# FlClash 多设备使用指南：手机与电脑分别配置订阅

FlClash 是基于 Mihomo（原 Clash Meta）内核的客户端，Android、Windows、macOS、Linux 都是同一个应用（README 说明布局会随手机和桌面自适应，各平台设置不完全相同）。本 Wiki 讲的是“一个人有几台设备”时怎么配：先在哪台设备上跑通、第二台设备怎么接同一条订阅、哪些设置需要在每台设备上单独做。其他客户端的页面也按同一个问题组织：在另一台设备上该怎么继续用。

## 先说清楚：设备之间不会自动同步

每台设备上的 FlClash 各自保存订阅、覆写和本机设置。FlClash README 写明支持通过 WebDAV 或本地文件**备份与恢复**，需要你手动在一台设备上备份、在另一台设备上恢复；它不是后台实时同步。服务方的订阅链接在两台设备上可以共用，前提是服务方允许多设备使用。

## 推荐的配置顺序

1. **只装一台设备**：从 FlClash 的 GitHub Releases 下载对应安装包，导入订阅、更新、选节点、开启代理，确认正常。
2. **决定第二台设备怎么接**：
   - 没改过规则：在第二台设备上重新导入同一条订阅链接；
   - 加过覆写脚本、自定义规则或代理组：在第一台设备上用 WebDAV 或本地文件备份，再到第二台设备恢复。
3. **在第二台设备上补做平台专属设置**：Android 的 VPN 授权和分应用代理，桌面的系统代理、TUN、托盘与快捷键，都需要在对应设备上重新设置。
4. 两台都正常后，再根据需要分别调整。

详细步骤见 [FlClash 多设备使用与 WebDAV 备份恢复](FlClash)。

## 两台设备各用各的客户端也可以

不一定每台设备都装 FlClash。只要两端客户端都读取 Clash/Mihomo 订阅，就能共用服务方的同一条订阅；区别在于你在某个客户端里做的修改不会出现在另一个客户端里。

| 设备 | 可以选 | 换设备时要注意 |
|---|---|---|
| Windows / macOS / Linux 电脑 | [Clash Verge Rev](Clash-Verge-Rev) | 扩展配置和扩展脚本只在本机，需要手动复制 |
| Android 手机 | [Clash Meta for Android](Clash-Meta-For-Android) | 订阅可一键导入，设置各自独立 |
| iPhone 和电脑都要 | [Clash Mi](Clash-Mi) | X-HWID 重装后可能变化，影响按设备计数的服务方 |
| 还有 Apple TV | [Karing](Karing) | 官方提供 tvOS 从其他设备同步配置的流程 |
| 只有 Mac | [ClashX Meta](ClashX-Meta) | 配置是 `~/.config/clash.meta/` 下的文件，可直接复制到新 Mac |

协议链接类订阅可以用 [v2rayN（电脑）与 v2rayNG（Android）搭配](v2rayN)。只拿到 Surge 格式配置时，看 [Surfboard 与 Clash 订阅分开准备](Surfboard)。

## 换新设备时顺便换掉旧客户端

如果旧电脑或旧手机上还在用 [Clash for Windows](Clash-for-Windows)、[Clash Verge](Clash-Verge)、[Clash for Android](Clash-for-Android) 或 [ClashX](ClashX)，换设备时不必再在新设备上装它们。对应页面说明了在旧设备上要导出哪些内容，以及在新客户端里怎样恢复。

## 多设备共用订阅时的几个提醒

- 订阅链接本身就是访问凭据，不要贴到群聊或公开的问题反馈里；需要发给自己时，优先在新设备上登录服务方后台重新复制。
- WebDAV 备份里可能包含订阅链接，选择 WebDAV 服务时要考虑这一点。
- 某一台设备连不上、另一台正常时，先比较两台设备的客户端版本、平台专属设置（VPN 授权、系统代理、TUN）以及是否有其他代理软件同时运行。

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashnext-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashnext-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashnext-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashnext-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashnext-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
