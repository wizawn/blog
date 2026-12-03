---
title: "Google Play Billing 多行订阅与 KEEP_EXISTING 踩坑复盘：从 BillingClient 枚举错位看 Google AI Ultra 状态机"
date: 2026-12-04T01:30:00+08:00
description: "复盘 Google Play Billing 多行订阅状态机：厘清 BillingClient 8.1+ 的 KEEP_EXISTING 枚举错位与两级互斥，附 Google AI Ultra 全量对账方案。"
categories: ["安全研究", "支付安全"]
tags: ["Google Play", "BillingClient", "Google One", "Google AI Ultra", "多行订阅", "Frida", "订阅安全"]
draft: false
weight: 10
---

> 说明：本文复盘灵感来源于近期公开技术讨论与社区研究样本，全文仅作内购协议思路学习、SDK 版本演进复盘与服务端防御参考，不提供任何利用工具，也不建议对相关漏洞进行实际利用（违规套利极易触发平台对账清退与账号封禁）。

前阵子在 macOS 的 MuMu 模拟器里挂 Frida 进 `Google One` 进程调 `BillingClient`，刚把 [Google AI Ultra 20x 的 $0 隐藏试用拉出来跑通](/posts/google-ai-ultra-trial/)。当时为了防脚本写歪手滑刷走 `$199.99` 月费，我特意在绑定的卡里只留了 `$3` 当物理护栏；不过那会儿折腾的思路还停留在单行订阅上，只要账号里原本挂着旧方案或者缺了首购新客资格，对着不带试用分支的日常正价款 `g1.ai.pro`（30TB，`$199.99`/月）就只能干瞪眼。

最近技术社区里流出一份围绕 `Google Play Billing` 多行订阅（官方叫 `Subscriptions with add-ons`）展开的研究样本，里面配了编排脚本 `multiline_ultra.py`、Frida 注入脚本 `plan_a.js` 和一个单独编译的 `module_910.apk`。它换了个挺刁钻的切入角度：先把低价基础存储档与附加项捆进同一笔订阅里，再用行项目级的 `KEEP_EXISTING` 钉住基础项、拿 `WITHOUT_PRORATION` 把附加项替换成正价 `g1.ai.pro`，最后靠差集省略把基础项剥掉。

顺着这份样本的说明文档和源码逐行对了一遍，底层的三阶段多行状态机确实很有研究价值，但里面的版本归属、枚举常量表和工程实现也埋了一地暗雷：把 `8.1.0` 就有的接口算到 `9.1.0` 头上，把新旧两套 `ReplacementMode` 的整数 `4` 和 `5` 抄反（真按错表传参会当场扣穿 `$199.99` 全款），漏拷 SQLite 的 `-wal` 日志却怪本地缓存有延迟，甚至在第三阶段落盘状态时留了个必崩的 `KeyError`。趁热把这套多行订阅协议的真实版本脉络、两级参数互斥边界、代码静态审计坑点以及服务端全量 `lineItems[]` 对账逻辑完整顺一遍。

## 0x00 先把 BillingClient 的版本演进账算准

拆开样本目录里的 `module_910.apk` 看一眼，里面其实就躺着一个单 `classes.dex`，作用跟我们之前往 `/data/local/tmp/module.apk` 塞的那个辅助包一模一样：因为 `Google One`（`com.google.android.apps.subscriptions.red`）本体没有直接打包全套公开 Java 层的结算类，挂进进程后得靠 `DexClassLoader` 把外部 DEX 动态加载进来调 API。可能就因为这个辅助包文件名里带了 `910`，社区流传的几份笔记里顺口写成了"`7.0` 起引入多行订阅、`9.1.0` 新增了 `SubscriptionProductReplacementParams`"，对照 `developer.android.com` 的官方发行说明一查，这两个版本号全给安错了地方。

客户端对多行订阅（`Subscriptions with add-ons`）的核心支持，早在 `Play Billing Library v5+` 时代就已经落地了，配套的是谷歌云端 `purchases.subscriptionsv2` 引入的多行项 `lineItems[]` 账本模型，允许单次结账把最多 `50` 个同计费周期的订阅项塞进同一枚 `purchaseToken` 底下。到了 `7.0` 版本，谷歌重点推的其实是分期付款订阅（Installment subscriptions）、预付费方案待处理交易，以及用来收口待处理购买配置的 `PendingPurchasesParams`（顺带彻底删掉了 v4 遗留的 `setReplaceProrationMode` 旧方法）。

真正让老 Frida 脚本一升级就集体报错的分水岭在 `8.0.0`。这个大版本一口气干掉了两处沿用多年的老写法，去翻 `plan_a.js` 的反射兼容分支也能看到它专门绕了这两道坎：第一处是 `BillingClient.Builder` 彻底移除了无参的 `enablePendingPurchases()`，强制要求构造并传入 `PendingPurchasesParams.newBuilder().enableOneTimeProducts().build()`；第二处是商品查询回调 `ProductDetailsResponseListener.onProductDetailsResponse` 的第二个参数，从原来直来直去的裸 `List<ProductDetails>` 改成了包装类 `QueryProductDetailsResult`，有效商品得调 `getProductDetailsList()` 拿，查不到或无权限的商品 ID 则被单独分流进了 `getUnfetchedProductList()`。

至于整套多行替换链路最核心的 `ProductDetailsParams.SubscriptionProductReplacementParams` 以及行项目级的 `KEEP_EXISTING` 模式，真正登场的版本是 `8.1.0`。就在 `8.1.0` 发布的同时，谷歌正式给原先挂在整笔订阅层面的 `SubscriptionUpdateParams.Builder.setSubscriptionReplacementMode()` 打上了 `@Deprecated` 废弃标记，并在官方 Javadoc 里白纸黑字写明了新旧两级接口严禁混用。而 `2026-06-18` 发布的 `9.1.0`，实际新增的重头戏是面向外部计费选择的 `Billing Choice` 系列接口（比如 `getBillingChoiceInfoAsync()` 和 `showBillingProgramInformationDialog()`）。拿 `9.1.0` 编译出来的 `module_910.apk` 只是顺带继承了 `8.1.0` 早就定型的行项目替换类，把账算回准确的 SDK 版本线上，后面看兼容性分支和报错码才不会犯迷糊。

