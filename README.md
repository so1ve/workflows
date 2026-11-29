# so1ve/workflows

A collection of reusable GitHub Actions workflows and actions for Ray's projects.

> Adapted from [sxzz/workflows](https://github.com/sxzz/workflows)

## Features

- Standardized CI/CD workflows for testing, building, and releasing
- Easy integration into any TypeScript, Go, or Rust repository
- Includes custom actions for setup and automation

## Included Workflows

### General & Automation

- **autofix.ci**: Unified multi-language autofix workflow (JS/TS, Go, Rust, or custom commands) in a single job
- **Lock Threads**: Automatically locks closed issues after a period of inactivity

### JavaScript/TypeScript

- **Conventional CI**: Runs typecheck, lint, and tests with configurable Node.js versions
- **Release**: Publishes releases to npm/JSR
- **Release to JSR**: Publishes releases specifically to JSR
- **Release Commit to pkg.pr.new**: Releases any commit as a package to pkg.pr.new
- **Upload code coverage to Codecov**: Uploads code coverage reports to Codecov

### Go

- **Go CI**: Runs gofumpt, go vet, golangci-lint, and tests with configurable Go version

### Rust

- **Rust CI**: Runs rustfmt, clippy, and tests with configurable toolchain
- **Rust Release**: Publishes releases using release-plz

## Usage

To use a workflow, reference it in your project’s `.github/workflows/*.yml`:

```yaml
# Example: Conventional CI
jobs:
  ci:
    uses: so1ve/workflows/.github/workflows/conventional-ci.yml@v2
```

### Custom Rust setup

Rust CI and Rust Release can run arbitrary caller-defined setup steps. Create a [composite action](https://docs.github.com/en/actions/sharing-automations/creating-actions/creating-a-composite-action) in the caller repository, then pass its directory through the `setup` input:

```yaml
jobs:
  ci:
    uses: so1ve/workflows/.github/workflows/rust-ci.yml@v2
    with:
      setup: .github/actions/setup-rust-ci
```

See the example workflow configurations in the [`examples/`](./examples) folder:

### General & Automation

- [autofix.ci](./examples/autofix-ci.yml)
- [Lock Threads](./examples/lock.yml)

### JavaScript/TypeScript

- [Conventional CI](./examples/conventional-ci.yml)
- [Release](./examples/release.yml)
- [Release Commit to pkg.pr.new](./examples/release-commit.yml)
- [Upload code coverage to Codecov](./examples/coverage.yml)

### Go

- [Go CI](./examples/go-ci.yml)

### Rust

- [Rust CI](./examples/rust-ci.yml)
- [Rust Release](./examples/rust-release.yml)

For more details, see the workflow definitions in the [`.github/workflows/`](./.github/workflows) folder.

## Actions

Each setup action supports `checkout: "false"` so multiple toolchains can be combined in a single job without overwriting working tree changes:

- [`setup-go/action.yml`](./setup-go/action.yml): Sets up Go toolchain with module/build cache
- [`setup-js/action.yml`](./setup-js/action.yml): Sets up Node.js and installs dependencies
- [`setup-rust/action.yml`](./setup-rust/action.yml): Sets up Rust toolchain with cargo cache

## License

[MIT](./LICENSE) License © 2025-PRESENT [Ray](https://github.com/so1ve)
