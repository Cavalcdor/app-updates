[English](README.md) | 简体中文

# App Updates

[![License](https://img.shields.io/badge/License-MIT-64748B?style=flat-square)](LICENSE)

![Format: JSON](https://img.shields.io/badge/Format-JSON-4B5563?style=flat-square) ![Validation: Python](https://img.shields.io/badge/Validation-Python-3776AB?style=flat-square) ![Installers: Private](https://img.shields.io/badge/Installers-Private-6B7280?style=flat-square)

游戏和工具软件共用的公开更新信息仓库。只发布软件名称、分类、版本和更新说明，不存放安装包、私有源码、题库、联系方式或访问凭据。

## 软件目录

| 类别 | 软件 | 平台 | 通道 | 分发 |
| --- | --- | --- | --- | --- |
| 游戏 | [下一格 / Next Square](apps/next-square/android/stable.json) | Android | 正式版 | 私下分发 |
| 实用工具 | 暂无登记软件 | — | — | — |
| 效率办公 | 暂无登记软件 | — | — | — |
| 学习教育 | 暂无登记软件 | — | — | — |
| 影音图像 | 暂无登记软件 | — | — | — |

其他预设类别：实用工具、效率办公、学习教育、影音图像。按实际需要添加软件，不创建占位产品。

## 固定地址与分类

- 总目录：[`catalog.json`](catalog.json)。软件类别仅在这里维护。
- 下一格 Android 正式版：[`apps/next-square/android/stable.json`](apps/next-square/android/stable.json)。
- 原始 JSON：<https://raw.githubusercontent.com/Cavalcdor/app-updates/main/apps/next-square/android/stable.json>。
- 发布历史：[`apps/next-square/android/stable.history.json`](apps/next-square/android/stable.history.json)。

每款软件固定一个 `app_id`。版本信息路径为 `apps/<app_id>/<platform>/<channel>.json`，不包含分类，改名或调整类别时保留原 ID 与地址。只有真实发布的平台和通道才建立文件。

## 数据格式 v1

`catalog.json` 包含 `schema_version`、`categories` 和 `apps`。每款软件声明唯一 `app_id`、显示名称、类别、简介、维护状态、分发方式及 `targets`（平台与通道）。当前统一为私下分发，`distribution` 固定为 `private`。

维护状态：`active` 正常维护、`maintenance` 仅维护、`discontinued` 停止维护。停止维护时保留目录和版本文件，不以删除文件表示停更。

每份版本 JSON 包含：

| 字段 | 含义 |
| --- | --- |
| `schema_version` | 当前为 `1`；未知格式不能当作已是最新版 |
| `app_id` / `platform` / `channel` | 客户端必须检查三者与自己的配置一致 |
| `enabled` | `false` 时暂停推荐该版本，不删除原地址 |
| `version` | 给用户阅读的版本名称，不用于字符串大小比较 |
| `build_number` | 同一软件、平台、通道内严格递增的正整数 |
| `published_at` | 正式发布日期，`YYYY-MM-DD` |
| `notes` | 纯文本更新说明数组，不含可执行内容 |

新增可选字段时保持 v1 兼容；不改变已有字段的含义。更新说明应包含旧用户升级时需要知道的重要变化，不能只列内部构建编号。

## 版本历史清单

每个已登记的平台和通道配套两份文件：

- `<channel>.json`：供检查更新使用的精简最新版信息，保留已有客户端地址和格式。
- `<channel>.history.json`：相同 `app_id`、`platform`、`channel` 的发布历史，使用 `schema_version: 1` 和 `releases` 数组。

每条历史记录包含 `enabled`、`version`、`build_number`、`published_at`、`notes`。按构建号严格倒序排列，允许编号有间隔，不允许重复。首条记录的五个字段必须与最新版清单完全一致。日期与最新版清单相同，使用 `YYYY-MM-DD`。

下一格历史已从私有 APK 归档核实并回填 32 个不同的 Android 版本，涵盖 v3.20.5–v3.20.15，以及 v3.20.20–v3.20.28、v3.21.0–v3.21.3、v3.22.0–v3.22.3、v3.23.0、v3.24.0–v3.24.2。其中 18 个有 GitHub 私有 Release，14 个属于本地归档构建，包含用于更新测试的 v3.20.22。通用最新版 APK 按包内版本号与构建号去重。每个 APK 均已核对包名、真实版本/构建号与原签名证书。Windows EXE 属于另一平台，不混入 Android 历史。

可选字段 `source` 区分 `private-release`（私有正式 Release）与 `local-archive`（本地归档）；省略时沿用原有 `private-release` 含义。本地归档的 `published_at` 使用该版本源码日志记录的日期，不代表 GitHub 发布日期。更新说明来自已公开元数据、已核实 Release 或对应版本的源码日志，不公开本机路径、安装包地址或签名凭据。

归档的 v3.20.10 是回退构建，实际构建号为 111，晚于 v3.20.11（109）与 v3.20.12（110），因此按构建号排序而非版本名排序。已回退的 v3.20.11 和 v3.20.12 保留记录并设为 `enabled: false`。

`enabled` 用于记录该条目是否撤回；历史条目的 `true` 不代表推荐安装旧版。撤回后保留条目并改为 `false`。撤回最新版时，应同时更新最新版清单和历史首条，不自动回退推荐旧构建。

历史文件上限为 1 MiB，总目录与最新版清单仍保持 64 KiB。历史字段使用明确白名单，防止混入下载地址或访问凭据。公开清单不提供安装包。现有游戏内更新日志仍随安装包提供，增加历史文件不会改变已安装客户端的行为。

## 客户端约定

启动时后台检查，每天最多自动检查一次；用户可关闭自动检查，也能手动检查。网络超时、格式错误或文件不存在不能显示“已是最新版”，更不能阻塞软件使用。

只有身份匹配、`enabled=true` 且 `build_number` 大于当前安装版本时才提示更新。不得自动降级。“稍后”按软件、平台、通道和目标构建号记录，手动检查仍可查看该版本。游戏中或工具运行任务期间延后弹窗。

按钮使用“稍后 / 如何更新”。下一格的更新说明为：

> 请联系发布者获取最新版安装包。
>
> 安装时直接覆盖更新，无需卸载。

安装方式由每款软件自己决定，不把下一格的覆盖安装说明直接套用于其他工具。客户端只读取更新信息，不执行远程代码，不在软件中内置 GitHub 访问令牌。

## 发布流程

1. 在软件自己的私有仓库中完成构建和测试。
2. 上传私有 Release，核对安装包签名、版本及文件校验值。
3. 同一提交中更新 `<channel>.json`，并将相同版本追加到 `<channel>.history.json` 首部，保留旧条目；同一更新目标的 `build_number` 必须递增。
4. 运行 `python3 -m unittest discover -s tests` 和 `python3 scripts/validate.py`；确认没有加入未发布功能、安装包、下载地址或敏感资料。
5. 最后推送本仓库，客户端才会收到新版提示。

有问题的发布将 `enabled` 改为 `false` 暂停推荐；修复后使用更大的构建号发布。较新安装版本不能因服务端撤回而被自动降级。

新软件需增加一条目录记录、对应最新版 JSON 和历史 JSON。已有软件添加平台或测试通道时，增加目标声明及对应文件。不要为每款软件重复创建公开更新仓库。

## 校验

```sh
python3 -m unittest discover -s tests
python3 scripts/validate.py
```

GitHub Actions 会在推送和 Pull Request 时校验格式、身份、目录与文件范围；构建号递增以及安装包是否就绪仍需在发布前核对。本仓库目前只提供版本信息，游戏内检查功能是否已经接入，应以软件自身的发布说明为准。

## 许可与权利范围

本仓库的原创代码、文档和更新元数据采用 [MIT 许可证](LICENSE)。该授权不涵盖目录中所列软件本身、其源码、安装包、题库、美术资源或商标；各软件仍遵循自身的许可与分发规则。
