# Clash Meta for Android 配合电脑使用：订阅一次导入两端

<img alt="Clash Meta for Android 多设备使用说明题图" src="https://github.com/user-attachments/assets/8efce600-4ecd-4670-be5a-e41417518567" />

Clash Meta for Android 只有 Android 版。手机用它、电脑用别的客户端是常见搭配，两边读取的是同一种 Clash/Mihomo 订阅，但设置各自独立。

## 电脑端怎么选

- Windows、macOS、Linux：Clash Verge Rev 或 FlClash；
- 只想要 macOS 菜单栏：ClashX Meta。

这些客户端都使用 Mihomo（原 Clash Meta）内核，同一条订阅在两边一般都能导入。你在手机上改过的设置（例如“覆写”里的选项）不会出现在电脑上，反之亦然。

## 把订阅从电脑送到手机

- 最直接：在手机上登录服务方后台复制订阅链接，在 Clash Meta for Android 里从 URL 新建配置；
- 服务方页面提供“一键导入”时，README 支持 `clash://install-config?url=` 和 `clashmeta://install-config?url=` 链接，在手机浏览器点击即可；
- 不建议通过聊天软件把订阅链接发给自己：链接本身就是访问凭据，发出去等于存了一份副本在聊天记录里。

## 再加一台 Android 设备

在新设备上重复导入即可。Android 上每个用户同一时间只有一个 VPN 服务生效，如果新设备上装着其他 VPN 应用并设了“始终开启”，先关掉。

### 截图

下面 9 张截图依次是主界面和新建配置、启动的步骤。截图的软件版本没有逐张核对，界面可能与你安装的版本不同。

![Clash Meta for Android 截图 1](https://github.com/user-attachments/assets/e626e1d5-78e7-4176-bfad-93e22d414583)

![Clash Meta for Android 截图 2](https://github.com/user-attachments/assets/97abef28-65ff-4ce3-8daa-5f15dda92e7d)

![Clash Meta for Android 截图 3](https://github.com/user-attachments/assets/647d778e-a74c-4063-b467-838468061205)

![Clash Meta for Android 截图 4](https://github.com/user-attachments/assets/0be1ab1d-59fb-4659-8006-10c59b8f888a)

![Clash Meta for Android 截图 5](https://github.com/user-attachments/assets/18ce73fb-c5e2-4055-8b2c-18633b2f9042)

![Clash Meta for Android 截图 6](https://github.com/user-attachments/assets/bb4ca80d-5acd-4df7-9472-8930bdf239a5)

![Clash Meta for Android 截图 7](https://github.com/user-attachments/assets/1ba3767a-8e93-456a-aca4-25737c8c249b)

![Clash Meta for Android 截图 8](https://github.com/user-attachments/assets/9ec81ba4-81e2-4e9a-99b3-535f233320e8)

![Clash Meta for Android 截图 9](https://github.com/user-attachments/assets/c6d12a09-8b2b-441a-a23b-68a883d0d3d4)

## 相关页面

- [返回 FlClash 多设备使用指南首页](Home)
- [电脑端：Clash Verge Rev](Clash-Verge-Rev)
- [两端用同一款应用：FlClash](FlClash)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashnext-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashnext-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashnext-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashnext-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashnext-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 官方来源与外部链接

官方项目资料：

- [Clash Meta for Android 项目仓库](https://github.com/MetaCubeX/ClashMetaForAndroid)
- [Clash Meta for Android Releases](https://github.com/MetaCubeX/ClashMetaForAndroid/releases)
- [Clash Meta for Android README](https://github.com/MetaCubeX/ClashMetaForAndroid/blob/main/README.md)
- [Android 开发者文档：VPN（每个用户同一时间一个 VPN 服务）](https://developer.android.com/develop/connectivity/vpn)

第三方站点（非项目官方）：

- [clashmetaforandroid.org：下载页](https://clashmetaforandroid.org/clash-meta-for-android-download/)
- [clashmetaforandroid.org：首页](https://clashmetaforandroid.org/?utm_source=github&utm_medium=clashnext)
