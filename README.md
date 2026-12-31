# joxing/rule — 个人代理配置与分流规则仓库

本仓库为个人专属的代理配置与分流规则仓库，主力维护 **mihomo (Clash Meta)** 与 **sing-box 1.14.x** 配置模板及自定义规则集。

所有配置文件中的规则集链接均已指向本仓库 [`joxing/rule`](https://github.com/joxing/rule)，移除了原上游仓库的个人域名与默认密码，可直接配合 **Sub-Store** 或客户端使用。

> [!WARNING]
> 本仓库为**公开仓库**。切勿将真实的机场订阅链接、自建 VPS 密码、UUID、Cloudflare API Token、Dashboard 密钥等敏感信息直接提交到仓库中。

---

## 目录结构

| 路径 | 状态 | 说明 |
| :--- | :--- | :--- |
| `config/mihomo/config/` | **主力** | `config.yaml`（通用版）、`mihomo.yaml`（防 DNS 泄露进阶版）、`overwrite.yaml`（覆写模板） |
| `config/singbox/1.14X/` | **主力** | 适配 sing-box 1.14.x 官方内核（`windows.json` / `linux.json` / `iphone.json` / `linux_mini.json`）、`momo.json`、`reF1nd.json`、`VPS/` |
| `rules/` | **主力** | 自定义直连/代理补充列表（`direct.list`、`proxy.list`）与 FakeIP 过滤规则（`fakeipfilter-*.json/.list`） |
| `config/mihomo/smart/` | 保留 | mihomo Smart 内核配置与辅助脚本 |
| `config/mihomo/other/` | 保留 | `full.ini`、`mini.ini`、`proxychain.yaml`、`openclash`、`nikki` |
| `config/singbox/1.13X/` | 归档 | sing-box 1.13.x 历史配置模板 |
| `config/singbox/1.12.x/` | 归档 | sing-box 1.12.x 历史配置模板 |
| `config/dae/`、`config/honk/` | 保留 | dae / honk 配置模板（含占位符） |

---

## 快速链接

### mihomo (Clash Meta)

| 文件 | 用途 | 原始链接（Raw） |
| :--- | :--- | :--- |
| `config.yaml` | 通用简洁版（新手首选，不含复杂 DNS 防泄露） | `https://raw.githubusercontent.com/joxing/rule/refs/heads/main/config/mihomo/config/config.yaml` |
| `mihomo.yaml` | 专业版（分流准确 + 防 DNS 泄露，适合 Nikki / OpenClash / Clash Verge 等） | `https://raw.githubusercontent.com/joxing/rule/refs/heads/main/config/mihomo/config/mihomo.yaml` |
| `overwrite.yaml` | 纯覆写模板（不含订阅和节点信息） | `https://raw.githubusercontent.com/joxing/rule/refs/heads/main/config/mihomo/config/overwrite.yaml` |

### sing-box 1.14.x

| 文件 | 用途 | 加速链接（gh-proxy） |
| :--- | :--- | :--- |
| `windows.json` | Windows 官方内核 | `https://gh-proxy.com/https://raw.githubusercontent.com/joxing/rule/refs/heads/main/config/singbox/1.14X/windows.json` |
| `linux.json` | Linux / 软路由官方内核 | `https://gh-proxy.com/https://raw.githubusercontent.com/joxing/rule/refs/heads/main/config/singbox/1.14X/linux.json` |
| `iphone.json` | iOS / SFI 官方内核 | `https://gh-proxy.com/https://raw.githubusercontent.com/joxing/rule/refs/heads/main/config/singbox/1.14X/iphone.json` |
| `linux_mini.json` | Linux 精简版（纯自建节点专用） | `https://gh-proxy.com/https://raw.githubusercontent.com/joxing/rule/refs/heads/main/config/singbox/1.14X/linux_mini.json` |
| `momo.json` | OpenWrt momo 插件专用 | `https://gh-proxy.com/https://raw.githubusercontent.com/joxing/rule/refs/heads/main/config/singbox/1.14X/momo.json` |
| `reF1nd.json` | reF1nd 修改版内核专用 | `https://gh-proxy.com/https://raw.githubusercontent.com/joxing/rule/refs/heads/main/config/singbox/1.14X/reF1nd.json` |

> 国内网络拉取 `raw.githubusercontent.com` 不稳定时，可在链接前统一加上 `https://gh-proxy.com/`（或替换为你自己的反代加速域名）。

---

## 一、mihomo 使用说明

### 1. 选择哪个文件？
- **初次使用 / 追求简单稳定**：使用 `config/mihomo/config/config.yaml`。
- **追求防 DNS 泄露与更精细分流**：使用 `config/mihomo/config/mihomo.yaml`。
  - 注意：`mihomo.yaml` 默认开启了绕过大陆，如果遇到 Google Play 无法更新，可将 `+.googleapis.cn` 与 `+.xn--ngstr-lra8j.com` 指定走国外 DNS 并在 `rules` 中添加代理规则，或关闭绕过大陆。
  - 文件内包含 `authentication: ["user:passwd"]` 与 `secret: ""`，部署到路由器或公网前请务必修改密码/密钥。
- **使用客户端覆写功能**：使用 `config/mihomo/config/overwrite.yaml`（不含 `proxy-providers` 与 `proxies`）。

### 2. 填入订阅地址
- 在 `config.yaml` 中找到 `proxy-providers` 下的 `Airport1`，将 `url: "订阅url"` 替换为你的机场订阅或 **Sub-Store 导出链接**。
- 在 `mihomo.yaml` 中找到 `proxy-providers` 下的 `HH`，将 `url: "订阅URL"` 替换为你的机场订阅或 **Sub-Store 导出链接**。
- 如有多家机场，可在 `proxy-providers` 下按相同格式新增条目（例如 `Airport2:`），因为策略组使用了 `include-all: true`，新增订阅的节点会自动参与筛选。

### 3. 其他常用调整
- **面板（Web UI）**：默认使用 `zashboard`，访问 `http://<设备IP>:9090/ui`。
- **TUN 协议栈**：默认 `stack: mixed`；mihomo 内核大于 `v1.19.31` 时可按需改为 `mips`。
- **IPv6**：默认关闭（`ipv6: false`），如需 IPv6 可在全局与 `dns` 段同步开启。

---

## 二、sing-box 1.14.x 使用说明

### 1. 模板特点
- `1.14X/` 目录下模板已适配官方 sing-box 1.14.x 内核语法，规则集使用 `SagerNet/sing-geosite`、`SagerNet/sing-geoip` 及 `MetaCubeX/meta-rules-dat` 的 `.srs` 二进制规则。
- `fakeipfilter-cn` 和 `fakeipfilter-!cn` 已指向本仓库 `joxing/rule/refs/heads/main/rules/{tag}.json`。
- 模板内的区域策略组（`日本手动`、`狮城手动`、`香港手动`、`美国手动`、`手动选择`、`自动选择`）的 `outbounds` 默认为空数组 `[]`，**需要通过 Sub-Store 远程脚本自动填充节点**（详见下方 Sub-Store 配置）。

### 2. VPS 自建配套
`config/singbox/1.14X/VPS/` 提供了 `server.json`、`client.json`、`client.yaml` 模板。部署前请将其中的 `your-email@example.com`、`YOUR_CLOUDFLARE_API_TOKEN` 等占位符替换为真实值（切勿提交到公开仓库）。

---

## 三、Sub-Store 详细配置方法

### 第一步：在 Sub-Store 中添加订阅

1. 打开 Sub-Store Web 管理界面，进入 **订阅（Subscriptions）**。
2. 点击右下角 `+` 新建订阅，选择 **单条订阅**（填写机场链接）或 **本地**（粘贴自建节点链接），并给它起一个清晰的英文名称，例如 `airport1`。
3. 如果你有多个订阅需要合并，切换到 **组合订阅（Collections）**，点击 `+` 新建，例如命名为 `singbox`（用于 sing-box）或 `mihomo`（用于 mihomo），勾选需要合并的单条订阅并保存。
   - **可选操作**：可以在订阅的「节点操作」中开启 **重命名** 或 **过滤**，去掉不需要的节点或过期提示节点。

---

### 第二步（方案 A）：Sub-Store 配置 sing-box 1.14.x

sing-box 1.13+ 官方内核不支持类似 Clash 的 `proxy-providers`，推荐在 Sub-Store 的 **文件（Files）** 中使用远程脚本动态注入节点。

1. 进入 Sub-Store → **文件（Files）** → 点击 `+` 新建文件。
2. 填写基础信息：
   - **名称**：例如 `sb-windows`（自定义，导出 URL 中会用到）
   - **显示名称**：例如 `sing-box Windows`
   - **类型**：选择 `文件（File）`
   - **来源**：选择 **远程（Remote）**，填入本仓库 `1.14X` 对应模板 URL，例如：
     ```text
     https://gh-proxy.com/https://raw.githubusercontent.com/joxing/rule/refs/heads/main/config/singbox/1.14X/windows.json
     ```
     （Linux 换成 `linux.json`，iOS 换成 `iphone.json`，momo 换成 `momo.json`）
3. 点击 **添加操作 → 脚本操作 → 远程脚本**，填入以下链接：
   ```text
   https://gh-proxy.com/https://raw.githubusercontent.com/xream/scripts/main/surge/modules/sub-store-scripts/sing-box/template.js#type=组合订阅&name=singbox&outbound=🕳ℹ️手动选择|自动选择🏷ℹ️^(?!.*(?:官网|剩余|流量|套餐|免费|订阅|到期时间|直连|[0-9]+GB|Expire|Traffic)).*🕳ℹ️香港手动🏷ℹ️^(?!.*(?:ZJ|zijian|自建|官网|剩余|流量|套餐|免费|订阅|到期|Expire|Traffic)).*(🇭🇰|HK|hk|HKG|香港|港|Hong\s*Kong|HongKong|hongkong)🕳ℹ️台湾手动🏷ℹ️^(?!.*(?:ZJ|zijian|自建|官网|剩余|流量|套餐|免费|订阅|到期|Expire|Traffic)).*(🇹🇼|TW|tw|TWN|台湾|台|Taiwan|taiwan|Taipei|台北|新北|高雄|台中|Hinet)🕳ℹ️日本手动🏷ℹ️^(?!.*(?:ZJ|zijian|自建|官网|剩余|流量|套餐|免费|订阅|到期|Expire|Traffic)).*(🇯🇵|JP|jp|JPN|日本|日|Japan|japan|Tokyo|tokyo|Osaka|osaka|东京|大阪|埼玉)🕳ℹ️狮城手动🏷ℹ️^(?!.*(?:ZJ|zijian|自建|官网|剩余|流量|套餐|免费|订阅|到期|Expire|Traffic)).*(🇸🇬|新加坡|坡|狮城|SG|sg|SGP|Singapore|singapore)🕳ℹ️美国手动🏷ℹ️^(?!.*(?:ZJ|zijian|自建|官网|剩余|流量|套餐|免费|订阅|到期|Expire|Traffic|AUS|aus|RUS|rus)).*(🇺🇸|US|us|USA|usa|美国|美|United\s*States|America|Los\s*Angeles|San\s*Jose|Seattle|Silicon|New\s*York|洛杉矶|圣何塞|西雅图|硅谷|纽约)
   ```
4. **必须检查并修改的参数**：
   - `type=组合订阅`：
     - 如果你使用的是 **组合订阅**，保持 `type=组合订阅`。
     - 如果你使用的是 **单条订阅**，改为 `type=1`（或删除 `type=` 参数并确保 `name=` 匹配单条订阅名）。
   - `name=singbox`：改成你在第一步创建的**订阅/组合订阅名称**（区分大小写）。
   - `outbound=...`：控制节点按正则填入哪些策略组，格式为：
     - `🕳ℹ️<策略组名1|策略组名2>🏷ℹ️<正则表达式>`
     - 如果想把自建节点（如含 `ZJ` / `自建`）也纳入地区分组，去掉正则中的 `(?!.*(?:ZJ|zijian|自建))` 即可。
     - 与 `1.14X` 模板对应的策略组名：`手动选择`、`自动选择`、`香港手动`、`台湾手动`、`日本手动`、`狮城手动`、`美国手动`。
   - 若 Sub-Store 后端提示有新协议（如部分 VLESS/Hysteria2 参数）需要兼容，可在脚本参数末尾追加 `&includeUnsupportedProxy=true`。
5. 点击 **保存**，然后点击该文件右侧的 **复制/预览** 按钮，即可获得完整的 sing-box 配置下载链接，直接导入客户端（如 sing-box、SFI、SFW、GUI.for.SingBox 等）使用。

---

### 第二步（方案 B）：Sub-Store 配置 mihomo

mihomo 原生支持 `proxy-providers`，配置更加灵活，推荐以下两种方式之一：

#### 方式 1：Sub-Store 只负责汇聚节点（最推荐）
1. 在 Sub-Store 中打开你的订阅或组合订阅，点击 **预览/复制链接**，选择 **ClashMeta**（或 `Mihomo`）目标格式，复制生成的订阅 URL（如 `https://你的sub-store地址/download/collection/mihomo?target=ClashMeta`）。
2. 将该 URL 填入本仓库 `config/mihomo/config/config.yaml` 的 `proxy-providers.Airport1.url`（或 `mihomo.yaml` 的 `proxy-providers.HH.url`）。
3. 之后你在 Sub-Store 里增减机场或调整节点重命名/过滤，mihomo 只需要刷新 `proxy-providers` 即可生效。

#### 方式 2：在 Sub-Store 的「文件」中一键导出完整 mihomo 配置
如果你希望客户端只需填入一个 URL 就能同时拉取完整配置和节点：
1. 进入 Sub-Store → **文件（Files）** → 新建文件。
2. **来源** 选择远程，填入本仓库 `config.yaml` 或 `mihomo.yaml` 的 Raw URL。
3. 添加 **脚本操作 → 本地脚本**（或远程脚本），用简单脚本把 `proxy-providers` 中的占位符 `"订阅url"` 替换为你的 Sub-Store 组合订阅导出链接，或直接下载本地修改后托管到私有 Gist / 私有仓库。

> **建议**：不要在公开仓库中写死你的 Sub-Store 公网订阅 URL（带有随机 token 也不建议），可以通过私有 Gist 或本地客户端覆写加载。

---

### Sub-Store 常见问题排查

1. **sing-box 策略组是空的 / 提示 `outbound not found`**：
   - 检查 `name=` 是否与 Sub-Store 里的订阅名称完全一致。
   - 检查 `type=` 是否与订阅类型匹配（组合订阅用 `type=组合订阅`，单订阅用 `type=1`）。
   - 检查机场节点名是否被正则过滤掉（例如没有包含 `HK` / `港` 等关键字），可在 Sub-Store 文件预览里查看生成的 JSON 中各 `outbounds` 是否已填入节点。
2. **打开预览超时或拉取失败**：
   - 检查 Sub-Store 所在服务器是否能访问 `raw.githubusercontent.com` / `gh-proxy.com`。
   - 尝试去掉 `https://gh-proxy.com/` 前缀（海外 VPS 推荐直接用 `raw.githubusercontent.com`）。
3. **mihomo 导入后延迟测试全超时**：
   - 确认 `proxy-providers` 中的 `url` 返回的是 Clash/YAML 格式（带 `?target=ClashMeta`），而不是 Base64 节点链接。
   - 确认 `proxy: 直连` 与本配置中的直连节点名称 `直连` 一致。

---

## 四、自定义规则维护

直接编辑本仓库 `rules/` 目录下的文件并推送到 `main` 分支，客户端定时更新规则集后自动生效：

| 文件 | 用途 |
| :--- | :--- |
| `rules/direct.list` | 自定义直连域名/IP 补充列表（Clash 格式） |
| `rules/proxy.list` | 自定义代理域名/IP 补充列表（Clash 格式） |
| `rules/fakeipfilter-cn.list` / `.json` | 国内 FakeIP 过滤列表（mihomo 用 `.list`，sing-box 用 `.json`） |
| `rules/fakeipfilter-!cn.list` / `.json` | 非国内 FakeIP 过滤列表（mihomo 用 `.list`，sing-box 用 `.json`） |
| `rules/fakeipfilter.json` | 合并版 FakeIP 过滤列表（兼容旧版 sing-box 1.12.x） |

---

## 致谢

本仓库最初 Fork 自 [qichiyuhub/rule](https://github.com/qichiyuhub/rule)，规则集依赖 [SagerNet/sing-geosite](https://github.com/SagerNet/sing-geosite)、[SagerNet/sing-geoip](https://github.com/SagerNet/sing-geoip)、[MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) 及 [xream/scripts](https://github.com/xream/scripts) 提供的 Sub-Store 脚本。
