# v2rayN 和 v2rayNG 搭配：电脑与 Android 共用协议链接订阅

<img alt="v2rayN 多设备使用说明题图" src="https://github.com/user-attachments/assets/d7fa91ad-1c56-4c06-967b-91b2826a5ae1" />

v2rayN（Windows、Linux、macOS）和 v2rayNG（Android）都由 2dust 维护，两者处理的都是协议分享链接类订阅，所以电脑用 v2rayN、手机用 v2rayNG 时，服务方的同一条订阅地址通常两边都能用。

## 两端的对应关系

| 项目 | v2rayN（电脑） | v2rayNG（Android） |
|---|---|---|
| 订阅内容 | 协议链接或 v2rayN 支持的内部格式 | 协议链接 |
| 路由 | 系统代理决定接管哪些程序，核心路由决定流量走向，两层分开 | 依赖 geoip/geosite 数据文件 |
| 授权 | 系统代理 / TUN | Android VPN 授权 |

路由规则和本机设置不会在两端之间同步，需要各自设置。

## 换一台电脑

在新电脑上下载对应系统的发布包（官方说明：Windows 10+、macOS 13.6+、Linux 按发行版），重新添加订阅并更新。v2rayN 包里带有 mihomo 核心，但这不代表把 Clash YAML 订阅填进 v2rayN 的订阅列表就能用。

### 截图

下面 8 张截图展示主界面与添加订阅等步骤。截图的软件版本没有逐张核对，界面可能与你安装的版本不同。

![v2rayN 截图 1](https://github.com/user-attachments/assets/28277e93-249b-44dd-91b0-b3f1decb07ba)

![v2rayN 截图 2](https://github.com/user-attachments/assets/091c2467-ff0c-4e66-b261-8458db646398)

![v2rayN 截图 3](https://github.com/user-attachments/assets/e0b2bfe1-e2c8-4a30-99b1-198209e50a78)

![v2rayN 截图 4](https://github.com/user-attachments/assets/b466dd88-6e66-4d1f-bbb7-9de0d57c877d)

![v2rayN 截图 5](https://github.com/user-attachments/assets/b4d660c7-45cd-4243-b5c0-99f905eb6e51)

![v2rayN 截图 6](https://github.com/user-attachments/assets/dcbe9084-1f3f-46ff-b774-1d78cff51b45)

![v2rayN 截图 7](https://github.com/user-attachments/assets/5ddb5e10-bbd9-4430-afa5-22d6d85e90ee)

![v2rayN 截图 8](https://github.com/user-attachments/assets/5ba97299-dfa7-4d04-9c7e-13d945f9c255)

## 相关页面

- [返回 FlClash 多设备使用指南首页](Home)
- [Android 端：v2rayNG](v2rayNG)
- [Mac 上的另一选择：V2rayU](V2rayU)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashnext-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashnext-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashnext-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashnext-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashnext-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 官方来源与外部链接

官方项目资料：

- [v2rayN 项目仓库](https://github.com/2dust/v2rayN)
- [v2rayN Releases](https://github.com/2dust/v2rayN/releases)
- [v2rayN 官方 Wiki](https://github.com/2dust/v2rayN/wiki)
- [v2rayN 发布包说明](https://github.com/2dust/v2rayN/wiki/Release-files-introduction)
- [v2rayN 订阅说明](https://github.com/2dust/v2rayN/wiki/Description-of-subscription)
- [v2rayN 系统代理与路由说明](https://github.com/2dust/v2rayN/wiki/Description-of-system-proxy-routing)
- [v2rayN FAQ](https://github.com/2dust/v2rayN/wiki/Faq)

第三方站点（非项目官方）：

- [v2rayn.org：下载页](https://v2rayn.org/v2rayn-download/)
- [v2rayn.org：首页](https://v2rayn.org/?utm_source=github&utm_medium=clashnext)
