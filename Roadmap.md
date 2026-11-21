# Roadmap

Built means merged to `main` and covered by tests.

## Built

- **Nine ecosystems**: npm, PyPI, crates.io, Go, JSR, RubyGems, NuGet,
  Maven/AndroidX, and Composer, each with an honest `not_checked` list.
- **Commands**: `npm`/`pypi`/`crates`/`go`/`jsr`/`gem`/`nuget`/`maven`/
  `composer`, `audit`, `lock`, `watch`, `inspect`, `diff`, `guard`, `hook`,
  and `mcp`.
- **Lockfiles**: npm v2/v3, pnpm, yarn (classic and Berry), bun, Deno,
  requirements, Pipfile.lock, Poetry, uv, Cargo.lock, go.mod, Gemfile.lock,
  NuGet lock and packages.config, Composer, and gradle.lockfile.
- **Release transitions**: dormant-then-published (INFO), install-script changes
  (WARN/HIGH), added dependencies, publisher changes, release bursts (INFO),
  repository changes (INFO), and dropped provenance (WARN).
- **Archive inspection**: checksum verification, Sigstore verification for npm
  (offline), 16 text rules, release diffs, bounded decompression, and partial
  scan disclosure.
- **Agent tools**: `guard`, a Claude Code PreToolUse hook with install/uninstall,
  and a stdio MCP server.
- **Reliability**: retries with backoff, a five-minute advisory TTL, a 24-hour
  stale cap with disclosure, and a 3-OS test matrix.

## Next

1. Cryptographic provenance for ecosystems beyond npm, and source-commit checks.
2. SARIF and SBOM output for CI consumers.
3. Publisher history beyond the immediately previous release.
4. More ecosystem lockfiles (a Maven tree format where one exists).

## Not planned

- A risk score. Scores hide evidence.
- Executing package code to learn what it does.
- Sending package names to anything but the public registries and OSV.
