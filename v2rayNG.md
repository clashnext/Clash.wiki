# v2rayNG 加一台设备：Android 之间与电脑端的订阅共用

<img alt="v2rayNG 多设备使用说明题图" src="https://github.com/user-attachments/assets/3c5ddbf6-8c7b-4a8f-9658-e07c3e120da3" />

v2rayNG 只有 Android 版。它的订阅和服务器信息保存在手机本地，新手机需要重新导入。

## 换到新 Android 手机

1. 在新手机上按 CPU 架构选择 APK（官方 Wiki 区分 `arm64-v8a`、`armeabi-v7a`、`x86`、`x86_64` 和 `universal`，F-Droid 版本单独列出）。
2. 添加同一条订阅地址并更新；单个服务器可以通过分享链接或二维码导入。
3. 如果你更新过 geoip/geosite 数据文件，新手机上需要重新更新，README 说明了文件位置与更新方法。

官方说明里列有签名文件，可用来手动核对下载的 APK；它不会自动判断其他下载渠道是否可信。换安装渠道前，先记下订阅地址。

## 电脑端

- Windows、Linux、macOS：v2rayN；
- 只在 Mac 上：V2rayU。

它们处理的同样是协议链接类订阅。如果你想在电脑上改用 Clash 类客户端，需要从服务方另取 Clash 格式订阅。

### 截图

下面 7 张截图展示界面与添加服务器、连接步骤。截图的软件版本没有逐张核对，界面可能与你安装的版本不同。

![v2rayNG 截图 1](https://github.com/user-attachments/assets/dfc1ab15-e2ff-433a-b0a3-3ca6eb3136c7)

![v2rayNG 截图 2](https://github.com/user-attachments/assets/5652e61f-dd75-4f03-a978-2a1cf249b83b)

![v2rayNG 截图 3](https://github.com/user-attachments/assets/4a4231f2-69ae-4df4-9c52-3433331200d0)

![v2rayNG 截图 4](https://github.com/user-attachments/assets/df0da1f6-593c-4ce0-a749-9a71f61d9fb0)

![v2rayNG 截图 5](https://github.com/user-attachments/assets/9f5bc3d6-c96d-42a0-a9d4-c3d727fe762d)

![v2rayNG 截图 6](https://github.com/user-attachments/assets/7665f128-313d-4b37-b185-d7c78fc89892)

![v2rayNG 截图 7](https://github.com/user-attachments/assets/8e3aa92b-9fdf-42c5-bed7-d0b1c3879b53)

## 相关页面

- [返回 FlClash 多设备使用指南首页](Home)
- [电脑端：v2rayN](v2rayN)
- [手机改用 Clash 订阅时：Clash Meta for Android](Clash-Meta-For-Android)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashnext-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashnext-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashnext-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashnext-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashnext-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 官方来源与外部链接

官方项目资料：

- [v2rayNG 项目仓库](https://github.com/2dust/v2rayNG)
- [v2rayNG Releases](https://github.com/2dust/v2rayNG/releases)
- [v2rayNG 官方 Wiki](https://github.com/2dust/v2rayNG/wiki)
- [v2rayNG Android 发布包说明](https://github.com/2dust/v2rayNG/wiki/Release-files-introduction-for-Android)

第三方站点（非项目官方）：

- [v2rayng.org：下载页](https://v2rayng.org/v2rayng-download/)