## 0x01 差一个数字就扣穿 $199.99：ReplacementMode 整型 4/5/6 的位移碰撞

在 Frida 的 JS 环境里调 Java 构建器，很多人懒得一层层反射去读静态内部类的常量字段，习惯直接往 `setReplacementMode(int)` 里塞裸整数。单行订阅时代这么干问题不大，偏偏到了 `8.1.0+` 的行项目级替换接口里，谷歌重新排了一遍整型枚举的座次，这也是样本代码注释（比如 `plan_a.js` 第 346 行附近）和配套说明里最让人后背发凉的一处硬伤。

先把早年 v4 时代淘汰掉的老名字清干净：像 `IMMEDIATE_WITH_TIME_PRORATION`、`IMMEDIATE_AND_CHARGE_PRORATED_PRICE`、`IMMEDIATE_WITHOUT_PRORATION`、`IMMEDIATE_AND_CHARGE_FULL_PRICE` 这串带着 `IMMEDIATE_` 前缀的冗长常量，从 v5 换代起就已经被精简后的 `ReplacementMode` 取代了。更要命的变化发生在整数 `4`、`5`、`6` 这三个槽位上。把已废弃的订阅级 `SubscriptionUpdateParams.ReplacementMode` 跟 `8.1.0+` 新增的行项目级 `SubscriptionProductReplacementParams.ReplacementMode` 摆在一起逐个数字比对，位移碰撞一目了然：

| 整型值 | 旧订阅级 `SubscriptionUpdateParams.ReplacementMode` | 新行项目级 `SubscriptionProductReplacementParams.ReplacementMode`（`8.1.0+`） | 按错表混传的实际结算后果 |
|---|---|---|---|
| `0` | `UNKNOWN_REPLACEMENT_MODE` | `UNKNOWN_REPLACEMENT_MODE` | 默认未知占位，新旧两套一致 |
| `1` | `WITH_TIME_PRORATION` | `WITH_TIME_PRORATION` | 按剩余价值折算时间并立即切换，新旧两套一致 |
| `2` | `CHARGE_PRORATED_PRICE` | `CHARGE_PRORATED_PRICE` | 当场补收剩余周期净差价且保持原到期锚点不变 |
| `3` | `WITHOUT_PRORATION` | `WITHOUT_PRORATION` | 新项立即生效且当期补 `$0` 差价，下个周期按新价扣款 |
| `4` | 空缺（未定义任何枚举常量） | `CHARGE_FULL_PRICE` | 误拿 `4` 当 `DEFERRED` 传进新接口，收银台当场全额扣 `$199.99` |
| `5` | `CHARGE_FULL_PRICE` | `DEFERRED` | 旧接口传 `5` 是当场扣全款，新行项目接口传 `5` 才是下周期延迟生效 |
| `6` | `DEFERRED` | `KEEP_EXISTING` | 旧接口传 `6` 走延迟切换，新行项目接口传 `6` 才是原样保留该行项目 |

看懂为什么会撞车了吧？在老的 `SubscriptionUpdateParams.ReplacementMode` 里，整数 `4` 历史上一直空着没用，全额扣款和延迟生效分别占着 `5` 和 `6`。等到 `8.1.0` 新建行项目级 `SubscriptionProductReplacementParams.ReplacementMode` 时，谷歌顺手把中间空缺的 `4` 给填上了：于是 `CHARGE_FULL_PRICE` 从 `5` 往前挪到了 `4`，`DEFERRED` 从 `6` 往前挪到了 `5`，腾出来的 `6` 交给了新面孔 `KEEP_EXISTING`。

社区那份对照表把新接口写成 `4 = DEFERRED`、`5 = CHARGE_FULL_PRICE`，正好把最关键的两个付费动作彻底颠倒了。设想一下，有人照着那张错表在 `8.1.0+` 的行项目接口里传入 `4`，满心以为自己在给 `$199.99` 的 `g1.ai.pro` 排一个安全的下周期延迟生效，结果 Play 收银台收到的是货真价实的 `CHARGE_FULL_PRICE`（`4`），确认框一点下去当场就刷走 `$199.99` 全款；反过来，要是在老的订阅级接口里硬传 `6` 想保留原项，发出去的实际指令却是 `DEFERRED`。在支付协议逆向里，绑一张只留 `$3` 余额的限额卡真算不上谨慎过度，一个枚举整数的错位就是实打实的两百美金教训。

## 0x02 三阶段多行状态机、两级参数互斥与 deferredItemRemoval

把枚举数字校准之后，再来看多行订阅的三阶段状态流转是怎么一环扣一环跑起来的。动手拆状态机之前，顺手把 `Google One` 目录里几个常被贴错标签的商品 ID 拎清楚：标准美区付款资料下常见的低价基础档是 `g1.100gb`（100GB，`$1.99`/月），常见的同周期附加项有 `g1.workspace_addon`（`Google One` 底下的 Gmail 与 Workspace 附加功能项，测试区标价 `$2.00`/月，别跟独立定价 `$9.99`/月的 `Google Workspace Individual` 搞混了）或 `g1.youtube_premium_individual_add_on`。至于有些清单里列出来的 `g1.30gb`（`Google One Lite`，30GB 单人基础档，砍掉了家庭共享与高阶 AI 权益），其实只在印度（`₹59`/月）、巴西、印尼等少数新兴市场投放，拿美区账号去调 `queryProductDetailsAsync` 只会被塞进 `getUnfetchedProductList()`；还有人把某个账号抓出来的 `g1.play.helium` 硬标成 `$4.99` 的 `Google One Pro`，这同样忽略了 Play 商店按付款资料国家动态下发目录与币种的机制，毕竟在标准美区目录里 `Google AI Plus`（2TB）是 `$9.99`/月、`Google AI Pro`（5TB）是 `$19.99`/月，单凭单一低价区账号扫出来的数字千万别当成全区统一定价。

