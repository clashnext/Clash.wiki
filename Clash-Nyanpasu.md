# Clash Nyanpasu 换电脑或加手机：配置类型决定怎么迁

<img alt="Clash Nyanpasu 多设备使用说明题图" src="https://github.com/user-attachments/assets/1dfc6aa4-0cc0-4229-a589-ef90c5a75765" />

Clash Nyanpasu 是桌面客户端（Windows、macOS、Linux），没有手机版。换电脑或在手机上接同一条订阅时，要先看你的配置是哪一种类型。

## 按配置类型处理

官方文档把配置分成三类，迁到另一台设备时做法不同：

| 类型 | 迁移方式 |
|---|---|
| Remote（订阅链接） | 在新设备上重新添加同一条链接 |
| Local（本地文件） | 把文件复制到新设备，再新建 Local 配置导入 |
| Linked file（链接到本机文件） | 只记录了本机路径，换设备后路径失效，需要把文件拷过去并重新链接 |

## 新电脑的系统要求

官方文档写明 Windows 10+、macOS 12.6+、Linux 要求 glibc 2.39 及以上。旧电脑上跑得好好的 1.x 版本，文档已说明 1.6.x 及更早版本归档、不受支持；在新电脑上直接装 2.0，不要照搬 1.x 的服务安装命令，2.0 在设置里管理服务。

## 手机端

手机上可以用 Clash Meta for Android（Android）或 Clash Mi（iOS）导入同一条订阅。Clash Nyanpasu 可以切换多个核心，如果你在电脑上换过非默认核心并依赖它的特性，手机客户端的兼容性要单独确认。

### 截图

下面 5 张截图展示主界面、导入、启用配置、节点和系统代理。截图的软件版本没有逐张核对，界面可能与你安装的版本不同。

![Clash Nyanpasu 截图 1](https://github.com/user-attachments/assets/87f5b9f1-69a7-431a-bcbf-637de58bb566)

![Clash Nyanpasu 截图 2](https://github.com/user-attachments/assets/979d9279-562d-4984-a194-f9441cad4a24)

![Clash Nyanpasu 截图 3](https://github.com/user-attachments/assets/e6a061b5-2b18-4d5c-979e-11b147bbdcc8)

![Clash Nyanpasu 截图 4](https://github.com/user-attachments/assets/ff2d193d-77dd-4c61-bec7-d97eb47bcc12)

![Clash Nyanpasu 截图 5](https://github.com/user-attachments/assets/dc90b8fc-8958-49a1-8979-37b7a1eedeb1)

求助时不要公开完整订阅链接，官方排障文档也特别提醒了这一点。

## 相关页面

- [返回 FlClash 多设备使用指南首页](Home)
- [Android 手机端：Clash Meta for Android](Clash-Meta-For-Android)
- [iPhone 端：Clash Mi](Clash-Mi)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashnext-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashnext-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashnext-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashnext-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashnext-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 官方来源与外部链接

官方项目资料：

- [Clash Nyanpasu 项目仓库](https://github.com/libnyanpasu/clash-nyanpasu)
- [Clash Nyanpasu Releases](https://github.com/libnyanpasu/clash-nyanpasu/releases)
- [Clash Nyanpasu 官方文档](https://nyanpasu.org)
- [Clash Nyanpasu 安装文档](https://nyanpasu.org/tutorial/install)
- [Clash Nyanpasu 配置与订阅文档](https://nyanpasu.org/tutorial/profiles-and-subscriptions/)
- [Clash Nyanpasu 故障排查文档](https://nyanpasu.org/tutorial/troubleshooting/)

第三方站点（非项目官方）：

- [clashnyanpasu.org：下载页](https://clashnyanpasu.org/clash-nyanpasu-download/)
- [clashnyanpasu.org：首页](https://clashnyanpasu.org/?utm_source=github&utm_medium=clashnext)
