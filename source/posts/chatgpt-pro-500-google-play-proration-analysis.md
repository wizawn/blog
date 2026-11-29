---
title: "$0.5 开出 ChatGPT Pro 500 的账单是怎么算出来的：复盘 BillingClient 隐藏商品、临期折算与宽限期错位"
date: 2026-11-29T22:30:00+08:00
lastmod: 2026-11-30T01:44:00+08:00
description: "复盘 $0.5 开出 $500 ChatGPT Pro 500 的订阅链路：从 BillingClient 拉出未停用隐藏档位、卡临期最后 44 分钟按比例补差价，到后端误信谷歌 30 天宽限期顺延时间的错位。"
categories: ["安全研究", "支付安全"]
tags: ["ChatGPT", "ChatGPT Pro 500", "Google Play", "BillingClient", "RevenueCat", "prorationMode", "订阅安全"]
draft: false
weight: 10
---

> 说明：本文复盘灵感来源于近期网络社区流传的公开讨论，全文仅作内购协议思路学习、支付架构交流与服务端防御参考，不提供任何利用工具，也不建议对相关漏洞进行实际利用（违规套利极易触发平台对账清退与账号封禁），适当了解底层状态机原理即可。

OpenAI 把高阶订阅拆成 $100、$200 和 $500 三档之后，顶配的 `ChatGPT Pro 500` 月费直接拉到了 $500，给到了约 25 倍 Plus 的算力池，取消了 Plus 档烦人的 5 小时滚动限流窗口，还单独开放了 Codex 与 ChatGPT Work 的 `Ultrafast` 8 倍速推理通道。结果这两天圈子里流出一批后台截图：有人一连搞出 27 个 `ChatGPT Pro 500` 现成号，每单在 `Google Play` 实付只有 $0.5（50 美分），挂上卡网截图时每个号里还稳稳躺着 26 天的 100% 满额周配额（Weekly Quota）。

前阵子我在 MuMu 模拟器里挂 Frida 借 Google One 进程调 `BillingClient`，刚把 [Ultra 20x 的 $0 隐藏试用拉出来跑通](/posts/google-ai-ultra-trial/)。当时怕脚本写歪手滑扣走 $199.99，我还特意往绑定的卡里只塞了 3 美元当防呆护栏；真没想到转头在 `ChatGPT Pro 500` 这条链路上，往虚拟卡里只留 $0.80 到 $1 的极限余额，反倒成了算准时间触发谷歌宽限期的关键一环。

群里转发的几份复盘把大致轮廓猜得八九不离十，不过细看里面的协议字段，把 `Claude Max` 拼成 `Marx` 的有之，编出谷歌根本不存在的 `PLAN_CHANGED` 通知枚举的也有之。趁着站里今年攒过几篇 `Google Play`、`RevenueCat` 和 `prorationMode` 的实测底稿，干脆把这条四方状态机错位的真实调用链、金额账本结构以及服务端止血逻辑完整顺一遍。

## 0x00 先把底账拎清：这枚 purchaseToken 是谷歌亲手签发的真票

整件事最反直觉的地方就在第一步：OpenAI 后端收到的那枚 `Pro 500` 购买凭据 `purchaseToken` 半点假都没掺，确确实实是谷歌官方服务器收完 $0.50 后亲手落库生成的真票。

刚接触安卓内购服务端验票的人，很容易顺着客户端思维以为后端调 `purchases.subscriptionsv2.get` 是在验什么"凭证签名"，或者习惯性去返回 JSON 的顶层找 `state = ACTIVE` 字段。之前在 [四种 ChatGPT 免费试用路子辟谣](/posts/chatgpt-pro-free-trial-methods-2026/) 里我们专门拆过这一层：`Google Play` 的 `purchaseToken` 本质上是一串不透明的服务端查库凭据（Opaque Token），压根算不上离线自包含签名的 JWT。只有手机本地 `BillingClient` 回调给客户端的 `Purchase` 对象里才会带一串 RSA 签名字段 `INAPP_DATA_SIGNATURE`；到了业务服务端或者订阅聚合层 `RevenueCat` 核销时，走的是 Google Cloud Service Account 的 OAuth 2.0 授权，直接调谷歌云端接口查账本：

```text
GET https://androidpublisher.googleapis.com/androidpublisher/v3/applications/com.openai.chatgpt/purchases/subscriptionsv2/tokens/{token}
```

这个 HTTPS 接口由谷歌云端账本库直接吐回 `SubscriptionPurchaseV2` 对象，全程不存在本地验签这一步。而在 `subscriptionsv2` 的真实结构里，顶层状态字段名叫 `subscriptionState`，具体的商品标识、最新成功扣款单号、到期时间锚点以及自动续订目录价全都挂在 `lineItems[]` 数组元素内部。刚花 $0.50 升完档的那一秒（记作 `T = 0`），谷歌账本吐回来的真实报文结构长这样：