为什么单行订阅玩不转非试用正价款 `g1.ai.pro`，换成多行订阅却多出了一层腾挪空间？核心差异就在 `lineItems[]` 的子项颗粒度上。

第一阶段是双项同周期建单。客户端在拼装 `BillingFlowParams` 时，往 `productDetailsParamsList` 里同时塞入两个计费周期一致的商品项，比如一个低价基础存储项 `g1.100gb` 搭配一个附加项 `g1.workspace_addon`（部分场景还会挑带首期优惠的附加分支压低起步成本）。收银台结账落库后，谷歌服务端签发一枚多行 `purchaseToken`，账本的 `lineItems[]` 数组里并排躺着这两项，共用同一个续费周期锚点。

第二阶段是锚定基础项并替换附加项。拿着第一阶段生成的旧令牌发起订阅更新，列表里照旧传两项，但分别挂载 `8.1.0+` 的行项目级替换参数：对 `g1.100gb` 声明 `oldProductId = "g1.100gb"` 且模式设为 `KEEP_EXISTING`（`6`），把整笔订阅的计费周期稳稳锚在原地；对新塞进来的正价 `g1.ai.pro`，声明它替换的是旧附加项 `oldProductId = "g1.workspace_addon"`，并将行项目替换模式设为 `WITHOUT_PRORATION`（`3`）。只要商店后台没有在服务端封死跨商品附加项的免差价替换策略，收银台就会维持 `g1.100gb` 不动，同时把附加项当场切换成 `g1.ai.pro`，本周期补收差价 `$0`，吐出包含 `["g1.100gb", "g1.ai.pro"]` 的第二枚令牌。

这里有个特别耐人寻味的界面现象：第二阶段刚把 `["g1.100gb", "g1.workspace_addon"]` 替换成 `["g1.100gb", "g1.ai.pro"]` 的时候，切回 `Google One` 客户端主界面看一眼，顶上显示的会员等级居然还死死停在基础存储档 `Basic (100GB)` 上，表面根本看不出订阅肚子里已经塞进了一项 Ultra；一直要等到第三阶段把 `g1.100gb` 剥离出去，客户端 UI 才会刷新成 `Google AI Ultra`。这个小细节刚好暴露了 `Google One` 自身的前后端等级展示逻辑：当同一笔多行订阅里并存多项商品时，展示层同样把排在前面的基础存储项当成了主套餐锚点，跟后面 `0x04` 要聊的服务端 `lineItems[0]` 掩护效应简直如出一辙。

第三阶段则是靠差集省略剥离基础项。拿着第二枚令牌再发一次变更请求，这回在 `productDetailsParamsList` 里只放 `g1.ai.pro`（同样挂上 `KEEP_EXISTING`），故意不传 `g1.100gb`。按官方规范完成构造的 `8.1.0+` 合规参数结构如下（单元素与双元素列表直接用 Android JDK 原生的 `Arrays.asList` 与 `Collections.singletonList`，避开宿主进程缺失或混淆 Guava `ImmutableList` 的老坑）：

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
            // 严禁在此处同时调用已废弃的 setSubscriptionReplacementMode()，否则必报 code = 5
            .build())
    .build();

// 阶段三结构示意：仅保留 g1.ai.pro 一项，省略 g1.100gb 触发到期移除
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

第三阶段恰恰是社区复盘里概念搅得最浑的地方。有人试了所谓的"方案 A"（给 `g1.ai.pro` 设 `keep: false`、带上 `offerToken`，外层挂上订阅级的 `setSubscriptionReplacementMode(3)`），看到手机弹出 `"您已经拥有此内容"` 就下结论说这是触发了"未文档化的隐式行项目参数互斥"。

这就把两件完全不相干的校验机制混成一锅粥了。

先看方案 A 为什么弹 `"您已经拥有此内容"`。方案 A 的代码分支里压根就没调用过 `setSubscriptionProductReplacementParams()`，整包参数里根本不存在任何行项目级替换对象，哪来的两级参数互斥？它撞上的其实是 Play 收银台的重复持有校验（`BillingResponseCode.ITEM_ALREADY_OWNED`）：因为 `stage2PurchaseToken` 肚子里已经实打实躺着激活态的 `g1.ai.pro` 了，你既不声明 `KEEP_EXISTING` 继承原行项，又重新塞了一串 `offerToken` 进去，收银台自然把它当成对已持有商品的重复新购当场拦下。

再看切到"方案 B"之后为什么必须删掉外层的订阅级模式。为了告诉 Play 商店"我只是原样保留 `stage2PurchaseToken` 里已有的 `g1.ai.pro`、顺手把未列出的 `g1.100gb` 摘掉"，方案 B 给 `g1.ai.pro` 挂上了 `SubscriptionProductReplacementParams`（`KEEP_EXISTING = 6`，同时按规范省掉 `setOfferToken()`）。一旦列表里有任何一个商品启用了行项目级替换参数，外层 `SubscriptionUpdateParams.Builder` 上那个老的 `setSubscriptionReplacementMode()` 就绝对不能再碰了。而且这条规矩半点都不神秘，翻开 Android 官方 Javadoc 就能看到原话写得明明白白：`"Do not call this if ProductDetailsParams.setSubscriptionProductReplacementParams is called for any product in BillingFlowParams#getProductDetailsParamsList."` 两边同时传值，客户端 SDK 本地预检就会直接吐出 `DEVELOPER_ERROR`（`code = 5`）拒绝拉起弹窗。

还有一个容易被一眼滑过去的账本细节：第三阶段在列表里把 `g1.100gb` 省略掉（Omission = Removal），这件基础商品并不会在点完确认的那一秒立刻从订阅里人间蒸发。按照 Google Play 多行订阅的结算规则（样本脚本 `multiline_ultra.py` 第 475 行的辅助函数 `select_deferred_strip_purchase` 其实也印证了这个现象），省略已有行项目默认安排的是到期延迟移除。谷歌服务端会在 `SubscriptionPurchaseV2.lineItems[]` 对应的 `g1.100gb` 条目下挂上一个 `"deferredItemRemoval": {}` 标记（该字段与同级延迟换档标记 `deferredItemReplacement` 互斥）。在当前已付周期走完之前，用户在 Play 商店订阅管理页看到的可能依然是双项组合，直到下个续费时间点到来，系统才停止对 `g1.100gb` 计费并把它正式移出 `lineItems[]`。

