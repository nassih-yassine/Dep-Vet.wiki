# Usage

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

Version ranges are rejected with guidance: pass an exact version or a dist-tag,
not `^5.0.0`. Go accepts pseudo-versions and `/v2` suffixes.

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
- The parser follows the file name: `package-lock.json` (v2/v3),
  `requirements*.txt`, `Cargo.lock`, `go.mod`, `poetry.lock`, or `uv.lock`.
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

## Audit an installed tree

```sh
dep-vet audit package-lock.json      # npm
dep-vet audit requirements.txt       # PyPI, exact pins only
dep-vet audit poetry.lock            # PyPI via Poetry
dep-vet audit uv.lock                # PyPI via uv
dep-vet audit Cargo.lock             # crates.io
dep-vet audit go.mod                 # Go
dep-vet audit bun.lock               # Bun
dep-vet audit pnpm-lock.yaml         # pnpm
dep-vet audit yarn.lock              # Yarn classic and Berry
dep-vet audit deno.lock              # Deno (npm entries; JSR noted)
```

Vets every package the lockfile installs and reports the worst verdict. A cold
run costs one audit per package, four at a time; warm caches make it instant.
Exits `3` if any package could not be checked.

| File | Audited | Counts as incomplete |
|---|---|---|
| `package-lock.json` v2/v3 | every `node_modules` entry | v1 lockfiles |
| `requirements*.txt` | `name==version`, extras stripped | unpinned lines, URLs, `-r`/`-e` |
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
| `Cargo.lock` | registry packages | git dependencies |
| `go.mod` | `require` entries | unreadable lines; `replace` ignored |

Typosquat comparison uses the seed list for a whole tree, because every
dependency would resemble some other dependency.

## Watch mode

```sh
dep-vet watch package-lock.json
```

Audits once, then re-audits whenever that file changes on disk. Saves are
debounced (300 ms), so one edit produces one rerun. `Ctrl-C` stops it; without an
argument it watches the nearest `package-lock.json`. Any supported lockfile
works.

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

## JSON output

```sh
dep-vet npm crossenv --json
dep-vet lock package-lock.json --base main --json
dep-vet audit package-lock.json --json
```

Timestamps are Unix seconds. `verdict` and `exit_code` are derived from the
findings, so consumers do not have to re-implement the severity rules. `lock`
adds `lockfile`, `base`, `new_packages`, and `errors`; `audit` adds `lockfile`,
`packages`, and `errors`. `not_checked` lists signals an ecosystem cannot
provide and is omitted when everything ran.

## Color

Color is on for a terminal only. `--no-color` and `NO_COLOR` turn it off;
`FORCE_COLOR` turns it on.
