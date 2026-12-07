# shadowrocket-siri-ai

适用于 iOS **Shadowrocket（小火箭）** 的黑名单模式配置文件：**只有命中规则的域名才走代理，其余流量全部直连**。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `shadowrocket.conf` | 主配置文件，导入 Shadowrocket 使用 |
| `rules/siriai.list` | Siri / iCloud 隐私中继规则集，由 sing-box 语法改写为 Shadowrocket 语法 |
| `rules/proxy.list` | 由 [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules) 的 `proxy.txt` 转换而来，27,304 条域名后缀规则 |

## 规则转换对照

`siriai.list` 由以下 sing-box 语法改写为 Shadowrocket（Surge）语法：

| 原始写法（sing-box） | Shadowrocket 写法 | 匹配方式 |
| --- | --- | --- |
| `domain:example.com` | `DOMAIN-SUFFIX,example.com` | 该域名及其所有子域名 |
| `full:example.com` | `DOMAIN,example.com` | 仅精确匹配该域名 |
| `siri` | `DOMAIN-KEYWORD,siri` | 域名中包含 `siri` |

`proxy.list` 中的 Clash 域名列表（含 `+.example.com` 后缀写法）统一转换为 `DOMAIN-SUFFIX,example.com`。

## 使用方法

1. 确保本仓库为 **Public**（规则集需要通过公共 URL 下载）。
2. 打开 Shadowrocket → 底部「配置」→ 右上角 `+` → 选择「从 URL 下载」或「从文件导入」：
   - 配置地址：
     `https://cdn.jsdelivr.net/gh/POre303/shadowrocket-siri-ai@main/shadowrocket.conf`
   - 也可以直接下载仓库里的 `shadowrocket.conf` 文件，再通过「从文件导入」。
3. 选中导入的配置，打勾启用。
4. 首页「全局路由」选择 **「配置」**（Config），而不是「代理」。
5. 在首页选择你的订阅节点 —— 规则中的 `PROXY` 会自动使用当前选中的节点。

> 如果 jsDelivr 无法访问，可把配置里的规则集地址换成 GitHub 原始地址：
> `https://raw.githubusercontent.com/POre303/shadowrocket-siri-ai/main/rules/siriai.list`
> `https://raw.githubusercontent.com/POre303/shadowrocket-siri-ai/main/rules/proxy.list`

## 规则逻辑

```
局域网 / 本机 IP        → DIRECT（直连）
rules/siriai.list      → PROXY（Siri、iCloud 隐私中继相关域名）
rules/proxy.list       → PROXY（常用需要代理的域名）
其余全部                → DIRECT（FINAL,DIRECT）
```

## 注意事项

- **本配置不包含代理节点**，节点来自你自己的订阅；`PROXY` 指当前选中的节点。
- `DOMAIN-KEYWORD,siri` 匹配范围较广（例如 `siriusxm.com` 也会走代理）。如果只想代理 Apple 相关域名，可在 `rules/siriai.list` 中删除这一行。
- 原始列表中的 `apps.mastic.com` 疑似是 `apps.mzstatic.com` 的笔误，已按原样保留；列表末尾同时包含正确的 `apps.mzstatic.com`。
- `rules/proxy.list` 由 Clash 规则集自动转换生成，源列表更新后可重新生成。
