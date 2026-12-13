<!-- markframe:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/hero.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/hero-light.svg"/><img src="./brand/readme/hero.svg" width="100%" alt="env -- Struct-tag config, and daemon plumbing."/></picture>
</p>

<p align="center">
  <a href="#documentation"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-documentation.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-documentation-light.svg"/><img src="./brand/readme/nav-documentation.svg" alt="Documentation"/></picture></a>&nbsp;
  <a href="#quick-start"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-quick-start.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-quick-start-light.svg"/><img src="./brand/readme/nav-quick-start.svg" alt="Quick Start"/></picture></a>&nbsp;
  <a href="#highlights"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-highlights.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-highlights-light.svg"/><img src="./brand/readme/nav-highlights.svg" alt="Highlights"/></picture></a>&nbsp;
  <a href="#api-summary"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-api-summary.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-api-summary-light.svg"/><img src="./brand/readme/nav-api-summary.svg" alt="API Summary"/></picture></a>&nbsp;
  <a href="https://pkg.go.dev/github.com/zxdev/env"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-pkg-go-dev.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-pkg-go-dev-light.svg"/><img src="./brand/readme/nav-pkg-go-dev.svg" alt="pkg.go.dev ↗"/></picture></a>
</p>

<p align="center">
  <a href="docs/user-guide.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-config-without-boilerplate.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-config-without-boilerplate-light.svg"/><img src="./brand/readme/card-config-without-boilerplate.svg" width="48.8%" alt="Config Without Boilerplate"/></picture></a>&nbsp;
  <a href="example/main.go"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-graceful-lifecycle-utilities.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-graceful-lifecycle-utilities-light.svg"/><img src="./brand/readme/card-graceful-lifecycle-utilities.svg" width="48.8%" alt="Graceful Lifecycle &amp; Utilities"/></picture></a>
</p>

---
<!-- markframe:end -->

A small, zero-dependency Go package for bootstrapping command-line programs and
long-running services. It populates plain structs from struct tags, environment
variables, and command-line arguments, and bundles the runtime plumbing most
daemons end up rewriting: graceful startup/shutdown, environment paths, file
locks, on-disk persistence, and expiring scratch directories.

Everything is driven by struct tags instead of the `flag` package or a
third-party configuration library, and the whole package has no dependencies
beyond the standard library.

```bash
go get github.com/zxdev/env
```

Requires Go 1.26+.

<!-- markframe:block:env-layers:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/diagram-env-layers.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/diagram-env-layers-light.svg"/><img src="./brand/readme/diagram-env-layers.svg" width="100%" alt="ZXDEV/ENV PACKAGE SURFACE -- CONFIGURATION / DAEMON RUNTIME"/></picture>
</p>
<!-- markframe:block:env-layers:end -->

<!-- markframe:block:sec-docs:start -->
<a id="documentation"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-docs.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-docs-light.svg"/><img src="./brand/readme/section-sec-docs.svg" width="100%" alt="01 -- Documentation"/></picture>
</p>
<!-- markframe:block:sec-docs:end -->

- **[Executive Summary](docs/executive-summary.md)** — what it is, the problems it solves, and when to use it.
- **[User Guide](docs/user-guide.md)** — complete, task-oriented documentation of every feature.
- **[example/main.go](example/main.go)** — a runnable subcommand CLI whose `serve` command drives a graceful service.

<!-- markframe:block:sec-quickstart:start -->
<a id="quick-start"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-quickstart.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-quickstart-light.svg"/><img src="./brand/readme/section-sec-quickstart.svg" width="100%" alt="02 -- Quick Start"/></picture>
</p>
<!-- markframe:block:sec-quickstart:end -->

```go
type params struct {
    Action string `env:"a,order,require" help:"action to perform"`
    Secret string `env:"hidden"          help:"a shared secret"`
    Flag   bool   `default:"on"          help:"a flag setting"`
    Number int    `default:"5"           help:"a number"`
    when   int64  // unexported: never parsed or reported
}

func main() {
    var p params
    path := env.NewEnv(&p) // parse, populate, and log a summary
    _ = path               // *env.Path with Etc/Srv/Var/Tmp
}
```

`env.NewEnv` (an alias for `env.Configure`) parses the tagged struct, prints a
summary log, and returns an `*env.Path` describing the environment's standard
directories. Pass more than one struct to populate several at once. For
configuration precedence, struct tags, flag forms (including naked bools),
subcommands, the graceful lifecycle, and the utilities, see the
[User Guide](docs/user-guide.md).

<!-- markframe:block:sec-highlights:start -->
<a id="highlights"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-highlights.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-highlights-light.svg"/><img src="./brand/readme/section-sec-highlights.svg" width="100%" alt="03 -- Highlights"/></picture>
</p>
<!-- markframe:block:sec-highlights:end -->

- **Struct-tag configuration** — populate `string`, `bool`, `int`/`int64`,
  `uint`/`uint64`, `float32`/`float64`, and derived types (e.g. `time.Duration`)
  from `default:` tags, environment variables, and command-line flags, in a
  defined override order.
- **Flexible flags** — `-name value`, `-name=value`, `-name:value`, naked
  `-flag` for bools, aliases, and ordered positionals; automatic `help` /
  `version` handling.
- **Subcommands** — go-tool style dispatch via `env.Commands`.
- **Graceful lifecycle** — signal-aware startup/shutdown that drives a master
  context and blocks until managed processes report done.
- **Utilities** — directory creation, JSON config loading, single-instance file
  lock, TTL scratch-file expiry, and gob persistence.

<!-- markframe:block:sec-api:start -->
<a id="api-summary"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-api.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-api-light.svg"/><img src="./brand/readme/section-sec-api.svg" width="100%" alt="04 -- API Summary"/></picture>
</p>
<!-- markframe:block:sec-api:end -->

<!-- markframe:block:env-api-table:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/table-env-api-table.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/table-env-api-table-light.svg"/><img src="./brand/readme/table-env-api-table.svg" width="100%" alt="TABLE 1 — EXPORTED SYMBOLS IN GITHUB.COM/ZXDEV/ENV"/></picture>
</p>

<details>
<summary>Copy as Markdown</summary>

| Symbol | Purpose |
| :--- | :--- |
| `env.NewEnv / Configure` | parse & populate tagged structs, return *env.Path |
| `env.Commands` | go-tool style subcommand dispatch |
| `env.Options` | configure Silent / NoHelp / SetENV / NoExit |
| `env.Path` | standard environment directories (Etc / Srv / Var / Tmp) |
| `env.Conf` | JSON config file with default: tag support |
| `env.Dir` | ensure a directory tree exists |
| `env.Lock` | single-instance file lock |
| `env.Expire` | TTL-based scratch-file cleanup (graceful Init) |
| `env.Persist / Map` | gob persistence with optional expiry |
| `env.NewGraceful` | graceful startup/shutdown controller |
| `env.Shutdown` | minimal signal/context shutdown helper |

<sub>TABLE 1 — EXPORTED SYMBOLS IN GITHUB.COM/ZXDEV/ENV</sub>

</details>
<!-- markframe:block:env-api-table:end -->

See the [User Guide](docs/user-guide.md) for details on each.

---

## License

MIT — see [LICENSE](LICENSE).

---

<div align="center">

<sub>Visual modules rendered with [markframe](https://github.com/grassclaw/markframe)</sub>

</div>