```json
{
  "kind": "androidpublisher#subscriptionPurchaseV2",
  "startTime": "2026-11-29T15:16:00Z",
  "subscriptionState": "SUBSCRIPTION_STATE_ACTIVE",
  "linkedPurchaseToken": "gpa_old_go_or_plus_token_redacted",
  "acknowledgementState": "ACKNOWLEDGEMENT_STATE_ACKNOWLEDGED",
  "externalAccountIdentifiers": {},
  "lineItems": [
    {
      "productId": "oai.chatgpt.pro_500_tier_placeholder",
      "expiryTime": "2026-11-29T16:00:00Z",
      "latestSuccessfulOrderId": "GPA.3389-0000-0000-00000",
      "autoRenewingPlan": {
        "autoRenewEnabled": true,
        "recurringPrice": {
          "currencyCode": "USD",
          "units": "500",
          "nanos": 0
        }
      },
      "offerDetails": {
        "basePlanId": "monthly"
      }
    }
  ]
}
```

盯住上面的 `startTime`、`lineItems[0].expiryTime` 和 `recurringPrice` 看一眼就能发现两处极有迷惑性的细节：一方面，`recurringPrice` 里明晃晃写着 `"units": "500"`，很容易让人误以为这笔单子收了 $500；另一方面，订单是 `15:16:00Z` 生效的，状态堂堂正正写着 `SUBSCRIPTION_STATE_ACTIVE`，但 `expiryTime` 定在 `16:00:00Z`，离过期只剩短短 44 分钟。至于为什么 `productId` 我填了占位符，下一节马上细说。

## 0x01 前端撤了按钮，Play Console 没点 Deactivate 照样能拉出条码

正常打开安卓版 ChatGPT（`com.openai.chatgpt`）切到订阅页，客户端会先向自家网关发一条配置拉取请求：

```text
GET https://android.chat.openai.com/backend-api/accounts/check/v4-2023-04-27
```

早年我们在 [早期 ChatGPT Android 三类 0 元订阅漏洞复盘](/posts/gpt-plus-exploit-revenuecat-vulnerability/) 里抓过这条接口。服务端在这个口子上做了严格的菜单过滤，下发给普通客户端渲染的只有月费 $8 的 `ChatGPT Go` 和月费 $20 的 `ChatGPT Plus`，屏幕上连 `Pro 500` 的影子都见不着。

问题在于，"应用自己的接口给不给画按钮"跟"应用商店后台认不认这件商品"完全是两本账。这套前后端视图错位我们十一月刚在 Google One 双端连着撞见过两回：先是在安卓模拟器里，App 升级按钮死死绑在不带试用的 `g1.ai.pro` 上，同一个 30TB 档位底下却躺着带 4 个试用分支的 `g1.play.ai.pro`；紧接着上周写的 [iOS 免越狱改写 SKU 拿 Google AI Ultra 试用与一折价](/posts/ios-shadowrocket-google-ai-ultra-sku/) 里，也是在本地拦下 `one.google.com/ai` 与原生 `GetDynamicStorefrontInfo` 响应，把默认的 `g1.ios.*` 正价编号换成后台未关停的 `.acq` 隐藏促销编号直接拉起苹果 `StoreKit`。再往前翻 9 月份复盘过的 [iOS 端借 `buyProduct` 强开 ChatGPT Pro 20x](/posts/ios-chatgpt-pro20x-forced-subscription-apple-iap-2026/)，OpenAI 同样是把网页和客户端的购买入口全撤了，却没在 App Store Connect 里下架 `salableAdamId=6657954405`（内部名 `oai_chatgpt_pro_20000_1m`），结果拿着参数直敲 `MZBuy.woa/wa/buyProduct` 照样买得通。

顺手交代一下上面 JSON 里的商品 ID 占位符。平时大家口头讨论常拿 `pro_500` 当简写代号，不过只要掏过本机 Play 商店的 `/data/data/com.android.vending/databases/library.db`（现代 Android 默认开着 SQLite WAL 模式，查的时候记得连同旁边的 `library.db-wal` 一块合并读取）或者看过发往 `RevenueCat` 的核销包就知道，OpenAI 在安卓商店的商品命名一贯走 `oai.chatgpt.*` 前缀体系，比如 Plus 就叫 `oai.chatgpt.plus`。在没有从实测样本库里导出精确字符串之前，按 `oai.chatgpt.*` 同系独立商品来表述才不会误导人。

不少开发团队在后台把内测或灰度期的 `Pro 500` 一直挂着 `Active` 状态，主要是担心一旦关停会断掉内部测试号或存量订户的自动续费。其实翻一下 Play Console 的生命周期文档就能解开这个顾虑：`Google Play` 原生提供了停用基础方案（`Deactivate Base Plan`，对应 API `monetization.subscriptions.basePlans.deactivate`）的能力。点下 `Deactivate` 之后，已经订上这个方案的老用户每个月照常续费不受半点波及，但任何新设备再去调 `BillingClient.queryProductDetailsAsync()` 都再也查不出可下单的 `offerToken` 了。只关自家 `/backend-api/accounts/check` 的前端菜单，却让商店后台的 Base Plan 敞着 `Active` 大门，相当于把收银台条码直接留在了货架外面。

