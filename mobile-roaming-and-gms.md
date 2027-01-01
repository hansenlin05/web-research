# Mobile Roaming, Google Services & Device Bands Abroad

**Scope**: Why China-Mobile international data packages cannot reach Google services abroad; why China-market Android phones fail identity checks for Lime / Lyft / Google Wallet;北美频段与eSIM替代。 conclusions only; verbatim evidence in local workspace records.

**Source tiers**: Tier 1 = official carrier / Google / OEM pages. Tier 3 = reputable third-party reporting. Access 2027-01-01.

## 1. 中国移动漫游包为何"有的好有的坏"

- **First-hand (Tier 1)**: 中国移动国际漫游流量包产品说明原文「客户境外上网权限与国内相同，因此部分特殊网页或APP无法登录使用，谷歌地图、Facebook、Instagram、YouTube等软件」(10086.cn / 在售产品说明, 2027-01-01)。漫游数据出口仍受国内网络管控 → Google 系服务不可达，而依赖普通 HTTPS 的国内 App 正常。这直接给出「有的好有的坏」的解释：不是信号强度问题，是出口策略问题。
- **First-hand (Tier 1)**: 官方排障仅涉及 APN=CMNET、数据漫游开关、手动选网 (10086.cn/roaming/zizhu/myzn/) —— 这些只能恢复"能上网"，不能解除 Google 拦截。
- **Inference**: 需要 Google API / Play 服务 / Google 登录的应用必然失败；不依赖 Google 的应用正常。症状与"出口过滤"一致，非终端故障。

## 2. Lime / Lyft / Google Wallet 身份验证为何出错

- **First-hand (Tier 1)**: Google Play 服务负责 Google 登录、Google 地图等关联；Play 保护机制认证需设备通过完整性校验，解锁 bootloader / 修改系统 / root 会失败 (support.google.com/android/answer/7165974, /googleplay/answer/9037938)。
- **Tier 3**: 手动装 GMS 的设备常显示"设备未认证"，Play Integrity 判定失败时银行类及部分 App 拒绝运行或限制功能 (idctop.com/article/837844)。
- **Inference (multi-factor)**:
  1. +86 号码在漫游地收短信验证码延迟或失败 → 验证环节卡住。
  2. 号码归属国（CN）与 GPS 定位（US）不一致 → 风控触发额外验证。
  3. 国行 MagicOS 无 GMS / Play 认证 → Google 登录与设备完整性判定失败。
- **Not verified**: 用户 Magic5 是国行还是海外版未确认；若海外版带 GMS，则换本地网络后 Google 钱包有望恢复，若国行则基本无解。

## 3. 荣耀 Power 在美国"无信号"的成因

- **First-hand (Tier 1)**: 荣耀 Power = DVD-AN00，MagicOS 9.0，2025-04 上市，进网许可 02-E219-250706；官方网络制式仅列中国移动 / 电信 / 联通 / 广电 5G/4G，并注明"需根据运营商网络部署确定是否支持" (honor.com/cn/phones/honor-power/spec/)。NFC 卡模拟为荣耀钱包 / NFC-SIM / HCE，无 Google Pay / Wallet。
- **Tier 3**: GSM 850/900/1800/1900，UMTS 850/900/1900/2100，LTE/5G 频段未在规格页逐条列出 (gsmchoice.com)。
- **Inference**: 国行全网通硬件不含北美主力 LTE 频段（低频 B12/B13/B17、中频 B66/B71），属硬件限制，换卡无法解决。不是"旗舰 vs 功能机"差别，是频段覆盖差别。

## 4. chatr 卡在美国的状态（关键事实纠正）

- **First-hand (Tier 1)**: chatr 官方 "Starting July 1, 2022, US roaming isn't available to chatr customers"；chatr 频段 LTE B12/B5/B2/B25/B4/B66/B7；非 chatr 机型 APN=chatrweb.apn (chatrwireless.com/support/network-and-data)。
- **Tier 3**: 2025-08-29 起 chatr 首次推出国际漫游加油包 $20/5GB 美加 30 天 (iphoneincanada.ca)。
- **Inference**: chatr 在美国可用是 2025-08 之后的新政策，需确认用户是否已购买该加油包；未购则 chatr 在美国无服务。

## 5. 现场处置优先级（推断层）

1. 短期绕过 Google 拦截：用 chatr（若已购美加包）或当地实体/ eSIM 数据卡做热点，出口不在国内 → Google 钱包 / Lime / Lyft 恢复。
2. Lime 验证：换非 +86 号码注册；或确认 Magic5 是否海外版（有 GMS），必要时用 GMS 容器 / 海外版设备跑验证 App。
3. 荣耀 Power 在美国不作主力联网设备；频段缺失换卡无效。
4. 不使用未授权"一键root/刷机"工具修复 Play 认证，有安全与保修风险。

## 6. Not adopted / weak signals

- "APN 设置 / 手动选网即可解 Google"：官方排障只恢复数据连接，不动出口过滤，被否 (Tier 1 反证, 2027-01-01)。
- "旗舰机就一定能在海外用 Google"：国行旗舰同样无 GMS / 无 Google 认证，被否。
- 数字来源中为匿名论坛的频段说法未采信，仅用官方 + 主流媒体。

**Boundary**: 所有个人设备结论为推断层；Magic5 版本、chatr 加油包状态、Power 具体频段号三项待用户现场核实。
