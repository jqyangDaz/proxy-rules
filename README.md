# proxy-rules

自用纯分流规则集仓库，适配 **Loon**、**FlClash（Mihomo / Clash Meta）** 与 **OpenWrt PassWall 1 & 2**。

> **安全声明**：本仓库**仅包含纯域名/IP 分流规则与无真实节点的脱敏配置模板**，不包含任何服务器真实 IP、UUID、公钥、密码、MitM 证书私钥、家庭 Wi-Fi 名称或个人银行规则，可放心公开托管并免鉴权拉取更新。

## 无节点配置模板（可直接下载后在本机填入节点）

| 客户端 | 模板文件 | Raw 下载地址 | 包含内容 |
| :--- | :--- | :--- | :--- |
| **Loon** | [`templates/loon.conf`](templates/loon.conf) | `https://raw.githubusercontent.com/jqyangDaz/proxy-rules/main/templates/loon.conf` | `[General]` + SSID 场景/手动策略组 + 13 条远程规则（自建 + iKeLee 互补）+ 9 个常用插件（零真实节点/零证书私钥） |
| **FlClash / Mihomo** | [`templates/flclash.yaml`](templates/flclash.yaml) | `https://raw.githubusercontent.com/jqyangDaz/proxy-rules/main/templates/flclash.yaml` | DNS 防阻断 + Sniffer + 5 个策略组 + 7 个 `rule-providers` 自动经代理更新（零真实节点） |
| **PassWall 1 & 2** | [`templates/passwall-guide.md`](templates/passwall-guide.md) | `https://raw.githubusercontent.com/jqyangDaz/proxy-rules/main/templates/passwall-guide.md` | PassWall 1 & 2 分流规则映射表与 LuCI 配置步骤（零节点链接） |

## 规则匹配优先级（1 → 8）

| 优先级 | 规则集 | Loon `.list` | FlClash / Mihomo `.yaml` | PassWall `.txt` | 建议策略 / 出口 |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | 局域网与私有地址 | `loon/lan_private.list` | `mihomo/lan_private.yaml` | `passwall/direct_cn_ips_fallback.txt` | `DIRECT` |
| 2 | 常见广告与追踪拦截 | `loon/ad_block.list` | `mihomo/ad_block.yaml` | `passwall/ad_block.txt` | `🛑 广告拦截`（默认 `REJECT`） |
| 3 | AI 服务全家桶（Gemini / Antigravity / ChatGPT / Claude / Cursor / Copilot / Apple Intelligence 等） | `loon/ai_us.list` | `mihomo/ai_us.yaml` | `passwall/ai_us.txt` | `🤖 AI 服务`（默认美区 VLESS） |
| 4 | 大流量视频流媒体（YouTube / Netflix / Disney+ / Prime Video / HBO / Twitch / TikTok / Vimeo） | `loon/video_se.list` | `mihomo/video_se.yaml` | `passwall/video_se.txt` | `🎬 视频流媒体`（锁定非限流节点） |
| 5 | 日本网站（`.jp` + Pixiv / DMM / Abema / Line / Mercari / Rakuten / DLsite / Nintendo 等） | `loon/japan_jp.list` | `mihomo/japan_jp.yaml` | `passwall/japan_jp.txt` | `🇯🇵 日本网站`（默认日区 VLESS） |
| 6 | 苹果 / 微软大流量服务（App Store / iCloud / Windows Update / OneDrive / Office / Bing） | `loon/direct_apple_ms.list` | `mihomo/direct_apple_ms.yaml` | `passwall/direct_apple_ms.txt` | `DIRECT` |
| 7 | 中国大陆直连 | `loon/direct_cn.list` | `mihomo/direct_cn.yaml` | `passwall/direct_cn_geosite.txt` + `direct_cn_geoip.txt` | `DIRECT` |
| 8 | 其余海外流量兜底 | 本地 `[Rule]` 中 `FINAL` | 本地 `rules` 中 `MATCH` | 分流节点 `Default` | `🚀 默认代理`（默认美区 VLESS） |

> **为什么顺序不能乱**：`AI 服务` 与 `视频流媒体` 必须位于 `苹果/微软直连` 之前，否则 `copilot.microsoft.com`、`sydney.bing.com`、`guzzoni.apple.com` 与 `tv.apple.com` 会被宽泛的 `microsoft.com` / `apple.com` 直连规则劫持。

