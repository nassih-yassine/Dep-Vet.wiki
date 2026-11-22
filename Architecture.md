# Architecture

One binary, one report shape, one exit-code contract.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/architecture-dark.png">
  <img alt="How dep-vet works: callers reach dep-vet, which queries registries and OSV and returns evidence with a verdict" src="images/architecture.png" width="100%">
</picture>

Diagram made with [stack-diagram](https://github.com/caru-ini/stack-diagram).
`inspect` adds the archive download and Sigstore verification step on top of the
metadata path shown here.

## Commands

```
CLI (clap)
  ├─ <ecosystem> <pkg>       → PackageSpec → Auditor → PackageReport
  ├─ audit <lockfile>        → every package in the tree
  ├─ lock <file> --base      → git show base, diff name@version
  ├─ watch <file>            → re-audit on change (notify, 300ms debounce)
  ├─ inspect <eco> <pkg>     → download, verify, extract, rules
  ├─ diff <eco> <old> <new>  → content + findings diff
  ├─ guard --check -- <cmd>  → intent::parse → audits → guard JSON
  ├─ hook claude             → PreToolUse JSON → child guard → decision
  └─ mcp                     → JSON-RPC stdio tools
```

All package audits converge on `signals::report(meta, downloads, advisories,
now)`; the renderer and exit code are shared.

## Modules

| File | Owns |
|---|---|
| `src/cli.rs` | clap surface |
| `src/model.rs` | `PackageSpec`, `Severity`, `Finding`, `PackageReport`, `Provenance` |
| `src/allowlist.rs` | `.depvet.toml` allowlist and `[inspect]` settings |
| `src/lockfile.rs` | all lockfile formats, flat diff, `git show` access |
| `src/registry.rs` | npm packument, downloads, attestations, repository |
| `src/pypi.rs`, `crates.rs`, `go.rs`, `jsr.rs` | their registries and profiles |
| `src/rubygems.rs`, `nuget.rs`, `maven.rs`, `composer.rs` | their registries |
| `src/osv.rs` | batch IDs, detail fetch, severity, alias dedupe |
| `src/http.rs` | one agent, retries, cache policy, response source |
| `src/cache.rs` | SQLite cache: TTL, stale cap, retention, archive blobs |
| `src/signals.rs` | metadata rules, transitions, typosquat suppression |
| `src/typosquat.rs` | Levenshtein, homoglyphs, per-ecosystem seeds |
| `src/archive/` | bounded in-memory tar.gz/zip/gem extraction |
| `src/rules.rs` | archive text rules, comment stripping, partial-scan disclosure |
| `src/inspect.rs` | archive URLs, checksums, Sigstore, release diff, cache |
| `src/provenance.rs` | offline Sigstore verification for npm |
| `src/intent.rs` | pure install-command parser |
| `src/guard.rs` | guard report and JSON contract |
| `src/hook/` | Claude hook mapping, deadline, settings merge |
| `src/mcp.rs` | newline-delimited JSON-RPC loop and tool schemas |
| `src/report.rs` | human and JSON rendering |
| `src/date.rs` | RFC 3339 parsing, no date crate |
| `src/branding.rs` | banner from `assets/banner.txt` |
| `src/main.rs` | wiring, color, exit codes, tool implementations |

## Decisions worth knowing

**Signals are pure.** `signals.rs` takes metadata, advisories, and `now` in Unix
seconds. No I/O, no clock, no environment.

**Profiles drive honesty.** A signal an ecosystem cannot support produces no
finding and appears in `not_checked`; it never reads as clean.

**Advisory failure is an INFO finding.** "We could not check" must never read as
"nothing found".

**Cache policy is deliberate.** Fresh entries skip the network; transient
failures may use stale data, except 404. Advisory answers are capped at 24 hours
and stale service is disclosed.

**Archive work never executes or writes.** Extraction is in memory under caps;
oversize, entry-cap, and decompression stops are disclosed as findings.

**Agent tools are advisory.** They catch hallucinated names and typosquats, not
a hostile agent, and never inspect transitive dependencies.

**Provenance is presence in audits, verification in `inspect`.** `present` never
means a signature was verified. `inspect npm` verifies offline against the
embedded Sigstore root and states exactly what passed.
