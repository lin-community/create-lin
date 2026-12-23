# create-lin

零依赖、纯 Lin 的离线项目脚手架 CLI，一键生成 [`web-kit`](https://github.com/lin-community/web-kit)、[`grove`](https://github.com/lin-community/grove)、[`db`](https://github.com/lin-community/db)、[`orm`](https://github.com/lin-community/orm)、全栈 Vue 3 + TypeScript + Vite 以及 `grove.desktop` + `grove-webview` 桌面应用骨架。

## 构建与运行

需要 [Lin](https://github.com/linlang-dev/lin) `>= 0.20.0`（已在 `Lin 0.20.2` 验证）：

```bash
lin build .
lin run . -- presets
```

> 为兼容 `Lin 0.20.2`，当前使用标准可执行配置 `entry = "src"` + `src/main.lin`；待 `Lin 0.21.0` 发布后补充 `[[bin]]` 支持 `lin install` 全局安装。

## CLI 命令

```text
create-lin new <name> [--preset api|crud|fullstack|desktop] [--db memory|mysql|postgres] [--dir <path>] [--force]
create-lin presets
create-lin doctor
create-lin --version | --help
```

### 内置模板预设

| 预设 | 技术栈 | 说明 |
|---|---|---|
| `api` | `web-kit`（别名 `web_kit`）+ `grove`（`>=0.3.2`） | 包含 `/healthz`、`/openapi.json`、`/docs`、`RouteModule`/`RouteHandler`、`trustProxyHeaders: false`、零端口 `TestClient` 单测、双系统 `ci.yml` 与 `.env.example` |
| `crud` | `api` + `db` + `orm` | 新增 `WithTx` 事务示例与 `sql/001_init.sql` / `sql/items.sql`（按 `--db memory\|mysql\|postgres` 切换） |
| `fullstack` | `crud` + `StaticSpa` | 极简 Vue 3 + TS + Vite 前端壳，内置 Lin Cyan Editorial 主题变量（`#0EA5E9` / `#06B6D4`） |
| `desktop` | `grove.desktop` + `grove-webview` | 框架无关的 `window.__lin.invoke(cmd, args)` 桥接层、Vue 3 + TS + Vite 壳与 10 行 React 接入示例 |

## 核心 API

```lin
pub enum Preset { Api; Crud; Fullstack; Desktop }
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

在 `Lin 0.20.2`（`aarch64-macos`）下使用 `lin bench . --samples 5 --time 200ms` 实测：

| Benchmark | Median | Mean | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchRenderApiPreset` | `197.1 us` | `194.5 us` | `44.1 KB` | `80` |
| `BenchRenderCrudPreset` | `271.7 us` | `234.1 us` | `54.5 KB` | `112` |
| `BenchScaffoldToTempDir` | `2.0 ms` | `3.3 ms` | `46.2 KB` | `110` |
| `BenchValidateProjectName1k` | `1.2 ms` | `1.3 ms` | `58.2 KB` | `745` |

*说明*：`BenchValidateProjectName1k` 每 8 次轮转 5 个合法样本与 3 个非法样本；非法输入会分配结构化的 `ScaffoldError` 诊断消息。

## 已知限制

- V1 为纯命令行非交互生成（后续可按需接入 `grove.cli` 交互向导）。
- `create-lin` 是独立应用工具仓，不作为其他库仓的依赖。
- `[[bin]]` 全局安装（`lin install`）需等待 `Lin 0.21.0`。
- 生成的 `fullstack` / `desktop` 前端模板需在本地使用 Node.js / Vite 构建 `frontend/dist`。

## 许可证

Apache-2.0