## 0x02 从 Claude Max 的模式 3 到卡最后 44 分钟的模式 2：把 BillingClient 调用链串起来看

光从 `BillingClient` 里查出 `Pro 500` 的 `ProductDetails` 和 `offerToken` 还不够。如果像当初开 Google One 免费试用那样直接走常规购买，收银台当场就要刷 $500 全款，卡里那点不到 1 美元的余额第一步就会被银行拒掉，什么凭据都拿不到。

把之前开 Google One 隐藏试用、7 月份 `Claude Max` 升档和这回 `ChatGPT Pro 500` 临期折算放在一块儿看，客户端底层的 `BillingClient` 调用链其实一脉相承。不管是哪个宿主 App，第一步都是塞入 `BillingClient.ProductType.SUBS` 调 `queryProductDetailsAsync` 把商店里处于 `Active` 状态的隐藏商品拉回进程内存；真正的分水岭在第二步拼装 `BillingFlowParams` 的时候：开 Ultra 20x 试用是白板新购，而从低价档跳上 `Pro 500` 则是在构建器里多挂了一个升级替换参数块，把旧订阅的 `purchaseToken` 和替换模式 `2`（`CHARGE_PRORATED_PRICE`）一块塞进去。

顺带理一下谷歌这套 API 的版本演进：早年 Billing Library v4 叫 `setReplaceProrationMode`，到了 v5.1 至 v6 标记过渡废弃并在 v7 彻底移除，统一收口为 `SubscriptionUpdateParams.Builder.setSubscriptionReplacementMode(...)`，等到了 v8.1+ 又进一步下沉进 `ProductDetailsParams.SubscriptionProductReplacementParams`。这里用最普及的 `SubscriptionUpdateParams` 写出核心调用结构（注意单元素列表直接用 Android JDK 原生自带的 `Collections.singletonList`，之前往宿主进程动态塞 `module.apk` 时我就吃过亏，不少宿主包没打或者混淆了 Guava 的 `ImmutableList`，用系统自带集合类最稳）：

```java
import java.util.Collections;

// 1. 查隐藏商品：与 Google One 拉 g1.play.ai.pro 完全一致，只认 Play Console 的 Active 状态
QueryProductDetailsParams queryParams = QueryProductDetailsParams.newBuilder()
    .setProductList(Collections.singletonList(
        QueryProductDetailsParams.Product.newBuilder()
            .setProductId(targetHiddenProductId) // 形如 oai.chatgpt.* 的独立高档商品 ID
            .setProductType(BillingClient.ProductType.SUBS)
            .build()))
    .build();

// 2. 拼升级参数：比白板新购多挂一段 SubscriptionUpdateParams，指定旧凭据与折算模式 2
BillingFlowParams.ProductDetailsParams productParams =
    BillingFlowParams.ProductDetailsParams.newBuilder()
        .setProductDetails(pro500Details)
        .setOfferToken(pro500OfferToken)
        .build();

BillingFlowParams flowParams = BillingFlowParams.newBuilder()
    .setProductDetailsParamsList(Collections.singletonList(productParams))
    .setSubscriptionUpdateParams(
        BillingFlowParams.SubscriptionUpdateParams.newBuilder()
            .setOldPurchaseToken(expiringGoOrPlusToken)
            .setSubscriptionReplacementMode(
                BillingFlowParams.SubscriptionUpdateParams.ReplacementMode.CHARGE_PRORATED_PRICE) // 整型常量 2
            .build())
    .build();
```

等 `launchBillingFlow(activity, flowParams)` 跑起来，SDK 内部把上面这堆对象打平塞进 `android.os.Bundle`，通过本地 Binder IPC 发给 `com.android.vending`（Play 商店进程）时，字典里躺着的就是我们熟悉的老朋友 `"prorationMode": 2` 和旧订阅令牌。

回想 2026 年 7 月我们在站里复盘过的 [Claude Android `prorationMode` 升档漏洞](/posts/google-play-ccmax-proration-vulnerability-2026/)（偶尔见人手滑把 `Claude Max` 打成 `Marx`，还以为年中那波也是卡临期，其实完全两码事）：当时是在 `Bundle.putInt` 那一层把 `"prorationMode"` 硬改成了 `3`（`WITHOUT_PRORATION`），刚花 $20 开完基础 Pro 下一秒就能免当期差价 $0 直升 $250 的 `Claude Max` 20x，根本不用熬时间。后来各家陆续封堵了未授权的 `WITHOUT_PRORATION`（模式 `3`），后端也开始紧盯实付 $0 的升档异常单，利用手法才顺着枚举表退到了模式 `2`（`CHARGE_PRORATED_PRICE`，按剩余周期比例当场补差价，且保持原续费时间锚点不变）。

