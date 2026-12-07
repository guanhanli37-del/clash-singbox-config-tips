# 02 FlClash（Windows / macOS / Linux / Android）

FlClash 是基于 mihomo 内核的开源客户端，同一套界面覆盖电脑和安卓。家里电脑、手机想用同一款软件，它是省心的选择。

## 下载安装

GitHub 搜索 `FlClash`，到官方仓库 Releases 下载：

- Windows：`setup.exe` 或免安装 zip，ARM 电脑选 `arm64`；
- macOS：`.dmg`，Apple 芯片选 `arm64`，Intel 选 `amd64`；
- Android：一般选 `arm64-v8a`，不确定就选 `universal` 通用包。

安装前先退出 Clash Verge、v2rayN 等其他代理软件，避免抢端口。

## 导入订阅

1. 复制 **Clash 格式** 订阅；
2. FlClash →「配置」→ 右下角「+」→「URL」；
3. 粘贴链接，等待下载完成；
4. 在配置列表里点选刚导入的配置。

## 启动

- **电脑**：「仪表盘」打开启动按钮，并开启「系统代理」；需要命令行、桌面 App 也走代理时，在「设置」里开启「虚拟网卡」（TUN），首次会要求管理员权限；
- **安卓**：点启动后系统弹出 VPN 请求，选「确定」。安卓上本身就是 VPN 模式，所有 App 按规则分流；
- 模式选「规则」。

## 选节点

「代理」页展开分组点选节点，右上角闪电图标测延迟。延迟只代表握手速度，实际打开网页 / 看视频体验更准。用 AI 服务时建议**手动固定一个节点**，不要放在自动选择组。

## 安卓后台保活

锁屏后断线，多半是被系统省电策略杀了后台：

- 电池设置里把 FlClash 设为「不限制」/「无限制」；
- 多任务界面把 FlClash 锁定；
- 部分国产系统还要在「自启动管理」「后台弹出」里允许。

## 覆写规则

FlClash 的「覆写」功能可以在不改原订阅的前提下追加规则，写法见 [07](07-rules-and-override.md)。

---

延伸阅读：[FlClash 教程（原文）](https://m.mingfeng-mall.xyz/guide/flclash-jiaocheng.html?utm_source=gh_own_client)

[← 返回目录](../README.md)
