# Clash Mi 多设备使用：同一款应用跨 iOS、Android 和电脑

<img alt="Clash Mi 多设备使用说明题图" src="https://github.com/user-attachments/assets/f629c3f6-ef3b-400f-885e-9fe1d069593f" />

Clash Mi 提供 iOS、macOS、Android、Windows、Linux 版本，可以在手机和电脑上都用同一款应用。每台设备上的订阅和覆写设置仍是分开保存的。

## 每台设备都要单独做的事

1. 安装：iOS/macOS 从 App Store（官方 FAQ 提到需要能下载该应用的地区账号），其他平台从官网下载页或 GitHub Releases。
2. 添加订阅：[官方 FAQ](https://clashmi.app/guide/faq) 的“订阅添加失败”条目写明，Clash Mi 仅支持 Clash 订阅（扩展名 .yml 或 .yaml），不支持 sing-box、v2ray 等订阅。
3. 如果服务方要求特定 User-Agent，在每台设备的“应用设置 → UserAgent”里分别设置。
4. 覆写：Clash Mi 的覆写分三层（订阅配置、自定义覆写配置、应用内置覆写），这些都是本机设置，需要在每台设备上分别确认。

## 关于 X-HWID 和设备数限制

官方 FAQ 说明：有的服务方在下载订阅时需要 X-HWID（设备标识），需要你手动开启才会发送。Clash Mi 的 X-HWID 由算法生成、与硬件无关，在部分系统上删除应用后会清除，重装会生成新的。如果你的服务方按设备计数，重装或换设备可能被当成一台新设备。

## 平台差异

- Windows：启用 TUN 需要以管理员身份运行；
- iOS：系统对 VPN 扩展有内存上限，规则过多可能导致连接后立即断开，FAQ 建议减少规则或改用 mrs 格式规则集；
- Apple TV：官方资料没有明确列出可用的下载渠道，本页不把它当作已支持设备。

### 截图

下面 8 张截图展示主界面与订阅、设置步骤。截图的软件版本没有逐张核对，界面可能与你安装的版本不同。

![Clash Mi 截图 1](https://github.com/user-attachments/assets/36460f5e-264a-4ce4-8d6d-0fc1800e18f2)

![Clash Mi 截图 2](https://github.com/user-attachments/assets/9a32567d-692e-4f83-9313-4808a9ad722d)

![Clash Mi 截图 3](https://github.com/user-attachments/assets/9af692d4-1b95-4fe8-9c8f-0728742d554c)

![Clash Mi 截图 4](https://github.com/user-attachments/assets/b16a72cb-02a9-4d7c-a0d5-3d6c61258d4d)

![Clash Mi 截图 5](https://github.com/user-attachments/assets/7181a0f6-1950-4dcf-99b6-4b57a42cc189)

![Clash Mi 截图 6](https://github.com/user-attachments/assets/f79318d2-d49f-4b18-9bfa-6f0c751cf301)

![Clash Mi 截图 7](https://github.com/user-attachments/assets/49835a29-4216-47ce-a628-4f66136b1380)

![Clash Mi 截图 8](https://github.com/user-attachments/assets/9597d8f7-5c58-4208-81a5-568f7c49a4aa)

## 相关页面

- [返回 FlClash 多设备使用指南首页](Home)
- [同团队、支持 tvOS 同步的 Karing](Karing)
- [同样跨手机和电脑的 FlClash](FlClash)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashnext-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashnext-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashnext-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashnext-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashnext-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 官方来源与外部链接

官方项目资料：

- [Clash Mi 项目仓库](https://github.com/KaringX/clashmi)
- [Clash Mi Releases](https://github.com/KaringX/clashmi/releases)
- [Clash Mi 官网（README 写明的唯一官网）](https://clashmi.app)
- [Clash Mi 官方下载页](https://clashmi.app/download)
- [Clash Mi 官方 FAQ](https://clashmi.app/guide/faq)

第三方站点（非项目官方）：

- [clash-mi.org：下载页](https://clash-mi.org/clash-mi-download/)
- [clash-mi.org：首页](https://clash-mi.org/?utm_source=github&utm_medium=clashnext)
