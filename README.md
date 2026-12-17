# proxylist

按国家/地区分组的代理池，自动生成。共 1221 条，覆盖 95 个国家/地区。

## 文件说明

- `proxylist.txt` —— 纯净版，每行严格 `协议://IP:端口`，无任何注释，供程序拉取
- `proxylist-country.txt` —— 带 `#国家` 注释，便于人工查看
- `country/XX.txt` —— 单个国家的纯净列表（XX 为 ISO 国家代码）

## 直链

- 纯净版：https://cdn.jsdelivr.net/gh/CreativeMarian/proxylist@main/proxylist.txt
- 带国家：https://cdn.jsdelivr.net/gh/CreativeMarian/proxylist@main/proxylist-country.txt
- 单国示例（美国）：https://cdn.jsdelivr.net/gh/CreativeMarian/proxylist@main/country/US.txt