---
title: "Google Play Billing 多行订阅与 KEEP_EXISTING 踩坑复盘：从 BillingClient 枚举错位看 Google AI Ultra 状态机"
date: 2026-12-04T01:30:00+08:00
lastmod: 2026-12-04T04:05:00+08:00
description: "复盘 Google Play Billing 多行订阅与 KEEP_EXISTING 状态机：厘清 BillingClient 8.1+ 枚举 4/5/6 位移、两级互斥、WAL 掏库与多跳洗记录，附跨平台防御审计工具。"
categories: ["安全研究", "支付安全"]
tags: ["Google Play", "BillingClient", "Google One", "Google AI Ultra", "多行订阅", "Frida", "订阅安全"]
draft: false
weight: 10
---

> 说明：本文复盘灵感来源于近期公开技术讨论与社区研究样本，全文仅作内购协议思路学习、SDK 版本演进复盘与服务端防御参考，不提供任何利用工具，也不建议对相关漏洞进行实际利用（违规套利极易触发平台对账清退与账号封禁）。

前阵子在 macOS 的 MuMu 模拟器里挂 Frida 17.26.4 进 `Google One` 进程调 `BillingClient`，刚把 [Google AI Ultra 20x 的 $0 隐藏试用拉出来跑通](/posts/google-ai-ultra-trial/)。当时为了防脚本写歪手滑刷走 `$199.99` 月费，我特意在绑定的卡里只留了 `$3` 当物理护栏。

不过那会儿折腾的思路还停留在单行订阅上。只要账号里原本挂着旧方案，或者缺了首购新客资格，对着不带试用分支的日常正价款 `g1.ai.pro`（30TB，`$199.99`/月）就只能干瞪眼。

最近技术社区里流出一份围绕 `Google Play Billing` 多行订阅（官方叫 `Subscriptions with add-ons`）展开的研究样本，里面配了编排脚本 `multiline_ultra.py`、独立 Frida 脚本 `plan_a.js` 和一个单独编译的 `module_910.apk`。它换了个更细的切入角度：先把低价基础存储档与附加项捆进同一笔订阅，再用行项目级的 `KEEP_EXISTING` 钉住基础项、拿 `WITHOUT_PRORATION` 把附加项替换成正价 `g1.ai.pro`，最后靠差集省略把基础项剥掉。

把这份样本的说明文档、源码和早晚两个打包版本逐行过了一遍，底层的三阶段状态机确实值得拆透，但里面的版本归属、枚举常量表和工程实现也埋了一地暗雷：把 `8.1.0` 就有的接口算到 `9.1.0` 头上，把新旧两套 `ReplacementMode` 的整数 `4` 和 `5` 抄反（按错表传参会当场扣穿 `$199.99` 全款），漏拷 SQLite 的 `-wal` 日志却怪本地缓存有延迟，甚至在第三阶段落盘状态时留了个必崩的 `KeyError`。

这篇笔记把整套多行订阅协议的真实版本脉络、枚举位移、两级参数互斥、代码静态审计坑点、跨篇演进对照以及服务端 `lineItems[]` 多跳对账逻辑从头顺一遍，文末顺手附上一套纯标准库编写的跨平台防御性审计工具（Windows / macOS / Linux 离线直接跑）。

## 0x00 先把 BillingClient 的版本演进账算准

拆开样本目录里的 `module_910.apk` 看一眼，里面就躺着一个单 `classes.dex`，干的活跟我们之前往 `/data/local/tmp/module.apk` 塞的那个辅助包一模一样。因为 `Google One`（`com.google.android.apps.subscriptions.red`）本体没有直接打包全套公开 Java 层的结算类，挂进进程后得靠 `DexClassLoader` 把外部 DEX 动态加载进来调 API。

大概是文件名里带了个 `910`，社区几份笔记顺口写成了"`7.0` 起引入多行订阅、`9.1.0` 新增 `SubscriptionProductReplacementParams`"。拿 `developer.android.com` 的发行说明一条条核对，这两个版本号全安错了地方。

客户端对多行订阅（`Subscriptions with add-ons`）的基础支持，早在 `Play Billing Library 5.0+` 就落地了，对应谷歌云端 `purchases.subscriptionsv2` 的多行项 `lineItems[]` 模型。官方文档对这套机制划了三条硬约束：单次 `launchBillingFlow` 最多塞 `50` 个商品（已有活跃项加新增项合计），所有行项目必须共用同一个计费周期且均为自动续费基础方案（不能把包年主项和包月附加项混在一起，也不能往多行里混预付费方案），另外韩国（`KR`）等个别地区暂不支持多行加购。

到了 `7.0.0`，谷歌主推的是分期付款订阅（Installment subscriptions）、预付费待处理交易，以及用来收口待处理购买开关的 `PendingPurchasesParams`，顺手彻底删掉了 v4 遗留的 `setReplaceProrationMode`。

真正让老 Frida 脚本一升级就集体报错的分水岭，是 `2025-06-30` 发布的 `8.0.0`。这个大版本一口气动了三处地方：第一，`BillingClient.Builder` 彻底移除了无参的 `enablePendingPurchases()`，强制构造并传入 `PendingPurchasesParams.newBuilder().enableOneTimeProducts().build()`；第二，`ProductDetailsResponseListener.onProductDetailsResponse` 的第二个参数从裸 `List<ProductDetails>` 换成了包装类 `QueryProductDetailsResult`，有效商品改调 `getProductDetailsList()`，查不到或地区无权的商品 ID 单独分流进 `getUnfetchedProductList()`。

第三处是新增了 `enableAutoServiceReconnection()` 自动重连选项。去翻 `plan_a.js` 的反射兼容分支，能明显看到它专门绕的就是前两道坎。

至于整套多行替换最核心的 `ProductDetailsParams.SubscriptionProductReplacementParams` 和行项目级 `KEEP_EXISTING` 模式，真正登场的是 `2025-11-06` 发布的 `8.1.0`（同一版还新增了 `Purchase.isSuspended()` 用来拦截挂起订阅）。就在 `8.1.0` 发布的同时，谷歌正式给原先挂在整笔订阅层面的 `SubscriptionUpdateParams.Builder.setSubscriptionReplacementMode()` 打上了 `@Deprecated` 废弃标记，并在 Javadoc 里白纸黑字写明新旧两级严禁混用。

再往后，`2026-05-19` 的 `9.0.0` 升级了 `targetSdkVersion 35` 适配、把 Play 商店被系统禁用时的返回码从 `ERROR` 细分成了 `BILLING_UNAVAILABLE`、补了应用内涨价同意弹窗并清理旧废弃接口；而 `2026-06-18` 的 `9.1.0` 新增的是外部计费选择 `Billing Choice` 系列接口（`getBillingChoiceInfoAsync()`、`showBillingProgramInformationDialog()` 等）。拿 `9.1.0` 编译的 `module_910.apk` 只是顺带继承了 `8.1.0` 早就定型的行项目替换类，把版本线对准，后面看兼容性分支和报错码才不会发懵。

## 0x01 差一个数字就扣穿 $199.99：ReplacementMode 整型 4/5/6 的位移碰撞

在 Frida 的 JS 环境里调 Java 构建器，很多人懒得一层层反射读静态内部类常量，习惯直接往 `setReplacementMode(int)` 里塞裸整数。单行订阅时代这么写还能凑合，到了 `8.1.0+` 的行项目级接口里，谷歌重排了整型枚举的座次。这也是样本代码注释（`plan_a.js` 第 346 行）和原稿对照表里最让人后背发凉的硬伤。

先把 v4 时代淘汰掉的老名字清干净：像 `IMMEDIATE_WITH_TIME_PRORATION`、`IMMEDIATE_AND_CHARGE_PRORATED_PRICE`、`IMMEDIATE_WITHOUT_PRORATION`、`IMMEDIATE_AND_CHARGE_FULL_PRICE` 这串带 `IMMEDIATE_` 前缀的名字，从 v5 起就已经被精简后的 `ReplacementMode` 取代。

