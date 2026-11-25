# Usage

## Updating

```sh
dep-vet update            # current, latest, and the command for this channel
dep-vet update --check    # exit 1 when newer, 0 when current, 3 on failure
```

The channel is detected from the executable path (Homebrew, Cargo, npm, Scoop,
Docker) or the distro marker (Debian, Fedora, Arch, Alpine). `--check` never
exits `2`; a failed check is `3`, so it cannot be confused with a HIGH verdict.
`update` never replaces the binary.

## Check one package

```sh
dep-vet npm express              # npm, latest
dep-vet npm express@5.3.0        # exact version
dep-vet npm @types/node          # scoped names

dep-vet pypi requests              # PyPI
dep-vet pypi requests==2.31.0      # exact version, extras are dropped

dep-vet crates serde               # crates.io
dep-vet crates serde@1.0.229       # exact version

dep-vet go github.com/gin-gonic/gin        # Go module
dep-vet go github.com/gin-gonic/gin@v1.9.1 # exact version

dep-vet jsr @std/assert                    # JSR
dep-vet jsr @std/assert@1.0.19             # exact version

dep-vet gem rack                           # RubyGems
dep-vet gem rack@3.2.9                     # exact version

dep-vet nuget Newtonsoft.Json              # NuGet
dep-vet nuget Newtonsoft.Json@13.0.3       # exact version

dep-vet maven org.slf4j:slf4j-api          # Maven Central
dep-vet maven org.slf4j:slf4j-api@2.0.17   # exact version

dep-vet composer monolog/monolog           # Packagist
dep-vet composer monolog/monolog@3.13.0    # exact version
```

Gradle builds are audited through their lockfile, not their build scripts:

```sh
dep-vet audit gradle.lockfile              # requires dependency locking
dep-vet audit buildscript-gradle.lockfile

dep-vet audit Pipfile.lock                 # Pipenv
```

Vetting is read-only. `dep-vet` never installs the package, never writes a
lockfile, and never executes package code. It only reads registry metadata and
advisories, then applies local rules.

One-package audits accept an exact version or a dist-tag, not a range like
`^5.0.0`; `plan` is the command that resolves ranges. Go accepts
pseudo-versions and `/v2` suffixes.

For npm, if the current directory or a parent contains `package-lock.json`, its
dependency names join the typosquat list, so a package one edit from something
you already use is flagged. `--no-local` ignores it.

## Audit a lockfile change

```sh
dep-vet lock package-lock.json --base main
```

Reads the lockfile now and the same file at the base revision, diffs
`name@version` pairs, and vets every package the change adds.

- A version bump counts as new, because the new tarball has not been reviewed.
- Unchanged packages are never fetched.
- `--base` defaults to `main`.
- The parser follows the file name: `package-lock.json`, `pnpm-lock.yaml`,
  `yarn.lock`, `bun.lock`, `deno.lock`, `requirements*.txt`, `Pipfile.lock`,
  `poetry.lock`, `uv.lock`, `Cargo.lock`, `go.mod`, `Gemfile.lock`,
  `packages.lock.json`, `packages.config`, `composer.lock`, or
  `gradle.lockfile`.
- If any added package cannot be fetched, the report lists it and exits `3`.

## Inspect a release archive

```sh
dep-vet inspect npm lodash@4.17.20      # download, verify, scan source
dep-vet diff npm lodash@4.17.20 lodash@4.17.21
```

Archives are extracted in memory under hard caps (25 MB compressed, 100 MB
total, 10k entries, 5 MB/file); absolute paths, `..`, symlinks, and hardlinks
are skipped. Nothing is executed.

For npm, `inspect` also verifies the published Sigstore bundle offline against
the trusted root embedded in the binary: DSSE signature, Fulcio chain, SCT,
Rekor inclusion, and artifact binding. The report shows the signer identity
and issuer, or why verification was not possible. Audits only report
attestation presence and claims.

## Plan an npm tree

```sh
dep-vet plan npm express@5
dep-vet plan npm express@^4.18 --json
```

Reads npm packuments, picks the highest version satisfying each range, and
follows `dependencies`, `optionalDependencies`, and `peerDependencies`. It never
downloads a tarball, runs a lifecycle script, or installs. `||` alternatives are
tried; multiple versions of a name are listed; cycles terminate. The resolver is
capped at 2,000 packages and 50 levels, and required unresolved edges or
truncation exit `3`. Optional/peer misses do not. Non-semver specs, dev
dependencies, and npm hoisting are not modeled.

