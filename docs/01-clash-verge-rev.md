# 01 Clash Verge Rev（Windows / macOS / Linux）

Clash Verge Rev 是目前桌面端最常用的 Clash 系客户端，默认使用 mihomo（Clash Meta）内核，支持 VLESS Reality、Hysteria2、TUIC 等协议。

## 下载

在 GitHub 搜索 `clash-verge-rev`，到官方仓库的 Releases 下载：

- Windows：`x64-setup.exe`（ARM 电脑选 `arm64`）；
- macOS：Apple 芯片选 `aarch64.dmg`，Intel 选 `x64.dmg`；首次打开提示「无法验证开发者」时，右键图标选「打开」；
- Linux：`.deb` / `.rpm` / AppImage。

> 只从官方仓库下载，不要用来源不明的「汉化版 / 破解版」。

## 导入订阅

1. 复制 **Clash 格式** 订阅链接；
2. 打开「订阅」页，粘贴到顶部输入框，点「导入」；
3. 点击导入后的订阅卡片，使其高亮（生效）；
4. 到「代理」页，模式选「规则」，在各策略组里选节点。

建议在订阅卡片的编辑里把「更新间隔」设为 720～1440 分钟（12～24 小时）。

## 系统代理与 TUN

- **系统代理**：设置页打开即可，浏览器马上能用；
- **TUN（虚拟网卡）**：让终端、游戏、所有 App 都走代理。Windows 上需要先在设置里安装 **服务模式**（Service Mode），装好后再打开 TUN 开关；macOS 首次开启会要求输入系统密码。

两者的区别见 [06](06-tun-vs-system-proxy.md)。

## 常用设置

| 设置 | 建议 |
|-----|-----|
| 混合端口 | 默认 7897，终端设置代理时用这个端口 |
| 允许局域网连接 | 需要给手机 / WSL / 局域网设备共享代理时才开 |
| IPv6 | 不确定就先关，避免出口不一致 |
| 开机自启 | 按需开启，配合「静默启动」 |

## 常见报错

| 报错 / 现象 | 原因 | 处理 |
|-----------|-----|-----|
| 导入时提示解析失败 | 订阅格式不是 Clash | 换 Clash 格式订阅 |
| 订阅更新超时 | 当前网络访问不到订阅地址 | 切换「使用代理更新」，或换网络再试 |
| TUN 打不开 / 开了没效果 | 服务模式没装好、被安全软件拦截 | 重装服务模式，安全软件放行 |
| 端口被占用（port already in use） | 另一个代理客户端在运行 | 退出其他客户端，或改混合端口 |
| 节点全部超时 | 订阅过期 / 流量用完 / 系统时间不准 | 检查订阅状态，开启自动设置时间 |
| 内核启动失败 | 手改配置写错 | 删除手改内容，改用覆写（见 [07](07-rules-and-override.md)） |

## 看日志

「日志」页把级别调成 `info` 或 `debug`，复现一次问题，看最后几行报错。求助时附上客户端版本 + 完整报错截图，比「连不上了」有用得多（截图前遮掉订阅链接和节点地址）。

---

延伸阅读：[Clash Verge Rev 导入订阅（原文）](https://m.mingfeng-mall.xyz/guide/clash-verge-dingyue.html?utm_source=gh_own_client) · [Clash Verge Rev 常见报错](https://m.mingfeng-mall.xyz/guide/clash-verge-baocuo.html?utm_source=gh_own_client)

[← 返回目录](../README.md)