真正要命的位移发生在 `4`、`5`、`6` 这三个整数槽位上。把已废弃的订阅级 `SubscriptionUpdateParams.ReplacementMode` 跟 `8.1.0+` 新增的行项目级 `SubscriptionProductReplacementParams.ReplacementMode` 摆在一张表里逐个核对：

| 整型值 | 旧订阅级 `SubscriptionUpdateParams.ReplacementMode` | 新行项目级 `SubscriptionProductReplacementParams.ReplacementMode`（`8.1.0+`） | 按错表混传的实际结算后果 |
|---|---|---|---|
| `0` | `UNKNOWN_REPLACEMENT_MODE` | `UNKNOWN_REPLACEMENT_MODE` | 默认未知占位，新旧一致 |
| `1` | `WITH_TIME_PRORATION` | `WITH_TIME_PRORATION` | 立即切换并把剩余价值折算为时长，新旧一致 |
| `2` | `CHARGE_PRORATED_PRICE` | `CHARGE_PRORATED_PRICE` | 仅限升级：保持原到期锚点，当场补收剩余周期净差价 |
| `3` | `WITHOUT_PRORATION` | `WITHOUT_PRORATION` | 立即切换且当期补 `$0` 差价，下个周期按新价扣款 |
| `4` | 空缺（未定义任何枚举常量） | `CHARGE_FULL_PRICE` | 误拿 `4` 当 `DEFERRED` 传进新接口，收银台当场扣穿 `$199.99` |
| `5` | `CHARGE_FULL_PRICE` | `DEFERRED` | 旧接口 `5` 是当场扣全款，新行项目接口 `5` 才是下周期延迟生效 |
| `6` | `DEFERRED` | `KEEP_EXISTING` | 旧接口 `6` 走延迟切换，新行项目接口 `6` 才是原样保留该行项目 |

撞车原因一眼就能看穿。老的 `SubscriptionUpdateParams.ReplacementMode` 里，整数 `4` 历史上一直空着，全额扣款和延迟生效分别占 `5` 和 `6`。`8.1.0` 新建行项目级枚举时，谷歌顺手把空着的 `4` 填上了：`CHARGE_FULL_PRICE` 往前挪到 `4`，`DEFERRED` 往前挪到 `5`，腾出的 `6` 交给了 `KEEP_EXISTING`。

样本注释第 346 行和配套文档把新表写成 `4 = DEFERRED`、`5 = CHARGE_FULL_PRICE`，刚好把最关键的两个扣费动作彻底颠倒。如果有人照着这张错表往 `8.1.0+` 的行项目接口里塞 `4`，满心以为给 `$199.99` 的 `g1.ai.pro` 排了个安全的下周期延迟切换，收银台实际收到的是 `CHARGE_FULL_PRICE`，点完确认当场刷走 `$199.99` 全款。反过来，在旧订阅级接口里硬塞 `6` 想保留原项，发出去的其实是 `DEFERRED`。

在支付协议研究里，绑一张只留 `$3` 余额的限额卡真算不上小题大做。一个数字写偏，就是实打实的两百美金学费。

## 0x02 SKU 命名纠偏、三阶段状态机与两级参数互斥

动手拆状态机前，先把 `Google One` 目录里几个常被贴错标签的商品 ID 对齐。这一块刚好能接上我们半个月前在 [Google AI Ultra 试用实录](/posts/google-ai-ultra-trial/) 里拖 `StoragePlansDataCache.db` 查出来的原始记录。

标准美区付款资料下，常见的低价基础档是 `g1.100gb`（100GB，`$1.99`/月）；常见同周期附加项有 `g1.workspace_addon`（`Google One` 底下的 Gmail 与 Workspace 附加功能，标价 `$2.00`/月，别跟独立定价 `$9.99`/月的 `Google Workspace Individual` 搞混）和 `g1.youtube_premium_individual_add_on`。

至于样本脚本 `multiline_ultra.py` 默认写死的 `g1.30gb`（约 `$0.89`/月），它其实是 `Google One Lite`（30GB 单人基础档，砍掉了家庭共享与高阶 AI 权益），只在印度（`₹59`/月）、巴西、印尼等少数新兴市场供应。拿美区账号去查 `g1.30gb`，`BillingClient 8.0+` 会直接把它丢进 `getUnfetchedProductList()`，所以原稿实测时也临时换成了 `g1.100gb`。

另一个被贴错标签的是 `g1.play.helium`（`$4.99`/月）。原稿把它标成了 `Google One Pro`，但翻回我们置顶那篇自己拖出来的缓存库清单就对上号了：`g1.helium` 对应的是 `400GB` 档位，也就是 `Google AI Plus` 400GB（`$4.99`/月，往上 2TB 档是 `$9.99`/月）；真正的美区 `Google AI Pro`（`g1.2tb.ai`，已扩到 5TB）是 `$19.99`/月，`Google AI Ultra` 5x（20TB）是 `$99.99`/月、20x（30TB）是 `$199.99`/月（另有一个无试用的 `g1.30tb` 卖 `$149.99`/月）。你看 `g1.helium` 配 `g1.play.helium`、`g1.ai.pro` 配 `g1.play.ai.pro`，加上 Ultra 5x（20TB）的 `g1.play.20tb`，带试用的渠道款名字里清一色嵌着 `play`。只不过不同付款资料国家下发的目录和币种差异很大，单账号扫出的价格千万别直接当全球统一定价。

理清 SKU 之后，再看三阶段多行状态机是怎么转起来的。

第一阶段是双项同周期建单。客户端构造 `BillingFlowParams` 时，往 `productDetailsParamsList` 同时放两个月付（`P1M`）商品，例如 `g1.100gb` 配 `g1.workspace_addon`。结账落库后，Play 服务端签发一枚多行 `purchaseToken`，账本的 `lineItems[]` 里并排躺着两项，共用同一个续费周期锚点。

第二阶段是锚定基础项、替换附加项。拿着第一阶段的旧令牌发起订阅更新，列表里仍传两项，分别挂载 `8.1.0+` 的行项目级替换参数：对 `g1.100gb` 设 `oldProductId = "g1.100gb"`、`KEEP_EXISTING`（`6`）且不传 `offerToken`，把整笔订阅的计费周期稳稳钉住；对新塞进来的正价 `g1.ai.pro`，设 `oldProductId = "g1.workspace_addon"`、`WITHOUT_PRORATION`（`3`）。只要商店后台没在服务端封死跨商品附加项的免差价替换，收银台就会维持 `g1.100gb` 不动，把附加项当场换成 `g1.ai.pro`，当期补差 `$0`，签发包含 `["g1.100gb", "g1.ai.pro"]` 的第二枚令牌。

这里有个挺有意思的界面细节。第二阶段刚把组合换成 `["g1.100gb", "g1.ai.pro"]` 时，切回 `Google One` 客户端主界面看，顶上显示的会员等级居然还死死停在 `Basic (100GB)`，表面完全看不出肚子里已经挂了 Ultra；一直等到第三阶段把 `g1.100gb` 剥离，客户端 UI 才刷新成 `Google AI Ultra`。这暴露出展示层把排在前面的基础存储项当成了主套餐锚点，跟后面 `0x04` 要讲的服务端 `lineItems[0]` 掩护效应如出一辙。

第三阶段是靠差集省略剥离基础项。拿着第二枚令牌再发一次更新，`productDetailsParamsList` 里只放 `g1.ai.pro`（挂 `KEEP_EXISTING`），故意不传 `g1.100gb`。按官方 `8.1.0+` 规范写出来的合规参数结构如下（列表直接用 JDK 原生的 `Arrays.asList` 与 `Collections.singletonList`，省得撞上宿主进程缺失或混淆 Guava `ImmutableList` 的老坑）：

