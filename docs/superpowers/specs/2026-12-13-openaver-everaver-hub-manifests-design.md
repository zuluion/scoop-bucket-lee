# OpenAver / EverAver HUB Scoop Manifest 设计

日期：2026-12-13
范围：新增 `bucket/openaver.json`、`bucket/everaver-hub.json` 两个 manifest，不修改其他文件。

## 目标

把两个 JavSP 的替代工具放进本 bucket，作为备用安装来源；不改变现有 JavSP 用法。

## 非目标

- 不做 JavSP 的替换或联动
- 不在 bucket 内加入 WebView2、ffmpeg 等运行时依赖
- 不处理 EverAver HUB 自带的 Android APK / 浏览器扩展（随包保留，不做快捷方式）

## 已确认事实

| 项 | OpenAver | EverAver HUB |
|---|---|---|
| 最新版本 | v0.19.16 (2026-12-08) | 1.0.48.1 |
| 许可 | MIT | 未声明（freeware） |
| 下载 | GitHub Releases `OpenAver-v<ver>-Windows-x64.zip` | `everaver.app/download/EverAverHUB-<ver>-win64.zip` |
| 版本检测 | `checkver: github` | `version.json` 的 `$.version` |
| 压缩包结构 | 顶层 `OpenAver/` | 平铺 |
| 启动 | `OpenAver.bat`（自带 pythonw + 浏览器） | `EverAverHUB.exe`（本地 8760 端口 + 浏览器） |
| 数据目录 | `app\output`（源码确认） | `data`（实测确认，按 exe 所在目录解析，与启动 cwd 无关） |
| 其他写入 | 日志在 `%USERPROFILE%\OpenAver\logs` | 无（仅 exe 同级 `EAHUB.version`） |
| 运行时依赖 | Edge WebView2 Runtime | 无 |

## 方案

采用“版本化 zip + persist 数据目录”的标准 Scoop 写法，两个 manifest 结构一致：

- `architecture.64bit.url` + sha256（已实际下载计算）
- `extract_dir`：OpenAver 用 `OpenAver`；HUB 不需要
- `persist`：OpenAver `app\output`；HUB `data`
- `bin`：OpenAver 用 `OpenAver.bat`；HUB 用 `EverAverHUB.exe`
- `shortcuts`：各加一个开始菜单项
- `checkver` / `autoupdate`：按上表
- OpenAver 加 `notes` 说明 WebView2 依赖
- HUB 的 `license` 留空（不臆造）

## 已知取舍

- HUB 启动时会提示新版本，若用户在应用内升级会覆盖 Scoop 管理的 exe；manifest 不阻止该行为，接受此风险。
- HUB 的 `data` 含 `hub.db-wal/shm`，persist 整个目录即可，无需细分。
- 两者都是“启动后开浏览器”的 GUI 应用，`bin` shim 只是为了命令行可启动。

## 验证

1. `scoop install` 前用 `scoop checkver` 或本地 JSON 校验语法
2. 用 `json.tool` 校验两个文件
3. 用 `scoop install ./bucket/...` 实装（如环境允许）后确认 `current` 链接与 persist