## Plan a Maven tree

```sh
dep-vet plan maven org.slf4j:slf4j-api@2.0.17
dep-vet plan maven org.springframework.boot:spring-boot-starter-web@3.2.0 --json
dep-vet plan maven ./pom.xml
```

Fetches POMs from Maven Central and applies parent chains, properties,
classifiers, exclusions, `dependencyManagement`, and imported BOMs. Follows
compile/runtime dependencies with nearest-definition mediation. Profiles are
not evaluated, ranges and `LATEST`/`RELEASE` are unresolved, and a missing POM
or required edge exits `3`. Only `repo.maven.apache.org` is fetched; a
repository declared inside a POM is ignored. A local `pom.xml` resolves the
project's declared dependencies; its parent and BOMs are fetched, but a parent
that lives only beside it (multi-module reactor) is unresolved.

## See the dependency graph

```sh
dep-vet tree package-lock.json
dep-vet tree package-lock.json --json
```

`tree` reads the graph npm already resolved: nodes, parent/child edges (normal,
dev, optional, peer), direct flags, and nested versions. A missing dependency is
listed under `unresolved`; cycles are cut. No network is used.

## Compare two releases

```sh
dep-vet diff npm lodash@4.17.20 lodash@4.17.21
```

Beyond file content, `diff` compares npm publisher accounts, verified
attestation status and signer identity, declared `package.json` dependencies,
and registry checksums. OSV is queried for both versions: advisories introduced
by the new release carry severity and a link, and resolved ones are noted. If
either lookup fails, the advisory delta is reported as not checked.

## SARIF and SBOM

```sh
dep-vet audit package-lock.json --format sarif -o results.sarif
dep-vet sbom package-lock.json --format cyclonedx
dep-vet sbom package-lock.json --format spdx -o bom.json
```

SARIF 2.1.0 maps HIGH to `error`, WARN to `warning`, and INFO to `note`, with
stable rule ids and a lockfile artifact location. CycloneDX 1.5 and SPDX 2.3
inventories use only lockfile data: PURLs, npm checksums and edges, and the
project component. Missing licenses, downloads, or provenance stay absent or
`NOASSERTION`; skipped entries are disclosed.

## Publisher trust policy

```toml
[provenance]
require_attestation = true
require_verified_source = true

[trusted_publishers]
github_organizations = ["trusted-org"]
repositories = ["trusted-org/example"]
workflows = ["trusted-org/example/.github/workflows/release.yml"]
```

`inspect npm` matches the verified Fulcio signer against these lists and
requires the GitHub Actions issuer. Violations are WARN findings
(`PROVENANCE-TRUST-001/002/003`). Defaults are off; a valid signature alone is
not trust. Non-npm inspections report the policy as not checked.

## Outbound URLs

Archive and provenance URLs are untrusted registry data. dep-vet requires
`https`, an ecosystem host allowlist, no credentials or non-default ports, and a
public IP literal; loopback, RFC 1918, link-local, CGNAT, ULA, documentation,
Teredo, discard-only, and transition ranges embedding a private IPv4 are
refused. Composer's origin comes from `source.url` only. Outside Packagist,
the dist host must be exactly GitHub, GitLab, or Bitbucket (no subdomains) and
the source host must match that provider; GitHub URLs must name the same
owner/repo, with GitHub's codeload redirect allowed. The downloaded archive
must declare the requested package name in `composer.json`, or inspection
exits `3`.
Redirects are followed manually at most three times, revalidated on every hop,
with no `https`→`http` downgrade. DNS answers are filtered before connecting.

`DEPVET_*_BASE` requires `DEPVET_ALLOW_INSECURE_BASES=1` or `--dev-registry`,
applies only to that exact host/port, warns once, and marks reports
`unofficial_registry`. Refusals exit `3` and name the host.

## Guard an install command

```sh
dep-vet guard --check -- npm i express
dep-vet guard --check --json -- npm i -D expresss
```

The parser covers npm, pnpm, yarn, bun, npx/dlx/bunx, pip/uv/pipx/Poetry/Pipenv,
cargo, go, gem/bundler, NuGet, and Composer. It splits on `&&`, `||`, `;`, `|`,
newlines, comments, redirections, and background markers; follows one level of
`sh -c` / `bash -lc`; and never invents a package from a URL, VCS spec, or path.