这里藏着一个极关键的 `Google Play` 商品建模细节：为什么 Play 商店后台没拦住客户端自己传 `CHARGE_PRORATED_PRICE`？

翻开谷歌官方的订阅替换规则就能找到答案。如果开发者把 `Go`（$8）、`Plus`（$20）和 `Pro 500`（$500）建成同一个 `productId` 底下的三个不同 `basePlanId`，同商品内部切基础方案只认商店后台配死的扣费策略（`CHARGE_FULL_PRICE` 或 `WITHOUT_PRORATION`），客户端敢强传 `CHARGE_PRORATED_PRICE`，`BillingClient` 当场就会报 `Requested replacement mode is not supported` 把请求打回。偏偏 OpenAI 把不同档位拆成了彼此独立的 `oai.chatgpt.*` 商品 ID！在跨独立 `productId` 升级且单位时间单价上涨的场景下，`Google Play` 允许客户端自行指定替换模式：传模式 `5`（`CHARGE_FULL_PRICE`）会当场扣满 $500 开启新月度周期，并把旧档位没用完的那点残值折算成额外秒数顺延到末尾；传模式 `2`（`CHARGE_PRORATED_PRICE`）则保持原到期时间锚点 `lineItems[0].expiryTime` 纹丝不动，收银台只按下面这条公式收剩余时长的净差价：

```text
当场应补差价 = (新档月费 - 旧档月费) × (当前周期剩余时长 / 当前计费周期总时长)
```

挑跳板订阅时也有讲究：免费试用单一旦用 `CHARGE_PRORATED_PRICE` 往付费高档升，谷歌会当场终止免费试用期，而且试用资格受首购严控，远不如拿现成的低价付费档做跳板稳定。拿月费 $8 的 `ChatGPT Go` 来算一笔精确账：一个标准 30 天周期共 `43,200` 分钟，等这笔 Go 订阅熬到距离 `expiryTime` 只剩最后 `44` 分钟（剩余周期占比 `44 / 43200 ≈ 0.10185%`）时发起跨商品 `CHARGE_PRORATED_PRICE` 升级，月费差价基数是 `$500 - $8 = $492`，当场实收净差价就是：

```text
($500 - $8) × (44 / 43200) = $492 × 0.0010185 ≈ $0.50
```

要是拿月费 $20 的 `ChatGPT Plus` 当跳板，卡在最后 `45` 分钟升级，算出来同样严丝合缝：`$480 × (45 / 43200) = $0.50`。实操里还有一个细碎的税务小插曲：如果谷歌账号的付款资料没绑在俄勒冈（比如邮编 `97201`）这类免税州，收银台结账时还会在 `$0.50` 基础上叠几美分的州消费税，实扣落在 `$0.54` 上下。所以测试或批量跑单的虚拟卡里通常会留 `$0.80` 到 `$1.00` 的余额，既能稳稳过掉含税的折算差价，又能保证 44 分钟后面对 `$500` 正式续费时铁定余额不足拒付。钱一扣成，谷歌账单中心当场作废旧令牌并在新凭证里填上 `linkedPurchaseToken`，吐出了 `0x00` 里那张 `SUBSCRIPTION_STATE_ACTIVE` 的真凭实据。

## 0x03 根本没有 PLAN_CHANGED，真正的暗礁在第 45 分钟的 expiryTime 顺延

按理说，花 $0.50 只买到了最后 44 分钟的 `Pro 500`，44 分钟一过就该到头了，怎么会演变成 27 个号全都稳稳跑满近一个月？顺着通知链往下摸，就能看清整件事里最要命的两处状态机错位。

先把通知链路上的事件名对准。不少人直觉以为订阅换档时谷歌会推一个叫 `PLAN_CHANGED` 的事件，但去翻 `Google Play` 实时开发者通知（RTDN，`SubscriptionNotification.notificationType` 从 `1` 排到 `22`）的官方枚举表就会扑个空，里面压根没有 `PLAN_CHANGED` 这个名字。跨商品立即升级在谷歌眼里算作一笔带 `linkedPurchaseToken` 的新订阅购买，Cloud Pub/Sub 推过来的 `notificationType` 是 `4`（`SUBSCRIPTION_PURCHASED`）。再结合我们在 [Google Play 与 RevenueCat 订阅转移复盘](/posts/gpt-plus-google-play-subscription-transfer/) 里拆过的架构，ChatGPT 安卓端中间还垫着一层订阅聚合平台 `RevenueCat`（客户端付完钱调 `POST https://api.revenuecat.com/v1/receipts` 上送 `fetch_token`，配合服务端 RTDN 同步），`RevenueCat` 识别出同组档位切换后，往 OpenAI 业务后端转发的 Webhook 事件名叫 `PRODUCT_CHANGE`（常伴随 `INITIAL_PURCHASE`）。

