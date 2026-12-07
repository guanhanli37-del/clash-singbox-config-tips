# 03 sing-box 与 Hiddify

sing-box 是一个通用代理内核，官方有 Android、iOS / macOS（App Store 外区）、Windows 客户端；Hiddify 是基于 sing-box 内核、界面更友好的客户端。

## sing-box：导入远程配置

1. 复制 **sing-box 格式** 的订阅（JSON，不能用 Clash 或节点链接格式）；
2. 打开 sing-box →「Profiles」→ 新建（New Profile）；
3. 类型选 **Remote**，粘贴 URL，打开自动更新，间隔建议 12～24 小时；
4. 回到 Dashboard，选中该配置并启动。

## sing-box 的分流在哪

规则写在配置文件的 `route.rules` 里，通常用 `rule_set` 引用 geosite / geoip 规则集，例如：

```json
{
  "route": {
    "rules": [
      { "rule_set": "geosite-cn", "outbound": "direct" },
      { "rule_set": "geoip-cn", "outbound": "direct" }
    ],
    "final": "proxy"
  }
}
```

新手建议直接用服务商下发的完整配置，不要手改。

## 版本升级后启动失败

sing-box 的配置字段在大版本之间有变化（例如旧的 `geosite` / `geoip` 数据库字段被 `rule_set` 取代，DNS、入站配置写法也调整过）。升级客户端后启动失败：

1. 看日志里提示的是哪个字段；
2. 先更新一次订阅（服务商通常会跟进新版本格式）；
3. 自己写的配置，对照 sing-box 官方文档的迁移说明（Migration）修改。

## Hiddify

- 「+」→「从剪贴板添加」，Clash、sing-box、节点链接格式基本都能识别；
- 首页大按钮连接，「代理」页选节点；
- 设置里可以切换「VPN 模式 / 系统代理模式」，电脑上需要终端也走代理时选 VPN（TUN）模式。

## 常见问题

**sing-box 提示配置解析失败？**
多半是导入了 Clash 格式或节点链接。换成 sing-box 格式订阅。

**iOS 上哪里下载？**
sing-box 的 iOS 版不在中国大陆区 App Store，需要使用其他地区的 Apple 账号，按 App Store 规则操作。

---

延伸阅读：[sing-box / Hiddify 教程（原文）](https://m.mingfeng-mall.xyz/guide/sing-box-hiddify-jiaocheng.html?utm_source=gh_own_client)

[← 返回目录](../README.md)
