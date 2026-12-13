# Roadmap

Built means merged to `main`, tested, and documented.

## Built

- **Ten ecosystems**: npm, PyPI, crates.io, Go, JSR, RubyGems, NuGet,
  Maven/AndroidX, Composer, and Pub (Dart/Flutter), each with an honest
  `not_checked` list.
- **28 commands**: ten package checks (`npm`, `pypi`, `crates`, `go`, `jsr`,
  `gem`, `nuget`, `maven`, `composer`, `pub`), `audit`, `lock`, `watch`, `tree`,
  `plan`, `fix`, `inspect`, `diff`, `sbom`, `guard`, `hook`, `mcp`, `workflows`,
  `mcp-config`, `cache`, `completions`, `man`, and `update`; `audit` also emits
  SARIF.
- **Trees**: resolved graphs from eight lockfile formats; npm plan from
  packuments; Maven plan from POMs or a local `pom.xml`; Maven trees from
  `mvn dependency:tree`; 18 lockfile formats in total.
- **Release intelligence**: EPSS, CISA KEV, OpenSSF Scorecard, SPDX license
  normalisation, publisher history across every release the registry names.
- **Archive inspection**: checksum verification, offline Sigstore verification
  for npm, source rules, release diffs, bounded decompression, partial-scan
  disclosure.
- **Automation**: GitHub Actions workflow scan, MCP/agent config scan, Claude
  Code hook, MCP server, reusable PR action, and one sticky pull-request comment
  that updates in place with the new-since-base report.
- **Output**: human, JSON with confidence, SARIF 2.1.0, CycloneDX 1.5, SPDX 2.3.
- **Adoption**: `--write-baseline` / `--baseline` so an existing repository can
  start from its current findings, and `fix` with `--apply` to act on a verdict
  without rewriting lockfiles by hand.
- **Reliability**: retries with backoff, deliberate cache TTLs, a five-minute
  advisory TTL with a stale cap, a 3-OS test matrix, and a self-auditing CI job.

## Next

1. Reachability from an import graph (Rust and npm first), so an advisory whose
   code is never imported is reported as such instead of as a warning.
2. Publisher identity for ecosystems that do not expose it per release. npm and
   crates.io already have complete history.

## Not planned

- A risk score. Scores hide evidence.
- Executing package code to learn what it does.
- Sending package names anywhere except the public registries, advisory
  services, and the opt-outable update check.
- A YAML engine inside the workflow scanner. It is a first pass; zizmor and
  actionlint remain the deeper tools.
