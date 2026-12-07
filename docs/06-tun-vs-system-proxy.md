# 06 TUN 模式 vs 系统代理

「客户端显示已连接，浏览器能用，但终端 / 游戏 / 某个软件就是不走代理」——几乎都是这个区别造成的。

## 两者的区别

| 对比 | 系统代理 | TUN（虚拟网卡） |
|-----|---------|---------------|
| 原理 | 在系统设置里登记一个代理地址，程序**自愿**读取 | 创建一块虚拟网卡，从网络层接管流量 |
| 谁会走代理 | 浏览器、大部分读取系统代理的 App | 几乎所有程序 |
| 终端（git / npm / pip / AI CLI） | 默认不走 | 走 |
| 游戏、部分聊天软件 | 多数不走 | 走 |
| UDP | 不支持 | 支持 |
| 权限 | 不需要 | 需要管理员 / 服务模式 |
| DNS | 交给系统 | 可由客户端接管，减少泄露 |

## 什么时候需要 TUN

- 要用命令行 AI 工具、git、npm、Docker；
- 游戏、语音通话需要 UDP；
- 网页正常，但某个桌面 App 一直连不上；
- 想避免 DNS / IPv6 绕开客户端。

只是浏览网页的话，系统代理就够了。

## 不想开 TUN：给程序单独设代理

```bash
# 终端临时设置（端口以客户端混合端口为准）
export HTTPS_PROXY=http://127.0.0.1:7897
export HTTP_PROXY=http://127.0.0.1:7897
```

```powershell
# Windows PowerShell
$env:HTTPS_PROXY="http://127.0.0.1:7897"
```

## 各客户端开 TUN 的位置

| 客户端 | 位置 |
|-------|-----|
| Clash Verge Rev | 设置 → 先装「服务模式」→ 打开「虚拟网卡模式」 |
| FlClash | 设置 → 虚拟网卡 |
| v2rayN | 主界面「启用 Tun」，需管理员运行 |
| sing-box / Hiddify | 选 VPN / TUN 模式 |
| 手机端（安卓 / iOS） | 本身就是 VPN 模式，相当于 TUN |

## 开了 TUN 之后的注意事项

- 同一时间只开一个客户端的 TUN；
- 公司 VPN 和 TUN 可能冲突，用公司 VPN 时先关掉 TUN；
- 局域网设备（打印机、NAS）访问异常时，确认规则里有局域网直连（`GEOIP,LAN,DIRECT` 或 `IP-CIDR,192.168.0.0/16,DIRECT`）。

## 确认流量有没有进客户端

打开客户端的「连接」页，再访问一个网站：

- 列表里**完全没有新记录** → 流量没进客户端（系统代理没生效 / 程序不读系统代理）；
- **有记录但走了 DIRECT** → 分流规则问题，见 [07](07-rules-and-override.md)。

---

延伸阅读：[TUN 模式与系统代理的区别（原文）](https://m.mingfeng-mall.xyz/guide/tun-vs-xitong-daili.html?utm_source=gh_own_client) · [Windows 代理不生效](https://m.mingfeng-mall.xyz/guide/windows-daili-bushengxiao.html?utm_source=gh_own_client)

[← 返回目录](../README.md)