## 0x03 本地掏库、ART 段错误与参考代码的静态审计坑点

协议状态机在纸面上画通只是第一步，真去掏本机数据库核验状态、或者细读那套配套脚本（`plan_a.js` 与 `multiline_ultra.py`）的源码时，底下的工程暗坑一串接着一串。

第一个极容易让人写错判断条件的地方，是 `library.db` 原始回执 JSON 里的 `purchaseState` 数字跟客户端 Java API 的返回值压根对不上号。不少人打开 `/data/data/com.android.vending/databases/library.db` 的 `ownership` 表，瞄见 `inapp_purchase_data` 列存的 JSON 里写着 `"purchaseState": 0`，顺手就按直觉记成了 `0 = 已购买, 1 = 待处理`。其实在 Play 商店落盘的原始 JSON（也就是 `Purchase.getOriginalJson()` 拿到的原始串）里，真实的定义是 `0` 代表 `PURCHASED`（已购买）、`1` 代表 `CANCELED`（历史取消或退款作废态）、`4` 才代表 `PENDING`（待处理，比如便利店线下现金待付）；而平时安卓开发在 Java 层调 `Purchase.getPurchaseState()` 拿到的却是经过 SDK 内部 `switch` 二次转译的常量：SDK 源码专门把原始 JSON 的 `4` 映射成了 `PurchaseState.PENDING`（`2`），其余非 `4` 分支默认返回 `PurchaseState.PURCHASED`（`1`），把 `0` 留给了 `UNSPECIFIED_STATE`。要是写轮询脚本时把原始库里的 `1` 当成待处理单子傻等，等到天荒地老也等不来激活。

顺着 `library.db` 往下翻，样本代码掏本地数据库的写法更是一脚连踩了三颗雷。先看 `plan_a.js` 第 464 行附近的 `VERIFY_LIBRARY` 分支：Frida 脚本注入在 `Google One` 宿主进程里，当前进程拿的只是普通应用沙盒 UID，代码居然直接调 `Runtime.getRuntime().exec(["/system/bin/sh", "-c", "sqlite3 /data/data/com.android.vending/..."])` 去跨沙盒硬读隔壁 Play 商店的私有目录，既没加 `su -c` 提权，调完也没读子进程的 `getErrorStream()`，结果 `Permission denied` 被吞得无影无踪，日志里永远干巴巴吐出一句 `0 records found`。同样地，在宿主机直接敲 `adb shell sqlite3 ...` 要是漏了 `su -c`，在默认非 root `adbd` 的模拟器上照样一步都走不通。等翻到外围 Python 脚本 `multiline_ultra.py` 第 513 到 518 行去拷库文件时，非但照旧没写 `su -c` 提权（直接裸跑 `device.sh("shell", "cp /data/data/com.android.vending/databases/library.db ... 2>/dev/null; chmod 666 ...")`，完全赌目标机器事先切过 `adb root`，还顺手挂上 `2>/dev/null` 把权限报错一并吞掉），而且就算在默认给了 root shell 的环境里把主文件拷出来了，它又一头栽进了我们 7 月份在 [Google Play 与 RevenueCat 订阅转移复盘](/posts/gpt-plus-google-play-subscription-transfer/) 里专门提醒过的 SQLite WAL 老坑：只拷了一个孤零零的 `library.db`，把同目录下至关重要的预写日志 `library.db-wal` 和共享内存索引 `library.db-shm` 全落下了，末尾还给临时库拍了一个全机全局可读可写的 `chmod 666`。现代 Android 的 SQLite 默认全开着 WAL 模式，收银台刚付完款那几分钟里，最新写入的购买记录还躺在 `library.db-wal` 里没触发 Checkpoint 刷回主库。有人看刚买完查不出新记录就怀疑"`library.db` 本地缓存存在短暂延迟"，说白了，Play 商店落盘一点都不慢，纯粹是拷文件时把装着最新回执的预写日志丢在了原地。

进到进程内存里连续跑多阶段操作时，还有一个挺吓人的偶发闪退：Play 收银台关掉弹窗、把购买结果广播回投给 `com.android.billingclient.api.zzy.onReceive` 的瞬间，进程偶尔直接崩掉并抛出 `SIGSEGV (signal 11, SEGV_ACCERR)`。有讨论猜测这是 Frida 钩子引发了 JNI `Indirect Reference Table`（局部或全局间接引用表）溢出，只要翻过 Android ART 虚拟机源码就能排除这个说法：ART 一旦检测到 `IndirectRefTable` 容量超限，标准动作是打完详细表项日志后主动调 `Runtime::Abort` 终止进程，发出的信号永远是 `SIGABRT`（`signal 6`），绝不会抛出代表内存页读写执行权限冲突的 `SIGSEGV`（`signal 11, SEGV_ACCERR`）。去盯 `plan_a.js` 第 543 到 567 行的上下文，真正的病根得按运行架构分开看：如果是在 macOS Apple Silicon 原生 ARM64 模拟器里跑，重点要盯紧 `boot()` 函数里用 `Java.registerClass` 动态构造的 `PurchasesUpdatedListener` 局部变量 `listener` 未挂全局强引用保活（一旦被 GC 回收就会留下悬空指针）、动态类名 `"pa.Q" + Date.now()` 同毫秒重入撞名，以及主线程与异步回调线程无锁竞态改写全局 `Java.classFactory.loader` 触发的 `DexClassLoader` 权限页违例；要是换到 PC 端的 `x86_64` 模拟器上（就像我们 7 月份复盘 `Claude Max` 时用的那套环境），底下还会再叠一层 `houdini` 二进制翻译层对动态代理内存页权限的兼容性坑，跨进程广播回到混淆接收器 `zzy.onReceive` 时踩中受保护页爆出 `SEGV_ACCERR` 也就不足为奇了。

