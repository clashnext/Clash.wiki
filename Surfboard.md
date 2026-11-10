# Surfboard 搭配电脑使用：Surge 配置与 Clash 订阅要分开准备

<img alt="Surfboard 多设备使用说明题图" src="https://github.com/user-attachments/assets/f51ba3e3-2e48-47f6-84e6-0be10fb8c20c" />

Surfboard 是 Android 应用，使用 Surge 配置格式。电脑上的 Clash 类客户端读不了 Surge 配置，所以“手机 Surfboard + 电脑 Clash 客户端”这种组合，需要从服务方分别拿两种格式。

## 两端分别要什么

| 设备 | 客户端 | 需要的订阅格式 |
|---|---|---|
| Android 手机 | Surfboard | Surge 格式 profile |
| 电脑 | Clash Verge Rev、FlClash 等 | Clash/Mihomo YAML |

很多服务方在后台同时提供多种格式的订阅链接，分别复制即可。如果服务方只提供一种格式，就让两端都用能读这种格式的客户端，而不是在一端强行导入另一种格式。

## 再加一台 Android 设备

Surfboard 的配置里通常有 `#!MANAGED-CONFIG` 行，记录了这份配置的更新地址。在新设备上用同一个更新地址导入即可。官方 FAQ 提醒：如果配置是订阅转换工具生成的，而它写入的更新地址是本机地址，换到另一台设备后更新会失败，需要检查这一行。

### 截图

下面 6 张截图展示界面与导入配置的步骤。截图的软件版本没有逐张核对，界面可能与你安装的版本不同。

![Surfboard 截图 1](https://github.com/user-attachments/assets/e9bfe3b5-770c-4a82-b332-675fc97e35cd)

![Surfboard 截图 2](https://github.com/user-attachments/assets/12879b1a-32e1-4e13-881f-1c437748db98)

![Surfboard 截图 3](https://github.com/user-attachments/assets/18865416-2e64-4497-ace2-79641dfbc2e7)

![Surfboard 截图 4](https://github.com/user-attachments/assets/3d6f9cec-8714-44b6-b64b-f9f68ccffafd)

![Surfboard 截图 5](https://github.com/user-attachments/assets/f9bff981-d3d5-4368-9535-408b9cbb823a)

![Surfboard 截图 6](https://github.com/user-attachments/assets/209dcd23-8639-4524-88a6-f0177d332041)

## 相关页面

- [返回 FlClash 多设备使用指南首页](Home)
- [手机改用 Clash 订阅时：Clash Meta for Android](Clash-Meta-For-Android)
- [电脑端读取 Clash 订阅：FlClash](FlClash)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashnext-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashnext-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashnext-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashnext-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashnext-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 官方来源与外部链接

官方项目资料：

- [Surfboard 项目仓库](https://github.com/getsurfboard/surfboard)
- [Surfboard Releases](https://github.com/getsurfboard/surfboard/releases)
- [Surfboard 官方手册](https://getsurfboard.com/)
- [Surfboard 安装说明](https://getsurfboard.com/docs/installation)
- [Surfboard 配置格式说明](https://getsurfboard.com/docs/profile-format/overview/)
- [Surfboard FAQ](https://getsurfboard.com/docs/faq)

第三方站点（非项目官方）：

- [getsurfboard.org：下载页](https://getsurfboard.org/surfboard-download/)
- [getsurfboard.org：首页](https://getsurfboard.org/?utm_source=github&utm_medium=clashnext)
