# sing-box 1.14.x Sub-Store 远程脚本配置

在 Sub-Store 的 **文件（Files）** 页面中新建文件：

- **来源**：选择本仓库的模板 URL（例如 `linux.json`、`windows.json`、`iphone.json`）：
  ```text
  https://gh-proxy.com/https://raw.githubusercontent.com/joxing/rule/refs/heads/main/config/singbox/1.14X/windows.json
  ```
- **添加操作 → 脚本操作 → 远程脚本**，填入以下链接（根据你自己的 Sub-Store 组合订阅名称修改 `name=` 参数）：

```text
https://gh-proxy.com/https://raw.githubusercontent.com/xream/scripts/main/surge/modules/sub-store-scripts/sing-box/template.js#type=组合订阅&name=singbox&outbound=🕳ℹ️手动选择|自动选择🏷ℹ️^(?!.*(?:官网|剩余|流量|套餐|免费|订阅|到期时间|直连|[0-9]+GB|Expire|Traffic)).*🕳ℹ️香港手动🏷ℹ️^(?!.*(?:ZJ|zijian|自建|官网|剩余|流量|套餐|免费|订阅|到期|Expire|Traffic)).*(🇭🇰|HK|hk|HKG|香港|港|Hong\s*Kong|HongKong|hongkong)🕳ℹ️台湾手动🏷ℹ️^(?!.*(?:ZJ|zijian|自建|官网|剩余|流量|套餐|免费|订阅|到期|Expire|Traffic)).*(🇹🇼|TW|tw|TWN|台湾|台|Taiwan|taiwan|Taipei|台北|新北|高雄|台中|Hinet)🕳ℹ️日本手动🏷ℹ️^(?!.*(?:ZJ|zijian|自建|官网|剩余|流量|套餐|免费|订阅|到期|Expire|Traffic)).*(🇯🇵|JP|jp|JPN|日本|日|Japan|japan|Tokyo|tokyo|Osaka|osaka|东京|大阪|埼玉)🕳ℹ️狮城手动🏷ℹ️^(?!.*(?:ZJ|zijian|自建|官网|剩余|流量|套餐|免费|订阅|到期|Expire|Traffic)).*(🇸🇬|新加坡|坡|狮城|SG|sg|SGP|Singapore|singapore)🕳ℹ️美国手动🏷ℹ️^(?!.*(?:ZJ|zijian|自建|官网|剩余|流量|套餐|免费|订阅|到期|Expire|Traffic|AUS|aus|RUS|rus)).*(🇺🇸|US|us|USA|usa|美国|美|United\s*States|America|Los\s*Angeles|San\s*Jose|Seattle|Silicon|New\s*York|洛杉矶|圣何塞|西雅图|硅谷|纽约)
```

## 参数说明

| 参数 | 说明 |
| :--- | :--- |
| `type=组合订阅` | 如果是单个订阅而非组合订阅，请删除该参数或改为 `type=单条订阅`（`type=1`） |
| `name=singbox` | 改成你在 Sub-Store 中创建的订阅/组合订阅名称 |
| `outbound=...` | 按正则将节点填入模板对应的 `outbounds`（`手动选择`、`自动选择`、`香港手动`、`台湾手动`、`日本手动`、`狮城手动`、`美国手动`） |

> 完整步骤说明见仓库根目录 [README.md](../../../README.md)。