第一处错位发生在收到升档事件的那一刻（`T = 0`）。OpenAI 的权益服务查完账本，看到 `subscriptionState` 是 `SUBSCRIPTION_STATE_ACTIVE`、商品对应 `Pro 500`，再加上 `autoRenewingPlan.recurringPrice` 写着 `$500`，没去管这张票离过期只剩 44 分钟，也没去调订单接口核对实收金额，直接按新开订户的标准流程给账号初始化了 100% 满额的 `Pro 500` 周配额（Weekly Quota）并打开 Codex `Ultrafast` 8 倍速算力池。光在这 44 分钟窗口里挂并发任务跑 `Ultrafast`，能消耗掉的推理算力就已经远超 50 美分了。

更深的一处暗礁藏在第 45 分钟（`T = +45m`）。

44 分钟到期点一到，`Google Play` 准时去那张虚拟卡上划扣第一笔正式的 $500 月费。卡里原本就只留了不到 1 美元，付完刚才那笔含税折算款早就剩不下几个子儿了，$500 扣款毫无悬念吃了银行拒付。扣款失败的瞬间，订阅自动转入 `Google Play` 的宽限期（Grace Period），谷歌推送 `notificationType = 6`（`SUBSCRIPTION_IN_GRACE_PERIOD`），`RevenueCat` 对应发出 `BILLING_ISSUE` 事件，同时继续把用户的 `entitlement` 维持在有效状态。

聊到宽限期，有两个细节特别容易让人踩空。第一个是后台可选的天数档位：在 Google Play Console 里，`3 天` 其实是周度（Weekly）订阅才有的选项；到了月度（Monthly）基础方案配置页，官方给的固定宽限期档位只有 `无（0 天，但谷歌底层仍强制保留至少 1 天静默扣款重试缓冲）`、`7 天`、`14 天` 和 `30 天`（外加可选的 `0` 到 `30 天` 动态智能恢复窗口）。批量起号触发顶格 `30 天` 宽限期之后，号商屯在手里过三四天再挂上卡网截图，页面上显示的剩余有效期自然就齐刷刷落在了 `26` 到 `27` 天。

第二个细节最隐蔽。第一眼看过去，直觉上最顺手的修法好像就是让 OpenAI 后端去读凭证里的 `expiryTime`，拿 `min(expiryTime, 30天)` 把自家权限周期截断，以为这样 44 分钟后权限就会自动收回。

真去拉一下第 45 分钟转入宽限期后的 `subscriptionsv2.get` 返回报文，就会迎面撞上暗礁。按照 Google Play Developer API 的设计，一旦续费扣款失败进入宽限期，谷歌服务端为了配合"宽限期内维持用户访问权限以便换卡"的机制，会自动把 `SubscriptionPurchaseV2` 里的 `lineItems[0].expiryTime` 动态往后顺延到宽限期结束的那一天！此时再去查同一枚 `purchaseToken`，返回的 JSON 已经变成了下面这副模样：

```json
{
  "kind": "androidpublisher#subscriptionPurchaseV2",
  "startTime": "2026-11-29T15:16:00Z",
  "subscriptionState": "SUBSCRIPTION_STATE_IN_GRACE_PERIOD",
  "linkedPurchaseToken": "gpa_old_go_or_plus_token_redacted",
  "acknowledgementState": "ACKNOWLEDGEMENT_STATE_ACKNOWLEDGED",
  "externalAccountIdentifiers": {},
  "lineItems": [
    {
      "productId": "oai.chatgpt.pro_500_tier_placeholder",
      "expiryTime": "2026-12-29T16:00:00Z",
      "latestSuccessfulOrderId": "GPA.3389-0000-0000-00000",
      "autoRenewingPlan": {
        "autoRenewEnabled": true,
        "recurringPrice": {
          "currencyCode": "USD",
          "units": "500",
          "nanos": 0
        }
      },
      "offerDetails": {
        "basePlanId": "monthly"
      }
    }
  ]
}
```

盯住 `2026-12-29T16:00:00Z` 这个新时间戳（同时注意 `latestSuccessfulOrderId` 依然停在最初那笔 $0.50 的差价单上，压根没有产生带 `..0` 后缀的首期续费成功单），问题一下子就通透了：哪怕业务后端在 `T = 0` 精确到毫秒读了 `lineItems[0].expiryTime` 把本地权限卡死在 44 分钟，只要它在第 45 分钟收到宽限期同步通知时照旧把 `SUBSCRIPTION_STATE_IN_GRACE_PERIOD` 当成有效态放行、继续照抄谷歌动态顺延后的新 `expiryTime`，所谓的 `min(expiryTime, 30天)` 截断逻辑当场就会被这个顺延出来的新日期覆盖掉。空卡账号就这么顺理成章地拿走了整整 30 天的 `Pro 500` 周配额刷新，直到宽限期耗尽跌入 `SUBSCRIPTION_STATE_ON_HOLD`（账号冻结期，`notificationType = 5`）或被风控脚本人工清退。