```java
import java.util.Arrays;
import java.util.Collections;
import com.android.billingclient.api.BillingFlowParams;
import com.android.billingclient.api.BillingFlowParams.ProductDetailsParams;
import com.android.billingclient.api.BillingFlowParams.ProductDetailsParams.SubscriptionProductReplacementParams;
import com.android.billingclient.api.BillingFlowParams.ProductDetailsParams.SubscriptionProductReplacementParams.ReplacementMode;

// 阶段二结构示意：基础项设 KEEP_EXISTING (6) 且不传 offerToken，附加项走独立行项目替换
ProductDetailsParams keepBaseParams = ProductDetailsParams.newBuilder()
    .setProductDetails(base100GbDetails)
    // 官方规范：KEEP_EXISTING 保留既有周期与优惠阶段时，不调用 setOfferToken()
    .setSubscriptionProductReplacementParams(
        SubscriptionProductReplacementParams.newBuilder()
            .setOldProductId("g1.100gb")
            .setReplacementMode(ReplacementMode.KEEP_EXISTING) // 整型常量 6
            .build())
    .build();

ProductDetailsParams replaceAddonParams = ProductDetailsParams.newBuilder()
    .setProductDetails(ultraDetails)
    .setOfferToken(ultraBaseOfferToken)
    .setSubscriptionProductReplacementParams(
        SubscriptionProductReplacementParams.newBuilder()
            .setOldProductId("g1.workspace_addon")
            .setReplacementMode(ReplacementMode.WITHOUT_PRORATION) // 整型常量 3
            .build())
    .build();

BillingFlowParams stage2Flow = BillingFlowParams.newBuilder()
    .setProductDetailsParamsList(Arrays.asList(keepBaseParams, replaceAddonParams))
    .setObfuscatedAccountId(accountSha256Hex)
    .setSubscriptionUpdateParams(
        BillingFlowParams.SubscriptionUpdateParams.newBuilder()
            .setOldPurchaseToken(stage1PurchaseToken)
            // 严禁在此同时调用已废弃的 setSubscriptionReplacementMode()，否则必报 code = 5
            .build())
    .build();

// 阶段三结构示意：仅保留 g1.ai.pro 一项，省略 g1.100gb 触发到期延迟移除
ProductDetailsParams keepUltraOnlyParams = ProductDetailsParams.newBuilder()
    .setProductDetails(ultraDetails)
    .setSubscriptionProductReplacementParams(
        SubscriptionProductReplacementParams.newBuilder()
            .setOldProductId("g1.ai.pro")
            .setReplacementMode(ReplacementMode.KEEP_EXISTING)
            .build())
    .build();

BillingFlowParams stage3Flow = BillingFlowParams.newBuilder()
    .setProductDetailsParamsList(Collections.singletonList(keepUltraOnlyParams))
    .setObfuscatedAccountId(accountSha256Hex)
    .setSubscriptionUpdateParams(
        BillingFlowParams.SubscriptionUpdateParams.newBuilder()
            .setOldPurchaseToken(stage2PurchaseToken)
            .build())
    .build();
```

第三阶段正是原稿概念搅得最浑的地方。有人试了"方案 A"（`g1.ai.pro` 设 `keep: false`、带 `offerToken`，外层挂订阅级 `setSubscriptionReplacementMode(3)`），看到 `launchBillingFlow` 返回 `code = 0`、收银台拉起后弹出 `"您已经拥有此内容"`，就下结论说这是踩中了"未文档化的隐式两级参数互斥"。

这就把两件毫不相干的校验混成了一锅粥。

先看方案 A 为什么弹 `"您已经拥有此内容"`。方案 A 的分支压根没调用 `setSubscriptionProductReplacementParams()`，整包参数里没有半个行项目级替换对象，哪来的两级互斥？它撞上的是 Play 收银台的重复持有校验（`BillingResponseCode.ITEM_ALREADY_OWNED`，`code = 7`）：`stage2PurchaseToken` 肚子里已经躺着激活态的 `g1.ai.pro`，你既没声明 `KEEP_EXISTING` 继承原项，又重新塞了 `offerToken`，服务端自然按重复新购拦下。

再看切到"方案 B"后为什么必须删掉外层的订阅级模式。方案 B 给 `g1.ai.pro` 挂了 `SubscriptionProductReplacementParams`（`KEEP_EXISTING = 6`，且按规范省掉 `setOfferToken()`）。一旦列表里任意一项启用了行项目级替换，外层已废弃的 `setSubscriptionReplacementMode()` 就绝不能再调。这条规矩半点都不神秘，Android 官方 Javadoc 原话早就写得清清楚楚：`"Do not call this if ProductDetailsParams.setSubscriptionProductReplacementParams is called for any product in BillingFlowParams#getProductDetailsParamsList."` 两边同时传值，SDK 本地预检直接返回 `DEVELOPER_ERROR`（`code = 5`），连收银台弹窗都不会拉起。

还有一个容易滑过去的账本细节：第三阶段把 `g1.100gb` 从列表里省略掉（Omission = Removal），基础项并不会在点完确认的那一秒立刻蒸发。按照 `Subscriptions with add-ons` 规则（`multiline_ultra.py` 第 475 行的 `select_deferred_strip_purchase` 也印证了这一点），省略已有行项目触发的是到期延迟移除。谷歌服务端会在 `SubscriptionPurchaseV2.lineItems[]` 对应的 `g1.100gb` 条目下挂上 `"deferredItemRemoval": {}`（与同级 `deferredItemReplacement` 互斥）。当前已付周期走完前，Play 订阅管理页里可能仍看得到双项组合，等到下个续费日才停止对 `g1.100gb` 计费并正式移出。

## 0x03 本地掏库、ART 段错误与参考代码的静态审计坑点

协议状态机画通只是第一步，真去核验本地数据库或者细读 `plan_a.js`、`multiline_ultra.py` 这套脚本时，底下的工程暗坑一串接着一串。

第一个容易写反的条件，是 `library.db` 原始回执 JSON 里的 `purchaseState` 数字跟 Java API 返回值对不上号。打开 `/data/data/com.android.vending/databases/library.db` 的 `ownership` 表（`doc_type = 15` 对应订阅记录），看到 `inapp_purchase_data` 列里写着 `"purchaseState": 0`，很多人按直觉记成 `0 = 已购买, 1 = 待处理`。

翻原始回执（也就是 `Purchase.getOriginalJson()`）的真实定义其实是：`0` 代表 `PURCHASED`（已购买），`1` 代表 `CANCELED`（历史取消或退款态），`4` 才代表 `PENDING`（待处理，比如便利店现金待付）。平时安卓开发调 Java 层的 `Purchase.getPurchaseState()` 拿到的是 SDK 内部 `switch` 二次转译后的值：只把 `4` 映成 `PurchaseState.PENDING`（`2`），其余非 `4` 分支一律默认返回 `PurchaseState.PURCHASED`（`1`），把 `0` 留给 `UNSPECIFIED_STATE`。轮询脚本如果拿原始库里的 `1` 当待处理单傻等，根本等不来激活。

顺着 `library.db` 往下看，样本代码掏本地库的写法连踩了三颗雷。

第一颗雷在 `plan_a.js` 第 464 行的 `VERIFY_LIBRARY`。脚本注入在 `Google One` 宿主进程里，拿的只是普通应用沙盒 UID，代码却直接 `Runtime.getRuntime().exec(["/system/bin/sh", "-c", "sqlite3 /data/data/com.android.vending/..."])` 跨沙盒硬读 Play 商店私有目录。既没走 `su -c` 提权，也没读子进程的 `getErrorStream()`，`Permission denied` 被吞得干干净净，日志永远只吐 `0 records found`。同样地，原稿里在宿主机敲 `adb shell sqlite3 ...` 漏了 `su -c`，在默认非 root `adbd` 的模拟器上一样寸步难行。