最后把外围编排脚本 `multiline_ultra.py` 和测试集 `tests/test_multiline_ultra.py` 做一遍纯静态代码审计，还能翻出四处挺典型的工程疏漏。最致命的一处崩在第三阶段终点线上：作者修好方案 B 之后，在第 163 行把第三阶段入参改成了不带 `"offerToken"` 键的 `[{"product": ULTRA_SKU, "keep": True}]`，却忘了改第 597 行的状态保存字典推导式 `offer_tokens = {row["product"]: row["offerToken"] for row in message["items"]}`，导致第三步弹窗刚确认完准备写状态文件时当场必爆 `KeyError: 'offerToken'`。往上看第 145 到 149 行还横着一道冗余死校验：第二阶段的基础项明明标了 `keep: True`（底层 JS 根本不调 `setOfferToken`），断点续跑逻辑却强制检查 `saved_tokens.get(BASE_SKU)`，没有就直接抛 `StateError` 拦路。再打开 `tests/test_multiline_ultra.py` 第 120 到 128 行看一眼，单测断言里居然还保留着旧方案 A 的 `keep: False` 与 `replacementMode: 3`，显然改完主逻辑后压根没重跑过测试套件。至于外围环境与归档细节，命令行示例前一行刚敲 `adb connect 127.0.0.1:16384` 连上 MuMu，下一行就写成 `-s emulator-5554` 序列号自相矛盾；打 ZIP 包时没置 UTF-8 文件名标志位导致跨平台解压中文脚本名全乱码；更得敲响警钟的是，整理研究代码归档时千万记得配置排除列表，绝不能手滑把本机测试导出的 `library-live.db` 数据库副本或 `.local` 本地环境文件一并打进压缩包里，毕竟那张 `ownership` 表里把测试号的邮箱、历史流水和有效令牌全记成了明文。

## 0x04 串起站内六篇内购旧账：同一套 BillingClient 底座的攻防演进

如果孤立地看这份多行订阅样本，很容易觉得它是一套凭空冒出来的新奇路数；但把它放回我们站里今年一路拆过来的六篇移动内购笔记里横向一对，就会发现不管是宿主注入手法还是后端账本盲区，全都在同一条清晰的技术演进线上。

先看客户端底座的延续性。这次挂进 `com.google.android.apps.subscriptions.red` 的路子，跟我们半个月前写的 [Google One 隐藏 `$0` 试用实录](/posts/google-ai-ultra-trial/) 简直是一个模子刻出来的：同样是借 `DexClassLoader` 往宿主塞外部结算 DEX，同样要在系统类与结算类之间切 `Java.classFactory.loader`，同样得用 `Handler(Looper.getMainLooper()).post(...)` 切回主线程、并在回调执行那一刻去 `ActivityThread.currentActivityThread().mActivities` 里现捞活跃未销毁的 `Activity` 拉起收银台，连绑小额限额卡与配俄勒冈 `97201` 免税邮编（之前在 [iOS 免越狱改写 SKU 拿 Google AI Ultra 试用与一折价](/posts/ios-shadowrocket-google-ai-ultra-sku/) 里也细聊过美区税州规则）的防翻车习惯都一脉相承。再往前翻 11 月初审过的 [Google AI Pro 两年零成本自动化脚本审计](/posts/google-ai-pro-2year-zero-cost-analysis/)，当时网页端被拦截的结账弹窗地址就叫 `tokenized.play.google.com/eacquire/multiline`，请求数组里把主套餐跟 `g1.youtube_premium_individual_add_on` 绑在一起、还在 `ear8` 槽位硬塞魔数传叠加模式，其实那就是 Google Play 多行订阅底座在网页前端的投影。

平心而论，相比我当初调完 Ultra 试用时"回查脚本打出 `Connected` 后一直没输出、最后干脆肉眼看弹窗确认"的糙快猛写法，这套多行研究样本在工程结构上确实往前迈了两步：一方面把动态加载的结算库升级到了兼容 `8.0+` 与 `8.1+` 的新签名（补齐了 `PendingPurchasesParams`、`QueryProductDetailsResult` 与行项目级 `SubscriptionProductReplacementParams`），另一方面设计了跨阶段的状态落盘与本地 `library.db` 交叉核验思路（前提是按前文把 `-wal` 日志合并与 `su -c` 提权补齐）。只不过在枚举表核对、JNI 代理生命周期保活和补丁回归测试上还是栽了跟头。

更有意思的是攻击面颗粒度的步步下沉。把年中到年底这几条典型内购链路摆到同一张桌子上对照，能清清楚楚看清利用焦点是怎么从"找公开试用分支"一步步缩到"多行数组里的单个附加项"的：

| 演进阶段与站内案例 | 作用层级与核心参数 | 触发门槛与实付成本 | 服务端核销容易漏看的盲区 |
|---|---|---|---|
| 单行隐藏促销（[Android Ultra 试用](/posts/google-ai-ultra-trial/) / [iOS SKU 改写](/posts/ios-shadowrocket-google-ai-ultra-sku/)） | 单商品新购，调取前端未展示的 `eft-*` 或 `.acq` 促销分支 | 实付 `$0` 或首期一折，受严格无订阅与首购新客资格限制 | 前端只藏了升级按钮，未在商店后台将非公开促销方案设为停用 |
| 网页多行捆绑改包（[AI Pro 两年脚本审计](/posts/google-ai-pro-2year-zero-cost-analysis/)） | 网页 `Ngbm` 与 `eacquire/multiline` 注入多组促销 `offerToken` | 依赖外部攒下的促销令牌，脚本 `"0.00"` 子串匹配极易误刷全款 | 仅靠前端组装多行结账参数，未在后端收紧跨渠道优惠叠加约束 |
| 单行免差价升档（[Claude Max `prorationMode`](/posts/google-play-ccmax-proration-vulnerability-2026/)） | 整笔单行订阅级 IPC `Bundle` 强改 `prorationMode = 3` | 先付 `$20` 基础档，升档当期补 `$0` 直拿 `$250` 档位权益 | 只验激活态与目录价，未顺着 `linkedPurchaseToken` 核查当期补差单 |
| 跨商品临期折算（[ChatGPT Pro 500 复盘](/posts/chatgpt-pro-500-google-play-proration-analysis/)） | 独立 `productId` 卡最后 44 分钟传模式 `2` 叠 30 天宽限期 | 临期补 `$0.50` 差价，借拒付后 `expiryTime` 自动顺延白拿整月算力 | 宽限期盲信动态顺延的 `expiryTime`，未拦截首期从未付满全款的升档单 |
| 多行子项级替换（本文 Google One 多行状态机） | `8.1.0+` 行项目级 `KEEP_EXISTING (6)` 锚定基础项 + 子项 `WITHOUT_PRORATION (3)` + 省略移除 | 借低价基础项锚定周期，对无试用正价 `g1.ai.pro` 走子项 `$0` 补差切入 | 验票逻辑只取 `lineItems[0]` 漏检后续高阶行项，忽略 `deferredItemRemoval` |

