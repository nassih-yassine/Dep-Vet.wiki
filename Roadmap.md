# Roadmap

Built means merged to `main` and covered by tests.

## Built

- `dep-vet npm <name>[@version]` — registry metadata, install scripts,
  typosquat, freshness, publisher, deprecation, repository.
- OSV advisories for the exact version, hydrated per advisory, capped at 25.
- Offline SQLite cache with 24h TTL and stale fallback on network/5xx only.
- `dep-vet lock package-lock.json --base <ref>` — audit newly added
  dependencies against a git revision, four packages at a time.
- `--json` for both commands, with `verdict` and `exit_code` included.
- PyPI: `dep-vet pypi <name>[==version]`, sdist-only build warning, yanked
  releases, PyPI typosquat seed, OSV ecosystem `PyPI`.
- crates.io: `dep-vet crates <name>[@version]`, owner list, publisher check,
  yanked releases, crates typosquat seed, OSV ecosystem `crates.io`.
- Go: `dep-vet go <module>[@version]`, deps.dev versions and publish times,
  deprecation, module-path typosquat, OSV ecosystem `Go`; structural signals
  labelled `not checked`.
- GitHub Actions: CI on every push, plus a reusable PR workflow that runs
  `lock` and keeps one sticky comment updated.
- `dep-vet audit package-lock.json`: whole-tree audit, not just the diff.
- Hermetic test suite: the end-to-end tests pass in a network namespace with
  only loopback.

## Next

1. **Download-ranked seed** for `dep-vet npm`; lockfile and audit checks
   already compare against your own dependencies.
2. **`.depvet.toml` allowlists**, with a reason required per entry.

## Designed, not started

- **PyPI, crates.io, Go.** `Ecosystem` enum, `PackageSource` trait, and a
  per-ecosystem `Profile` so a signal that does not exist is reported as not
  checked. The full design is kept locally by the maintainer.
- **Tree-wide advisories**: cover the installed graph, not just the package or
  the diff.
- **Non-npm lockfiles**: `requirements.txt`, `Cargo.lock`, `go.mod`,
  `yarn.lock`, `pnpm-lock.yaml`, `bun.lock`.

## Not planned

- A hosted service, accounts, or telemetry.
- A risk score.
- An LLM in the verdict.
- Replacing Dependabot. dep-vet answers a different question at a different
  moment.
