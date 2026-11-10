# Karing 多设备使用：手机、电脑与 Apple TV 的配置同步方式

<img alt="Karing 多设备使用说明题图" src="https://github.com/user-attachments/assets/66897e97-436d-48bd-815b-5f3a6680c820" />

Karing 覆盖 iOS、macOS、tvOS、Android、Windows、Linux。它基于 sing-box 分支内核，兼容 Clash 配置和多种订阅格式。多设备使用时，Karing 官方快速入门专门说明了 tvOS 上从其他设备同步配置的方法，这是本页列出的客户端里少有的官方跨设备流程。

## Apple TV（tvOS 17+）

电视上输入长订阅链接很麻烦。[Karing 快速入门](https://karing.app/quickstart/)给出的 tvOS 步骤是：在 Apple TV 和手机上都装好 Karing，打开 Apple TV 上的 Karing，再用手机上的 Karing 扫描电视屏幕上的二维码。具体步骤以官方快速入门为准，同步需要你手动发起，不是后台持续同步。

## 手机与电脑

- 在每台设备上安装 Karing 并添加配置，然后选择服务器、连接；
- 订阅可以是 Clash 配置或 Karing 支持的其他订阅格式；如果你的订阅用了 Mihomo 独有的扩展字段，Karing 不保证全部支持，换设备前后表现不同时先查这一点；
- Linux 当前的 DEB 包要求 glibc 2.38 及以上，老发行版装不上时并不是订阅问题。

## 新设备上导入失败

官方 FAQ 按错误类型分别说明：403/404、空响应、域名解析失败、User-Agent 不符、端口被占用，各有不同处理方法。新设备上出现而旧设备没有的错误，常见于该设备上另有代理软件占用端口，或网络环境不同。

### 截图

下面 5 张截图展示界面与设置步骤。截图的软件版本没有逐张核对，界面可能与你安装的版本不同。

![Karing 截图 1](https://github.com/user-attachments/assets/01cb1cb9-4e0e-46fc-b671-ed47147b38b4)

![Karing 截图 2](https://github.com/user-attachments/assets/905d969e-2aef-42a2-9978-79d4e862e3e0)

![Karing 截图 3](https://github.com/user-attachments/assets/946923ef-5727-4175-8647-6d4f5a9b8c04)

![Karing 截图 4](https://github.com/user-attachments/assets/f50a3d70-b949-484a-84fd-d8e29f5a392c)

![Karing 截图 5](https://github.com/user-attachments/assets/1cfa5486-2c59-44f3-85c6-3093fdd9110f)

## 相关页面

- [返回 FlClash 多设备使用指南首页](Home)
- [同团队、Mihomo 内核的 Clash Mi](Clash-Mi)
- [电脑上用 Clash Verge Rev 时](Clash-Verge-Rev)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashnext-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashnext-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashnext-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashnext-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashnext-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 官方来源与外部链接

官方项目资料：

- [Karing 项目仓库](https://github.com/KaringX/karing)
- [Karing Releases](https://github.com/KaringX/karing/releases)
- [Karing 官网](https://karing.app)
- [Karing 快速入门](https://karing.app/en/quickstart/)
- [Karing FAQ](https://karing.app/en/faq/)

第三方站点（非项目官方）：

- [getkaring.org：下载页](https://getkaring.org/karing-download/)
- [getkaring.org：首页](https://getkaring.org/?utm_source=github&utm_medium=clashnext)