## 0x04 四方状态机与高算力订阅的成本错位

把整条链条拆回四个参与方各自的视角里，单拎出任何一方看，好像都是按文档办事：

| 参与角色 | 看到的输入与协议状态 | 按各自规则做出的动作 | 信任链条脱节的真因 |
|---|---|---|---|
| 客户端与菜单网关 | `/backend-api/accounts/check` 未返回 `Pro 500` | 界面隐藏购买按钮，默认普通用户无法触达 | `BillingClient.queryProductDetailsAsync` 只认商店 `Active` 状态，不认前端 UI 菜单 |
| Google Play 收银台 | 跨独立 `productId` 升级，传入模式 `2` 且结清 $0.50 差价 | 扣款记账，签发带 `linkedPurchaseToken` 的 `SUBSCRIPTION_STATE_ACTIVE` 凭证 | 不同档位拆成独立 `productId` 放开了客户端自选折算模式，44 分钟后扣 $500 失败又将 `expiryTime` 顺延 30 天 |
| RevenueCat 聚合层 | 收到客户端 `/v1/receipts` 令牌与谷歌 RTDN 通知 | 确认消费后向业务端推 `PRODUCT_CHANGE`，续费失败推 `BILLING_ISSUE` 但维持有效标记 | 忠实透传商店宽限期语义，未替上游业务区分"老订户换卡"与"首期全款从未结清"的极小额升档单 |
| OpenAI 权益后端 | 查 `subscriptionsv2.get` 见高档商品处于激活态及后续宽限期 | 初始化 100% `Pro 500` 周配额与 `Ultrafast` 通道，宽限期内持续按新 `expiryTime` 续命 | 误信目录价 `recurringPrice` 而未调 `orders.get` 核对实付金额，无条件给 $0.50 首升用户放行 30 天算力 |

为什么谷歌官方文档会建议开发者在 `SUBSCRIPTION_STATE_IN_GRACE_PERIOD` 期间继续保留用户权益？因为这套规则诞生在传统数字内容与工具型 SaaS 时代。你想想看，像 Spotify 听歌、云盘扩容、去广告会员或者电子报刊这类业务，多让一个信用卡刚过期的老用户白听半个月缓存音乐、多读几篇付费文章，平台付出的边际服务器成本几乎等于零；只要这半个月里有一半人顺手换上新卡续费成功，留存收益就远远大过那点带宽开销。

可一旦把这套"善意宽限期"原封不动搬到月费 $500、带 `Ultrafast` 8 倍速推理且没有 5 小时限流护栏的 `ChatGPT Pro 500` 身上，底层账本瞬间就崩了。大模型推理每跑一个 Token 都在机房里实打实地烧高优 GPU 算力，边际成本硬得像块铁板。对传统网盘来说只是"多挂半个月会员角标"的小事，落到高算力 AI 订阅上，直接变成了拿 50 美分门票敞开抽用一个月顶配 GPU 集群的出血口。

再把这回的安卓 `ChatGPT Pro 500` 跟我们站里今年先后拆过的另外三条移动内购链路摆到一张桌子上比对，整条攻防演进线就更清楚了：

| 站内复盘案例 | 目标平台与核心接口 | 钻进去的协议缝隙 | 实付资金成本与约束边界 |
|---|---|---|---|
| [Google One Ultra 20x](/posts/google-ai-ultra-trial/) | Android `BillingClient` (`g1.play.ai.pro`) | 前端绑无试用商品，同档隐藏商品挂着公开 `$0` 试用 `offerToken` | 实付 `$0`（依赖官方自己在后台留了促销分支，受无订阅与首购资格限制） |
| [Claude Max 20x](/posts/google-play-ccmax-proration-vulnerability-2026/) | Android IPC `Bundle` (`prorationMode = 3`) | 篡改跨进程参数强制走 `WITHOUT_PRORATION` 免当期差价立即升档 | 跳板实付 `$20`，升档补 `$0`（无需卡临期，但模式 `3` 极易被商店和后端一刀封死） |
| [iOS ChatGPT Pro 20x](/posts/ios-chatgpt-pro20x-forced-subscription-apple-iap-2026/) | iOS `MZBuy.woa/wa/buyProduct` | 前端撤入口但 App Store Connect 未下架 `Approved` 商品，抓五项鉴权直购 | 实付 `$200` 全款（`price=200000`，仅绕过停售入口限制，无法少交钱） |
| Android ChatGPT Pro 500 | Android `BillingClient` + `prorationMode = 2` + 宽限期 | 未 `Deactivate` 隐藏商品 + 跨 `productId` 临期 44 分钟折算 + 宽限期 `expiryTime` 顺延 | 临期跳板补 `$0.50` 撬动整月 `$500` 算力（不依赖官方留试用分支，攻击面最宽） |

## 0x05 真正能焊死口子的修法：从 Play Console 收口到跨区同币种对账