盯住表格最后两行的对比就能看出服务端面临的新挑战。上一篇在 [ChatGPT Pro 500 临期折算复盘](/posts/chatgpt-pro-500-google-play-proration-analysis/) 里写服务端防御代码时，针对的是单行订阅，读账本时直接取了 `lineItems[0]`。可一旦业务接入了多行订阅，同一枚 `purchaseToken` 底下的 `lineItems[]` 里同时排着好几件商品！就像 `0x02` 里客户端界面被 `g1.100gb` 锚在 `Basic (100GB)` 一样，如果后端的开权模块写的是"只要遍历 `lineItems[]` 看见 `g1.ai.pro` 就发 Ultra 算力"，而对账风控模块却偷懒只检查 `lineItems[0]` 的实付金额，那么在 `["g1.100gb", "g1.ai.pro"]` 并存的阶段里，排在零号位的 `g1.100gb`（实付 `$1.99`，匹配目录价 `$1.99`）就会完美替排在一号位的 `$0` 升档 `g1.ai.pro` 打掩护，整道对账防线当场形同虚设。

## 0x05 服务端多行订阅防御状态机：把 lineItems[] 全量对账焊死

要把多行订阅子项级替换的口子彻底堵死，首先还是得在 Google Play Console 后台把跨商品升降级的规则收紧，不在业务预期内的附加项跨档替换一律封禁 `WITHOUT_PRORATION`（模式 `3`）。紧接着在业务服务端调 `purchases.subscriptionsv2.get` 核销凭据时，必须彻底改掉"只看 `lineItems[0]`"和"只查单笔订单"的单行惯性思维。

这里还有一个非常值得拉出来细说的协议变化。7 月份我们在复盘 `Claude Max` 升档时曾提到，早期的单行 `subscriptionsv2` 接口不在顶层直接返回 `prorationMode` 字符串；后来 Google Play Developer API 在 `SubscriptionPurchaseLineItem` 下专门补上了一个保留窗口为新购后 `60` 天的 `itemReplacement` 溯源对象，包含被替掉旧子项的 `productId`、`basePlanId`、`offerId` 以及本次生效的 `replacementMode` 四个官方字段。在第二阶段刚把 `g1.workspace_addon` 免差价替换成 `g1.ai.pro` 的那一刻（对应 `gpa_stage2_multiline_token_redacted`），阶段二账本的 `g1.ai.pro` 行项目里确实清清楚楚记着 `"productId": "g1.workspace_addon"` 与 `"replacementMode": "WITHOUT_PRORATION"`。

但千万别以为后端只要盯着当前最新令牌里的 `itemReplacement` 就能高枕无忧！一旦紧跟着跑完第三阶段（对 `g1.ai.pro` 传 `KEEP_EXISTING` 自己继承自己、同时省略 `g1.100gb`），谷歌 `subscriptionsv2.get` 对最新这枚阶段三令牌吐回来的 `SubscriptionPurchaseV2` 账本快照就变成了下面这样：

```json
{
  "kind": "androidpublisher#subscriptionPurchaseV2",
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
      },
      "itemReplacement": {
        "productId": "g1.ai.pro",
        "basePlanId": "p1m",
        "replacementMode": "KEEP_EXISTING"
      }
    }
  ]
}
```

盯住上面阶段三快照里的 `g1.ai.pro` 看三秒钟，就能发现一记极隐蔽的"多跳洗记录"效应：因为第三阶段又发起了一次 `KEEP_EXISTING` 自我继承，最新令牌上 `g1.ai.pro` 的 `itemReplacement` 已经被刷新成了继承自 `"g1.ai.pro"` 本身且模式为 `"KEEP_EXISTING"`，而最初那条"`$2.00` 的 `g1.workspace_addon` 靠 `WITHOUT_PRORATION` 跳变成 `$199.99` 主套餐"的铁证，已经被顶到了上一跳 `linkedPurchaseToken`（也就是阶段二令牌 `gpa_stage2_multiline_token_redacted`）的账本肚子里！如果风控代码图省事只看当前这一跳的 `itemReplacement.replacementMode`，多走一跳 `KEEP_EXISTING` 就能把替换痕迹洗得干干净净。

不过再怎么多跳腾挪，有一本铁账永远洗不掉：`KEEP_EXISTING` 不会产生新的全额扣款，所以阶段三快照里 `g1.ai.pro` 的 `latestSuccessfulOrderId` 依然死死钉在第二阶段那笔实付 `$0` 的 `GPA.3392-0000-0000-00002` 上（而 `lineItems[0]` 待移除的 `g1.100gb` 则指着第一阶段实付 `$1.99` 的 `GPA.3392-0000-0000-00001`），外加顶层还有客户端调 `setObfuscatedAccountId` 刻进去、服务端读回名为 `externalAccountIdentifiers.obfuscatedExternalAccountId` 的 64 位 SHA-256 账号哈希（规则详见 [订阅转移复盘](/posts/gpt-plus-google-play-subscription-transfer/)）。除了顺着 `linkedPurchaseToken` 链条回溯前序 `itemReplacement` 之外，把每一行各自的 `latestSuccessfulOrderId` 收集去重后一次性送进 Google Play Developer API v3 的批量订单接口查实收净额，才是真正兜底的硬手段：