---

## Loon 远程规则订阅片段（`[Remote Rule]`）

在你的本地 Loon 配置中，把 `[Remote Rule]` 写为以下 7 行，本地 `[Rule]` 中仅保留 `FINAL,🚀 默认代理` 即可：

```ini
[Remote Rule]
https://raw.githubusercontent.com/jqyangDaz/proxy-rules/main/loon/lan_private.list, policy=DIRECT, tag=局域网直连, enabled=true
https://raw.githubusercontent.com/jqyangDaz/proxy-rules/main/loon/ad_block.list, policy=🛑 广告拦截, tag=广告拦截, enabled=true
https://raw.githubusercontent.com/jqyangDaz/proxy-rules/main/loon/ai_us.list, policy=🤖 AI 服务, tag=AI 服务, enabled=true
https://raw.githubusercontent.com/jqyangDaz/proxy-rules/main/loon/video_se.list, policy=🎬 视频流媒体, tag=视频流媒体, enabled=true
https://raw.githubusercontent.com/jqyangDaz/proxy-rules/main/loon/japan_jp.list, policy=🇯🇵 日本网站, tag=日本网站, enabled=true
https://raw.githubusercontent.com/jqyangDaz/proxy-rules/main/loon/direct_apple_ms.list, policy=DIRECT, tag=苹果微软直连, enabled=true
https://raw.githubusercontent.com/jqyangDaz/proxy-rules/main/loon/direct_cn.list, policy=DIRECT, tag=中国大陆直连, enabled=true

[Rule]
FINAL,🚀 默认代理
```

---

## FlClash / Mihomo 远程规则集订阅片段（`rule-providers`）

```yaml
rule-providers:
  lan_private:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/jqyangDaz/proxy-rules/main/mihomo/lan_private.yaml"
    path: ./ruleset/proxy-rules/lan_private.yaml
    interval: 86400
    proxy: "🚀 默认代理"
  ad_block:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/jqyangDaz/proxy-rules/main/mihomo/ad_block.yaml"
    path: ./ruleset/proxy-rules/ad_block.yaml
    interval: 86400
    proxy: "🚀 默认代理"
  ai_us:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/jqyangDaz/proxy-rules/main/mihomo/ai_us.yaml"
    path: ./ruleset/proxy-rules/ai_us.yaml
    interval: 86400
    proxy: "🚀 默认代理"
  video_se:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/jqyangDaz/proxy-rules/main/mihomo/video_se.yaml"
    path: ./ruleset/proxy-rules/video_se.yaml
    interval: 86400
    proxy: "🚀 默认代理"
  japan_jp:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/jqyangDaz/proxy-rules/main/mihomo/japan_jp.yaml"
    path: ./ruleset/proxy-rules/japan_jp.yaml
    interval: 86400
    proxy: "🚀 默认代理"
  direct_apple_ms:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/jqyangDaz/proxy-rules/main/mihomo/direct_apple_ms.yaml"
    path: ./ruleset/proxy-rules/direct_apple_ms.yaml
    interval: 86400
    proxy: "🚀 默认代理"
  direct_cn:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/jqyangDaz/proxy-rules/main/mihomo/direct_cn.yaml"
    path: ./ruleset/proxy-rules/direct_cn.yaml
    interval: 86400
    proxy: "🚀 默认代理"

rules:
  - RULE-SET,lan_private,DIRECT
  - RULE-SET,ad_block,🛑 广告拦截
  - RULE-SET,ai_us,🤖 AI 服务
  - RULE-SET,video_se,🎬 视频流媒体
  - RULE-SET,japan_jp,🇯🇵 日本网站
  - RULE-SET,direct_apple_ms,DIRECT
  - RULE-SET,direct_cn,DIRECT
  - MATCH,🚀 默认代理
```

---

## PassWall 规则文件说明

- `passwall/ad_block.txt`、`ai_us.txt`、`video_se.txt`、`japan_jp.txt`、`direct_apple_ms.txt` 可直接复制到 PassWall 1/2「规则管理 → 分流规则」的域名列表中。
- `Direct_CN` 优先使用 `passwall/direct_cn_geosite.txt`（域名）+ `passwall/direct_cn_geoip.txt`（IP）；无 `geosite.dat` 的小闪存路由器改用 `direct_cn_domains_fallback.txt` + `direct_cn_ips_fallback.txt`。
