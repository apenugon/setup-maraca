# Setup Maraca (`apenugon/setup-maraca@v1`)

GitHub Action for [maraca](https://github.com/apenugon/maraca) and [maraca.dev](https://maraca.dev) — installs `maraca` + the prebuilt Rattle & AnTT toolchain with zero external dependencies (no Bazel required), caches `~/.maraca`, runs `maraca shake` / `maraca audit`, and publishes verified Seeds via secretless GitHub Actions OIDC.

## Quickstart: Prove & Audit on Every PR

```yaml
name: Verify Rattle Proofs

on: [push, pull_request]

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: apenugon/setup-maraca@v1
        with:
          rattle-version: latest
          run-audit: true
          audit-level: full_spec
          run-shake: true
```

## Secretless OIDC Publish on Tag

Register your repository as a trusted publisher (`maraca trust add <seed> --repo owner/repo --workflow release.yml`), then publish with zero stored API tokens:

```yaml
name: Publish Seed

on:
  push:
    tags: ["v*"]

permissions:
  contents: read
  id-token: write

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: apenugon/setup-maraca@v1
        with:
          run-audit: true
          run-shake: true
          run-publish-oidc: true
```

## Inputs

| Input | Default | Description |
|---|---|---|
| `maraca-version` | `latest` | `maraca` CLI version (e.g. `latest` or `v0.1.16`) |
| `rattle-version` | `latest` | Rattle toolchain version (`latest`, `0.1.0`, `0.1.0-preview.3`) |
| `install-toolchain` | `true` | Download prebuilt Rattle + AnTT toolchain |
| `cache` | `true` | Cache `~/.maraca` & `~/.local/bin/maraca` across CI runs |
| `working-directory` | `.` | Project or workspace directory |
| `run-shake` | `false` | Run `maraca shake --brief` |
| `run-audit` | `false` | Run `maraca audit` |
| `audit-level` | `""` | Override audit level (`strict`, `full_spec`, `full_functional`, `used_functional`, `proved`) |
| `audit-online` | `false` | Verify lockfile provenance against `maraca.dev` |
| `run-publish-oidc` | `false` | Publish via secretless OIDC (`maraca publish --oidc`) |
| `workspace` | `false` | Pass `--workspace` to `shake`, `audit`, and `publish` |
