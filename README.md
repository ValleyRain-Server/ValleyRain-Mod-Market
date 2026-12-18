# ValleyRain-Mod-Market · SMAPI Mod 市场目录

本仓库自动同步 ValleyRain 服务端使用的 SMAPI mod 市场目录：

- `catalog.json`：CurseForge 目录（有 `CURSEFORGE_API_KEY` 走官方 API，否则免 Key 遍历）
- `nexus-catalog.json`：Nexus 目录（解析 SMAPI 兼容列表，免 Key 浏览）

由 `.github/workflows/forge-catalog.yml` 每 6 小时或手动触发更新，直接提交到 `main`。

服务端默认配置：

- `CatalogGithubUrl`: https://raw.githubusercontent.com/ValleyRain-Server/ValleyRain-Mod-Market/main/catalog.json
- `NexusCatalogGithubUrl`: https://raw.githubusercontent.com/ValleyRain-Server/ValleyRain-Mod-Market/main/nexus-catalog.json