第二颗和第三颗雷在 `multiline_ultra.py` 第 513 到 518 行。这里照样没写 `su -c`，直接裸跑 `cp /data/data/com.android.vending/databases/library.db ... 2>/dev/null; chmod 666 ...`，完全赌目标机事先切过 `adb root`，还拿 `2>/dev/null` 吞掉了权限错误。哪怕真在 root shell 里把主库拷出来了，它又一头栽进了我们 7 月份在 [Google Play 与 RevenueCat 订阅转移复盘](/posts/gpt-plus-google-play-subscription-transfer/) 里专门提醒过的 SQLite WAL 老坑：只拷了孤零零一个 `library.db`，把同目录下装着最新未刷盘事务的 `library.db-wal` 和 `library.db-shm` 全落在了原地，末尾还顺手拍了个全局可读可写的 `chmod 666`。

现代 Android 的 SQLite 默认全开 WAL 模式。刚付完款那几分钟，新回执还躺在 `-wal` 里没触发 Checkpoint 刷回主库。有人查不到新单就怀疑"`library.db` 本地缓存存在短暂延迟"，其实 Play 落盘一点不慢，纯属拷库时把预写日志丢了。

说完掏库，再看那个挺吓人的偶发闪退：Play 收银台关闭、把结果广播回投给 `com.android.billingclient.api.zzy.onReceive` 的瞬间，进程偶尔直接崩掉，抛出 `SIGSEGV (signal 11, SEGV_ACCERR)`。原稿推测是 Frida 导致 JNI `Indirect Reference Table` 溢出，但翻一下 Android ART 虚拟机源码就能排除：ART 遇到局部或全局间接引用表超限，会打完表项日志后调 `Runtime::Abort` 自杀，信号永远是 `SIGABRT`（`signal 6`），绝不会吐代表内存页权限违例的 `SIGSEGV (SEGV_ACCERR)`。

把 `plan_a.js` 里的 `Java.registerClass` 全搜出来，真正的隐患按 CPU 架构分两层看。在 macOS Apple Silicon 原生 ARM64 模拟器上，重点看三点：第一，`boot()`（第 543 到 567 行）动态注册 `PurchasesUpdatedListener` 的局部变量 `listener` 没有挂全局强引用保活，一旦被 GC 回收就会留下悬空回调；第二，全脚本六处 `Java.registerClass`（`pa.Q` 第 62 行、`pa.R` 第 175 行、`pa.QP` 第 390 行、`pa.VF` 第 424 行、`pa.L` 第 544 行、`pa.S` 第 585 行）全部用 `Date.now()` 拼类名，同毫秒重入必然撞名（应该换单调递增计数器）；第三，主线程与异步回调线程无锁竞态改写全局 `Java.classFactory.loader`。

要是换到 PC 端 `x86_64` 模拟器，底下还会再叠一层 `houdini` 二进制翻译层对动态代理内存页权限的兼容坑。

好在 Google Play 的购买事务是服务端原子提交的。即便客户端在 `zzy.onReceive` 回调里当场崩掉，已经确认的订阅变更也不会回滚。对正经业务 App 来说，这也正好提醒了一条老规矩：千万别把发货和确认完全押在 `onPurchasesUpdated` 单次回调上，必须在 `onResume` 里调 `queryPurchasesAsync(SUBS)` 补偿拉单，并且在 3 天内完成服务端 `acknowledge`，否则 `ACKNOWLEDGEMENT_STATE_PENDING` 超时会被谷歌自动全额退款。

最后把外围脚本 `multiline_ultra.py`、单测和归档包做一遍纯静态代码审计，还能翻出五处非常典型的工程坑：

第一个崩在第三阶段终点线上。修复方案 B 后，`multiline_ultra.py` 第 163 行把第三阶段入参改成了不带 `"offerToken"` 键的 `[{"product": ULTRA_SKU, "keep": True}]`，却漏改了第 597 行的状态落盘推导式 `offer_tokens = {row["product"]: row["offerToken"] for row in message["items"]}`，第三步刚确认完写状态文件当场必爆 `KeyError: 'offerToken'`。

第二个是第 145 到 149 行的冗余死校验。第二阶段的基础项已经标了 `keep: True`（底层 JS 根本不调 `setOfferToken`），断点续跑代码却照旧强查 `saved_tokens.get(BASE_SKU)`，缺失就直接抛 `StateError`（而且报错文案还写死着 `"缺少 30GB 原始 Offer token"`）。

第三个是过时单测没重跑。`tests/test_multiline_ultra.py` 第 120 到 128 行的断言还停在旧方案 A 的 `keep: False` 与 `replacementMode == 3`，改完主逻辑显然没重新跑 `unittest`。

第四个是命令行序列号自相矛盾。原稿前一行敲 `adb connect 127.0.0.1:16384`，下一行转发端口突然变成了 `-s emulator-5554`，小白照抄必报 `device not found`。

第五个最容易出事故，出在跨平台打包归档上。对比社区流传的早晚两个压缩包就能看出经典反面教材：早期纯 Windows 包给中文 `.bat` 文件名正确置了 ZIP 通用标志位 bit 11（`0x800`，UTF-8 标记），结果补完 macOS `.sh` 重新打包时丢了 bit 11，导致跨平台解压后 `21` 个中文脚本名全变成乱码；与此同时 `.gitignore` 从 `229` 字节误缩到 `23` 字节，导致本机测试导出的 `library-live.db`（`ownership` 表里明文躺着邮箱、流水和有效令牌）、`_env.local.*` 本地环境文件乃至 `__pycache__/*.pyc` 字节码一并被塞进了压缩包。平时整理任何研究样本或外发排查包之前，务必拿自动检查脚本扫一遍编码标志位和敏感文件清单。

## 0x04 串起站内七篇内购旧账：同一套 BillingClient 底座的攻防演进

把这份多行订阅样本单独拎出来看，似乎是一套全新的玩法；但放回我们站里今年一路拆下来的七篇内购笔记里横向比对，就会发现无论是客户端底座还是服务端账本盲区，全都在同一条演进线上。

先说底层共识与共同点。早在 4 月份的 [ChatGPT 免费试用路子辟谣](/posts/chatgpt-pro-free-trial-methods-2026/) 里我们就钉死过一条前提：`purchaseToken` 是谷歌云端签发的不透明查库令牌（Opaque Token），绝不存在客户端离线伪造签名的可能，所有异常账单本质上都是让谷歌官方收银台按错误参数签出了一张真凭据。

客户端注入这块，这次挂进 `com.google.android.apps.subscriptions.red` 跟半个月前的 [Google One 隐藏 `$0` 试用实录](/posts/google-ai-ultra-trial/) 如出一辙：同样用 Frida `17.26.4`（删掉了老参数 `--no-pause`），同样用 `DexClassLoader` 塞外部结算 DEX，同样注意 `getPriceAmountMicros()` 在 JS 里返回 Java `long` 对象不能用 `=== 0`。连来回切 `Java.classFactory.loader`、靠 `Handler(Looper.getMainLooper()).post(...)` 切主线程并在回调瞬间从 `ActivityThread.mActivities` 现捞活跃 `Activity`，以及绑 `$3` 限额卡和俄勒冈 `97201` 免税州邮编（在 [iOS 免越狱改写 SKU 复盘](/posts/ios-shadowrocket-google-ai-ultra-sku/) 里也细拆过美区税州与 `See All Plans` 误区），全都一脉相承。

甚至连多行捆绑本身，11 月初审 [Google AI Pro 两年零成本自动化脚本](/posts/google-ai-pro-2year-zero-cost-analysis/) 时就已经露过脸。当时网页端被改包的结账弹窗地址叫 `tokenized.play.google.com/eacquire/multiline`，请求数组把主套餐跟 `g1.youtube_premium_individual_add_on` 绑在一起（其实我们置顶文末尾的纯网页链接走的也是这个入口），那就是 Google Play 多行订阅底座在网页端的投影。