Named packages are audited four at a time. Anything it cannot check — a bare
`npm install`, a requirements file, a URL — is a note, and `guard` exits `3`
rather than pretending the command is clean. A failed audit also exits `3`.

## Claude Code hook

```sh
dep-vet hook install claude              # print the diff
dep-vet hook install claude --write      # .claude/settings.json
dep-vet hook install claude --user --write
dep-vet hook uninstall claude --write
```

The handler matches `Bash`, uses the absolute binary path, and sets
`timeout: 30` so dep-vet's internal 8-second budget fires first. HIGH denies,
WARN asks (deny with `--strict`), clean allows silently, and an audit that cannot
run allows unless `--strict`. The hook always exits `0` and prints one
documented `hookSpecificOutput` object: Claude treats exit `2` as BLOCK while
dep-vet uses it for HIGH.

What it does not cover: transitive dependencies, a bare install, URLs, VCS/path
specs, `$(...)`, `eval`, nested shells, `xargs`, absolute paths, or a hostile
agent. An allow entry with a reason and removing the hook are the only bypasses.
The child environment drops agent-settable registry/OSV bases and the cache
bypass.

## MCP server

```sh
dep-vet mcp                    # stdio JSON-RPC, one JSON object per line
dep-vet mcp --print-config     # .mcp.json + claude mcp add line
```

The server is listed in the official MCP Registry as
`io.github.nassih-yassine/dep-vet`, so registry-aware clients can find it there.

Requests must be JSON-RPC 2.0 objects with a string method and a string,
number, or null id; notifications get no response, invalid requests get
`-32600`, and batch arrays are rejected. Tools: `vet_package {ecosystem, name,
version?}`, `vet_command {command}`, and `vet_lockfile_change {lockfile,
base?}`. The lockfile tool shares the CLI differential audit, including JSR,
skipped entries, notes, and dependency paths. Calls return structured content plus a
text summary; bad arguments and unknown tools are JSON-RPC errors, while a
failed audit is an `isError` result. stdout carries only MCP messages.
Lockfiles must resolve under the server's working directory, commands are capped
at 64 KiB, and outputs are capped. The base ref defaults to `HEAD`.

## What to do about a finding

Reports with advisories end with the fix, not just the problem:

```console
  what to do

    guzzlehttp/guzzle 7.9.2    → 7.14.2   fixes GHSA-94pj-82f3-465w, ... (+6)
    crossenv 0.0.2-security    → cross-env
```

`fixed in` is what OSV says fixes the advisory. If no fix was published it says
so; if OSV would not return the advisory details it says `fix unknown`. The
`newest` line is a separate hint and never claims the new version is safe.
Advice never changes the verdict or the exit code.

## Allowlists

```toml
# .depvet.toml
[[allow]]
package = "crossenv"
finding = "typosquat"   # optional; omit to allow every finding
reason = "internal fork, reviewed 2026-11"
```

The nearest `.depvet.toml` walking up is used, or the file passed to `--config`.
An allowed finding stays in the report as `[ALLOWED]` with its reason and
evidence, and stops affecting the exit code. A missing reason or unknown finding
id is a configuration error (exit `3`).

Archive caps live in the same file:

```toml
[inspect]
max_download_mb = 25       # default; max 1024
max_total_mb = 100         # max 1024
max_entries = 10000        # max 1,000,000
max_file_mb = 5            # max 512
max_decompressed_mb = 200  # max 2048
disabled_rules = ["PY-IMPORT-001"]
```

Caps must be positive and at most their maximum. Values are validated and
converted with overflow-safe arithmetic at parse time; an oversized number is a
configuration error, not a wrapped limit.

Install thresholds live in the same file:

```toml
[policy]
min_age_days = 30
min_weekly_downloads = 1000
require_provenance = true
max_advisory_severity = "high"
allowed_licenses = ["MIT", "Apache-2.0"]
denied_licenses = ["GPL-3.0-only"]  # always HIGH
severity = "warn"                   # for the threshold rules
```

Every key is optional. Missing registry data is reported as not checked, never
as passing. Licenses are normalised to SPDX ids; an unreadable license is not
checked.

## Scan GitHub Actions workflows

```sh
dep-vet workflows                 # .github/workflows
dep-vet workflows path/to/ci.yml  # one file or a directory
dep-vet workflows --json
```

