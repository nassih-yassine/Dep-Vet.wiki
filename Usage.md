# Usage

## Check one package

```sh
dep-vet npm express@5.3.0
dep-vet pypi requests==2.31.0
dep-vet crates serde@1.0.229
dep-vet go github.com/gin-gonic/gin@v1.9.1
dep-vet jsr @std/assert@1.0.19
dep-vet gem rack@3.2.9
dep-vet nuget Newtonsoft.Json@13.0.3
dep-vet maven org.slf4j:slf4j-api@2.0.17
dep-vet composer monolog/monolog@3.13.0
dep-vet pub http@1.2.2
```

Add `--json` for machine output. A near `package-lock.json` joins the
typosquat comparison; `--no-local` ignores it. `--no-cache` bypasses the HTTP
cache. `--config path` selects a `.depvet.toml`.

## Audit a tree

```sh
dep-vet audit package-lock.json
dep-vet audit Cargo.lock
dep-vet audit uv.lock
dep-vet audit Gemfile.lock
dep-vet audit maven-tree.txt
```

`audit` checks every installed package and reports the worst verdict. `lock`
checks only packages a change adds:

```sh
dep-vet lock package-lock.json --base origin/main
```

`watch` re-audits on save.

`--jobs N` (or `DEPVET_JOBS`) sets how many packages are audited at once. The
default is the machine's cores capped at 16; the cap is 32, and `0` or a larger
value is exit `3`. The flag wins over the environment. Maven trees stay one
coordinate at a time because Central answers a burst with `403`. A 317-package
cold audit takes 7.5 s at `--jobs 32` and 29.7 s at `--jobs 8` on one measured
machine, which is why 16 is the default.

Supported inputs: `package-lock.json` v2/v3, `bun.lock`, `pnpm-lock.yaml`
(v5/v6/v9), `yarn.lock` (classic/Berry), `deno.lock`, `requirements*.txt` and
`*-requirements.txt`, `Pipfile.lock`, `poetry.lock`, `uv.lock`, `Cargo.lock`,
`go.mod`, `Gemfile.lock`, `packages.lock.json`, `packages.config`,
`composer.lock`, `pubspec.lock`, `gradle.lockfile`,
`buildscript-gradle.lockfile`, `settings-gradle.lockfile`, and
`maven-tree.txt` / `dependency-tree.txt` / `mvn-dependency-tree.txt` from
`mvn dependency:tree -DoutputFile=maven-tree.txt`. That is 18 parser formats
across 21 file names.

Anything that cannot be resolved becomes an incomplete result (exit `3`), not a
silent skip: unpinned pip lines, git/URL sources, a v1 npm lockfile, a malformed
Maven line.

## Resolve a tree before install

```sh
dep-vet plan npm express@5
dep-vet plan maven org.springframework.boot:spring-boot-starter-web@3.2.0
dep-vet plan maven ./pom.xml
dep-vet plan maven ./pom.xml -P native -Dskip.tests=true
dep-vet tree package-lock.json
```

npm ranges resolve from packuments. Maven resolves POMs with parent chains,
child-wins properties, classifiers, exclusions, `dependencyManagement`,
imported BOMs, and nearest-definition mediation. Profiles are evaluated from
`-P`/`--profiles`, `-D`/`--define` system properties, and the OS family; JDK
activation is reported `not checked` rather than guessed. A local `pom.xml`
builds a reactor: a `<parent>` whose `relativePath` exists on disk is read
locally, `<modules>` are walked, and an internal dependency resolves to the
reactor version. Version ranges and `LATEST`/`RELEASE` are reported as
unresolved. `tree` is offline and reads the graph a lockfile already resolved:
`package-lock.json` v2/v3, `Cargo.lock`, `yarn.lock` classic, `composer.lock`,
`poetry.lock`, `uv.lock`, `packages.lock.json`, or `Gemfile.lock`; a format
that records no edges (`go.mod`, `gradle.lockfile`) is refused rather than
guessed.

## Inspect and diff releases

```sh
dep-vet inspect npm lodash@4.17.20
dep-vet inspect pypi flask==2.0.0
dep-vet inspect maven org.slf4j:slf4j-api@2.0.17
dep-vet diff npm lodash@4.17.20 lodash@4.17.21
```

`inspect` downloads the archive, verifies its checksum, extracts in memory, and
scans source text. Nothing is executed or written to disk. `diff` compares two
exact versions by publisher, provenance, declared dependencies, integrity, and
new or resolved advisories.

## Output formats

```sh
dep-vet npm express --json
dep-vet audit package-lock.json --format sarif -o results.sarif
dep-vet sbom package-lock.json --format cyclonedx
dep-vet sbom package-lock.json --format spdx -o sbom.json
```

