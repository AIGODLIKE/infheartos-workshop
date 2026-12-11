# Tripo Studio

让 InfHeartOS 的 Agent 用你的 Tripo Studio 账号生成、编辑、绑定骨骼和导出 3D 模型，生成的模型直接导入当前场景。

- 只支持 Tripo **个人账号**，团队账号暂不支持（Tripo 的限制）。
- 生成会消耗你自己账号里的 **Studio 积分**；InfHeartOS 不另外收费。
- 连接方式：Tripo 官方托管的 Tripo Studio MCP，浏览器授权登录，不需要 API Key。

## 在 InfHeartOS 里安装（自动）

1. 打开创意工坊 → 应用 → **Tripo Studio** → 点「添加」。
   插件会自动完成两件事：
   - 在 Agent 的 MCP 连接里加上 `tripo`（地址见 `app.json` 的 `mcp.regions`）；
   - 安装 Tripo 官方技能 `tripo-studio-mcp`（从 Tripo 的 GitHub 下载，GitHub 不通时改用 jsDelivr 镜像；任何一个文件下载失败就整个不装）。
2. 点「连接 Tripo 账号」，浏览器打开 Tripo 的授权页，登录并同意授权。
3. 回到 Blender，看到「已连接」后，插件会自动查一次你的模型列表确认连接可用（只读，不花积分）。
4. 在 Agent 对话里直接说，例如：「用 Tripo 生成一个低多边形的木质宝箱，导入到场景里」。

断开：在同一个页面点「断开 Tripo 账号」，本地保存的授权会被删除。

## 用其他 Agent 连接

Claude Code、Codex、Cursor 等可以直接连 Tripo，不经过 InfHeartOS。

**Claude Code**（在终端运行）：

```
claude mcp add --transport http --scope user tripo https://msapi.tripo3d.ai/mcp
claude mcp login tripo
```

**Codex**（在终端运行，然后在浏览器里完成授权）：

```
codex mcp add tripo --url https://msapi.tripo3d.ai/mcp
```

**Cursor**：在 `~/.cursor/mcp.json` 的 `mcpServers` 里加上下面这项（保留已有的其他项），然后在 Customize → MCPs 里点 `tripo` 的 Sign in：

```json
{ "mcpServers": { "tripo": { "url": "https://msapi.tripo3d.ai/mcp" } } }
```

**技能（可选，让 Agent 更会用 Tripo）**：需要 Node.js 22.20 以上，在项目目录运行：

```
npx skills add Tripo-Developer/Tripo-Studio-MCP --skill tripo-studio-mcp
```

连好后新开一个对话，发这句确认连接（只读，不花积分）：

> Use the Tripo Studio MCP connection I just authorized. List up to two of my model assets and two of my recent model tasks. Use read-only tools only.

## 国内网络

- 目前只有海外地址 `msapi.tripo3d.ai` 可用。国内网络直连会超时，需要能访问海外网站的网络环境。
- Tripo 的国内地址 `msapi.tripo3d.com` 已经存在，国内能直接连上，但返回「MCP 未开启」，国内的登录服务也还连不上（2026-12-11 实测）。等 Tripo 开放后，只需把 `app.json` 里 `mcp.regions.cn.status` 改成 `available`，插件就会给国内用户切到国内地址。

## 常见问题

| 现象 | 处理 |
|---|---|
| 浏览器没有弹出授权页 | 在工坊里再点一次「连接 Tripo 账号」；外部 Agent 用 `claude mcp login tripo` / `codex mcp login tripo` |
| 连接超时 | 国内网络连不上海外地址，见上面「国内网络」 |
| 提示没有权限或账号不支持 | 换成个人账号登录；团队账号暂不支持 |
| 提示积分不足 | 到 Tripo Studio 充值或升级套餐 |
| 生成失败但积分被扣 | 不要重复提交；联系 Tripo 客服，附上任务 ID |

## 维护说明

- `app.json` 是插件读取的安装清单：MCP 地址、登录方式、技能来源和文件列表、连接引导文案（英文，翻译随插件发布）。
- Tripo 的官方技能没有声明开源许可证，所以本仓库**不复制**它的文件，只记录来源和文件列表，由插件在安装时从 Tripo 的 GitHub 下载。
- 升级技能：把 `skill.version`、两个 `base_urls` 里的版本号改成新的标签，如果技能新增或删除了文件就同步改 `files`，同时调高 `app.json` 的 `version`。