聊到加固方案，首先得排除掉"在客户端调 `launchBillingFlow` 前加一道服务端资格预检"这种思路：`launchBillingFlow` 是在用户手机进程里直接走本地 Binder IPC 找 `com.android.vending` 拉收银台，压根不经过业务服务端；调用方既然都能在进程内存里自己塞 `productId` 和 `prorationMode = 2`，写在客户端 Java 层的前置预检自然拦不住任何请求。真正管用的防线必须全部落在 Play Console 商品目录与业务服务端核销状态机里。

第一道锁扣在 Play Console 的商品状态与目录结构上。凡是还没准备全量开放的内测档或已停售档位，直接在后台把对应的 Base Plan 设为 `Deactivated`（停用），老订户续费纹丝不动，外部调 `queryProductDetailsAsync()` 则再也拉不出 `offerToken`。同时在规划订阅目录时，把 `Go`、`Plus`、`Pro` 等同族互斥档位合并成同一个 `productId` 底下的多个 `basePlanId`，从根源上消除跨独立 `productId` 升降级的空间，让 Play 商店自己在服务端把客户端传上来的 `CHARGE_PRORATED_PRICE` 拒掉，高价值升档统一锁死 `CHARGE_FULL_PRICE`。

第二道锁扣在业务服务端联查 `subscriptionsv2.get` 与 `orders.get` 的状态机里。很多后端开发没想过去调订单接口，是因为看了一眼 `SubscriptionPurchaseV2` 里的 `autoRenewingPlan.recurringPrice` 写着 `"units": "500"` 就觉得稳了；其实按谷歌官方文档，`recurringPrice` 永远只代表该基础方案未来续订时的目录挂牌价，根本不反映当期升级折算或促销实收了多少钱！要查真实入账金额，必须拿 `lineItems[0].latestSuccessfulOrderId` 再调一次订单详情接口：

```text
GET https://androidpublisher.googleapis.com/androidpublisher/v3/applications/com.openai.chatgpt/orders/{orderId}
```

写这段跨国对账逻辑时，有三个特别容易翻车的工程坑必须一并填平。第一个是金额精度与 Proto3 零值缺省问题：之前我们在 iOS `MZBuy` 那篇里提过苹果老协议用千分位 `milli-units`（`10^-3`，`$200` 记作 `200000`），安卓客户端本地 `BillingClient` 的 `getPriceAmountMicros()` 用的是微单位 `micros`（`10^-6`），而服务端 `subscriptionsv2` 的 `recurringPrice` 以及 `orders.get` 返回的 `lineItems[0].total`、`lineItems[0].tax` 统一采用谷歌标准 `Money` 结构，拆成整元字符串 `units` 加十亿分位整数 `nanos`（`10^-9`）。注意在谷歌的 Proto3 JSON 序列化里，当整元部分为 `0`（比如一笔含 4 美分州税的 `$0.54` 折算单）时，服务端有时会直接省掉 `"units"` 键只吐回 `{"currencyCode": "USD", "nanos": 540000000}`，解析时务必对缺省键做 `0` 兜底。

第二个加第三个坑连在一块儿：千万别硬编码 `"USD"` 浮点数，更不能不分青红皂白对所有国家一刀切执行 `total - tax`！在美加地区（`US` / `CA`），Play Console 的目录挂牌价 `recurringPrice`（如 `$500`）是税前价，含税州用户实付 `total = $540`、`tax = $40`，这时候确实得算 `total - tax` 才能跟 `$500` 对齐；可到了欧盟（比如德国 19% VAT）、英国（20% VAT）或日本（10% 消费税）等税内价地区，商店目录价 `recurringPrice`（如 `€500`）本身就是含税总价！一位正价付了 `total = €500.00` 的德国老订户，订单里同样带着内含税字段 `tax = €79.83`，如果你无脑拿 `total - tax` 扣成 `€420.17`（只占 `€500` 的 84%），整个欧洲和英国的正价老用户都会跌破 95% 阈值被当场误杀！

好在谷歌在 `Order` 顶层专门留了一个布尔字段 `orderDetails.taxInclusive` 来标明目录价是否含税：为真时直接拿 `total` 比对同币种的 `recurringPrice`，为假时再拿 `total - tax` 比对。再配合客户端下单调 `setObfuscatedAccountId` 写入 64 位 SHA-256 账号哈希（恰好卡满谷歌该参数 `64` 字符的硬上限且不含明文隐私；注意服务端 `SubscriptionPurchaseV2` 读回时的字段名多了个词，叫 `externalAccountIdentifiers.obfuscatedExternalAccountId`，别顺手写成客户端那个短名字），就能写出零汇率表、零浮点误差且通杀全球税制的准入状态机：

