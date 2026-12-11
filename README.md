# InfHeartOS 创意工坊

InfHeartOS 创意工坊的内容仓库。插件读取这里的 `catalog.json` 和技能文件，在工坊里展示和安装。

- GitHub（主仓库，只在这里修改）：https://github.com/AIGODLIKE/infheartos-workshop
- Gitee（国内镜像，自动同步，不要直接修改）：https://gitee.com/inf-heart-os/infheartos-workshop

## 目录

| 路径 | 内容 |
|---|---|
| `catalog.json` | 工坊目录：分类、技能、应用、在线工具。插件只读这个文件来知道有什么 |
| `skills/<id>/SKILL.md` | 技能正文，`<id>` 与 `catalog.json` 里的 `id` 一致 |
| `apps/<id>/` | 应用：`app.json` 是插件读取的安装清单（连接地址、登录方式、要装的技能），`README.md` 是给用户的连接引导 |

## 规则

- 只通过 Pull Request 修改，由团队成员审核后合并到 `main`。
- 合并到 `main` 后会自动同步到 Gitee（`.github/workflows/sync-gitee.yml`）。
- 修改已有技能时，同时把 `catalog.json` 里它的 `version` 调高，插件靠版本号判断有没有更新。
- 技能的 `title`、`summary` 写英文；中文、日文、韩文翻译随插件发布。
- 在线工具只收公开的 HTTPS 网页。
- 第一版不收含可执行代码的插件。
- 文件一律 UTF-8、LF 换行。
