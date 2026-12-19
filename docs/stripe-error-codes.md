# Stripe 拒付码与 3DS2 / BIN / MCC 深度排查手册（中英双语）

> **更新时间**：`2026-12-19` · **适用范围**：OpenAI（ChatGPT Plus/Pro & API）、Anthropic（Claude Pro/Max）、Cursor、xAI 等接入 Stripe Checkout / Stripe Billing 的 AI 订阅与账单结账。
>
> **交互诊断入口**：[中文交互诊断页 (`/error-card-not-supported`)](https://suzhe.ai/error-card-not-supported) · [English Interactive Guide (`/en/error-card-not-supported`)](https://suzhe.ai/en/error-card-not-supported) · [全球 20 国支付兼容速查](https://suzhe.ai/ai-region-checker) · [Stripe 拒付综合参考](https://suzhe.ai/stripe-card-declined-ai)

---

## 一、底层机理：为什么普通电商能刷，AI 订阅却被拒付？

在 OpenAI、Anthropic 或 Cursor 结账页看到 `Your card does not support this type of purchase` 或 `Your card was declined` 时，绝大多数情况并非余额不足，而是交易在以下三道网关中的某一层被规则引擎拦下：

1. **MCC 与 MIT 周期扣款属性（Issuer Authorization Switch）**
   - AI 订阅通常归类于计算机软件与 SaaS 商户类别码（常见 **MCC `5734` / `7372`**），并附带 **MIT（Merchant Initiated Transaction，商户发起循环扣款）** 标记，用于次月自动续费。
   - 大量区域发行的借记卡、单币种卡或特定储蓄卡即便支持单次跨境网购，也默认屏蔽境外美元循环扣款授权，导致发卡行直接向 Stripe 回传 `card_not_supported` 或 `do_not_honor`。
2. **BIN 发行国 × 出口 IP ASN × AVS 账单地址三元核验（Stripe Radar）**
   - Stripe Radar 会综合比对银行卡前 6–8 位 **BIN（Bank Identification Number）** 归属国家、结账浏览器的出口 IP 自治系统（云机房 ASN 风险分远高于家庭住宅 ASN）以及输入的邮编/州省（**AVS**）。
   - 如果用某国发行卡搭配另一国高噪声共享机房代理结账，或邮编随手乱填，极易触发 Radar 软拒付（`generic_decline` / `fraudulent`）。
3. **3-D Secure 2（3DS2 / SCA）验证链路中断**
   - 欧洲 EEA、日本、新加坡及部分海外发卡行对首次境外 SaaS 订阅强制弹出 3DS2 挑战窗（发卡行 ACS 页面，需短信或银行 App 授权）。
   - 浏览器广告拦截插件、严格隐私模式拦截第三方 Cookie、或代理分流导致重定向到 ACS 时出口 IP 跳变，都会让 3DS2 挑战静默超时，前端退化显示通用拒付提示。

---

## 二、中英双语 Stripe 高频报错与 `decline_code` 速查矩阵

| 前端提示 / Stripe `decline_code` | 真实触发层 | 中文定位与无损处理建议 | English Triage & Remediation |
| --- | --- | --- | --- |
| `Your card does not support this type of purchase` (`card_not_supported`) | 发卡行规则（MCC / 周期扣款 / 境外 CNP） | 停止重复提交；在银行 App 核对是否开通**境外线上美元消费与周期扣款**，关闭广告拦截确保 3DS2 正常弹出；如发卡行明确不支持 SaaS 周期扣款，改用商店内购或合规替代路径 | Issuer blocks international recurring USD SaaS MCC (`5734`/`7372`). Enable cross-border recurring CNP in banking app, disable iframe blockers, or switch to mobile store / direct billing. |
| `Your card was declined` (`do_not_honor` / `generic_decline`) | 发卡行风控或 Stripe Radar 综合评分 | **24 小时内同一账号切勿连刷超过 2 次**，防止触发速率锁；核对 BIN 国家与出口 IP 是否一致，静置 15–30 分钟后更换纯净住宅网络与合规本地卡 | Generic issuer or Radar soft decline. Stop retrying (max 2 attempts / 24h) to avoid velocity lock; align IP country with card BIN country on a residential network. |
| `We are unable to authenticate your payment method` (`authentication_required`) | 3DS2 / SCA 挑战未完成 | 临时关闭 `checkout.stripe.com` 上的拦截插件，允许第三方 Cookie，确保跳转到银行 ACS 验证页全程不切换网络出口 | 3DS2 / SCA challenge timed out or was stripped by ad-blockers / split-tunnel routing. Allow third-party cookies on `checkout.stripe.com` and keep egress IP stable through ACS redirect. |
| `Your card's security code / postal code is incorrect` (`incorrect_zip` / AVS) | AVS 账单地址校验 | 必须填写**发卡行预留的真实邮编与账单地址**，不要填代理节点所在城市或虚构免税州地址 | AVS mismatch against issuer records. Enter the exact ZIP/postal code registered with the issuing bank rather than the proxy exit city. |
| `Currency not supported` (`currency_not_supported`) | 卡组织 / 账户结算币种限制 | 目标卡片不支持美元（USD）或目标商户结算币种，需切换多币种/美元结算卡或在手机端以本币走应用商店内购 | Card rail cannot settle in USD or the merchant's billing currency. Switch to a USD-enabled card or settle in local currency via App Store / Google Play. |
| `Too many requests` / 结账页持续转圈报错 | Stripe Radar 速率限制（Velocity Block） | 短时间高频换卡或连点已触发账号/会话冷却；至少静置 **24 小时**，彻底清理浏览器 Cookie 后再做单次核验 | Velocity cap triggered by rapid retries or cycling cards. Wait at least 24 hours, clear checkout cookies, and test once in a clean browser profile. |
| `Transaction not permitted to cardholder` (`transaction_not_allowed`) | 卡片类型被发卡行或商户禁用 | 常见于特定限制型预付卡、企业差旅专卡或仅限境内银联/本地网络卡片，继续重试不会放行 | Card product restricted from international software/AI billing. Retrying will always fail; switch payment rail. |

---

## 三、3 步无损排查标准流程（防止触发风控锁死）

> **核心纪律**：只要收到一次明确拒付，**立刻停手至少 15–30 分钟**，不要连续换 3–5 张卡盲试，否则 Stripe 会将整个账号标记为高风险结账对象。

### 第 1 步：确认地区与支付通道基线
先核对目标平台是否支持你当前的地区与卡种，避免在不支持的卡组织上白耗尝试次数：
- 中文速查：[全球 20 国 AI 支付兼容性速查表](https://suzhe.ai/ai-region-checker)
- English Checker：[AI Region & Payment Compatibility Checker](https://suzhe.ai/en/ai-region-checker)
- 1 秒报错分流：[AI 支付报错 1 秒诊断器](https://suzhe.ai/ai-payment-fixer)

### 第 2 步：净化结账会话环境（排除 3DS2 与指纹干扰）
1. 打开全新的**无扩展浏览器配置文件（Clean Profile）**，不要仅依赖带满拦截插件的主窗口无痕页。
2. 确认本机系统时间与 NTP 误差在 30 秒以内。
3. 保持浏览器出口 IP 在整个结账与 3DS2 跳转流程中完全一致，避免规则分流把 `checkout.stripe.com` 与发卡行 ACS 域名路由到不同国家。
4. 账单地址与邮编严格与发卡行登记信息一致。

### 第 3 步：联系发卡行核对或切换合规替代路径
如果同一张卡在纯净会话下仍报 `card_not_supported` 或 `do_not_honor`：
- 致电发卡行客服，询问「是否拦截了境外美元周期性扣款（MCC `5734` / `7372`）或未触发 3DS2 授权」。
- 若无本人合规海外本地发行卡，可评估以下官方合规替代方案，避免触碰高风控预付卡或交出账号密码：
  - **移动端商店内购**：通过本人合规外区 App Store / Google Play 账户余额订阅；
  - **免密码合规原号直充**：在保留个人原号历史对话、Memory 与 Projects 的前提下完成订阅激活，详见 [官方免密码原号直充说明](https://suzhe.ai/official-ai-recharge) 与 [无海外信用卡开通总指南](https://suzhe.ai/no-credit-card-ai)。

---

## 四、高频区域发卡行特例备忘

- **中国大陆发行双币/全币信用卡**：部分银行风控对境外 AI 类周期扣款默认拦截，且 BIN 归属地（CN）与受支持账单国家不一致，直连 Stripe 网页结账通过率极低。
- **日本发卡行（JCB / 乐天 / 三井住友等）**：部分 AI 平台对 JCB 周期支持不完整；填写持卡人姓名时务必使用**半角大写罗马字（Half-width ASCII）**，避免输入全角假名触发格式拒付，同时提前开启对应银行的 3D Secure 2.0 通知。
- **欧洲 EEA / 英国发卡行**：受 PSD2 强客户认证（SCA）约束，几乎必弹 3DS2 App 确认窗，手机银行通知拦截会直接表现为结账失败。

---

## 五、相关排障与英文对照入口

- 中文交互自检：[OpenAI / Stripe `Your card does not support this type of purchase` 排障页](https://suzhe.ai/error-card-not-supported)
- English Interactive Guide：[Fix `Your card does not support this type of purchase` on OpenAI & Stripe](https://suzhe.ai/en/error-card-not-supported)
- 延伸阅读：[Stripe Card Declined on AI Checkout (EN)](https://suzhe.ai/en/stripe-card-declined-ai) · [返回总指南 README](../README.md)
