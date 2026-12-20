# setup-maraca

Official GitHub Action for [**maraca**](https://github.com/apenugon/maraca) and [**maraca.dev**](https://maraca.dev) — install `maraca` + the Rattle compiler + AnTT proof assistant in seconds with **zero Bazel, zero Homebrew, and automatic toolchain caching**, and run `maraca shake` + `maraca audit` on every PR.

> **Unofficial & Research Preview.** `maraca` and `setup-maraca` are community projects not affiliated with Anthropic. Rattle and AnTT are research previews.

## Quick Usage

```yaml
name: Verify Rattle Proofs

on: [push, pull_request]

jobs:
  verify:
    runs-on: ubuntu-latest # or macos-15 (Apple Silicon)
    steps:
      - uses: actions/checkout@v4
      - uses: apenugon/setup-maraca@v1
        with:
          run-shake: true
          run-audit: true
          audit-online: true
```

### Multi-Crate Workspace

```yaml
- uses: apenugon/setup-maraca@v1
  with:
    workspace: true
    run-shake: true
    run-audit: true
    audit-level: used_functional
```

## Inputs

| Input | Default | Description |
|---|---|---|
| `rattle-version` | `0.1.0` | Rattle toolchain version to install |
| `install-toolchain` | `true` | Set `false` if providing your own compiler via `MARACA_RATTLE_DIR` |
| `cache` | `true` | Cache `~/.maraca` toolchains & dependencies across runs |
| `working-directory` | `.` | Project or workspace directory |
| `run-shake` | `false` | Run `maraca shake --brief` automatically |
| `run-audit` | `false` | Run `maraca audit` automatically |
| `audit-level` | `""` | Override `[policy].level` (`strict`, `full_functional`, `used_functional`, `proved`, `permissive`) |
| `audit-online` | `false` | Pass `--online` to verify lockfile provenance against `maraca.dev` |
| `workspace` | `false` | Pass `--workspace` to run across all `[workspace]` members in topological order |

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
