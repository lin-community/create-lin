# create-lin

[English](README.md) | 简体中文

纯 Lin 离线项目脚手架 CLI，基于 [`stdio`](https://github.com/lin-community/stdio) 与 [`console`](https://github.com/lin-community/console)（自动适配 `NO_COLOR`/非 TTY 输出并提供 `console.Memory` 无头单测），一键生成 [`web-kit`](https://github.com/lin-community/web-kit)、[`grove`](https://github.com/lin-community/grove)、[`db`](https://github.com/lin-community/db)、[`orm`](https://github.com/lin-community/orm)、全栈 Vue 3 + TypeScript + Vite、`grove.webview` + `grove-webview` 桌面应用、[`tui`](https://github.com/lin-community/tui) 终端应用以及 [`mcp`](https://github.com/lin-community/mcp) + [`json-schema`](https://github.com/lin-community/json-schema) 服务骨架。

## 构建与运行

需要 [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`：

```bash
# 通过 [[bin]] 全局安装（Lin >= 0.22.0）
lin install lin-community/create-lin
# 或从本地仓库安装
lin install --path .

# 或直接构建运行
lin build .
lin run . -- presets
```

> `0.3.8` 在 CLI 中接入 `lin-community/stdio >=0.1.0` 与 `lin-community/console >=0.1.0`（提供 `RunCliWithConsole`、`NO_COLOR`/非 TTY 自动降级与 `console.Memory` 无头并发单测），将生成的 `frontend/package.json` 迁移至 `std.json.Encoder`，同步 `VERSION = "0.3.8"` 并补齐 `--opt speed` CI 门禁。`0.3.5` 对齐 `lin = ">=0.22.0"`，将 CRUD 模板迁移至 `mysql`/`postgres.OpenDatabase`，并在 `WriteProject` 中缓存 `lastParent`。`0.3.4` 将生成 CI 模板与 `RECOMMENDED_LIN_VERSION` 升至 `Lin 0.21.1`，将 `grove` 模板下限升至 `>=0.6.1`，全量对齐 6 个预设的 `lin fmt --check` 排版规则，并在 `examples/basic.lin` 恢复 `import create_lin`。`0.3.3` 将脚手架模板默认依赖下限对齐至 `grove >=0.6.0`、`grove-webview >=0.4.1`、`web-kit >=0.2.2`、`db >=0.1.3` 与 `orm >=0.1.3`。`0.3.2` 保留 CLI 参数 `--preset desktop`，将生成的桌面模板从 `grove.desktop` / `DesktopApp` 迁至 `grove.webview` / `WebViewApp`（`grove >=0.4.3`、`grove-webview >=0.3.0`）。`0.3.1` 新增 `doctor` 的 `~/.lin/bin/lin` 兜底探测与缺失/过期非零退出码、`new <name>` 含路径分隔符时的 `--dir <path>` 提示，并将模板依赖下限升级至 `grove >=0.4.2`、`web-kit >=0.2.0` 与 `grove-webview >=0.2.0`。`0.3.0` 起已配置 `[[bin]]`（`name = "create-lin"`，`entry = "src"`），支持使用 `lin install` 全局安装。

## CLI 命令

```text
create-lin new <name> [--preset api|crud|fullstack|desktop|tui|mcp] [--db memory|mysql|postgres] [--dir <path>] [--force]
create-lin presets
create-lin doctor
create-lin --version | --help
```

`create-lin doctor` 通过 `std.process.Command` 参数数组安全探测 `lin --version`（零 shell 字符串拼接），检查 `LIN_HOME`，在未设置 `LIN_HOME` 且 `PATH` 未命中时回退探测 `~/.lin/bin/lin`（Windows 为 `%USERPROFILE%\.lin\bin\lin.exe`），输出推荐最低版本提示；当 `lin` 缺失、版本过旧或临时目录不可用时输出结构化诊断并返回退出码 `1`。

### 内置模板预设

| 预设 | 技术栈 | 说明 |
|---|---|---|
| `api` | `web-kit`（`>=0.2.2`）+ `grove`（`>=0.6.0`） | 包含 `/healthz`、`/openapi.json`、`/docs`、`RouteModule`/`RouteHandler`、`trustProxyHeaders: false`、零端口 `TestClient` 单测、双系统 `ci.yml` 与 `.env.example` |
| `crud` | `api` + `db`（`>=0.1.3`）+ `orm`（`>=0.1.3`） | 新增 `WithTx` 事务示例与 `sql/001_init.sql` / `sql/items.sql`（按 `--db memory\|mysql\|postgres` 切换） |
| `fullstack` | `crud` + `StaticSpa` | 极简 Vue 3 + TS + Vite 前端壳，内置 Lin Cyan Editorial 主题变量（`#0EA5E9` / `#06B6D4`） |
| `desktop` | `grove.webview`（`>=0.6.0`）+ `grove-webview`（`>=0.4.1`） | 框架无关的 `window.__lin.invoke(cmd, args)` 桥接层、`WebViewApp` 骨架、Vue 3 + TS + Vite 壳与 10 行 React 接入示例 |
| `tui` | `tui`（`>=0.1.0`） | Elm `Model`/`Msg`/`Update`/`View` 骨架、Lin Cyan Editorial 配色（`#0EA5E9` / `#06B6D4`）、`NO_COLOR` 支持与无头 `MockTerminal` 单测 |
| `mcp` | `mcp`（`>=0.1.0`）+ `json-schema`（别名 `json_schema`） | `stdio` JSON-RPC 2.0 入口（`mcp.ServeStdio`）、带 Schema 校验守卫的 `echo` 工具与无头握手单测 |

## 核心 API

```lin
pub enum Preset { Api; Crud; Fullstack; Desktop; Tui; Mcp }
pub enum DbBackend { Memory; Mysql; Postgres }
pub struct ScaffoldOptions {
	pub name: String
	pub preset: Preset = .Api
	pub db: DbBackend = .Memory
	pub targetDir: String = ""
	pub force: Bool = false
}
pub struct GeneratedFile { pub relPath: String; pub content: String }
pub enum ScaffoldErrorKind { InvalidName; InvalidPath; DirNotEmpty; Io; InvalidConfig }
pub struct ScaffoldError { pub kind: ScaffoldErrorKind; pub message: String }

pub fun ValidateProjectName(name: String) -> Unit ! ScaffoldError
pub fun RenderProjectFiles(opts: ScaffoldOptions) -> List[GeneratedFile] ! ScaffoldError
pub fun WriteProject(opts: ScaffoldOptions) -> List[String] ! ScaffoldError
```

## 安全保障

- 严格校验项目名正则 `^[a-z0-9][a-z0-9_-]{0,63}$`。
- 在 `targetDir` 与每个生成文件 `relPath` 上拦截 `..`、`.`、空路径段、盘符前缀、反斜杠（`\`）、NUL（`\0`）与控制字符。
- 目标目录非空且未指定 `--force` 时 Fail-Closed 返回 `ScaffoldErrorKind.DirNotEmpty`。
- 生成的 `api`/`crud`/`fullstack` 模板默认 `BootSecurityOptions.trustProxyHeaders = false`，并在 `prod` 模式下缺失 `JWT_SECRET` 时 Fail-Closed 拒绝启动。
- 所有模板严禁硬编码密码或密钥，统一输出占位符至 `.env.example`。
- 100% 离线 `.rodata` 模板，零网络请求、零 `unsafe`、零 FFI。

## 性能基准

在 `Lin 0.22.0`（`aarch64-macos`）下使用 `lin bench --opt speed --time 100ms --samples 3 .` 实测：

| Benchmark | Median | Mean | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchRenderApiPreset` | `10.6 us` | `11.3 us` | `45.3 KB` | `78` |
| `BenchRenderCrudPreset` | `13.9 us` | `14.0 us` | `55.8 KB` | `110` |
| `BenchScaffoldToTempDir` | `341.1 us` | `350.1 us` | `47.4 KB` | `108` |
| `BenchValidateProjectName1k` | `114.4 us` | `114.4 us` | `74.1 KB` | `873` |

*说明*：`BenchValidateProjectName1k` 每 8 次轮转 5 个合法样本与 3 个非法样本；非法输入会分配结构化的 `ScaffoldError` 诊断消息。

## 已知限制

- V1 为纯命令行非交互生成（后续可按需接入 `grove.cli` 交互向导）。
- `create-lin` 是独立应用工具仓，不作为其他库仓的依赖。
- 生成的 `fullstack` / `desktop` 前端模板需在本地使用 Node.js / Vite 构建 `frontend/dist`。

## 许可证

Apache-2.0
