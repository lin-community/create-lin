# create-lin

Zero-dependency, pure-Lin offline CLI project scaffolder for [`web-kit`](https://github.com/lin-community/web-kit), [`grove`](https://github.com/lin-community/grove), [`db`](https://github.com/lin-community/db), [`orm`](https://github.com/lin-community/orm), fullstack Vue 3 + TypeScript + Vite, and `grove.desktop` + `grove-webview` projects.

## Installation & Build

Requires [Lin](https://github.com/linlang-dev/lin) `>= 0.20.0` (verified on `Lin 0.20.2`):

```bash
lin build .
lin run . -- presets
```

> Uses standard executable manifest `entry = "src"` + `src/main.lin` for `Lin 0.20.2` compatibility (`[[bin]]` will be added once `Lin 0.21.0` lands for `lin install`).

## CLI Usage

```text
create-lin new <name> [--preset api|crud|fullstack|desktop] [--db memory|mysql|postgres] [--dir <path>] [--force]
create-lin presets
create-lin doctor
create-lin --version | --help
```

### Presets

| Preset | Stack | Notes |
|---|---|---|
| `api` | `web-kit` (`web_kit`) + `grove` (`>=0.3.2`) | `/healthz`, `/openapi.json`, `/docs`, `RouteModule`/`RouteHandler`, `trustProxyHeaders: false`, zero-port `TestClient` tests, 2-OS `ci.yml`, `.env.example` |
| `crud` | `api` + `db` + `orm` | `WithTx` sample repo, `sql/001_init.sql` & `sql/items.sql` switched by `--db memory\|mysql\|postgres` |
| `fullstack` | `crud` + `StaticSpa` | Minimal Vue 3 + TS + Vite shell using Lin Cyan Editorial tokens (`#0EA5E9` / `#06B6D4`) |
| `desktop` | `grove.desktop` + `grove-webview` | Framework-agnostic `window.__lin.invoke(cmd, args)` bridge, Vue 3 + TS + Vite shell, React 10-line note |

## Library API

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

## Security Guarantees

- Strict project name validation matching `^[a-z0-9][a-z0-9_-]{0,63}$`.
- Rejects `..`, `.`, empty segments, drive prefixes, backslashes (`\`), NUL (`\0`), and control bytes in `targetDir` and every `GeneratedFile.relPath`.
- Fails closed with `ScaffoldErrorKind.DirNotEmpty` when the target directory is non-empty and `--force` is not set.
- Generated `api`/`crud`/`fullstack` templates default to `BootSecurityOptions.trustProxyHeaders = false` and fail closed if `JWT_SECRET` is missing in `prod` mode.
- Zero hardcoded secrets or passwords in generated templates (all credentials live as placeholders in `.env.example`).
- 100% offline `.rodata` templates; zero network calls, zero `unsafe`, zero FFI.

## Performance Baselines

Measured with `lin bench . --samples 5 --time 200ms` on `Lin 0.20.2` (`aarch64-macos`):

| Benchmark | Median | Mean | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchRenderApiPreset` | `197.1 us` | `194.5 us` | `44.1 KB` | `80` |
| `BenchRenderCrudPreset` | `271.7 us` | `234.1 us` | `54.5 KB` | `112` |
| `BenchScaffoldToTempDir` | `2.0 ms` | `3.3 ms` | `46.2 KB` | `110` |
| `BenchValidateProjectName1k` | `1.2 ms` | `1.3 ms` | `58.2 KB` | `745` |

*Note*: `BenchValidateProjectName1k` rotates 5 valid and 3 invalid samples per 8 calls; invalid inputs allocate structured diagnostic messages inside `ScaffoldError`.

## Known Limitations

- V1 is a non-interactive CLI generator (interactive wizard integration via `grove.cli` is planned later).
- `create-lin` is an application tool repository and is not intended to be consumed as a library dependency by other packages.
- `[[bin]]` global installation (`lin install`) awaits `Lin 0.21.0`.
- Generated `fullstack` / `desktop` frontend shells expect Node.js / Vite locally for building `frontend/dist`.

## License

Apache-2.0
