# Architecture

One binary, one report shape, one exit-code contract. npm only, for now.

## Data flow

```
CLI (clap)
  ├─ npm <pkg>            → PackageSpec
  └─ lock <file> --base   → parse lockfile, git show base, diff name@version
                ↓
         Auditor
           ├─ RegistryClient → packument, weekly downloads
           └─ OsvClient      → querybatch IDs, then /v1/vulns/{id} details
                ↓
         signals::report(meta, downloads, advisories, now) → PackageReport
                ↓
         report::render_human / render_json → stdout
                ↓
         exit code: worst severity, or 3 for incomplete checks
```

## Modules

| File | Owns |
|---|---|
| `src/cli.rs` | clap surface |
| `src/model.rs` | `PackageSpec`, `Severity`, `Finding`, `PackageReport`, `LockReport` |
| `src/allowlist.rs` | `.depvet.toml` parsing and finding downgrades |
| `src/lockfile.rs` | `package-lock.json` v2/v3 parsing, flat diff, `git show` access |
| `src/registry.rs` | npm packument fetch + parsing, download counts, repo URL normalization |
| `src/pypi.rs` | PyPI JSON API, version resolution, sdist-only detection, yanked releases |
| `src/crates.rs` | crates.io API, owner list, publisher, yanked releases |
| `src/go.rs` | deps.dev Go module index, versions, publish times, deprecation |
| `src/jsr.rs` | JSR meta/package APIs, repository, archived flag |
| `src/rubygems.rs` | RubyGems versions, timestamps, source URL, yank flag |
| `src/nuget.rs` | NuGet flat container, registration pages, times, deprecation |
| `src/maven.rs` | Maven Central search: versions, timestamps |
| `src/composer.rs` | Packagist p2 versions, maintainers, abandoned flag |
| `src/osv.rs` | advisory IDs, per-advisory detail fetch, severity mapping |
| `src/http.rs` | one agent, 64 MB body limit, cache read/write policy |
| `src/cache.rs` | SQLite cache: TTL, stale fallback |
| `src/archive/` | safe tar.gz/zip/gem extraction, in-memory, capped |
| `src/inspect.rs` | archive URLs, checksums, provenance, release diff |
| `src/rules.rs` | static text rules with id, severity, confidence, file, line |
| `src/signals.rs` | the rules: metadata in, findings out |
| `src/typosquat.rs` | Levenshtein, homoglyph folding, popular-name seed |
| `src/report.rs` | human and JSON rendering |
| `src/date.rs` | RFC 3339 parsing, no date crate |
| `src/branding.rs` | the wordmark, help header |
| `src/main.rs` | wiring, color choice, exit codes |

## Ecosystems and honest absences

`Ecosystem` names the ecosystem in reports and OSV queries instead of a string
literal, and nine variants exist today: npm, PyPI, crates.io, Go, JSR,
RubyGems, NuGet, Maven, and Composer. `Profile` lists which signals an
ecosystem can support. A disabled signal produces no finding, appears as
`not_checked` in the human report and JSON (omitted when everything ran), and
never influences the exit code. A second ecosystem lands with its source; the
`PackageSource` trait is deferred until that second implementation exists.

## Decisions worth knowing

**Signals are pure.** `signals.rs` takes `PackageMeta`, advisories, and `now` as
Unix seconds. No I/O, no clock, no environment. Freshness rules are
deterministic in tests because time is a parameter.

**`audit` and `lock` share one loop.** `audit_packages` in `main.rs` owns the
four-at-a-time batches, per-package validation, and error collection; `lock`
feeds it the diff, `audit` feeds it the whole lockfile with an empty local
typosquat list.

**Two concurrency caps.** Advisory details fetch 8 at a time per package;
lockfile audits run 4 packages at a time. Both batches join before the next
starts, which keeps output order stable and keeps the burst of requests to OSV
and npm predictable.

**The cache policy is deliberate.** Fresh entries skip the network; stale
entries are used only for network errors and 5xx. A `404` never falls back, or a
deleted package would look alive.

**`querybatch` returns IDs only.** OSV's batch endpoint answers with little more
than advisory IDs. Summary, aliases, and severity come from
`GET /v1/vulns/{id}`. Treating the batch as full records shows "advisory without
a summary" for every real advisory. Details are fetched 8 at a time: 25 parallel
requests per package invited rate limiting, and a 429 mid-list turns the rest
into "details unavailable".

**One HTTP client.** Registry and OSV share an agent, a body limit, and a cache.
ureq's default body cap is 10 MB; the client raises it to 64 MB because large
npm packuments exceed it.

**Advisory failure is an INFO finding.** "We could not check" must never read as
"nothing found", and must never turn a clean package into a tool error.

**Automation publishers are excluded.** Trusted publishing reports
`_npmUser.name` as `GitHub Actions`; that is not a maintainer handoff.

## Multi-ecosystem direction

PyPI, crates.io, and Go are designed but not built. The plan is an `Ecosystem`
enum plus a `PackageSource` trait, with per-ecosystem `Profile` flags so a
signal that does not exist is reported as **not checked**, never as clean. Full
design is kept locally by the maintainer, not published.
