# 07 规则分流与覆写

服务商下发的配置一般已经包含完整分流规则，**大多数人不需要改**。只有想让某些网站固定走某个节点（例如 AI 服务）、或者让某些域名直连时，才需要自定义。

## 规则从上往下匹配

Clash / mihomo 规则按顺序匹配，命中第一条就停：

```yaml
rules:
  - DOMAIN-SUFFIX,example.com,DIRECT     # 域名后缀
  - DOMAIN-KEYWORD,google,PROXY           # 域名关键字
  - DOMAIN,api.example.org,PROXY          # 完整域名
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
  - GEOIP,CN,DIRECT
  - MATCH,PROXY                           # 兜底
```

所以自定义规则要放在**最前面**，否则会被后面更宽的规则先命中。

## 不要直接改订阅配置

直接编辑订阅生成的 YAML，下次更新订阅就被覆盖。用客户端的覆写功能：

### Clash Verge Rev：扩展配置（Merge）

订阅卡片右键 →「编辑扩展配置 / Merge」（新版也叫「覆写」），写入：

```yaml
prepend-rules:
  - DOMAIN-SUFFIX,openai.com,AI
  - DOMAIN-SUFFIX,chatgpt.com,AI
  - DOMAIN-SUFFIX,anthropic.com,AI
  - DOMAIN-SUFFIX,claude.ai,AI
  - DOMAIN,gemini.google.com,AI

prepend-proxy-groups:
  - name: AI
    type: select
    proxies:
      - 日本-01        # 换成你订阅里真实存在的节点名
      - 台湾-01
```

- `prepend-rules`：插到原规则最前面；
- `prepend-proxy-groups`：新增策略组；
- 规则里引用的策略组名**必须存在**，否则内核启动报错。

（上面涉及 Claude：Claude 账号需自备，限 Anthropic 支持的国家/地区使用。）

### Clash Verge Rev：扩展脚本（Script）

需要更灵活的修改（比如把某个组的节点按名称过滤）时，用 JavaScript 脚本：

```javascript
function main(config) {
  const ai = (config.proxies || [])
    .map(p => p.name)
    .filter(n => /日本|台湾/.test(n));
  config["proxy-groups"].unshift({ name: "AI", type: "select", proxies: ai });
  config.rules.unshift(
    "DOMAIN-SUFFIX,openai.com,AI",
    "DOMAIN-SUFFIX,chatgpt.com,AI"
  );
  return config;
}
```

### FlClash / Stash

FlClash「配置 → 覆写」、Stash「覆写」功能写法类似，具体字段以各客户端文档为准。

## 规则集（rule-providers）

规则很多时，用远程规则集比手写更好维护：

```yaml
rule-providers:
  my-direct:
    type: http
    behavior: domain
    url: "https://example.com/my-direct.yaml"   # 换成你信任的规则集地址
    path: ./ruleset/my-direct.yaml
    interval: 86400

rules:
  - RULE-SET,my-direct,DIRECT
```

只使用你信任的规则集来源。

## 为什么 AI 分组要用 select

`url-test` / `fallback` 会自动换节点。普通网页无所谓，但 AI 的长对话、流式回复中途换节点会断开，出口地区来回变化还容易触发重新验证。AI 分组用 `select`，手动选一个稳定节点。

## 验证规则生效

访问目标网站后，打开客户端「连接」页，看该域名命中了哪条规则、走了哪个节点。

---

延伸阅读：[Clash Meta 规则分流入门（原文）](https://m.mingfeng-mall.xyz/guide/clash-meta-guize-fenliu-rumen.html?utm_source=gh_own_client) · [url-test 与 fallback 策略](https://m.mingfeng-mall.xyz/guide/url-test-fallback-celve.html?utm_source=gh_own_client)

[← 返回目录](../README.md)
