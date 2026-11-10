# ClashX Meta 换一台 Mac：复制配置文件与手机端搭配

<img alt="ClashX Meta 多设备使用说明题图" src="https://github.com/user-attachments/assets/6eece346-b511-4412-966a-da7b9f83e968" />

ClashX Meta 只有 macOS 版，以菜单栏应用的形式运行。它的配置是普通的 YAML 文件，换 Mac 时可以直接复制文件，这一点比只能在界面里管理配置的客户端更直接。

## 换到另一台 Mac

1. 在旧 Mac 上找到 README 说明的配置目录 `~/.config/clash.meta/`，其中 `config.yaml` 是默认配置；复制整个目录。
2. 在新 Mac 上从 ClashX Meta 的 Releases 下载 `ClashX.Meta.zip` 并安装（README 里的旧下载链接已 404，以本项目 Releases 为准）。
3. 把复制的文件放回新 Mac 的同一目录，在菜单的 Config 里选择对应配置。
4. 远程订阅类配置只需在新 Mac 上重新添加订阅链接。

配置目录里可能保存着带凭据的订阅链接，复制时不要放到公开的位置。

## 手机端

- iPhone：Clash Mi 或 Karing；
- Android：Clash Meta for Android 或 FlClash。

手机客户端读取的是服务方的订阅，不会读取你在 Mac 上手动改过的 `config.yaml`；手动改动需要在手机客户端里另外实现。

### 截图

下面 8 张截图展示菜单栏图标、配置和节点选择。截图的软件版本没有逐张核对，界面可能与你安装的版本不同。

![ClashX Meta 截图 1](https://github.com/user-attachments/assets/d9326f03-8a28-4f4d-a7e5-8861f03c6edd)

![ClashX Meta 截图 2](https://github.com/user-attachments/assets/a166d9ca-d210-49e4-807b-e58f33c21205)

![ClashX Meta 截图 3](https://github.com/user-attachments/assets/a59fd306-334c-463b-9c60-684bc3cbc17a)

![ClashX Meta 截图 4](https://github.com/user-attachments/assets/5f76673e-d718-40eb-a0b3-8348608a49cc)

![ClashX Meta 截图 5](https://github.com/user-attachments/assets/f38c9aa9-ff80-4b62-a26f-f3f08d2ab132)

![ClashX Meta 截图 6](https://github.com/user-attachments/assets/10b51d15-850a-4b91-842c-3affcc6d9890)

![ClashX Meta 截图 7](https://github.com/user-attachments/assets/9e53e686-618d-46e0-b342-7894a55ce749)

![ClashX Meta 截图 8](https://github.com/user-attachments/assets/e21c43fa-2592-40c1-9680-d1f8b9f55207)

## 相关页面

- [返回 FlClash 多设备使用指南首页](Home)
- [iPhone 端：Clash Mi](Clash-Mi)
- [Mac 上需要完整窗口时：Clash Verge Rev](Clash-Verge-Rev)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashnext-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashnext-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashnext-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashnext-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashnext-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 官方来源与外部链接

官方项目资料：

- [ClashX Meta 项目仓库](https://github.com/MetaCubeX/ClashX.Meta)
- [ClashX Meta Releases](https://github.com/MetaCubeX/ClashX.Meta/releases)
- [ClashX Meta README](https://github.com/MetaCubeX/ClashX.Meta/blob/master/README.md)

第三方站点（非项目官方）：

- [clashxmeta.org：下载页](https://clashxmeta.org/clashx-meta-download/)
- [clashxmeta.org：首页](https://clashxmeta.org/?utm_source=github&utm_medium=clashnext)
