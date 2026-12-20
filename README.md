# my-scoop-bucket

[![Tests](https://github.com/kangsiye/my-scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/kangsiye/my-scoop-bucket/actions/workflows/ci.yml)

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

## 维护清单

在仓库根目录打开 PowerShell 后，可以用仓库自带脚本检查或更新清单：

```powershell
# 检查所有清单
.\bin\checkver.ps1

# 只检查某个清单
.\bin\checkver.ps1 arke
.\bin\checkver.ps1 feishu

# 按 checkver 和 autoupdate 规则自动更新清单
.\bin\checkver.ps1 arke -Update
```

需要强制重新生成清单时，可使用 `-ForceUpdate`。`bucket/app-name.json.template` 只是新增清单时的模板，Scoop 不会把它当作软件。

[`bucket/arke.json`](bucket/arke.json) 改编自 [Arke 官方 Scoop 清单](https://github.com/Koimsurai/scoop-bucket/blob/main/bucket/arke.json)。

## 许可

本仓库的模板和脚本沿用 [LICENSE](LICENSE) 中的 Unlicense。仓库列出的软件归各自权利人所有，适用各自的许可条款。
