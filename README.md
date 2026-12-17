# proxylist

按国家/地区分组的代理池，自动生成。共 3873 条，覆盖 81 个国家/地区。

来源：iplocate/free-proxy-list、gproxynet/free-proxy-list、ProxyScrape 官方 API（仅保留 uptime >= 40%）。

## 文件说明

- `proxylist.txt` —— 纯净版，每行严格 `协议://IP:端口`，无任何注释，供程序拉取
- `data.txt` —— 与 `proxylist.txt` 内容完全相同（备用直链，避开 CDN 旧缓存）
- `proxylist-country.txt` —— 带 `#国家` 注释，便于人工查看
- `bestip.txt` —— `IP:端口#国家`，可直接作为 edgetunnel「自定义优选」的 TXT 列表地址
- `chain.txt` —— `入口#国家$socks5://IP:端口`，edgetunnel 链式代理格式
- `country/XX.txt` —— 单个国家的纯净列表（XX 为 ISO 国家代码）

## 直链

- 纯净版：https://cdn.jsdelivr.net/gh/CreativeMarian/proxylist@main/proxylist.txt
- 备用：https://cdn.jsdelivr.net/gh/CreativeMarian/proxylist@main/data.txt
- 带国家：https://cdn.jsdelivr.net/gh/CreativeMarian/proxylist@main/proxylist-country.txt
- 优选IP：https://cdn.jsdelivr.net/gh/CreativeMarian/proxylist@main/bestip.txt
- 链式代理：https://cdn.jsdelivr.net/gh/CreativeMarian/proxylist@main/chain.txt
- 单国示例（美国）：https://cdn.jsdelivr.net/gh/CreativeMarian/proxylist@main/country/US.txt