再说工程上的进步点与遗留短板。比起我当初开 Ultra 试用时"回查脚本打出 `Connected` 后就没输出，干脆肉眼看弹窗"的糙快猛写法，这套样本往前走了三步：一是把动态加载的 DEX 升到了兼容 `8.0+ / 8.1+` 的新签名（补齐 `PendingPurchasesParams`、`QueryProductDetailsResult` 与 `SubscriptionProductReplacementParams`）；二是主控脚本改用 Frida 原生 RPC 通道替代了 `200ms` 轮询文件 IPC，加了 JSON 状态机落盘；三是尝试做 API 查询与本地 `library.db` 交叉核验。只不过在枚举常量核对、代理对象 GC 保活、WAL 合并、单测回归和归档脱敏这几处基本功上还是栽了跟头。

把七篇旧账连同本文摆到一张演进表里，能一眼看清攻击面颗粒度是怎么一步步从"整笔新购"下沉到"多行数组里的单个附加项"的：

| 演进阶段与站内案例 | 作用层级与核心参数 | 触发门槛与实付成本 | 服务端核销容易漏看的盲区 |
|---|---|---|---|
| 单行隐藏促销（[Android Ultra 试用](/posts/google-ai-ultra-trial/) / [iOS SKU 改写](/posts/ios-shadowrocket-google-ai-ultra-sku/)） | 单商品新购，调取前端隐藏的 `eft-*` 或 `.acq` 促销分支 | 实付 `$0` 或首期一折，受无订阅与首购新客资格限制 | 前端只藏了按钮，未在商店后台停用非公开促销方案 |
| 网页多行捆绑改包（[AI Pro 两年脚本审计](/posts/google-ai-pro-2year-zero-cost-analysis/)） | 网页 `Ngbm` 与 `eacquire/multiline` 注入多组 `offerToken` | 依赖外部攒下的促销令牌，`"0.00"` 子串匹配极易误刷全款 | 仅靠前端组装多行结账参数，未在后端收紧跨渠道叠加 |
| 凭据归属解耦（[Play 与 RevenueCat 订阅转移](/posts/gpt-plus-google-play-subscription-transfer/)） | 拦截 `/v1/receipts` 或掏含 `-wal` 的 `library.db` 换绑 `account_id` | 正常付过款但付款人与开权账号脱钩 | 未写入 `setObfuscatedAccountId` 并在服务端校验 `obfuscatedExternalAccountId` |
| 单行免差价升档（[Claude Max `prorationMode`](/posts/google-play-ccmax-proration-vulnerability-2026/)） | 单行订阅级 IPC `Bundle` 强改 `prorationMode = 3` | 先付 `$20` 基础档，升档当期补 `$0` 拿 `$250` 权益 | 只验激活态与目录价，未顺 `linkedPurchaseToken` 查当期补差单 |
| 跨商品临期折算（[ChatGPT Pro 500 复盘](/posts/chatgpt-pro-500-google-play-proration-analysis/)） | 独立 `productId` 卡最后 44 分钟传模式 `2` 叠 30 天宽限期 | 临期补 `$0.50` 差价，借拒付后 `expiryTime` 顺延拿整月算力 | 宽限期盲信顺延后的 `expiryTime`，未拦截从未付满全款的升档单 |
| 多行子项级替换（本文 Google One 状态机） | `8.1.0+` 行项目级 `KEEP_EXISTING (6)` + 子项 `WITHOUT_PRORATION (3)` + 省略移除 | 低价基础项锚定周期，对无试用正价 `g1.ai.pro` 走 `$0` 补差切入 | 只取 `lineItems[0]` 漏检后续高阶行项，忽略多跳洗记录与 `deferredItemRemoval` |

盯住表格最后两行就能体会服务端面临的麻烦。上一篇写 [ChatGPT Pro 500 防御逻辑](/posts/chatgpt-pro-500-google-play-proration-analysis/) 时，针对的是单行订阅，直接读了 `lineItems[0]`。可到了多行订阅里，一枚 `purchaseToken` 底下并排挂着多件商品。如果开权模块写的是"遍历 `lineItems[]`，看见 `g1.ai.pro` 就发 Ultra 算力"，而风控对账模块却偷懒只查 `lineItems[0]`，那么在 `["g1.100gb", "g1.ai.pro"]` 共存期里，零号位实付 `$1.99` 的 `g1.100gb` 就会完美替一号位实付 `$0` 的 `g1.ai.pro` 打掩护。

## 0x05 服务端多行订阅防御状态机：RTDN 17、多跳回溯与全量对账

要把多行子项替换的口子焊死，第一道闸门仍在 Google Play Console 后台：收紧跨商品升降级规则，业务不允许的附加项跨档替换一律禁用 `WITHOUT_PRORATION`（模式 `3`）。

第二道闸门是事件驱动触发。很多老后端的 Cloud Pub/Sub 消费者只订阅了早期 `1` 到 `13` 的单行 RTDN（Real-time developer notifications）事件，一遇到多行加购/删项就哑火。按照官方 RTDN 规范，Google Play 在多行订阅组合发生增删改时会推送 `notificationType = 17`（`SUBSCRIPTION_ITEMS_CHANGED`）；`14` 到 `16` 目前空缺预留，`18` 到 `22` 分别对应分期排期取消、价格变更更新、待处理购买取消、方案过渡更新和阶梯涨价同意。无论收到哪种 RTDN，都绝不能直接凭通知体发权，必须拿着 `purchaseToken` 回查 `purchases.subscriptionsv2.get`。

第三道闸门是识破"多跳 `KEEP_EXISTING` 洗记录"效应。Google Play Developer API 在 `SubscriptionPurchaseLineItem` 下提供了一个购买后保留 `60` 天的 `itemReplacement` 溯源对象，包含 `productId`、`basePlanId`、`offerId` 和 `replacementMode` 四个字段。第二阶段刚把 `g1.workspace_addon` 换成 `g1.ai.pro` 时，阶段二令牌 `gpa_stage2_multiline_token_redacted` 的 `lineItems[1].itemReplacement` 里清清楚楚记着 `"productId": "g1.workspace_addon"` 与 `"replacementMode": "WITHOUT_PRORATION"`。

但紧接着跑完第三阶段（对 `g1.ai.pro` 用 `KEEP_EXISTING` 保留、省略 `g1.100gb`），最新令牌吐回来的 `SubscriptionPurchaseV2` 快照就变了样：

```json
{
  "kind": "androidpublisher#subscriptionPurchaseV2",
  "regionCode": "US",
  "startTime": "2026-12-03T12:00:00Z",
  "subscriptionState": "SUBSCRIPTION_STATE_ACTIVE",
  "linkedPurchaseToken": "gpa_stage2_multiline_token_redacted",
  "acknowledgementState": "ACKNOWLEDGEMENT_STATE_ACKNOWLEDGED",
  "externalAccountIdentifiers": {
    "obfuscatedExternalAccountId": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"
  },
  "lineItems": [
    {
      "productId": "g1.100gb",
      "expiryTime": "2027-01-02T12:00:00Z",
      "latestSuccessfulOrderId": "GPA.3392-0000-0000-00001",
      "autoRenewingPlan": {
        "autoRenewEnabled": true,
        "recurringPrice": {
          "currencyCode": "USD",
          "units": "1",
          "nanos": 990000000
        }
      },
      "offerDetails": {
        "basePlanId": "p1m"
      },
      "deferredItemRemoval": {}
    },
    {
      "productId": "g1.ai.pro",
      "expiryTime": "2027-01-02T12:00:00Z",
      "latestSuccessfulOrderId": "GPA.3392-0000-0000-00002",
      "autoRenewingPlan": {
        "autoRenewEnabled": true,
        "recurringPrice": {
          "currencyCode": "USD",
          "units": "199",
          "nanos": 990000000
        }
      },
      "offerDetails": {
        "basePlanId": "p1m"
      }
    }
  ]
}
```

