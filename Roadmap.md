# Roadmap

Built means merged to `main` and covered by tests.

## Built

- `dep-vet npm <name>[@version]` — registry metadata, install scripts,
  typosquat, freshness, publisher, deprecation, repository.
- OSV advisories for the exact version, hydrated per advisory, capped at 25.
- Offline SQLite cache with 24h TTL and stale fallback on network/5xx only.
- `dep-vet lock package-lock.json --base <ref>` — audit newly added
  dependencies against a git revision.
- `--json` for both commands, with `verdict` and `exit_code` included.
- Hermetic test suite: the end-to-end tests pass in a network namespace with
  only loopback.

## Next

1. **GitHub Action** wrapping `lock` with a sticky PR comment, so a reviewer
   reads one comment instead of job logs.
2. **Popular-name list from download counts** instead of the curated seed, which
   is the current limit on typosquat accuracy.
3. **Parallel fetches** for lockfile audits. A PR adding 50 dependencies is
   currently 50 sequential audits on a cold cache.
4. **`.depvet.toml` allowlists**, with a reason required per entry.

## Designed, not started

- **PyPI, crates.io, Go.** `Ecosystem` enum, `PackageSource` trait, and a
  per-ecosystem `Profile` so a signal that does not exist is reported as not
  checked. See `docs/superpowers/specs/2026-11-21-multi-ecosystem-design.md`.
- **Tree-wide advisories**: cover the installed graph, not just the package or
  the diff.
- **Prebuilt binaries** via `cargo-dist`, plus a shell installer.
- **Non-npm lockfiles**: `yarn.lock`, `pnpm-lock.yaml`, `bun.lock`.

## Not planned

- A hosted service, accounts, or telemetry.
- A risk score.
- An LLM in the verdict.
- Replacing Dependabot. dep-vet answers a different question at a different
  moment.
