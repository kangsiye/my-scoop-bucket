# my-scoop-bucket

[![Tests](https://github.com/kangsiye/my-scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/kangsiye/my-scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/kangsiye/my-scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/kangsiye/my-scoop-bucket/actions/workflows/excavator.yml)

这是 [kangsiye](https://github.com/kangsiye) 的个人 [Scoop](https://scoop.sh) bucket，用来维护和安装自己需要的 Windows 软件。

## 可用软件

| 清单 | 软件 | 说明 |
| --- | --- | --- |
| `feishu` | 飞书 | 飞书 Windows 64 位桌面客户端，[官网](https://www.feishu.cn/) |
| `arke` | Arke | 开源 Windows 文件资源管理器，支持 x64 和 ARM64，[GitHub](https://github.com/Koimsurai/Arke) |

各软件的版本以 `bucket` 目录中的对应清单为准。新增软件时，在 `bucket` 目录放一个 `<软件名>.json` 清单即可。

## 使用方法

### 1. 添加 bucket

当前电脑已经安装 Scoop，并已添加此 bucket。在其他电脑上，请先在 PowerShell 中运行：

```powershell
scoop bucket add my-scoop-bucket https://github.com/kangsiye/my-scoop-bucket
```

以后要刷新 bucket 索引，运行 `scoop update`。

### 2. 安装软件

```powershell
scoop install my-scoop-bucket/feishu
scoop install my-scoop-bucket/arke
```

如果还添加了其他包含同名软件的 bucket，请像上面这样用 `my-scoop-bucket/<清单名>` 明确指定来源。

安装后的常用命令：

```powershell
# 先刷新 bucket 索引
scoop update

# 更新软件
scoop update feishu
scoop update arke

# 卸载软件
scoop uninstall arke
scoop uninstall feishu

# 查看 bucket 中的软件
scoop bucket list
```

Arke 使用官方便携版，安装后会创建 `arke` 命令和开始菜单快捷方式。它的设置保存在 `%APPDATA%\Arke`；卸载时清单会调用 Arke 自带的清理命令，撤销其注册的文件夹关联等改动。

## 后续添加其他软件

下面以“把一个 GitHub 上的 Windows 软件加入本 bucket”为例。除特别说明外，命令都在仓库根目录 `F:\资料\scoop` 的 PowerShell 中运行。

### 1. 确认软件来源和打包形式

- 只从项目官网、官方 GitHub Releases 或作者认可的分发渠道获取安装包。不要从网盘、转载站或不明镜像复制下载地址。
- 优先选择免安装版：单个便携 `exe`，或可直接解压的 `zip`、`7z` 等压缩包。Scoop 可以直接下载和解压这类文件。
- 如果只有安装器（例如 Inno Setup、NSIS 或 MSI），先确认它支持静默安装或有可靠的解包方式。不要把一个需要交互点击“下一步”的安装器直接写成普通便携软件清单。
- 确认许可证，并填写 SPDX 标识，例如 `MIT`、`Apache-2.0`、`AGPL-3.0-only`。闭源软件可按实际条款填写，例如本仓库的飞书使用许可证对象。
- 如果项目已经有官方 Scoop bucket，可以参考官方清单，并在本 README 中注明来源；仍然要对照官方 Release 核对版本、URL 和哈希。`bucket/arke.json` 就是改编自 [Arke 官方清单](https://github.com/Koimsurai/scoop-bucket/blob/main/bucket/arke.json) 的例子。

### 2. 创建清单文件

每个软件对应一个 `bucket/<清单名>.json`，清单名建议使用小写字母、数字和连字符，例如 `some-app.json`。安装时 `my-scoop-bucket/` 后面的名字就是文件名去掉 `.json`。

可以从模板开始：

```powershell
Copy-Item .\bucket\app-name.json.template .\bucket\some-app.json
```

也可以参考已经验证过的 [`bucket/arke.json`](bucket/arke.json)（GitHub Releases、双架构、官方 `.sha256`）或 [`bucket/feishu.json`](bucket/feishu.json)（自定义 JSON API、CDN 下载地址）。模板包含所有可选的占位字段，请删除不用的字段，不要留下空的必填值。

### 3. 填写下载、哈希和启动信息

下面是一个 **GitHub Releases 托管便携 ZIP** 的示例骨架。`owner`、`repo`、`app`、版本号和文件名都要替换成实际值：

```json
{
    "version": "1.2.3",
    "description": "一句话说明软件用途",
    "homepage": "https://github.com/owner/repo",
    "license": "MIT",
    "architecture": {
        "64bit": {
            "url": "https://github.com/owner/repo/releases/download/v1.2.3/app-1.2.3-win64.zip",
            "hash": "在这里填64位安装包的小写SHA-256"
        }
    },
    "bin": "app.exe",
    "shortcuts": [
        [
            "app.exe",
            "软件名称"
        ]
    ],
    "checkver": "github",
    "autoupdate": {
        "architecture": {
            "64bit": {
                "url": "https://github.com/owner/repo/releases/download/v$version/app-$version-win64.zip"
            }
        }
    }
}
```

各字段的要点：

- `version`：当前稳定版本号，不带前缀 `v`。例如 Release 标签 `v1.2.3` 对应 `"version": "1.2.3"`。
- `description`、`homepage`、`license`：必填。说明软件用途、指向官方主页，并选择正确的许可证。
- `architecture`：按官方提供的架构填写 `64bit`、`arm64` 或 `32bit`；每个架构分别写自己的 `url` 和 `hash`，不支持的架构直接省略。`url` 应指向固定版本的官方资产，不要用 `releases/latest/download/...` 这种会变化的地址。
- `hash`：下载文件的实际 SHA-256，小写 64 位十六进制。可以用 PowerShell 计算：

  ```powershell
  (Get-FileHash -LiteralPath .\app-1.2.3-win64.zip -Algorithm SHA256).Hash.ToLower()
  ```

  也可以对照上游发布的 `.sha256` 文件，或用 `gh api repos/owner/repo/releases/tags/v1.2.3 --jq '.assets[] | {name, digest}'` 查看 GitHub 官方资产摘要。示例里的中文占位符必须替换，否则下载校验会失败。
- `bin`：希望暴露的命令行程序，示例假设 ZIP 解压后的根目录有 `app.exe`。如果软件只有图形界面，可以省略 `bin`。需要把下载文件改名时，可在 URL 末尾加 `#/目标文件名`，例如 Arke 的 `...#/arke.exe`。
- `shortcuts`：开始菜单快捷方式，每项为 `[程序相对路径, 显示名称]`。图形界面软件通常需要这一项；纯命令行工具可省略。
- `notes`、`persist`、`pre_uninstall` 等：按需添加。`persist` 用于保留需要跨版本保存的文件；`pre_uninstall` 会在卸载时执行 PowerShell，只应对照软件官方说明添加，并在测试环境验证。Arke 用它调用 `arke.exe --uninstall` 清理自己注册的系统改动。

### 4. 配置版本检查和自动更新

- GitHub 项目的 Release 标签规范、资产文件名包含版本号时，通常可以使用 `"checkver": "github"`。`autoupdate` 中用 `$version` 引用新版本号；如果标签前缀或资产命名规则不同，要相应调整 URL 模板，或改用自定义的 `url`、`jsonpath`、`regex`。
- 有多个架构时，在 `autoupdate.architecture` 下分别配置 `64bit`、`arm64` 等 URL。自动更新必须同时覆盖清单中的每个架构。
- 如果软件发布 `.sha256`、校验和页面，或使用自定义 HTTP/JSON API，可以像 `bucket/arke.json` 那样指定 `autoupdate.hash.url`，或像 `bucket/feishu.json` 那样用 `checkver.url`、`jsonpath`、`regex` 提取版本、下载路径和哈希。正则中的命名捕获组会变成 `autoupdate` 可用的 `$match名称` 变量，例如 Arke 的 `$matchId`。
- 对于 GitHub Releases，如果省略 `autoupdate.hash`，Scoop 会尝试使用 Release 资产的 `digest` 计算新哈希；拿不到时会下载文件再计算。其他下载源建议明确配置哈希提取方式，避免自动更新写错或漏写哈希。
- 上游更改标签格式、资产名、API 字段或校验文件格式后，自动更新可能失败。这时先查看 Actions 日志或手动运行 `checkver`，再修改 `checkver` 和 `autoupdate` 规则。

### 5. 在本地验证

先检查版本规则是否识别到当前版本：

```powershell
.\bin\checkver.ps1 some-app
```

预期输出类似 `some-app: 1.2.3`。接着验证自动更新规则。`-ForceUpdate` 会重写清单，即使版本没有变化；请先提交当前版本或备份文件，运行后检查差异，必要时用 `git restore -- .\bucket\some-app.json` 恢复：

```powershell
.\bin\checkver.ps1 some-app -ForceUpdate
git diff -- .\bucket\some-app.json
```

然后让 Scoop 按清单实际下载并校验哈希。第一条验证当前架构，第二条验证 ARM64；清单没有 ARM64 时省略第二条。`scoop download` 只下载并校验，不会安装软件：

```powershell
scoop download .\bucket\some-app.json
scoop download .\bucket\some-app.json --arch arm64
```

如果需要在实机测试安装、启动和卸载，可运行 `scoop install .\bucket\some-app.json`；它会真正安装软件，建议只在测试环境或你愿意安装该软件时执行。测试前请先阅读清单中的 `pre_uninstall` 等脚本。

GitHub Actions 会自动运行官方 bucket 测试。若本机已安装所需模块（`Pester` 5.2.0 及以上、`BuildHelpers` 2.0.1 及以上），也可以先在本地运行：

```powershell
.\bin\test.ps1
```

### 6. 更新文档、提交并发布

1. 在本文“可用软件”表格中新增一行，写明清单名、软件用途和官方链接；必要时补充安装、卸载或数据目录说明。
2. 检查差异后提交并推送：

   ```powershell
   git status
   git diff --check
   git add bucket\some-app.json README.md
   git commit -m "feat: add some-app manifest"
   git push
   ```

3. 打开仓库的 [Actions](https://github.com/kangsiye/my-scoop-bucket/actions) 页面，确认新提交的 `Tests` 工作流通过。如果通过 Pull Request 提交，先处理 `Pull Requests` 机器人报告的检查项，再推送修复并在 PR 评论 `/verify` 重新检查。
4. 推送成功后刷新本机 bucket，并确认 Scoop 能识别新清单。只有这一步之后，新软件才会进入本机 Scoop 的索引：

   ```powershell
   scoop update
   scoop info my-scoop-bucket/some-app
   scoop install my-scoop-bucket/some-app
   ```

后续版本更新由 `Excavator` 工作流定期检查。它是修改仓库中的清单并提交，不会自动升级你电脑上已经安装的软件；本机仍用 `scoop update` 刷新索引，再用 `scoop update some-app` 更新已安装软件。

## GitHub Actions 工作流的作用

工作流文件位于 [`.github/workflows`](.github/workflows)。`Tests`、`Excavator` 等名称会显示在 Actions 页面；标记为 `workflow_dispatch` 的工作流也可以在页面点击 **Run workflow** 手动运行。

| 文件 | 工作流名称 | 触发条件 | 主要作用 |
| --- | --- | --- | --- |
| [`ci.yml`](.github/workflows/ci.yml) | `Tests` | 推送到 `master`/`main`、Pull Request、手动触发 | 在 Windows PowerShell 和 PowerShell 7 中运行 Scoop bucket 测试，检查文件规范、JSON 格式和清单 schema；只报告结果，不发布软件或提交更新。 |
| [`excavator.yml`](.github/workflows/excavator.yml) | `Excavator` | 每 4 小时定时运行（UTC 时间的 `20 */4 * * *`）、手动触发 | 调用 `auto-pr` 和 `checkver -Update` 检查全部清单；上游有新版本时按 `autoupdate` 改写版本、URL 和哈希，并把改动提交、推送到 `master`。 |
| [`issues.yml`](.github/workflows/issues.yml) | `Issues` | Issue 新建，或已有 Issue 被添加标签（工作流只处理带 `verify` 的标签事件） | 识别 Scoop 格式的故障报告：哈希校验失败时自动检查并创建/更新修复 PR；下载失败时诊断 URL 并评论；解压失败时给出对应工具的建议。 |
| [`issue_comment.yml`](.github/workflows/issue_comment.yml) | `Commented Pull Request` | 新建 Issue/PR 评论 | 仅在 PR 评论以 `/verify` 开头时，重新执行该 PR 的清单检查并更新结果评论和标签；普通评论由 Action 端直接忽略。 |
| [`pull_request.yml`](.github/workflows/pull_request.yml) | `Pull Requests` | Pull Request 打开（`opened`） | 检查 PR 中改动的 `bucket/*.json`：Lint/格式、`description` 与 `license`、下载哈希、`checkver`、`autoupdate` 及其哈希提取；随后评论检查结果并添加 `review-needed` 或 `manifest-fix-needed` 标签。不会自动合并 PR。 |

### Tests（持续集成）

`ci.yml` 包含两个并行任务：`WindowsPowerShell` 使用 Windows PowerShell，`PowerShell` 使用 `pwsh`。它们检出当前 bucket 和上游 Scoop，运行 `bin/test.ps1`，覆盖 JSON 语法、文件编码/换行/行尾空白、PowerShell 脚本语法，以及 Scoop 官方 schema 对清单的校验。它确保提交至少没有格式和结构错误，但**不会**代替 PR 机器人的下载哈希、`checkver` 和 `autoupdate` 实测。推送后的绿色勾或 README 顶部的 `Tests` 徽章就是它的结果。

### Excavator（自动更新）

`excavator.yml` 在 `windows-latest` 上检出 `master`，以 `ScoopInstaller/GithubActions@main` 调用 `auto-pr.ps1`（内部使用各清单的 `checkver` 和 `autoupdate`），并传入 `SKIP_UPDATED=1` 隐藏已是最新版本的普通日志。只有存在更新且改写了清单时，机器人才提交并推送；提交会显示为 `github-actions[bot]`。需要自动推送时仓库工作流令牌必须有写权限；如果上游规则失效或资产名称改变，运行会报错或没有产生预期提交，此时应查看该次运行日志并手动修复清单。

### Issues（故障报告分诊）

`issues.yml` 在 Issue 打开或被标记时启动，但任务条件限定为新开 Issue 或添加 `verify` 标签；Action 还会进一步要求 Issue 标题符合 Scoop 问题格式，并能解析出清单名、版本和问题类型。目前自动处理的主要是：

- **Hash check failed**：运行 `checkhashes` 校验清单。若哈希确实不对，会添加标签并创建（或复用）标题形如 `<清单>@<版本>: Fix hash` 的 PR；若不是哈希问题，则评论可能原因并关闭 Issue。
- **Download failed**：逐个测试清单中的下载 URL，把结果和可能原因评论到 Issue，并添加相应标签。
- **Decompression/Extraction error**：根据正文中出现的 7zip、MSI、Inno Setup、WiX 等线索评论对应的排查建议。

普通的 package request、功能建议或不带上述故障标题的 Issue 不会被它自动修复。需要重新运行分诊时，在 Issue 上添加 `verify` 标签。

### Pull Requests 与 `/verify`（清单审查）

`pull_request.yml` 在 PR 创建时运行 PR 检查；它只关注 `bucket/*.json` 的改动。机器人会评论每个清单的各项检查结果，并给 PR 加上 `review-needed`（通过）或 `manifest-fix-needed`（需要修复）标签；它不会代替人工审查，也不会自动合并。PR 后续追加提交不会自动再次触发 `opened`，因此在修复并推送后，需要在 PR 评论一条以 `/verify` 开头的内容，由 `issue_comment.yml` 重新检查。检查通过只表示自动化通过，最终仍需维护者审查合并。

### Actions 权限与注意事项

- 工作流使用 GitHub 自动提供的 `GITHUB_TOKEN`，仓库中没有保存个人访问令牌。为了让 `Excavator` 提交更新、让 Issue/PR 机器人评论、打标签或创建修复 PR，本仓库的默认工作流权限已设为 **Read and write**。`can_approve_pull_request_reviews` 保持关闭。
- `Tests` 的设计目的只是校验；`Excavator` 会修改并推送清单；`Issues` 与 PR 处理流程会写评论/标签/分支或修复 PR。若不需要某项自动化，可在对应 YAML 中删掉触发器并显式设置最小 `permissions`。
- 目前的模板引用 `actions/checkout@main`、`ScoopInstaller/GithubActions@main` 和 `potatoqualitee/psmodulecache@main` 等上游主分支，上游更新会直接生效。如果更看重供应链可复现性，可以把这些引用固定到经审查的完整提交 SHA。
- `pull_request.yml` 使用 `pull_request_target` 并在基础仓库上下文中持有写权限。只应信任经人工审查的清单；不要轻易合并含不明 `pre_install`、`post_install`、`pre_uninstall` 或其他 `script` 的 PR。准备接受外部贡献时，建议先审查并升级为上游推荐的最小权限工作流方案。

## 维护现有清单

`Excavator` 会自动检查更新，也可以手动执行同样的版本检查和更新。在仓库根目录运行：

```powershell
# 检查所有清单的版本
.\bin\checkver.ps1

# 只检查某个清单
.\bin\checkver.ps1 arke
.\bin\checkver.ps1 feishu

# 按 checkver 和 autoupdate 规则自动更新指定清单
.\bin\checkver.ps1 arke -Update
.\bin\checkver.ps1 feishu -Update
```

需要强制重新生成清单时，可使用 `-ForceUpdate`。检查 `git diff` 后，按“更新文档、提交并发布”的步骤提交。新增或更新后的清单若包含 `pre_uninstall` 等脚本，也应经过实际安装/卸载测试。`bucket/app-name.json.template` 只是新增清单时的模板，Scoop 不会把它当作软件。

更多清单字段和规则可参考 [Scoop App Manifests Wiki](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests) 和官方 [BucketTemplate](https://github.com/ScoopInstaller/BucketTemplate)。

## 许可

本仓库的模板和脚本沿用 [LICENSE](LICENSE) 中的 Unlicense。仓库列出的软件归各自权利人所有，适用各自的许可条款；例如 Arke 使用 `AGPL-3.0-only`，飞书使用其专有许可。