```python
import hashlib
from datetime import datetime, timezone


def money_to_nanos(money: dict) -> int:
    if not money:
        return 0
    return int(money.get("units") or 0) * 1_000_000_000 + int(money.get("nanos") or 0)


def evaluate_play_pro500_entitlement(
    sub_v2: dict,
    latest_order: dict,
    current_account_id: str,
    prior_full_cycle_settled: bool = False,
) -> dict:
    # 1. 核对 obfuscatedExternalAccountId（客户端 setObfuscatedAccountId 写入的 64 位 SHA-256）
    expected_hash = hashlib.sha256(current_account_id.encode("utf-8")).hexdigest()
    ext_ids = sub_v2.get("externalAccountIdentifiers") or {}
    if ext_ids.get("obfuscatedExternalAccountId") != expected_hash:
        return {"grant": False, "reason": "account_id_mismatch"}

    state = sub_v2.get("subscriptionState", "")
    line_items = sub_v2.get("lineItems") or []
    if not line_items:
        return {"grant": False, "reason": "empty_line_items"}

    target_product_id = line_items[0].get("productId", "")
    recurring_price = (line_items[0].get("autoRenewingPlan") or {}).get("recurringPrice") or {}
    recurring_nanos = money_to_nanos(recurring_price)
    order_items = latest_order.get("lineItems") or [{}]
    matched_order_item = next(
        (it for it in order_items if it.get("productId") == target_product_id),
        order_items[0],
    )
    order_total = matched_order_item.get("total") or {}
    order_tax = matched_order_item.get("tax") or {}

    if recurring_nanos <= 0 or order_total.get("currencyCode") != recurring_price.get("currencyCode"):
        return {"grant": False, "reason": "invalid_or_mismatched_currency"}

    # 按 orderDetails.taxInclusive 区分欧日英税内价与美加税外价，跟同币种目录价对齐
    tax_inclusive = bool((latest_order.get("orderDetails") or {}).get("taxInclusive", False))
    comparable_paid_nanos = (
        money_to_nanos(order_total)
        if tax_inclusive
        else max(0, money_to_nanos(order_total) - money_to_nanos(order_tax))
    )
    full_cycle_threshold = (recurring_nanos * 95) // 100
    has_settled_full_cycle = prior_full_cycle_settled or (comparable_paid_nanos >= full_cycle_threshold)

    expiry_str = line_items[0]["expiryTime"]
    expiry_dt = datetime.fromisoformat(expiry_str.replace("Z", "+00:00"))
    remaining_sec = max(0.0, (expiry_dt - datetime.now(timezone.utc)).total_seconds())

    # 2. 宽限期核验：从未结清过至少一期全款周期的升档单，严禁借动态顺延的 expiryTime 续命
    if state == "SUBSCRIPTION_STATE_IN_GRACE_PERIOD":
        if not has_settled_full_cycle:
            return {
                "grant": False,
                "downgrade_to": "free_or_previous_tier",
                "reason": "grace_period_without_prior_full_payment",
            }
        # 真正付过全款的老订户仅保留最多 72 小时换卡缓冲，不盲信顺延 30 天的 expiryTime
        return {"grant": True, "quota_mode": "grace_capped_72h"}

    if state != "SUBSCRIPTION_STATE_ACTIVE":
        return {"grant": False, "reason": f"inactive_state:{state}"}

    # 3. 激活态核验：拦截可比实付不足目录价 1% 或剩余不足 24 小时的临期折算升档，其余按比例缩放配额
    if sub_v2.get("linkedPurchaseToken") and not has_settled_full_cycle:
        if remaining_sec < 86400 or comparable_paid_nanos * 100 < recurring_nanos:
            return {
                "grant": False,
                "reason": "micro_prorated_upgrade_blocked_pending_full_charge",
            }
        quota_scale_bps = min(10000, (comparable_paid_nanos * 10000) // recurring_nanos)
        return {
            "grant": True,
            "expires_at": expiry_str,
            "weekly_quota_scale_bps": quota_scale_bps,
        }

    return {"grant": True, "expires_at": expiry_str, "weekly_quota_scale_bps": 10000}
```

把这套跨区同币种联查闸门立在服务端再回头看：第 45 分钟 `$500` 续费拒付刚滑进 `SUBSCRIPTION_STATE_IN_GRACE_PERIOD`，后端拿 `GPA.3389-0000-0000-00000` 去 `orders.get` 一拉，扣掉州税后的 `comparable_paid_nanos` 只有 `500_000_000`（`$0.50`），跟 `recurringPrice` 的 `500_000_000_000`（`$500.00`）差了整整一千倍，历史全款结清标记为假，高优算力当场就会熔断回收，谷歌把 `lineItems[0].expiryTime` 往后顺延再多天也撬不动半点 `Ultrafast` 配额。做订阅计费系统迟早得认清一个事实：第三方应用商店的收银台只管把它自己那本财务账算平，至于一张只收了 50 美分的合法收据值不值得换走你机房里五百美金的推理算力，这笔账只能由业务后端自己攥在手里算。

---

*本文灵感源于网络公开讨论，所涉协议结构与状态枚举均基于公开开发者文档整理，仅提供安全架构思路学习与防御参考，不建议对相关漏洞进行任何实际利用。*