JSON findings carry `severity` and `confidence`. SARIF is audit-only. The SBOM is
an inventory from lockfile data; missing licenses are `NOASSERTION`, never
invented.

## Private registries

`[[registries]]` in `.depvet.toml` routes a scope or a name prefix to a company
registry:

```toml
[[registries]]
ecosystem = "npm"          # or "pypi"
match = "@acme"            # an npm scope, or a name prefix
url = "https://npm.acme.internal"

[[registries]]
ecosystem = "pypi"
match = "internal-"
url = "https://pypi.acme.internal/simple"
```

Tokens are read only from `~/.config/dep-vet/registries.toml`:

```toml
[[registries]]
ecosystem = "npm"
match = "@acme"
url = "https://npm.acme.internal"
auth = "env:ACME_NPM_TOKEN"
```

A repository file may route but never authenticate; an `auth` there is an
error. `@scope:registry` entries are also discovered from `.npmrc` (yours and
the project's), and pip's own index configuration (`PIP_INDEX_URL`,
`PIP_EXTRA_INDEX_URL`, `pip.conf`) replaces PyPI for Python, with extra indexes
tried in order when a name is missing. A PyPI index is read through its simple
API, so most private mirrors work. `DEPVET_NO_NPMRC=1` and
`DEPVET_NO_PIP_CONFIG=1` turn discovery off.

Trust follows the source. A repository `.depvet.toml` or `.npmrc` may route
names to **public** hosts only: only your own `~/.config/dep-vet/registries.toml`,
`~/.npmrc`, or pip configuration may point at a private address or set
`probe_public = false`. A project `.npmrc` never expands `${VAR}` and its
`registry=` is ignored, so a repository cannot read the environment or replace
the default registry. Mirror the entry into your user file when the registry
lives on an internal address.

A routed name that also exists on the public registry is reported as
`dependency-confusion`: HIGH when the public copy is the same or a newer
version, WARN when only older versions exist, INFO when the probe could not
run. Set `probe_public = false` in the **user-level** entry for a registry that
mirrors public packages. The probe always asks the public registry itself,
never a configured mirror, and its answer is never cached. The token never
enters the cache, a report, or a redirect, and only the exact configured host
may resolve to a private address.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | clean, or informational findings only |
| `1` | warnings to review |
| `2` | high risk |
| `3` | the check could not run or could not finish |

`3` distinguishes "risky" from "scanner broke". `--help` and `--version` exit
`0`.

### Choosing what fails

`--fail-on info|warn|high` moves the threshold that fails the run. The default,
`warn`, is the table above. `--fail-on high` still reports warnings but exits
`0` unless a HIGH finding exists; `--fail-on info` fails on any finding,
informational ones included (exit `1`, never `2`). JSON and SARIF carry the same
effective `exit_code` as the process, so a script reading the field cannot
disagree with the shell.

The flag applies to `audit`, `lock`, and the single-package checks (`npm`,
`pypi`, `crates`, `go`, `jsr`, `gem`, `nuget`, `maven`, `composer`, `pub`).
Commands that own their exit code (`fix`, `guard`, `hook`, `update`, `plan`,
`tree`, `sbom`, `watch`, `inspect`, `diff`, `workflows`, `mcp-config`, `mcp`,
`cache`, `completions`, `man`) refuse it with exit `3` instead of ignoring it,
even when the value is the default `warn`. `guard` keeps its fixed hook mapping.

## Configuration

`dep-vet` reads the nearest `.depvet.toml`, or `--config`.

```toml
[[allow]]
package = "crossenv"
finding = "typosquat"
reason = "internal fork, reviewed 2026-11"

[policy]
min_age_days = 30
min_weekly_downloads = 1000
require_provenance = true
max_advisory_severity = "high"
allowed_licenses = ["MIT", "Apache-2.0"]
denied_licenses = ["GPL-3.0-only"]
severity = "warn"

[inspect]
max_download_mb = 25
max_total_mb = 100
max_entries = 10000
max_file_mb = 5
max_decompressed_mb = 200
disabled_rules = ["PY-IMPORT-001"]
```

Unknown keys, zero thresholds, conflicting license lists, and unknown rule ids
are exit `3`. A denied license is always HIGH; an unreadable license or missing
registry value is `not checked`.

## Agents and CI

```sh
dep-vet guard --check -- npm i express
dep-vet hook install claude --write
dep-vet hook uninstall claude
dep-vet mcp
dep-vet mcp --print-config
```

`guard` audits packages named in an install command; `guard --stdin` reads the
command from standard input for an agent that already has it there. The Claude
hook maps HIGH to deny and WARN to ask (deny with `--strict`) and always exits
`0`; `hook uninstall claude` prints the settings diff and writes only with
`--write`. The MCP server exposes `vet_package`, `vet_command`, `vet_fix`, and
`vet_lockfile_change` over stdio and is listed in the official MCP Registry.
`vet_fix` returns the target version and the lockfile-only command that closes a
finding, or says plainly that the ecosystem has no exact-pin command.

`dep-vet init` prints a starter `.depvet.toml`, the pinned reusable-workflow
caller, and a short agent instruction block; `--write` creates the first two and
refuses to overwrite without `--force`.

OpenCode (`opencode.jsonc`) groups servers under `mcp.servers`:

```jsonc
{
  "mcp": {
    "servers": {
      "dep-vet": {
        "type": "local",
        "command": ["dep-vet", "mcp"]
      }
    }
  }
}
```

Claude Code and Cursor use `mcpServers` with a string `command` and `args`;
`dep-vet mcp --print-config` prints that shape and the `claude mcp add` line:

```json
{
  "mcpServers": {
    "dep-vet": {
      "command": "/path/to/dep-vet",
      "args": ["mcp"]
    }
  }
}
```

## Scan automation files

```sh
dep-vet workflows .github/workflows
dep-vet mcp-config
dep-vet mcp-config --user
```

Workflow findings: unpinned actions, `pull_request_target` PR-head checkouts,
event data in `run`/`script`, `write-all`, pipe-to-shell, secret echo,
persisted credentials, `workflow_run` artifacts, self-hosted PRs,
`secrets: inherit`, and `$GITHUB_ENV` writes.

MCP config findings: network launchers, unpinned packages, literal secrets
(redacted), non-https URLs, unknown script hosts, prompt-injection text,
invisible characters, and unreadable server entries. No server is started and
the resolved command is never printed.

## Cache, completions, and the man page

```sh
dep-vet cache info     # path, size, entry count, age range, TTL
dep-vet cache verify   # SQLite integrity check; exit 3 when corrupt
dep-vet cache clear    # delete it; the next audit refetches
dep-vet completions bash > ~/.local/share/bash-completion/completions/dep-vet
dep-vet man | man -l -
```

The cache is optional: clearing it costs a refetch, never correctness.
`DEPVET_CACHE_DIR` moves the database (a relative or empty value is ignored and
caching turns off), `DEPVET_CACHE_TTL_SECONDS` changes the metadata TTL, and
`DEPVET_NO_CACHE=1` is the same as `--no-cache`.

## Stay current

```sh
dep-vet update
dep-vet update --check
dep-vet update --json
```

`--check` exits `1` when newer, `0` when current, `3` on failure. `--json`
prints `current`, `latest`, `update_available`, `channel`, the channel's
`command` (`null` when it has none), and `release_url`, without changing the
exit code. The passive hint is silent in CI, JSON/SARIF/file output, hook, MCP,
guard, and watch. Opt out with `DEPVET_NO_UPDATE_CHECK=1` or
`NO_UPDATE_NOTIFIER=1`.

## Fix what it finds

```sh
dep-vet fix package-lock.json              # the update each finding needs
dep-vet fix package-lock.json --apply      # run it, then re-audit
dep-vet fix Cargo.lock --apply --major     # allow a major jump
```

`fix` picks the lowest fixed version above the current one and delegates to the
ecosystem's resolver, so the lockfile stays valid:
`npm install --package-lock-only`, `pnpm update --lockfile-only`,
`yarn upgrade` (Classic) or `yarn up` (Berry), `bun update`,
`cargo update --precise`, `uv lock --upgrade-package`, `go get`,
`composer update`. No format is rewritten by hand.

npm, pnpm, Bun, and Yarn Classic get `--ignore-scripts`; Yarn Berry gets
`--mode=skip-build`; Composer gets `--no-scripts --no-plugins --no-install`.
None of them can run the hook the tool just flagged, and `--apply` still prints
each command before running it. `--apply` stops at the first failing command and
re-audits afterwards; a finding that survives is still reported. Unsupported
lockfiles and packages that no direct version can fix are listed as skipped
with the reason, never guessed at.

## Accept today's findings with a baseline

```sh
dep-vet audit package-lock.json --write-baseline .depvet-baseline.json
dep-vet audit package-lock.json --baseline .depvet-baseline.json
```

The second run exits `0` for findings recorded in the baseline and still fails
for anything new. A baselined finding stays visible, prefixed
`known from baseline:`, with its evidence. The match is strict: package,
version, rule id and an evidence digest (SHA-256 over the sorted label/value/url
triples) must all agree, so a version bump or a moved advisory URL re-surfaces
the finding. Relative paths resolve next to the lockfile, so a repository can
commit its baseline.
