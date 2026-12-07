# 04 v2rayN（Windows）

v2rayN 是 Windows 上的老牌客户端，新版本支持 Xray、sing-box、mihomo 等多个内核，使用**节点链接（Base64）订阅**。

## 下载

GitHub 搜索 `v2rayN`，到 2dust/v2rayN 的 Releases 下载。推荐带内核的完整包（文件名含 `With-Core` 或 `SelfContained` 一类字样，以当前版本命名为准），解压后运行 `v2rayN.exe`。

## 导入订阅

1. 「订阅分组」→「订阅分组设置」→「添加」；
2. 填一个备注，把订阅链接粘贴到「可选地址（url）」，确定；
3. 「订阅分组」→「更新全部订阅（不通过代理）」；
4. 在服务器列表里选中节点，回车或右键「设为活动服务器」。

## 系统代理与路由

窗口底部状态栏：

- **系统代理**：选「自动配置系统代理」；
- **路由**：选「绕过大陆」一类的规则模式（国内直连、海外走代理）。

## 内核选择

部分协议需要对应内核：

| 协议 | 可用内核 |
|-----|---------|
| VMess / VLESS / Trojan / Shadowsocks | Xray（默认） |
| Hysteria2 / TUIC | sing-box 或 mihomo |

某些节点无法启动时，到「设置 → 参数设置 → Core 类型设置」为对应协议改内核。

## TUN

新版在主界面有「启用 Tun」开关，需要以管理员身份运行 v2rayN。开启后终端、游戏等不读系统代理的程序也会走代理。

## 常见问题

| 现象 | 处理 |
|-----|-----|
| 更新订阅后没有节点 | 确认是节点链接格式订阅；订阅是否到期 |
| 节点测速全部 -1 | 先测「真连接延迟」；全部失败检查系统时间、订阅状态 |
| 某类节点启动报错 | 改 Core 类型（见上表） |
| 开了系统代理但浏览器不走 | 浏览器插件覆盖了系统代理，或另一个客户端改写了系统代理 |

---

延伸阅读：[v2rayN 教程（原文）](https://m.mingfeng-mall.xyz/guide/v2rayn-jiaocheng.html?utm_source=gh_own_client) · [v2rayN 常见问题](https://m.mingfeng-mall.xyz/guide/v2rayn-changjian-wenti.html?utm_source=gh_own_client)

[← 返回目录](../README.md)
