# Clash / sing-box 客户端配置与故障排查笔记

> Clash Verge Rev、FlClash、sing-box / Hiddify、v2rayN、Shadowrocket（小火箭）的**订阅导入、TUN 模式、规则分流、常见故障**整理。
> 面向「订阅已经有了，但不知道怎么配 / 配好了却不好用」的用户。

**最后更新：2026-12-07**

---

## 目录

| # | 文档 | 内容 |
|---|-----|-----|
| 01 | [Clash Verge Rev（Windows / macOS / Linux）](docs/01-clash-verge-rev.md) | 导入订阅、服务模式与 TUN、常见报错 |
| 02 | [FlClash（Windows / macOS / Linux / Android）](docs/02-flclash.md) | 一套界面全平台、虚拟网卡、安卓后台保活 |
| 03 | [sing-box 与 Hiddify](docs/03-sing-box-hiddify.md) | 订阅格式、远程配置、版本升级后启动失败 |
| 04 | [v2rayN（Windows）](docs/04-v2rayn.md) | 订阅分组、内核选择、路由模式 |
| 05 | [Shadowrocket 小火箭（iOS）](docs/05-shadowrocket.md) | 导入失败的四个原因、全局路由怎么选 |
| 06 | [TUN 模式 vs 系统代理](docs/06-tun-vs-system-proxy.md) | 为什么终端 / 游戏 / 部分 App 不走代理 |
| 07 | [规则分流与覆写（Merge / 覆写脚本）](docs/07-rules-and-override.md) | 自定义规则不被订阅更新覆盖、给 AI 单独分组 |
| 08 | [常见故障速查](docs/08-troubleshooting.md) | 订阅更新失败、已连接却不走代理、看日志定位 |

---

## 按设备选客户端

| 设备 | 推荐 | 备选 |
|-----|-----|-----|
| Windows | Clash Verge Rev、FlClash | v2rayN |
| macOS | Clash Verge Rev、FlClash | sing-box（App Store 外区）、Stash |
| Linux | Clash Verge Rev、FlClash | mihomo 命令行 |
| Android | FlClash | Clash Meta for Android、Hiddify、sing-box |
| iPhone / iPad | Shadowrocket | Stash、sing-box、Karing |

> 尽量选 **mihomo（Clash Meta）内核** 或 **sing-box 内核** 的客户端，才能支持 VLESS Reality、Hysteria2、TUIC 等较新的协议。原版 Clash / Clash for Windows 已停止维护，不建议继续使用。

## 订阅格式对照（最常见的导入失败原因）

| 客户端 | 需要的订阅格式 |
|-------|-------------|
| Clash Verge Rev / FlClash / Clash Meta for Android / Stash | Clash（YAML）格式 |
| sing-box | sing-box（JSON）格式 |
| Hiddify / Karing | 多数格式都能识别，优先用 Clash 或 sing-box 格式 |
| v2rayN / Shadowrocket / Passwall | 节点链接（Base64）订阅 |

把 Clash 订阅贴进 v2rayN，或把节点链接订阅贴进 Clash，都会提示「解析失败 / 无有效节点」。服务商面板一般有对应客户端的「一键导入」按钮，格式会自动匹配。

## 五条通用经验

1. **只开一个代理客户端**。两个客户端同时运行会互相抢端口、改写系统代理。
2. **先「规则」模式**。国内网站直连、海外走代理；排查问题时再临时切「全局」对比。
3. **需要终端 / 游戏 / 所有 App 都走代理 → 开 TUN**，不要逐个程序配代理。
4. **自定义规则写在「覆写 / Merge」里**，直接改订阅配置会在下次更新时被覆盖。
5. **订阅链接等同于账号密码**，不要发到群里或截图外传；泄露后到服务商面板重置。

---

## 相关仓库

- [ai-tools-network-guide](https://github.com/guanhanli37-del/ai-tools-network-guide)：ChatGPT / Gemini / Cursor / Claude Code 等 AI 工具的连接与报错排查（Claude 账号需自备，限 Anthropic 支持的国家/地区使用）
- [cloud-dev-environment-guide](https://github.com/guanhanli37-del/cloud-dev-environment-guide)：浏览器打开即用、预装 AI 编程工具的 Windows 远程电脑

## 推荐线路：云起机场

> 声明：本仓库由云起机场运营方整理维护，以下为自家服务介绍，按需参考。

云起机场的订阅支持上面所有客户端，官网控制台提供各客户端的一键导入；线路包含 VPS 直连与台湾 AI 专用住宅 IP 等。新用户可免费试用 **5 小时 2GB**，不用付款，先用自己的网络和设备实测。

使用中遇到任何连不上、用不了的问题，我们都会尽力帮你调整到能用：可以在官网控制台联系客服，或到 [Telegram 售后交流群](https://t.me/+3OqSu2mLBTJjMWE9) 找我们。

- 官网：<https://hank.hankli1214.xyz/?utm_source=gh_own_client>
- 客户端教程合集：<https://hank.hankli1214.xyz/guide/?utm_source=gh_own_client>

## 贡献

客户端界面经常随版本变化，发现设置项名称或位置不对，欢迎提 Issue / PR。

## 许可

本仓库文档采用 [CC BY 4.0](LICENSE) 许可，转载请注明出处。
