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
- GitHub Actions: CI on every push, plus a reusable PR workflow that runs
  `lock` and keeps one sticky comment updated.
- Hermetic test suite: the end-to-end tests pass in a network namespace with
  only loopback.

## Next

1. **Prebuilt binaries** via `cargo-dist`, so the PR workflow stops compiling
   from source and users stop needing a Rust toolchain.
2. **Popular-name list from download counts** instead of the curated seed, which
   is the current limit on typosquat accuracy.
3. **Parallel fetches across packages** in a lockfile audit. Advisory details
   are fetched in parallel now; the packages themselves are still sequential, so
   a PR adding 50 dependencies is 50 cold audits one after another.
4. **`.depvet.toml` allowlists**, with a reason required per entry.

## Designed, not started

- **PyPI, crates.io, Go.** `Ecosystem` enum, `PackageSource` trait, and a
  per-ecosystem `Profile` so a signal that does not exist is reported as not
  checked. The full design is kept locally by the maintainer.
- **Tree-wide advisories**: cover the installed graph, not just the package or
  the diff.
- **Non-npm lockfiles**: `yarn.lock`, `pnpm-lock.yaml`, `bun.lock`.

## Not planned

- A hosted service, accounts, or telemetry.
- A risk score.
- An LLM in the verdict.
- Replacing Dependabot. dep-vet answers a different question at a different
  moment.
