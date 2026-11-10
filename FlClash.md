# FlClash 多设备使用：手机和电脑分别导入订阅与 WebDAV 备份恢复

<img alt="FlClash 多设备使用说明题图" src="https://github.com/user-attachments/assets/c0925bcd-4313-4512-8121-f6077f964a17" />

FlClash 在 Android、Windows、macOS、Linux 上是同一个应用，README 说明界面会随手机和桌面布局自适应，但各平台的可用设置和操作并不完全相同。但每台设备上的 FlClash 各自保存配置，不会在后台自动同步；第二台设备要么重新导入订阅，要么从备份恢复。

## 第一台设备先跑通

在一台设备上完成导入订阅、选节点、开启代理，确认常用网站和应用都正常，再去配第二台。这样出问题时，你能分清是订阅的问题还是新设备的问题。

## 第二台设备的两种接法

| 做法 | 适合 | 注意 |
|---|---|---|
| 重新导入同一条订阅链接 | 只用服务方的原始订阅，没有自己改过规则 | 最简单；订阅内容由服务方下发，两台设备会拿到同样的节点 |
| 从备份恢复 | 在第一台设备上加过覆写脚本、自定义规则或代理组 | README 写明支持通过 WebDAV 或本地文件备份与恢复，需要你手动执行备份和恢复，不是自动同步；恢复了哪些项目以应用内显示为准 |

官网把这一功能称为“WebDAV sync”，描述是“跨设备备份与恢复数据”；实际仍需要你在一台设备上备份、在另一台设备上恢复。用 WebDAV 时，备份文件存放在你自己选择的 WebDAV 服务上，里面可能包含订阅链接，选择服务时要考虑这一点。

## 两台设备的版本最好一致

FlClash 官网更新日志显示近期界面和配置变化较多，例如 0.9.0（2026-10-14）的破坏性变更写明“自定义覆写已移除，需改建为自定义配置”，0.9.1 调整了桌面 TUN 设置的保存方式。因此：

- 备份和恢复的两台设备尽量装同一版本，跨过 0.9.0 这类版本恢复时，恢复后逐项检查规则和配置是否都在；
- 恢复后的界面布局在手机和电脑上本来就不同，本页不保证恢复后的界面与原设备一致；
- 官网更新日志 0.9.2 列有“配置二维码”和“手机到电视的链接”，可用来把配置传到另一台设备；这些功能需要两端都是相应版本，具体用法以应用内为准。

## 恢复后要在新设备上重新检查的设置

有些设置只属于某个平台，从手机恢复到电脑（或反过来）后不一定适用：

- Android 端：分应用代理、快速设置磁贴、VPN 授权，需要在手机上单独设置；
- 桌面端：系统代理、TUN、托盘菜单和全局快捷键；
- 两台设备都开着的时候，服务方是否限制同时在线设备数。

### 截图

下面 6 张截图依次是主界面、导入订阅、订阅确认、节点、代理模式和启用代理。截图的软件版本没有逐张核对，界面可能与你安装的版本不同。

![FlClash 截图 1](https://github.com/user-attachments/assets/650c2460-8218-4357-82b1-79b594310a99)

![FlClash 截图 2](https://github.com/user-attachments/assets/65971ed1-cc5f-495e-a7c9-bbbd79847bcf)

![FlClash 截图 3](https://github.com/user-attachments/assets/e3f44390-af6f-4d97-96e7-576893c7fa74)

![FlClash 截图 4](https://github.com/user-attachments/assets/6bec01a8-85f2-4f3e-845e-839a4a66e2fc)

![FlClash 截图 5](https://github.com/user-attachments/assets/1ce47d3d-0285-4299-9283-3fa4c896c5ea)

![FlClash 截图 6](https://github.com/user-attachments/assets/f292372e-2912-4b0a-8ac8-0906f5d67192)

## 安装包从哪里下载

各平台的安装包都在 FlClash 的 GitHub Releases；项目官网会按设备推荐合适的文件。Android 大多数手机选 `arm64-v8a`，ARM 笔记本选 ARM64 的 Windows 包。

## 相关页面

- [返回 FlClash 多设备使用指南首页](Home)
- [电脑上改用 Clash Verge Rev 时](Clash-Verge-Rev)
- [手机上改用 Clash Meta for Android 时](Clash-Meta-For-Android)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashnext-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashnext-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashnext-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashnext-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashnext-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 官方来源与外部链接

官方项目资料：

- [FlClash 项目仓库](https://github.com/chen08209/FlClash)
- [FlClash Releases](https://github.com/chen08209/FlClash/releases)
- [FlClash 官方网站（项目 GitHub Pages）](https://chen08209.github.io/FlClash)
- [FlClash README](https://github.com/chen08209/FlClash/blob/main/README.md)

第三方站点（非项目官方）：

- [getflclash.org：下载页](https://getflclash.org/flclash-download/)
- [getflclash.org：首页](https://getflclash.org/?utm_source=github&utm_medium=clashnext)