不管是未变更行项目在第三跳里直接省略 `itemReplacement`，还是某些接口版本记成指向 `g1.ai.pro` 自身的 `KEEP_EXISTING`，结果都一样：第二阶段那条"`$2.00` 的 `g1.workspace_addon` 经 `WITHOUT_PRORATION` 跳成 `$199.99` 主套餐"的记录，已经被顶回了上一跳 `linkedPurchaseToken`（`gpa_stage2_multiline_token_redacted`）的账本里。只看当前单跳快照的风控代码，多跳一次 `KEEP_EXISTING` 就会被彻底洗白。

但有一本铁账怎么跳都洗不掉：`KEEP_EXISTING` 不产生新全额扣款，阶段三里 `g1.ai.pro` 的 `latestSuccessfulOrderId` 依然钉死在阶段二那笔实付 `$0` 的 `GPA.3392-0000-0000-00002` 上。把每行的 `latestSuccessfulOrderId` 收集去重后，送进 Android Publisher API v3 的批量订单接口查实收净额：

```text
GET https://androidpublisher.googleapis.com/androidpublisher/v3/applications/{packageName}/orders:batchGet?orderIds=GPA.3392-0000-0000-00001&orderIds=GPA.3392-0000-0000-00002
```

调用 `orders:batchGet` 有两条硬坑要提前防住：单次必须传 `1` 到 `1000` 个互不重复的订单号；并且它是全有或全无（all-or-nothing）的原子接口，整批里哪怕混进一个不存在或跨包名的无效单号，整个请求都会报错失败，所以只能喂入从本包合法 `subscriptionsv2.get` 提取的 `latestSuccessfulOrderId`（若撞错需二分或回退单查 `orders.get` 定位坏单）。

上一版示例写成后，我又拿生产级边界条件来回压了一遍，顺手把六处实战里极容易栽跟头的细节一并补齐了：

第一，`SUBSCRIPTION_STATE_CANCELED` 不能一刀切封杀。付过全款的正经用户为了防忘记续费，经常刚买完就去 Play 商店点"取消订阅"（我自己在置顶文结尾也是这么建议的）。谷歌会立刻把 `subscriptionState` 翻成 `SUBSCRIPTION_STATE_CANCELED`，但用户对已付周期的剩余时间依然享有合法权益！正确做法是拆开 `canceledStateContext`：`userInitiatedCancellation` 在 `expiryTime` 之前照常放行；`replacementCancellation`（已被新令牌替换）和 `systemInitiatedCancellation`（计费失败/系统撤销）一律拒绝，防止新旧两枚令牌双倍发权。另外遇到 `SUBSCRIPTION_STATE_PENDING_PURCHASE_CANCELED` 时，新单作废但 `linkedPurchaseToken` 仍指向此前有效订阅。

第二，必须校验 `Order.state`。`orders:batchGet` 返回的每笔 `Order` 都带顶层 `state`（`PROCESSED`、`PENDING`、`CANCELED`、`PENDING_REFUND`、`PARTIALLY_REFUNDED`、`REFUNDED`）。一笔已经全额退款的订单，其 `lineItems[].total` 仍记着当初的 `$199.99`，只算金额不看 `Order.state` 会把退款单误放过去。

第三，防 `eft-1mo` 跨商品同名碰撞，同时封死多跳保留试用的缺口。我们在置顶文里抓过真实数据：`g1.play.helium`（`$4.99`）的试用 `offerId` 叫 `"eft-1mo"`，顶配 `g1.play.ai.pro`（`$199.99`）的试用 `offerId` 也叫 `"eft-1mo"`。白名单必须用 `(productId, offerId)` 二元组集合，而且一旦存在 `linkedPurchaseToken`，必须顺着链条回溯（带环路检测和深度上限）确认它不是从跨商品替换洗出来的；缺前序快照时默认拒绝。

第四，防 Python 3.9/3.10 与 Proto3 边界崩溃。谷歌 Protobuf `Timestamp` 可能带 9 位纳秒（如 `.123456789Z`），直接用 `datetime.fromisoformat()` 在老版本 Python 上会抛 `ValueError`，无时区字符串还会抛 `TypeError`；`google.type.Money` 要拒绝 `bool`（Python 里 `isinstance(True, int)` 为真）、`float` 以及 `units`/`nanos` 正负号相反的非法对象，且 `tax` 与 `total` 的 `currencyCode` 都要严格核对。

第五，沙盒单、重复项与 `hmac.compare_digest`。生产环境默认拦截带 `testPurchase` 的测试凭据；对空 `productId`、`lineItems[]` 重复 `productId` 以及订单内重复匹配行一律默认拒绝，防止后项覆盖前项的拦截记录；账号 SHA-256 哈希（服务端字段名是多了 `External` 的 `obfuscatedExternalAccountId`，详见 [订阅转移复盘](/posts/gpt-plus-google-play-subscription-transfer/)）用常量时间 `hmac.compare_digest` 比对；`prepaidPlan` 与 `autoRenewingPlan` 互斥，单独要求显式目录价，不再笼统报价格无效。

第六，过期检查放在宽限期分支之前，且 `deferredItemRemoval` 用 `is not None` 判断（避开反序列化出显式 `null` 的假阳性）。

把这些规则收口后的核心参考实现如下（可直接运行，也已完整集成进文末工具的 `auditor_core/sub_auditor.py`）：

