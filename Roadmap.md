# Roadmap

Built means merged to `main` and covered by tests.

## Built

- **Nine ecosystems**: npm, PyPI, crates.io, Go, JSR, RubyGems, NuGet,
  Maven/AndroidX, and Composer, each with an honest `not_checked` list.
- **Commands**: `npm`/`pypi`/`crates`/`go`/`jsr`/`gem`/`nuget`/`maven`/
  `composer`, `audit`, `lock`, `watch`, `tree`, `plan`, `inspect`, `diff`,
  `sbom`, `guard`, `hook`, `mcp`, `workflows`, and `mcp-config`; `audit`
  also emits SARIF 2.1.0.
- **Lockfiles**: npm v2/v3, pnpm, yarn (classic and Berry), bun, Deno,
  requirements, Pipfile.lock, Poetry, uv, Cargo.lock, go.mod, Gemfile.lock,
  NuGet lock and packages.config, Composer, and gradle.lockfile.
- **Release transitions**: dormant-then-published (INFO), install-script changes
  (WARN/HIGH), added dependencies, publisher changes with full
  per-release history where the registry exposes it, release bursts (INFO), repository changes (INFO), and dropped
  provenance (WARN).
- **Archive inspection**: checksum verification, Sigstore verification for npm
  (offline), 16 text rules, release diffs, bounded decompression, and partial
  scan disclosure.
- **Dependency intelligence**: npm lockfile graphs and dependency paths;
  packument-only npm range resolution with conflict, cycle, and unresolved
  reporting.
- **Exploit and repository intelligence**: EPSS scores, CISA KEV listings,
  OpenSSF Scorecard, SPDX-normalised licenses, and `.depvet.toml` install
  policy thresholds.
- **Trust output**: SARIF 2.1.0 and CycloneDX 1.5/SPDX 2.3; differential
  publisher, provenance, dependency, integrity, and advisory analysis.
- **Outbound URL policy**: ecosystem allowlists, private/transition IP
  rejection, bounded redirects, DNS answer filtering, and gated dev overrides.
- **Typosquat regression set**: 56 cases with measured precision/recall floors
  and exact documented-attack targets.
- **Agent tools**: `guard`, a Claude Code PreToolUse hook with install/uninstall,
  and a stdio MCP server.
- **Reliability**: retries with backoff, a five-minute advisory TTL, a 24-hour
  stale cap with disclosure, and a 3-OS test matrix.

## Next

1. Cryptographic provenance for ecosystems beyond npm, and source-commit checks.
2. A `tree pom.xml` project resolver (a single Maven coordinate is already resolved by `plan maven`).
3. `plan` for ecosystems beyond npm, and full npm hoisting semantics.

## Not planned

- A risk score. Scores hide evidence.
- Executing package code to learn what it does.
- Sending package names to anything but the public registries and OSV.
