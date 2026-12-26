# OpenWrt PassWall 1 & PassWall 2 分流配置模板（无节点信息）

本指南对应本仓库 `passwall/*.txt` 纯规则文件，**不含任何节点分享链接或个人私有规则**，可直接用于 OpenWrt 路由器端分流搭建。

## 1. 先在路由器「节点列表」导入你自己的节点
请在 PassWall 的 **节点列表 → 通过链接添加节点** 中导入你的美区、日区、视频专用节点（例如：`GCP-US-🇺🇸-Reality`、`GCP-JP-🇯🇵-Reality`、`瑞典🇸🇪` 等）。

## 2. 在「规则管理 → 分流规则」按顺序新建规则

| 顺序 | 规则名 | 域名列表文件 | IP 列表文件 | 指定出口 |
| :---: | :--- | :--- | :--- | :--- |
| 0 *(可选)* | `Direct_Private` | 本机自定义私有直连（如银行/券商） | 留空 | **直连 (Direct)** |
| 1 | `AD_Block` | [`passwall/ad_block.txt`](../passwall/ad_block.txt) | 留空 | **黑洞 (屏蔽)** |
| 2 | `AI_US` | [`passwall/ai_us.txt`](../passwall/ai_us.txt) | 留空 | **美区 VLESS 节点** |
| 3 | `Video_SE` | [`passwall/video_se.txt`](../passwall/video_se.txt) | 留空 | **视频专用节点（锁定单节点不自动切换）** |
| 4 | `Japan_JP` | [`passwall/japan_jp.txt`](../passwall/japan_jp.txt) | 留空 | **日区 VLESS 节点** |
| 5 | `Direct_AppleMS` | [`passwall/direct_apple_ms.txt`](../passwall/direct_apple_ms.txt) | 留空 | **直连 (Direct)** |
| 6 | `Direct_CN`（标准路由器） | [`passwall/direct_cn_geosite.txt`](../passwall/direct_cn_geosite.txt) | [`passwall/direct_cn_geoip.txt`](../passwall/direct_cn_geoip.txt) | **直连 (Direct)** |
| 6 *(备选)* | `Direct_CN`（小闪存无 `geosite.dat`） | [`passwall/direct_cn_domains_fallback.txt`](../passwall/direct_cn_domains_fallback.txt) | [`passwall/direct_cn_ips_fallback.txt`](../passwall/direct_cn_ips_fallback.txt) | **直连 (Direct)** |

## 3. 绑定分流节点并启用

### PassWall 1
1. **节点列表 → 添加**：类型选 `Xray` 或 `Sing-box`（如分流出口包含 Hysteria2 建议选 `Sing-box`），协议选 **`分流 (Shunt)`**。
2. 按上表为每条规则绑定对应出口，**默认 (Default)** 选美区 VLESS 节点，**域名策略** 选 `IPIfNonMatch`，勾选 **域名嗅探**。
3. **基本设置**：TCP / UDP 节点均选新建的分流节点；TCP / UDP 默认代理模式均选 **`中国列表以外`**；远程 DNS 填 `https://1.1.1.1/dns-query`（或 `8.8.8.8`）并勾选 **过滤代理域名 IPv6**。

### PassWall 2
1. **规则管理 → 分流规则**：确认所有规则从上到下**严格按上表顺序排列**，且与分流节点属于同一分组。
2. **节点列表**：编辑/新建 `Xray` 或 `Sing-box` 分流节点，按上表逐条绑定出口，**默认 (Default)** 选美区 VLESS 节点，**域名策略** 选 `IPIfNonMatch`，勾选 **域名嗅探**。
3. **基本设置**：主节点选该分流节点；直连 DNS 填 `223.5.5.5` / `https://dns.alidns.com/dns-query`，远程 DNS 填 `https://1.1.1.1/dns-query` 并开启远程 DNS 走代理、过滤代理域名 IPv6。