```python
from __future__ import annotations

import hashlib
import hmac
import re
from datetime import datetime, timedelta, timezone
from typing import Any

_RFC3339_RE = re.compile(
    r"^(\d{4})-(\d{2})-(\d{2})[Tt](\d{2}):(\d{2}):(\d{2})(?:\.(\d{1,9}))?([Zz]|[+-]\d{2}:\d{2})$"
)
_INT_STR_RE = re.compile(r"^[+-]?\d+$")
_BLOCKED_CROSS_MODES = {"WITHOUT_PRORATION", "WITH_TIME_PRORATION"}


def parse_rfc3339_utc(value: Any) -> datetime:
    if not isinstance(value, str):
        raise ValueError("timestamp_not_string")
    m = _RFC3339_RE.match(value.strip())
    if not m:
        raise ValueError("invalid_rfc3339_timestamp")
    y, mo, d, h, mi, s, frac, tz_s = m.groups()
    if int(s) == 60:
        raise ValueError("leap_second_unsupported")
    usec = int(((frac or "") + "000000")[:6])  # 纳秒保守截断至微秒，兼容 Python 3.9+
    if tz_s in ("Z", "z"):
        tz = timezone.utc
    else:
        sign = 1 if tz_s[0] == "+" else -1
        tzh, tzm = int(tz_s[1:3]), int(tz_s[4:6])
        if tzh > 23 or tzm > 59:
            raise ValueError("invalid_tz_offset")
        tz = timezone(timedelta(hours=sign * tzh, minutes=sign * tzm))
    return datetime(int(y), int(mo), int(d), int(h), int(mi), int(s), usec, tzinfo=tz).astimezone(timezone.utc)


def parse_money_nanos(money: Any, *, require_currency: bool = False) -> tuple[int, str | None]:
    if not isinstance(money, dict):
        raise ValueError("invalid_money_object")
    raw_cc = money.get("currencyCode")
    if raw_cc is not None and not isinstance(raw_cc, str):
        raise ValueError("currency_not_string")
    cc = raw_cc.strip().upper() if isinstance(raw_cc, str) and raw_cc.strip() else None
    if require_currency and (not cc or len(cc) != 3 or not cc.isalpha()):
        raise ValueError("missing_or_invalid_currency")
    def _to_int(v: Any) -> int:
        if v is None:
            return 0
        if isinstance(v, bool):
            raise ValueError("bool_forbidden")
        if isinstance(v, int):
            return v
        if isinstance(v, str) and _INT_STR_RE.match(v.strip()):
            return int(v.strip(), 10)
        raise ValueError("invalid_int_field")
    units = _to_int(money.get("units"))
    nanos = _to_int(money.get("nanos"))
    if abs(nanos) >= 1_000_000_000 or (units > 0 and nanos < 0) or (units < 0 and nanos > 0):
        raise ValueError("invalid_money_range_or_sign")
    return units * 1_000_000_000 + nanos, cc


def trace_origin_replacement(
    product_id: str,
    item: dict[str, Any],
    self_token: str | None,
    linked_token: str | None,
    chain_by_token: dict[str, dict[str, Any]],
    max_hops: int = 32,
) -> tuple[str | None, str | None, bool, bool]:
    """沿 linkedPurchaseToken 反向回溯，返回 (源商品, 源替换模式, 是否经 KEEP_EXISTING 洗记录, 链条是否不完整)。"""
    cur_rep = item.get("itemReplacement") if isinstance(item.get("itemReplacement"), dict) else {}
    cur_from = cur_rep.get("productId")
    cur_mode = cur_rep.get("replacementMode")
    if cur_from and cur_from != product_id:
        return cur_from, cur_mode, False, False

    visited = {self_token} if self_token else set()
    nxt, tracked = linked_token, cur_from or product_id
    for _ in range(max_hops):
        if not nxt:
            return cur_from, cur_mode, False, False
        if nxt in visited:
            return cur_from, cur_mode, False, True  # 检测到环路，按不完整默认拒绝
        visited.add(nxt)
        prev_sub = chain_by_token.get(nxt)
        if prev_sub is None:
            return cur_from, cur_mode, False, True
        prev_item = next(
            (it for it in (prev_sub.get("lineItems") or []) if isinstance(it, dict) and it.get("productId") == tracked),
            None,
        )
        if prev_item is None:
            return cur_from, cur_mode, False, False
        pr = prev_item.get("itemReplacement") if isinstance(prev_item.get("itemReplacement"), dict) else {}
        pf, pm = pr.get("productId"), pr.get("replacementMode")
        if pf and pf != tracked:
            washed = (cur_from in (None, product_id)) and (cur_mode in (None, "KEEP_EXISTING"))
            return pf, pm, washed, False
        if pf:
            tracked = pf
        raw_nxt = prev_sub.get("linkedPurchaseToken")
        nxt = raw_nxt.strip() if isinstance(raw_nxt, str) and raw_nxt.strip() else None
    return cur_from, cur_mode, False, bool(nxt)  # 达到跳数上限仍有前驱时按不完整处理


def audit_multiline_subscription_v2(
    sub_v2: dict[str, Any],
    orders_by_id: dict[str, dict[str, Any]],
    current_account_id: str,
    *,
    chain_by_token: dict[str, dict[str, Any]] | None = None,
    settled_products: set[str] | None = None,
    approved_free_offers: set[tuple[str, str]] | None = None,
    allow_test_purchases: bool = False,
    now_utc: datetime | None = None,
) -> dict[str, Any]:
    if sub_v2.get("testPurchase") is not None and not allow_test_purchases:
        return {"grant": False, "approved_products": [], "rejected_products": {}, "reason": "test_purchase_blocked"}

    # 1. 常量时间核对 64 位 SHA-256 账号哈希（服务端字段名为 obfuscatedExternalAccountId）
    expected_hash = hashlib.sha256(current_account_id.encode("utf-8")).hexdigest()
    actual_hash = (sub_v2.get("externalAccountIdentifiers") or {}).get("obfuscatedExternalAccountId")
    if not isinstance(actual_hash, str) or not hmac.compare_digest(actual_hash.strip().lower(), expected_hash):
        return {"grant": False, "approved_products": [], "rejected_products": {}, "reason": "account_id_mismatch"}

    state = sub_v2.get("subscriptionState", "")
    line_items = sub_v2.get("lineItems") or []
    if not line_items:
        return {"grant": False, "approved_products": [], "rejected_products": {}, "reason": "empty_line_items"}

    # 2. 区分主动退订保留与替换/系统撤销，防止误杀正常关续费用户或双倍发权
    if state == "SUBSCRIPTION_STATE_CANCELED":
        ctx = sub_v2.get("canceledStateContext") or {}
        if ctx.get("replacementCancellation") is not None:
            return {"grant": False, "approved_products": [], "rejected_products": {}, "reason": "canceled_by_replacement"}
        if ctx.get("userInitiatedCancellation") is None:
            return {"grant": False, "approved_products": [], "rejected_products": {}, "reason": "canceled_non_voluntary"}
    elif state not in ("SUBSCRIPTION_STATE_ACTIVE", "SUBSCRIPTION_STATE_IN_GRACE_PERIOD"):
        return {"grant": False, "approved_products": [], "rejected_products": {}, "reason": f"inactive_state:{state}"}

    now = (now_utc or datetime.now(timezone.utc)).astimezone(timezone.utc)
    settled = set(settled_products or ())
    free_offers = set(approved_free_offers or ())
    chain = chain_by_token or {}
    self_tok = sub_v2.get("purchaseToken") or sub_v2.get("_purchaseToken")
    linked_tok = sub_v2.get("linkedPurchaseToken") or None

    approved, rejected, seen, reports = [], {}, set(), {}
    for idx, item in enumerate(line_items):
        pid = item.get("productId", "").strip() if isinstance(item, dict) and isinstance(item.get("productId"), str) else ""
        if not pid:
            rejected[f"__empty_{idx}"] = "empty_product_id"
            continue
        if pid in seen:
            rejected[pid] = "duplicate_product_id"
            if pid in approved:
                approved.remove(pid)
            reports[pid] = {"grant": False, "lifecycle": "invalid", "reason": "duplicate_product_id"}
            continue
        seen.add(pid)

        if item.get("deferredItemRemoval") is not None:
            lifecycle = "pending_removal_at_expiry"
        elif state == "SUBSCRIPTION_STATE_CANCELED":
            lifecycle = "canceled_until_expiry"
        else:
            lifecycle = "active"
        auto_plan = item.get("autoRenewingPlan")
        if not isinstance(auto_plan, dict):
            reason = "prepaid_requires_catalog_policy" if isinstance(item.get("prepaidPlan"), dict) else "missing_plan"
            rejected[pid] = reason
            reports[pid] = {"grant": False, "lifecycle": lifecycle, "reason": reason}
            continue

        try:
            ref_nanos, ref_cc = parse_money_nanos(auto_plan.get("recurringPrice"), require_currency=True)
            expiry_dt = parse_rfc3339_utc(item.get("expiryTime"))
        except ValueError:
            rejected[pid] = "invalid_price_or_expiry"
            reports[pid] = {"grant": False, "lifecycle": lifecycle, "reason": "invalid_price_or_expiry"}
            continue

        remaining_sec = (expiry_dt - now).total_seconds()
        if ref_nanos <= 0 or remaining_sec <= 0:
            reason = "non_positive_price" if ref_nanos <= 0 else "line_item_expired"
            rejected[pid] = reason
            reports[pid] = {"grant": False, "lifecycle": lifecycle, "reason": reason}
            continue

        order_id = item.get("latestSuccessfulOrderId") or ""
        order = (orders_by_id or {}).get(order_id)
        if order is not None and order.get("state") not in (None, "PROCESSED"):
            reason = f"order_not_settled:{order.get('state')}"
            rejected[pid] = reason
            reports[pid] = {"grant": False, "lifecycle": lifecycle, "reason": reason}
            continue

        tax_inc = bool(((order or {}).get("orderDetails") or {}).get("taxInclusive", False))
        matches = [it for it in ((order or {}).get("lineItems") or []) if isinstance(it, dict) and it.get("productId") == pid]
        if len(matches) > 1:
            rejected[pid] = "duplicate_order_line_item"
            continue
        matched = matches[0] if matches else None

        paid_nanos = 0
        if matched is not None:
            try:
                tot_nanos, tot_cc = parse_money_nanos(matched.get("total"), require_currency=True)
                tax_nanos, tax_cc = (parse_money_nanos(matched["tax"]) if matched.get("tax") is not None else (0, None))
            except ValueError:
                rejected[pid] = "invalid_order_money"
                continue
            if tot_cc != ref_cc or (tax_cc is not None and tax_cc != tot_cc) or tot_nanos < 0 or tax_nanos < 0:
                rejected[pid] = "currency_or_amount_invalid"
                continue
            paid_nanos = tot_nanos if tax_inc else max(0, tot_nanos - tax_nanos)

        has_full = (pid in settled) or (matched is not None and paid_nanos >= (ref_nanos * 95) // 100)
        eff_from, eff_mode, washed, truncated = trace_origin_replacement(pid, item, self_tok, linked_tok, chain)
        is_cross = bool(eff_from and eff_from != pid)

        if not has_full and is_cross and eff_mode in _BLOCKED_CROSS_MODES:
            reason = f"washed_cross_replacement:{eff_mode}" if washed else f"blocked_cross_replacement:{eff_mode}"
            rejected[pid] = reason
            reports[pid] = {"grant": False, "lifecycle": lifecycle, "washed": washed, "reason": reason}
            continue

        if state == "SUBSCRIPTION_STATE_IN_GRACE_PERIOD":
            if not has_full:
                rejected[pid] = "grace_period_without_prior_full_payment"
                continue
            approved.append(pid)
            reports[pid] = {"grant": True, "lifecycle": lifecycle, "quota_mode": "grace_capped_72h"}
            continue

        if not has_full:
            if matched is None:
                rejected[pid] = "missing_order_line"
                continue
            offer_id = (item.get("offerDetails") or {}).get("offerId")
            if offer_id and (pid, offer_id) in free_offers and not is_cross:
                if linked_tok and truncated:
                    rejected[pid] = "unverified_kept_trial_missing_chain"
                    continue
                approved.append(pid)
                reports[pid] = {"grant": True, "lifecycle": lifecycle, "quota_mode": "authorized_free_trial"}
                continue
            if remaining_sec < 86400 or paid_nanos * 100 < ref_nanos or paid_nanos == 0:
                rejected[pid] = "zero_or_micro_prorated_blocked"
                continue
            approved.append(pid)
            reports[pid] = {"grant": True, "lifecycle": lifecycle, "quota_scale_bps": min(10000, (paid_nanos * 10000) // ref_nanos)}
            continue

        approved.append(pid)
        reports[pid] = {"grant": True, "lifecycle": lifecycle, "quota_mode": "full_cycle_settled", "quota_scale_bps": 10000}

    return {
        "grant": bool(approved) and not rejected,
        "acknowledgement_state": sub_v2.get("acknowledgementState"),
        "approved_products": approved,
        "rejected_products": rejected,
        "items": reports,
    }
```

