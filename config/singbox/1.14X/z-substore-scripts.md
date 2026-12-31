# sing-box 1.14.x Sub-Store 远程脚本配置

在 Sub-Store 的 **文件（Files）** 页面中新建文件：

- **来源**：选择本仓库的模板 URL（例如 `linux.json`、`windows.json`、`iphone.json`）：
  ```text
  https://gh-proxy.com/https://raw.githubusercontent.com/joxing/rule/refs/heads/main/config/singbox/1.14X/windows.json
  ```
- **添加操作 → 脚本操作 → 远程脚本**，填入以下链接（根据你自己的 Sub-Store 组合订阅名称修改 `name=` 参数）：

```text
https://gh-proxy.com/https://raw.githubusercontent.com/xream/scripts/main/surge/modules/sub-store-scripts/sing-box/template.js#type=组合订阅&name=singbox&outbound=🕳ℹ️手动选择|自动选择🏷ℹ️^(?!.*(?:官网|剩余|流量|套餐|免费|订阅|到期时间|直连|[0-9]GB|Expire Date|Traffic|ExpireDate)).*🕳ℹ️香港手动🏷ℹ️^(?!.*(?:ZJ|zijian|自建)).*(🇭🇰|HK|hk|香港|港|HongKong)🕳ℹ️日本手动🏷ℹ️^(?!.*(?:ZJ|zijian|自建)).*(🇯🇵|JP|jp|日本|日|Japan)🕳ℹ️狮城手动🏷ℹ️^(?!.*(?:ZJ|zijian|自建)).*(新加坡|坡|狮城|SG|Singapore)🕳ℹ️美国手动🏷ℹ️^(?!.*(?:ZJ|zijian|自建|AUS|RUS)).*(🇺🇸|US|美国|美|United States)
```

## 参数说明

| 参数 | 说明 |
| :--- | :--- |
| `type=组合订阅` | 如果是单个订阅而非组合订阅，请删除该参数或改为对应类型（`type=1` 表示单订阅，`type=组合订阅` 表示组合订阅） |
| `name=singbox` | 改成你在 Sub-Store 中创建的订阅/组合订阅名称 |
| `outbound=...` | 按正则将节点填入模板对应的 `outbounds`（`手动选择`、`自动选择`、`香港手动`、`日本手动`、`狮城手动`、`美国手动`） |

> 完整图文/步骤说明见仓库根目录 [README.md](../../../README.md)。
