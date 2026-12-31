# sing-box 配置说明

本目录包含 `sing-box` 多个版本的配置文件模板，所有 `rules/` 远程规则集引用均已指向本仓库 `joxing/rule`。

## 版本说明

| 目录 | 状态 | 适用说明 |
| :--- | :--- | :--- |
| `1.14X/` | **主力推荐** | 适配官方内核（`linux.json` / `windows.json` / `iphone.json`）、`momo`、`reF1nd`；`linux_mini.json` 为纯自建节点专用；`VPS/` 为自建服务端+客户端配套配置 |
| `1.13X/` | 归档保留 | 适配 1.13.x 官方内核、`momo`、`reF1nd` |
| `1.12.x/` | 归档保留 | 适配 1.12.x 内核及旧版 momo / 专用后端方案 |

> **提示**：sing-box 1.13+ 官方内核在使用 Sub-Store 生成配置时，需配合 `1.14X/z-substore-scripts.md`（或根目录 README 中的详细说明）中的远程脚本将节点填充进 `outbounds`。
