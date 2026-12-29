# Persona

基于 [yyhhyyyyyy/selfproxy](https://github.com/yyhhyyyyyy/selfproxy) 的个人配置，规则由 [Ordo](https://ordo.q9m3.com/) 提供。

| 客户端 | 配置 |
| --- | --- |
| Mihomo | [单订阅](Mihomo/mihomo_single.yaml) · [多订阅](Mihomo/mihomo_multi.yaml) |
| Surge | [macOS](Surge/Surge-Mac.conf) · [iOS](Surge/Surge-iOS.conf) |

下载到本地后，将 Mihomo 的「替换订阅链接」或 Surge 的 `https://example.invalid/subscription` 换成自己的订阅地址。仓库公开，请勿提交真实订阅、口令或密钥。

默认关闭 Mihomo 局域网共享和 Surge HTTP API。保留上游策略组和分流顺序。Mihomo 的[扩展脚本和更新说明](Mihomo/README.md)按需使用。

## 同步

在 `main` 使用 GitHub 的 Sync fork 更新上游，然后在本仓库将 `main` 合入 `dev`，复核规则域名与本地设置。个人改动只提交到 `dev`。
