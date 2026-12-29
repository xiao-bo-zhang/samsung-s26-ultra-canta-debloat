> **定版更新（2026-12-29）：** Canta 预设定版已更新为 **232 版**，文件 `canta-preset-20261229.json`（预设名 `s26-ultra-261229-232`，232 个包）。此前 202 版（`canta-preset-20261227.json`）作废，不再作为定版/恢复预设；旧文件保留仅供对照。232 版相对 202 版新增 31 个包、移除 1 个（`com.google.android.apps.bard`），无 Knox 相关包。以下历史说明如与本条冲突，以本条为准。

# Samsung Galaxy S26 Ultra Canta 激进精简预设

一份配合 [Canta](https://github.com/samolego/Canta) + [Shizuku](https://shizuku.rikka.app/) 使用的三星系统精简预设，共精简系统自带的 **207 个包**，预设名 `207 deleted`（description: `20261214`，2026-12-14 更新）。旧预设 `261212`（203 包，description: `safe`）仍保留在仓库中。**本预设只在三星 Galaxy S26 Ultra（SM-S948B）上实测；其它机型未知、未经测试，不要直接套用。**

**精简总览：** 系统自带的 207 个包主要精简掉以下功能：Bixby 与语音助手（含 Google 热词唤醒）；三星离线翻译语言包与口译（连带 S Pen 悬停翻译）；三星冗余服务与推广（如个性化推荐、主题商店、Galaxy Store）；三星自带应用（如三星键盘、「我的文件」、三星视频等，默认用第三方替代）；跨设备 / 互联服务；AI 相关组件；Google 冗余组件；Facebook 等预装；打印与梦想屏保；紧急警报等。也就是说，应用本预设后上述功能将不可用——若你依赖其中任何一项，请先从预设中剔除对应包，或事后在 Canta 里单独恢复（分类明细与代价见下文）。

> ⚠️ **先看完风险警告再动手。** 这是激进精简，不是“无脑一键瘦身”。删错、顺序错，可能导致锁屏输不了 PIN、安全文件夹打不开、紧急警报收不到等问题。后果自担。

## 适用机型 / 版本（实测环境）

| 项目 | 实测值 |
|---|---|
| 机型 | Samsung Galaxy S26 Ultra，型号 SM-S948B（越南版，CSC: XXV） |
| 系统 | One UI 9.0 / Android 17 |
| 预设文件 | [`canta-preset-20261214-207.json`](canta-preset-20261214-207.json)，精简系统自带 207 个包；旧版 [`canta-preset-261212.json`](canta-preset-261212.json)，203 包 |

**本预设只在三星 Galaxy S26 Ultra（SM-S948B，One UI 9.0 / Android 17）上实测。其它机型（包括其它三星机型、其它型号版本及 One UI 版本）在本预设下的表现未知、未经测试，不要直接套用、不要整表照搬。** 包名对不上的包 Canta 虽会自动跳过，但同名包在别的机型上可能承担不同功能；如要在其它机型上参考，务必逐项核对每个包的作用与代价，后果自担。

## 需要什么

- **Canta**：卸载系统应用的工具（通过 Shizuku 调用系统接口，无需 root）。
- **Shizuku**：给 Canta 提供系统级权限。需通过无线调试配对激活；**每次重启后都要重新激活**，恢复出厂后也要重新配对。
- 一个**第三方输入法**（预设会删三星键盘，见警告）。
- 一个**第三方文件管理器**（预设会删三星「我的文件」）。

## 导入方法

1. 安装并激活 Shizuku（无线调试配对），再打开 Canta 并授权。
2. 下载本仓库的 `canta-preset-20261214-207.json`，用文本编辑器打开，**复制全部 JSON 内容**。
3. 在 Canta 里进入预设（Presets）→ 导入（Import），**粘贴 JSON** 完成导入。
4. 选中预设 `207 deleted`，逐项扫一遍列表，确认没有你正在用的功能，再批量卸载。

> Canta 的卸载是“为当前用户卸载”，系统分区里的包还在，所以可以恢复（见下文），也**不会真正释放系统分区空间**，主要是让这些应用不再运行、不再占后台。

## 精简了什么（按类别）

系统自带的 207 个包大致构成：三星系（`com.samsung.*` 122 个 + `com.sec.*` 28 个）、Google 系（`com.google.*` 28 个）、AOSP/系统杂项（`com.android.*` 21 个）、Facebook 预装 3 个、其他 5 个。相比旧预设 `261212` 新增 4 个、无移除：`com.google.android.apps.bard`、`com.google.android.documentsui`、`com.samsung.android.appseparation`、`com.sec.android.gallery3d`。逐类说明如下（举例为代表包名）：

### 1. Bixby 与语音助手
`bixby.agent`、`bixby.wakeup`、`intellivoiceservice`，以及 Google 热词唤醒 `hotwordenrollment.okgoogle / xgoogle`。删后 Bixby 语音唤醒与相关语音服务不可用。

### 2. 翻译 / 语言包 / 口译
三星离线翻译语言包 `com.samsung.SMT.lang_*` 共 16 个（阿拉伯语、德语、英语、西班牙语、法语、印地语、印尼语、意大利语、波兰语、葡萄牙语、俄语、泰语、越南语等），外加 `app.interpreter`（口译）、`service.airviewdictionary`（S Pen 悬停词典/翻译）、`offline.languagemodel`（离线语言模型）。
**代价：S Pen 悬停翻译、口译功能没了**，需要的话在 Canta 里单独恢复对应包。

### 3. 三星冗余服务与推广
`rubin.app`（个性化推荐）、`themestore`（主题商店）、`samsungapps`（Galaxy Store 本体，注意见顺序警告）、`app.updatecenter`、`bbc.bbcagent`、`diagmonagent`（诊断上报）、`dqagent`、`scpm`、`scloud`（三星云）、`samsungpass / samsungpassautofill`（三星 Pass）、`spayfw`（Samsung Pay 框架）、`fmm`（查找我的手机）、`kidsinstaller`（儿童模式）、`app.parentalcare`（家长控制）、`warrantycare`、`securitybrief`、`safetyinformation` 等。

### 4. 三星自带应用（用第三方替代）
`honeyboard`（**三星键盘**）、`app.myfiles`（我的文件）、`android.video`（三星视频）、`app.routines`（模式和日常程序）、`app.sketchbook`、`app.moments`、`aremoji`（AR Emoji）、`stickercenter`、`app.sharelive`、`singletake.service`、`motionphoto.app`、`photoremasterservice`、`storyservice`（相册故事）等。

### 5. 跨设备 / 互联类
`mdx / mdx.kit`（多设备体验）、`mcfserver / mcfds / mcf.autohotspot`（跨设备服务）、`allshare.service.mediashare`、`audiomirroring`、`inputshare`、`hwresourceshare`、`accessory.budsunitemgr`（耳机管理）、`app.watchmanagerstub`（手表管理占位）、`carkey / dkey`（数字车钥匙）、`projection.gearhead`（Android Auto）。

### 6. AI 相关
`aicore`（三星与 Google 各一份）、`aioskernelservice`、`apps.aiwallpapers`、`visionintelligence / vision.model`、`visual.cloudcore`、`smartsuggestions`、`ondevicepersonalization.services`、`ambient.streaming`、`mhs.ai`。

### 7. Google 冗余
`apps.maps`（Google 地图）、`apps.photos`（Google 相册）、`youtube`、`apps.tachyon`（Google Meet）、`ar.core`（ARCore）、`as / as.oss`（Android System Intelligence）、`adservices.api`（广告服务）、`healthconnect.controller`、`gms.supervision`（家长监督）、`apps.restore`、`verifier`、`glasses.core`、`voiceaccess` 等。
注意：**没有删 GMS 核心**（`com.google.android.gms` 不在列表里），Google 服务框架本身保留。

### 8. Facebook / 微软预装
`com.facebook.appmanager / services / system` 三件套、`com.microsoft.appmanager`、`com.mygalaxy.service`。

### 9. 打印 / 梦想屏保 / 壁纸杂项
`printspooler`、`bips`（内置打印服务）、`printservice.recommendation`、`dreams.basic / dreams.phototable`（梦想屏保）、`wallpaper.livepicker`、`android.wallpaper.live`、`dynamiclock`（动态锁屏）、`widget.pictureframe`。

### 10. 系统杂项与调试残留
`egg`（彩蛋）、`traceur`（系统跟踪）、`dynsystem`、`DeviceAsWebcam`、`bluetoothmidiservice`、`bookmarkprovider`、`calllogbackup`、`carrierdefaultapp`、`sharedstoragebackup`、刘海屏模拟覆盖层 `display.cutout.emulation.*` 5 个、`epdgtestapp`、`modem.settings`、`wsomacp`、`qti.qcc`、`autoinstalls.config.samsung` 等。

### 11. 紧急 / 无障碍（⚠️ 删前想清楚）
`com.samsung.android.emergency`（紧急模式/SOS）、`com.google.android.cellbroadcastservice`（小区广播/紧急警报）、`accessibility.talkback`（TalkBack 屏幕阅读）。
**删后收不到地震/灾害等紧急警报**，紧急 SOS 相关功能也受影响。这是实测者个人取舍，不建议无脑跟删——不需要激进到这一步的，请在 Canta 里把这几个取消勾选。

### 12. 换机 / 设置向导残留
`easyMover / easyMover.Agent`（Smart Switch）、`smartswitchassistant`、`SecSetupWizard`、`setupwizardlegalprovider`、`easysetup`、`omcagent`。注意：**删了 Smart Switch，换机/恢复数据要在精简之前做完。**

## 保留了什么（千万别删）

以下包**不在**预设里，是实测踩坑后特意保留的，请不要自己往删除列表里加：

- **Knox 全部包**：删 Knox 会导致**安全文件夹（Secure Folder）无法安装/打开**，且重建后原内容不可恢复。安全文件夹还要用，Knox 一个都别碰。
- **外部存储** `com.android.externalstorage`：不在预设里，保留。
- ⚠️ **2026-12-14 新预设的变化**：三星相册 `com.sec.android.gallery3d` 与文件选择器 `com.google.android.documentsui` 在旧预设中特意保留（删相册后往安全文件夹里添加图片会失败；删文件选择器后各 App 的选文件/附件功能可能出问题），但新预设 `207 deleted` 已把这两项加入删除列表。跟删前请确认你有替代相册/文件选择方案，或在 Canta 里取消勾选这两项。

## ⚠️ 风险警告与正确顺序

### 绝对不要在恢复出厂后的第一次开机就跑这个预设
预设会删三星键盘、我的文件、Galaxy Store、Smart Switch。首启就删，会卡在没输入法输 PIN、没文件管理器、没法恢复数据的状态。

### 正确顺序（恢复出厂 / 新机时）
1. **先恢复数据**（Smart Switch 还在的时候做完）。
2. **装第三方输入法**并设为默认，**重启一次，确认锁屏 PIN 能正常输入**（三星键盘被删后，如果第三方输入法在锁屏不工作，就进不了系统）。
3. **装第三方文件管理器**替代「我的文件」。
4. **用 Galaxy Store 把系统应用更新完**（Galaxy Store 本体在删除列表里，删完就没了）。
5. **配对激活 Shizuku**（无线调试）。
6. 最后在 Canta 导入预设、批量卸载。

### 其他已知代价
- 紧急警报（cellbroadcast）与紧急模式（emergency）被删，灾害预警收不到。
- S Pen 悬停翻译、口译不可用（`airviewdictionary`、`interpreter`、`intellivoiceservice` 已删）。
- Bixby、模式和日常程序（Routines）、DeX/多设备互联（mdx）、Galaxy Store、我的文件、Smart Switch、主题商店、三星 Pass / Pay、三星云、查找我的手机等功能全部随包消失；需要哪项就在 Canta 里恢复哪项。
- Good Lock 本体及模块不在删除列表里；但 Routines 等被删后，依赖它们的功能（如部分自动化）会失效，属正常现象。
- 卸载系统包可能触发个别应用报错或设置项消失；不确定用途的包，先在 Canta 里**停用观察几天**再决定删不删。

## 恢复方法

Canta 的卸载是“为当前用户卸载”，包本体还在系统分区里，恢复不需要刷机：

1. 打开 Canta（确保 Shizuku 已激活），在已卸载列表里找到要恢复的包，点恢复（Restore）。
2. 或者用 adb：`adb shell cmd package install-existing <包名>`。
3. 实在恢复不了的极端情况：恢复出厂设置可还原全部系统包（数据会清空，先备份）。

## 免责声明

本预设是个人实测记录的分享，不保证适用于你的机型、CSC 与系统版本。卸载系统应用有风险，可能导致功能缺失、应用异常甚至无法进入系统。**使用前请自行逐项核对、做好备份；一切后果由使用者自行承担。**