```text
GET https://androidpublisher.googleapis.com/androidpublisher/v3/applications/{packageName}/orders:batchGet?orderIds=GPA.3392-0000-0000-00001&orderIds=GPA.3392-0000-0000-00002
```

调 `orders:batchGet` 时单次可传 `1` 到 `1000` 个去重后的订单号，但只要其中夹杂任何一个不存在或跨包名的无效单号，整批请求就会直接失败，因此务必只传入从本包合法 `subscriptionsv2.get` 账本里提取出的 `latestSuccessfulOrderId`，把返回的 `orders` 数组按 `orderId` 组装成 `orders_by_id` 字典再喂给对账函数。

写这版多行状态机时，还有一处极容易踩中的白名单碰撞暗坑必须提前堵上。回想我们在 [Google One 隐藏 `$0` 试用实录](/posts/google-ai-ultra-trial/) 里抓出来的真实样本：谷歌在不同档位的商品底下经常复用一模一样的短优惠名，比如低价档 `g1.play.helium` 的首月免费试用 `offerId` 叫 `"eft-1mo"`，而月费 `$199.99` 的顶配 `g1.play.ai.pro` 底下的首月试用 `offerId` 同样叫 `"eft-1mo"`！要是服务端拿一个扁平的字符串集合 `{"eft-1mo"}` 做免费试用放行白名单，本意只想给低价档放行试用，结果会把顶配档的同名 `offerId` 一块儿漏过去。稳妥的做法是把试用白名单严格定义为 `(productId, offerId)` 二元组集合 `approved_free_offers`（例如 `{("g1.play.helium", "eft-1mo")}`），并且强制要求 `replaced_from in (None, product_id)`，杜绝任何跨商品替换单借同名优惠混充新客试用。

把多订单独立税制核对、`deferredItemRemoval` 显式 `null` 防护、空币种默认拒绝、激活态过期时间戳（`remaining_sec <= 0`）兜底拦截以及二元组试用白名单全部收口后，完整的 `audit_multiline_subscription_v2` 实现如下：