The scanner reads workflow YAML line-wise (no YAML parser) and ignores
comments. It flags actions not pinned to a full commit SHA (Docker: `@sha256:`
plus 64 hex), `pull_request_target` with a per-job checkout of the PR head,
attacker-controlled event fields inside `run:`/`script:` (inputs are INFO),
`permissions: write-all`, downloaded scripts piped or substituted into a shell,
secrets echoed to the log, persisted checkout credentials on privileged
triggers, `workflow_run` artifact downloads, self-hosted pull requests,
`secrets: inherit`, and event data written to `$GITHUB_ENV`/`$GITHUB_PATH`.
Exit `0` clean, `1` warning, `2` HIGH, `3` unreadable path. Findings name the
file and line and are not package allowlist entries. This is a first pass, not a
YAML engine; use zizmor or actionlint for a deeper review.

## Scan MCP server configs

```sh
dep-vet mcp-config                 # known config names in this directory
dep-vet mcp-config path/to/.mcp.json
dep-vet mcp-config --json
```

Reads `.mcp.json`, `claude_desktop_config.json`, `.cursor/mcp.json`, and
`.vscode/mcp.json` without starting a server; `--user` adds the per-user Claude,
Cursor, Windsurf, VS Code, and Cline files. JSONC comments and trailing commas
are accepted. Flags network launchers (`npx -y`, `uvx`, `curl`), packages
without an exact version, literal secrets in `env`/headers/arguments/query
strings (values redacted), non-https URLs, unknown script hosts, text aimed at a
model, and server entries it cannot read. Exit `0/1/2`; malformed JSON or an
unreadable path is `3`.

## Audit an installed tree

```sh
dep-vet audit package-lock.json      # npm
dep-vet audit requirements.txt       # PyPI, exact pins only
dep-vet audit Pipfile.lock           # PyPI via Pipenv
dep-vet audit poetry.lock            # PyPI via Poetry
dep-vet audit uv.lock                # PyPI via uv
dep-vet audit Cargo.lock             # crates.io
dep-vet audit go.mod                 # Go
dep-vet audit bun.lock               # Bun
dep-vet audit pnpm-lock.yaml         # pnpm
dep-vet audit yarn.lock              # Yarn classic and Berry
dep-vet audit deno.lock              # Deno (npm and JSR entries)
dep-vet audit Gemfile.lock           # RubyGems
dep-vet audit packages.lock.json     # NuGet
dep-vet audit packages.config        # legacy NuGet
dep-vet audit composer.lock          # Composer
dep-vet audit gradle.lockfile        # Gradle dependency locking
dep-vet audit maven-tree.txt         # mvn dependency:tree -DoutputFile=maven-tree.txt
```

Vets every package the lockfile installs and reports the worst verdict. A cold
run costs one audit per package, four at a time; warm caches make it instant.
Exits `3` if any package could not be checked.

| File | Audited | Counts as incomplete |
|---|---|---|
| `package-lock.json` v2/v3 | every `node_modules` entry | v1 lockfiles |
| `requirements*.txt` | `name==version`, extras stripped | unpinned lines, URLs, `-r`/`-e` |
| `Pipfile.lock` | `default` and `develop` pins | path/git/URL entries, `*` versions |
| `poetry.lock` | PyPI packages | git/path/URL sources |
| `uv.lock` | PyPI packages, editable entries ignored | git/URL sources |
| `bun.lock` | `packages` tuples (JSONC) | unreadable entries |
| `pnpm-lock.yaml` | v5/v6/v9 keys, peer suffixes stripped | unrecognized keys |
| `yarn.lock` | classic and Berry entries | entries without a version; workspace links ignored |
| `deno.lock` | npm and JSR entries | JSR advisories, which OSV does not publish |
| `Gemfile.lock` | remote `GEM` specs | `PATH`/`GIT` sections; yanked versions are absent from the API |
| `packages.lock.json` | resolved dependencies per target framework | unresolved entries; project references |
| `packages.config` | `<package id version />` elements | elements without a version; unrelated XML |
| `composer.lock` | `packages` and `packages-dev` | dev-only advisories are still reported |
| `gradle.lockfile` | `group:artifact:version` lines, including `buildscript-`/`settings-` variants | unlocked configurations; Gradle without dependency locking |
| `maven-tree.txt` | every dependency line from `mvn dependency:tree -DoutputFile=...` | non-coordinate lines; an empty tree |
| `Cargo.lock` | registry packages | git dependencies |
| `packages.config` | `<package id version />` elements | elements without a version |
| `composer.lock` | `packages` and `packages-dev` | dev-only advisories are still reported |
| `gradle.lockfile` | `group:artifact:version`, including buildscript/settings variants | unlocked configurations |
| `go.mod` | `require` entries | unreadable lines; `replace` ignored |

