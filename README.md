# create-lin

English | [简体中文](README.zh-CN.md)

Pure-Lin offline CLI project scaffolder powered by [`stdio`](https://github.com/lin-community/stdio) and [`console`](https://github.com/lin-community/console) (automatic `NO_COLOR`/non-TTY adaptation and headless `console.Memory` tests) for [`web-kit`](https://github.com/lin-community/web-kit), [`grove`](https://github.com/lin-community/grove), [`db`](https://github.com/lin-community/db), [`orm`](https://github.com/lin-community/orm), fullstack Vue 3 + TypeScript + Vite, `grove.webview` + `grove-webview`, [`tui`](https://github.com/lin-community/tui), and [`mcp`](https://github.com/lin-community/mcp) + [`json-schema`](https://github.com/lin-community/json-schema) projects.

## Installation & Build

Requires [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`:

```bash
# Install globally via [[bin]] (Lin >= 0.22.0)
lin install lin-community/create-lin
# Or from a local checkout
lin install --path .

# Or build and run directly
lin build .
lin run . -- presets
```

> Release `0.3.8` adopts `lin-community/stdio >=0.1.0` and `lin-community/console >=0.1.0` in the CLI (`RunCliWithConsole`, automatic `NO_COLOR`/non-TTY adaptation, and headless `console.Memory` E2E/race tests), migrates generated `frontend/package.json` to `std.json.Encoder`, syncs `VERSION = "0.3.8"`, and adds `--opt speed` CI coverage. Release `0.3.5` aligns the package to `lin = ">=0.22.0"`, updates CRUD templates to `mysql`/`postgres.OpenDatabase`, and caches `lastParent` in `WriteProject`. Release `0.3.4` switched generated CI templates and `RECOMMENDED_LIN_VERSION` to `Lin 0.21.1`, bumped `grove` template floor to `>=0.6.1`, formatted all 6 rendered presets cleanly for `lin fmt --check`, and restored `import create_lin` in `examples/basic.lin`. Release `0.3.3` aligns scaffold template default dependency floors to `grove >=0.6.0`, `grove-webview >=0.4.1`, `web-kit >=0.2.2`, `db >=0.1.3`, and `orm >=0.1.3`. Release `0.3.2` keeps `--preset desktop` unchanged while migrating the generated desktop template from `grove.desktop` / `DesktopApp` to `grove.webview` / `WebViewApp` (`grove >=0.4.3`, `grove-webview >=0.3.0`). Release `0.3.1` adds `~/.lin/bin/lin` fallback and non-zero exit codes for `doctor` when `lin` is missing or outdated, prints a `--dir <path>` hint when `new <name>` contains `/` or `\`, and bumps template constraints to `grove >=0.4.2`, `web-kit >=0.2.0`, and `grove-webview >=0.2.0`. Release `0.3.0` added `[[bin]]` (`name = "create-lin"`, `entry = "src"`) for `lin install` global installation.

## CLI Usage

```text
create-lin new <name> [--preset api|crud|fullstack|desktop|tui|mcp] [--db memory|mysql|postgres] [--dir <path>] [--force]
create-lin presets
create-lin doctor
create-lin --version | --help
```

`create-lin doctor` probes `lin --version` safely via `std.process.Command` argv arrays (zero shell interpolation), checks `LIN_HOME`, falls back to `~/.lin/bin/lin` (`%USERPROFILE%\.lin\bin\lin.exe` on Windows) when `LIN_HOME` is unset and `PATH` misses, reports the recommended minimum Lin version, degrades gracefully with structured diagnostics when `lin` is absent, and exits with status `1` when `lin` is missing, outdated, or temp storage is unavailable.

### Presets

| Preset | Stack | Notes |
|---|---|---|
| `api` | `web-kit` (`>=0.2.2`) + `grove` (`>=0.6.0`) | `/healthz`, `/openapi.json`, `/docs`, `RouteModule`/`RouteHandler`, `trustProxyHeaders: false`, zero-port `TestClient` tests, 2-OS `ci.yml`, `.env.example` |
| `crud` | `api` + `db` (`>=0.1.3`) + `orm` (`>=0.1.3`) | `WithTx` sample repo, `sql/001_init.sql` & `sql/items.sql` switched by `--db memory\|mysql\|postgres` |
| `fullstack` | `crud` + `StaticSpa` | Minimal Vue 3 + TS + Vite shell using Lin Cyan Editorial tokens (`#0EA5E9` / `#06B6D4`) |
| `desktop` | `grove.webview` (`>=0.6.0`) + `grove-webview` (`>=0.4.1`) | Framework-agnostic `window.__lin.invoke(cmd, args)` bridge, `WebViewApp` shell, Vue 3 + TS + Vite, React 10-line note |
| `tui` | `tui` (`>=0.1.0`) | Elm `Model`/`Msg`/`Update`/`View` skeleton, Lin Cyan Editorial (`#0EA5E9` / `#06B6D4`), `NO_COLOR`, headless `MockTerminal` tests |
| `mcp` | `mcp` (`>=0.1.0`) + `json-schema` (`json_schema`) | `stdio` JSON-RPC 2.0 server (`mcp.ServeStdio`), schema-guarded `echo` tool, headless handshake tests |

## Library API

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

## Security Guarantees

- Strict project name validation matching `^[a-z0-9][a-z0-9_-]{0,63}$`.
- Rejects `..`, `.`, empty segments, drive prefixes, backslashes (`\`), NUL (`\0`), and control bytes in `targetDir` and every `GeneratedFile.relPath`.
- Fails closed with `ScaffoldErrorKind.DirNotEmpty` when the target directory is non-empty and `--force` is not set.
- Generated `api`/`crud`/`fullstack` templates default to `BootSecurityOptions.trustProxyHeaders = false` and fail closed if `JWT_SECRET` is missing in `prod` mode.
- Zero hardcoded secrets or passwords in generated templates (all credentials live as placeholders in `.env.example`).
- 100% offline `.rodata` templates; zero network calls, zero `unsafe`, zero FFI.

## Performance Baselines

Measured with `lin bench --opt speed --time 100ms --samples 3 .` on `Lin 0.22.0` (`aarch64-macos`):

| Benchmark | Median | Mean | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchRenderApiPreset` | `10.6 us` | `11.3 us` | `45.3 KB` | `78` |
| `BenchRenderCrudPreset` | `13.9 us` | `14.0 us` | `55.8 KB` | `110` |
| `BenchScaffoldToTempDir` | `341.1 us` | `350.1 us` | `47.4 KB` | `108` |
| `BenchValidateProjectName1k` | `114.4 us` | `114.4 us` | `74.1 KB` | `873` |

*Note*: `BenchValidateProjectName1k` rotates 5 valid and 3 invalid samples per 8 calls; invalid inputs allocate structured diagnostic messages inside `ScaffoldError`.

## Known Limitations

- V1 is a non-interactive CLI generator (interactive wizard integration via `grove.cli` is planned later).
- `create-lin` is an application tool repository and is not intended to be consumed as a library dependency by other packages.
- Generated `fullstack` / `desktop` frontend shells expect Node.js / Vite locally for building `frontend/dist`.

## License

Apache-2.0