```python
from __future__ import annotations

import hashlib
from datetime import datetime, timezone


def money_to_nanos(money: dict | None) -> int:
    if not money:
        return 0
    return int(money.get("units") or 0) * 1_000_000_000 + int(money.get("nanos") or 0)


def audit_multiline_subscription_v2(
    sub_v2: dict,
    orders_by_id: dict[str, dict],
    current_account_id: str,
    settled_products: set[str] | None = None,
    approved_free_offers: set[tuple[str, str]] | None = None,
) -> dict:
    settled = set(settled_products or ())
    free_offers = set(approved_free_offers or ())
    order_map = orders_by_id or {}

    # 1. 核对账号哈希锚点（对应客户端 setObfuscatedAccountId 写入的 64 位 SHA-256）
    expected_hash = hashlib.sha256(current_account_id.encode("utf-8")).hexdigest()
    ext_ids = sub_v2.get("externalAccountIdentifiers") or {}
    if ext_ids.get("obfuscatedExternalAccountId") != expected_hash:
        return {
            "grant": False,
            "approved_products": [],
            "rejected_products": {},
            "reason": "account_id_mismatch",
        }

    state = sub_v2.get("subscriptionState", "")
    line_items = sub_v2.get("lineItems") or []
    if not line_items:
        return {
            "grant": False,
            "approved_products": [],
            "rejected_products": {},
            "reason": "empty_line_items",
        }

    if state not in ("SUBSCRIPTION_STATE_ACTIVE", "SUBSCRIPTION_STATE_IN_GRACE_PERIOD"):
        return {
            "grant": False,
            "approved_products": [],
            "rejected_products": {},
            "reason": f"inactive_state:{state}",
        }

    now_utc = datetime.now(timezone.utc)
    approved_products: list[str] = []
    rejected_products: dict[str, str] = {}
    item_reports: dict[str, dict] = {}

    # 2. 全量遍历 lineItems[]，按每行自己的 latestSuccessfulOrderId 独立核对实付流水
    for item in line_items:
        product_id = item.get("productId", "")
        if not product_id:
            continue

        # 用 is not None 判断，防止网关反序列化出显式 {"deferredItemRemoval": null} 时误判
        pending_removal = item.get("deferredItemRemoval") is not None
        deferred_replacement = (item.get("deferredItemReplacement") or {}).get("productId")
        # 提取新购后 60 天内保留的 itemReplacement 溯源对象（多跳场景需配合 linkedPurchaseToken 回溯）
        item_rep = item.get("itemReplacement") or {}
        replaced_from = item_rep.get("productId")
        replacement_mode = item_rep.get("replacementMode")
        lifecycle = "pending_removal_at_expiry" if pending_removal else "active"

        recurring_price = (item.get("autoRenewingPlan") or {}).get("recurringPrice") or {}
        recurring_nanos = money_to_nanos(recurring_price)
        expiry_str = item.get("expiryTime", "")
        if recurring_nanos <= 0 or not expiry_str:
            rejected_products[product_id] = "invalid_price_or_expiry"
            item_reports[product_id] = {
                "grant": False,
                "lifecycle": lifecycle,
                "replaced_from_product": replaced_from,
                "replacement_mode": replacement_mode,
                "reason": "invalid_price_or_expiry",
            }
            continue

        order_id = item.get("latestSuccessfulOrderId", "")
        item_order = order_map.get(order_id)
        order_items = (item_order or {}).get("lineItems") or []
        tax_inclusive = bool(((item_order or {}).get("orderDetails") or {}).get("taxInclusive", False))

        # 按 productId 精确匹配该笔订单内的商品行，严禁无脑回退到 order_items[0]
        matched_order_item = next(
            (it for it in order_items if it.get("productId") == product_id),
            None,
        )

        comparable_paid_nanos = 0
        if matched_order_item is not None:
            order_total = matched_order_item.get("total") or {}
            order_tax = matched_order_item.get("tax") or {}
            order_currency = order_total.get("currencyCode")
            # 缺省或币种不一致一律按默认拒绝处理，防止空币种绕过校验
            if not order_currency or order_currency != recurring_price.get("currencyCode"):
                rejected_products[product_id] = "currency_mismatch"
                item_reports[product_id] = {
                    "grant": False,
                    "lifecycle": lifecycle,
                    "replaced_from_product": replaced_from,
                    "replacement_mode": replacement_mode,
                    "reason": "currency_mismatch",
                }
                continue
            comparable_paid_nanos = (
                money_to_nanos(order_total)
                if tax_inclusive
                else max(0, money_to_nanos(order_total) - money_to_nanos(order_tax))
            )

        full_cycle_threshold = (recurring_nanos * 95) // 100
        has_settled_full_cycle = (product_id in settled) or (
            comparable_paid_nanos >= full_cycle_threshold
        )

        # 用 (productId, offerId) 二元组防同名 eft-1mo 跨商品碰撞，且禁止跨商品替换冒充首购试用
        offer_id = (item.get("offerDetails") or {}).get("offerId")
        is_approved_free_trial = bool(
            offer_id
            and (product_id, offer_id) in free_offers
            and replaced_from in (None, product_id)
        )

        expiry_dt = datetime.fromisoformat(expiry_str.replace("Z", "+00:00"))
        remaining_sec = (expiry_dt - now_utc).total_seconds()

        # 3. 过期兜底：无论激活态还是宽限期，先拦截缓存或通知滞后导致的已过期子项
        if remaining_sec <= 0:
            rejected_products[product_id] = "line_item_expired"
            item_reports[product_id] = {
                "grant": False,
                "lifecycle": lifecycle,
                "replaced_from_product": replaced_from,
                "replacement_mode": replacement_mode,
                "reason": "line_item_expired",
            }
            continue

        # 4. 宽限期核验：从未付满全款周期的子项（含试用期满扣款失败单），严禁借顺延的 expiryTime 续命
        if state == "SUBSCRIPTION_STATE_IN_GRACE_PERIOD":
            if not has_settled_full_cycle:
                rejected_products[product_id] = "grace_period_without_prior_full_payment"
                item_reports[product_id] = {
                    "grant": False,
                    "lifecycle": lifecycle,
                    "replaced_from_product": replaced_from,
                    "replacement_mode": replacement_mode,
                    "reason": "grace_period_without_prior_full_payment",
                }
                continue
            approved_products.append(product_id)
            item_reports[product_id] = {
                "grant": True,
                "lifecycle": lifecycle,
                "quota_mode": "grace_capped_72h",
                "replaced_from_product": replaced_from,
                "replacement_mode": replacement_mode,
                "pending_replacement_product": deferred_replacement,
            }
            continue

        # 5. 激活态核验：放行合规二元组试用，拦截零元或微额折算替换
        if not has_settled_full_cycle:
            if matched_order_item is None:
                rejected_products[product_id] = "missing_order_line_for_unsettled_product"
                item_reports[product_id] = {
                    "grant": False,
                    "lifecycle": lifecycle,
                    "replaced_from_product": replaced_from,
                    "replacement_mode": replacement_mode,
                    "reason": "missing_order_line_for_unsettled_product",
                }
                continue
            if is_approved_free_trial:
                approved_products.append(product_id)
                item_reports[product_id] = {
                    "grant": True,
                    "lifecycle": lifecycle,
                    "expires_at": expiry_str,
                    "quota_mode": "authorized_free_trial",
                    "quota_scale_bps": 10000,
                    "replaced_from_product": replaced_from,
                    "replacement_mode": replacement_mode,
                    "pending_replacement_product": deferred_replacement,
                }
                continue
            if remaining_sec < 86400 or comparable_paid_nanos * 100 < recurring_nanos:
                rejected_products[product_id] = "zero_or_micro_prorated_item_blocked"
                item_reports[product_id] = {
                    "grant": False,
                    "lifecycle": lifecycle,
                    "replaced_from_product": replaced_from,
                    "replacement_mode": replacement_mode,
                    "reason": "zero_or_micro_prorated_item_blocked",
                }
                continue
            quota_scale_bps = min(10000, (comparable_paid_nanos * 10000) // recurring_nanos)
            approved_products.append(product_id)
            item_reports[product_id] = {
                "grant": True,
                "lifecycle": lifecycle,
                "expires_at": expiry_str,
                "quota_scale_bps": quota_scale_bps,
                "replaced_from_product": replaced_from,
                "replacement_mode": replacement_mode,
                "pending_replacement_product": deferred_replacement,
            }
            continue

        approved_products.append(product_id)
        item_reports[product_id] = {
            "grant": True,
            "lifecycle": lifecycle,
            "expires_at": expiry_str,
            "quota_scale_bps": 10000,
            "replaced_from_product": replaced_from,
            "replacement_mode": replacement_mode,
            "pending_replacement_product": deferred_replacement,
        }

    return {
        "grant": bool(approved_products) and not rejected_products,
        "approved_products": approved_products,
        "rejected_products": rejected_products,
        "items": item_reports,
    }
```

把这套批量订单对账与 `linkedPurchaseToken` 链路回溯立在服务端核销入口后，就算客户端多走一跳 `KEEP_EXISTING` 把最新账本上的 `itemReplacement` 刷成了自我继承，`GPA.3392-0000-0000-00002` 里那笔实收为零的流水依然无处遁形，未付足额又对不上 `(productId, offerId)` 试用白名单的 `g1.ai.pro` 当场就会落进 `rejected_products` 触发整单熔断，下游算力网关只认 `approved_products` 白名单里的商品编号发权即可。

---

*本文灵感源于公开技术讨论与社区研究样本，所涉协议枚举与账本结构均基于官方开发者文档整理并已脱敏，仅作移动内购协议思路学习与服务端防御参考，不提供利用工具，也不建议对相关漏洞进行任何实际利用。*