把这套多跳回溯与批量账单核对立在核销入口之后，哪怕客户端多走一跳 `KEEP_EXISTING` 把最新账本上的 `itemReplacement` 洗空或刷成自我继承，只要顺着 `linkedPurchaseToken` 查回阶段二快照（或者直接看 `GPA.3392-0000-0000-00002` 的实收净额 `$0`），未付足额又不在 `(productId, offerId)` 试用白名单里的 `g1.ai.pro` 当场就会落进 `rejected_products` 触发熔断；而真正付过全款后主动关掉自动续费的用户，或是老老实实付完下一个 `$199.99` 续费周期的订户，都不会被误杀。

## 0x06 配套防御审计工具下载与使用（Windows / macOS / Linux）

为了方便开发与安全同学把文里提到的状态机对账、枚举排查、源码静态扫描、离线 `library.db` WAL 检查和 ZIP 归档脱敏直接落地到日常排查或 CI 流水线里，我用纯 Python 标准库（`Python 3.9+`，零第三方依赖，无需 `pip install`）打包了一套纯防御性命令行工具（不含任何 Frida 注入、ADB 拉库或利用脚本）：

- 下载地址：[下载 Play Billing 多行订阅防御审计工具 v2.0.0（ZIP，66,743 B）](play-billing-multiline-auditor.zip)
- SHA-256：`22bd9232082cb120459104928786b5ebd11c6083e97f4e8f88ec0c93df3e3210`

打包时顺手把跨平台最容易翻车的细节都兜住了：`run_windows.bat` 采用标准 CRLF 换行、`chcp 65001` 切 UTF-8、用实际版本探针跳过 Windows 微软商店的 `0` 字节 `python3.exe` 占位符，双击无参自动弹出中文交互菜单；`load_json_file` 兼容 Windows PowerShell 默认写入的 UTF-8 BOM；`inspect-db` 遇到非空 `-wal` 时用 `shutil.copyfile` 复制到私有临时目录回放（不拷贝只读属性，避开 Windows `WinError 5`）并在退出前显式关闭 SQLite 连接（避开 Windows `WinError 32`），绝不改动原库文件且默认脱敏邮箱和 `purchaseToken`；ZIP 自身已通过自带的 `check-zip --strict-warnings` 核验（`28` 个文件、`0` 告警）。

macOS / Linux 解压后在终端运行：

```bash
cd play-billing-multiline-auditor
chmod +x run_macos_linux.sh

# 跑一遍内置 6 场景演示（Stage 1/2/3 多跳洗记录、EU VAT、宽限期、主动退订）
./run_macos_linux.sh demo

# 速查 4/5/6 枚举位移与 RTDN 1..22 事件表
./run_macos_linux.sh enum-diff --with-rtdn
./run_macos_linux.sh enum-diff 4 --fail-on-collision

# 审计三阶段多跳链路 + orders:batchGet 快照（支持 --json 与 --out 原子落盘）
./run_macos_linux.sh audit-sub \
  --sub samples/stage3_sub_v2.json \
  --orders samples/orders_batch.json \
  --chain samples/stage1_sub_v2.json \
  --chain samples/stage2_sub_v2.json \
  --policy samples/policy_example.json \
  --now 2026-12-10T12:00:00Z

# 静态扫描 Java/Kotlin/JS/Python 源码里的 4/5/6 裸整数、两级互斥与 WAL 漏拷
./run_macos_linux.sh scan-code samples/sample_risky_billing.java

# 离线只读检查本地 library.db 备份（自动提示缺失 -wal，默认脱敏）
./run_macos_linux.sh inspect-db /path/to/local_backup/library.db

# 发包前自查 ZIP 是否漏 UTF-8 标志位或误塞 .db / _env.local / 私钥
./run_macos_linux.sh check-zip /path/to/archive.zip --strict-warnings

# 解码 Pub/Sub RTDN 通知并生成去重分片（<=1000）的 orders:batchGet URL
./run_macos_linux.sh decode-rtdn --file samples/rtdn_items_changed.json --redact
./run_macos_linux.sh plan-batch --package com.example.subscriptions --from-sub samples/stage3_sub_v2.json

# 运行内置 42 项离线单元测试
./run_macos_linux.sh selftest
```

Windows 直接双击 `run_windows.bat` 进交互菜单，或在 `cmd` / PowerShell 中把 `./run_macos_linux.sh` 换成 `run_windows.bat`（或 `.\run_windows.ps1`）即可，参数完全一致。退出码统一约定为 `0`（通过）、`1`（参数或文件错误）、`2`（审计拒绝或命中高危规则）、`3`（存在告警），可以直接接进 CI 门禁。

---

*本文灵感源于公开技术讨论与社区研究样本，所涉协议枚举、账本结构与工具内置样例均基于官方开发者文档手工构造并已脱敏，仅作移动内购协议思路学习与服务端防御参考，不提供任何利用工具，也不建议对相关漏洞进行实际利用。*