Typosquat comparison uses the seed list for a whole tree, because every
dependency would resemble some other dependency.

## Audit a resolved Maven tree

Maven has no lockfile, so dep-vet reads the tree Maven already resolved:

```sh
mvn dependency:tree -DoutputFile=maven-tree.txt
dep-vet audit maven-tree.txt
```

Both the file and the copied log parse. Versions are Maven's decisions, never a
range; the project root is skipped; a malformed dependency line or an empty tree
exits `3`. Profiles and BOM imports are Maven's job: run it with the profiles
you build with.

## Watch mode

```sh
dep-vet watch package-lock.json
```

Audits once, then re-audits whenever that file changes on disk. Saves are
debounced (300 ms), so one edit produces one rerun. `Ctrl-C` stops it; without an
argument it watches the nearest `package-lock.json`. Any supported lockfile
works.

## Scope and limits

- **Nine ecosystems, uneven signals.** JSR has no advisory source; RubyGems has
  no owner list, downloads, or install-time files; NuGet and Maven expose no
  owners, downloads, or repository; Google Maven has no publish timestamps;
  Composer has no install-time file list or weekly downloads. Missing signals
  are `not checked`, never clean.
- **Audit/lock transitions are metadata only.** `inspect` and `diff` do unpack
  and scan archives. History is fetched only for releases from the last 30 days.
- **Provenance is presence, verification, and opt-in policy.** `present` never
  means verified. `inspect npm` verifies offline; `[trusted_publishers]` can
  judge the verified signer. `require_attestation` makes a missing attestation
  a `PROVENANCE-TRUST-001` warning.
- **Diff combines content and trust.** It compares files, rule hits, parsed
  install hooks, npm publisher, provenance/signer changes, declared
  dependencies, checksums, and new/resolved advisories. It does not decompile
  binaries; added binaries are INFO and are not scanned.
- **Archive inspection never executes code.** It downloads, verifies, extracts
  in memory, and reads text. Nothing is written outside the process.
- **SBOM is inventory, not license compliance.** CycloneDX/SPDX use lockfile
  data only; missing licenses, downloads, and provenance stay absent or
  `NOASSERTION`.
- **Composer source ownership is only archive-checked.** The registry's
  `source.url` claim is untrusted; the archive's `composer.json` name must match
  the package. A public fork with the same name can still pass.
- **Agent hooks are advisory.** Direct packages only; transitive dependencies,
  bare installs, URLs, `eval`, nested shells, and absolute paths are outside the
  parser's guarantee, and a hostile agent can bypass it.
- **MCP inputs are untrusted.** JSON-RPC 2.0 is required, specs are validated,
  commands and output are capped, and lockfiles must stay under the server's
  working directory.
- **Advice is a pointer.** `fixed in` comes from OSV; `newest` may be breaking
  or still vulnerable. dep-vet never upgrades or tests anything.
- No LLM in the verdict, no risk score, no hosted service, no accounts.
- SBOM and SARIF are outputs, not a replacement for Dependabot or a license
  scanner.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | clean, or informational findings only |
| `1` | warnings: review before adding |
| `2` | high risk |
| `3` | the check could not run or could not finish |

`3` is deliberately separate so CI can tell "this package is risky" from "the
scanner broke or was called wrong". clap's own usage-error code is `2`, which
would read as high risk, so parse failures are remapped to `3`; `--help` and
`--version` still exit `0`.

`guard` uses the same codes. The Claude hook never exposes them: it maps `2` to
deny, `1` to ask, and `3` to allow (or deny under `--strict`), always exiting
`0`.

## JSON output

```sh
dep-vet npm crossenv --json
dep-vet lock package-lock.json --base main --json
dep-vet audit package-lock.json --json
dep-vet guard --check --json -- npm i express
```

Timestamps are Unix seconds. `verdict` and `exit_code` are derived from the
findings, so consumers do not have to re-implement the severity rules. `lock`
adds `lockfile`, `base`, `new_packages`, and `errors`; `audit` adds `lockfile`,
`packages`, and `errors`; `guard` adds the intents, packages, notes, and errors.
MCP returns the same structures as `structuredContent`. `not_checked` lists signals an ecosystem cannot
provide and is omitted when everything ran.

## Color

Color is on for a terminal only. `--no-color` and `NO_COLOR` turn it off;
`FORCE_COLOR` turns it on.
