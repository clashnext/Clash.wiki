# Bettbox 在电脑、Android 手机和电视上分别使用

<img alt="Bettbox 多设备使用说明题图" src="https://github.com/user-attachments/assets/d568984d-e6a9-45da-8880-265d9bbbb9dd" />

Bettbox 使用 Mihomo 内核，提供 Windows、macOS、Linux 和 Android 版本，README 还提到 Android TV。手机、电脑、电视可以都装 Bettbox，但每台设备的配置分别保存。

## 设备组合

| 设备 | 系统要求（README） | 需要单独处理的 |
|---|---|---|
| Windows / macOS / Linux 电脑 | Windows 8.1+、macOS 12+、Linux 内核 5.4+ | 系统代理或 TUN 授权 |
| Android 手机 | Android 8+ | VPN 授权；Android 上每个用户同一时间只有一个 VPN 服务生效，与其他 VPN 应用不能同时连接 |
| Android TV | README 提到支持 | 电视上输入订阅链接不便，可先在手机上复制好再想办法输入；具体导入方式以应用为准 |

## 在第二台设备上导入

1. 按 README 的“安装与下载”选对架构的包；不确定时看 README 对兼容包（Compatible）的说明。
2. 添加配置，粘贴同一条订阅链接，保存后启用。
3. 两台设备都能连上后，再按需要在各自设备上调整设置。

Bettbox 是否提供跨设备备份或同步功能，本次核对的 README 没有写明，本页不作说明。

### 截图

下面 7 张截图依次是主界面、添加配置、获取 URL、保存、启用、选节点和开启系统代理。截图的软件版本没有逐张核对，界面可能与你安装的版本不同。

![Bettbox 截图 1](https://github.com/user-attachments/assets/bf335a27-6fbb-4f85-951e-4f9665891639)

![Bettbox 截图 2](https://github.com/user-attachments/assets/99bb477c-fee7-4f13-9869-f370bb78c6d9)

![Bettbox 截图 3](https://github.com/user-attachments/assets/cba7033b-ad5e-42fb-9317-b96ac4823589)

![Bettbox 截图 4](https://github.com/user-attachments/assets/d0c521ab-94f0-4dc2-a7c4-823fc711b0e4)

![Bettbox 截图 5](https://github.com/user-attachments/assets/570d9c48-eaf4-4386-a029-209d94494d91)

![Bettbox 截图 6](https://github.com/user-attachments/assets/4c310e7c-88b8-4825-abd6-9aff5df29ac0)

![Bettbox 截图 7](https://github.com/user-attachments/assets/21f5162d-3012-493a-9ee9-13e63bde00de)

## 相关页面

- [返回 FlClash 多设备使用指南首页](Home)
- [另一款覆盖电脑和 Android 的客户端：FlClash](FlClash)
- [Android 上的 Clash Meta for Android](Clash-Meta-For-Android)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashnext-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashnext-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashnext-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashnext-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashnext-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 官方来源与外部链接

官方项目资料：

- [Bettbox 项目仓库](https://github.com/appshubcc/Bettbox)
- [Bettbox Releases](https://github.com/appshubcc/Bettbox/releases)
- [Bettbox 官方 README](https://github.com/appshubcc/Bettbox/blob/main/README.md)
- [Android 开发者文档：VPN（每个用户同一时间一个 VPN 服务）](https://developer.android.com/develop/connectivity/vpn)

第三方站点（非项目官方）：

- [getbettbox.org：下载页](https://getbettbox.org/bettbox-download/)
- [getbettbox.org：首页](https://getbettbox.org/?utm_source=github&utm_medium=clashnext)
