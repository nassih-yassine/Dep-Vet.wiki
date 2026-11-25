# Welcome to the Dep-Vet wiki

**`dep-vet` checks a dependency's risk before it enters your lockfile.**

`npm install` runs code. `dep-vet` reads public registry metadata and OSV
advisories, then answers the question you actually have at that moment: what
will this package do when it runs on my machine?

It covers **npm, PyPI, crates.io, Go modules, JSR, RubyGems, NuGet, Maven, and
Composer**: install-time execution, name proximity to packages you trust, package
age, who published the version, known advisories, release-transition changes, and
deprecation — each finding linked to the raw evidence it came from. No account,
no API key, no telemetry, no risk score.

```console
$ dep-vet npm crossenv
npm/crossenv@0.0.2-security

  verdict      HIGH (exit 2)
  first seen   2017-07-19
  downloads    2,039/week

  [HIGH]  name is close to a popular package
        'crossenv' is 1 edit(s) away from the popular package 'cross-env'
        -> https://www.npmjs.com/package/cross-env

  [HIGH]  GHSA-c2m4-w5hm-vqjw affects this version
        crossenv is malware
        -> https://osv.dev/vulnerability/GHSA-c2m4-w5hm-vqjw
```

## What it does

```sh
dep-vet npm express@5.3.0                  # one package, before adding it
dep-vet audit package-lock.json            # every package in the tree
dep-vet lock package-lock.json --base main # only the packages a change adds
dep-vet watch package-lock.json            # re-audit on save
dep-vet tree package-lock.json             # show the resolved npm graph
dep-vet plan npm express@5                 # resolve a range without installing
dep-vet inspect npm lodash@4.17.20         # download, verify, scan the archive
dep-vet diff npm lodash@4.17.20 lodash@4.17.21
dep-vet audit package-lock.json --format sarif -o results.sarif
dep-vet sbom package-lock.json --format cyclonedx
dep-vet workflows                          # scan .github/workflows for risky patterns
dep-vet mcp-config                         # scan local MCP server configs without starting them
dep-vet guard --check -- npm i express     # vet an install command
dep-vet update                             # latest release and how to upgrade
dep-vet hook claude                        # Claude Code PreToolUse hook
dep-vet mcp                                # MCP server over stdio

Want to see it on a real project? The [NodeGoat showcase](https://github.com/nassih-yassine/Dep-Vet/tree/main/examples/nodegoat) pins a commit and walks through the output.
```

- **Metadata audits** cover nine ecosystems, advisories, typosquats against a
  seed and your own lockfile, publishers, dormancy, and release transitions.
- **Dependency intelligence** shows the graph a lockfile already resolved
  (`tree`) and resolves an npm range from packuments (`plan`) without running
  installs.
- **Archive inspection** verifies checksums and Sigstore provenance, extracts in
  memory under hard caps, and scans source without executing anything.
- **Release comparison** covers files, install scripts, publisher, provenance,
  declared dependencies, integrity, and new advisories.
- **CI output** includes SARIF 2.1.0 for code scanning and CycloneDX/SPDX
  inventories.
- **Agent tools** stop hallucinated or typosquatted direct installs before they
  run, with an honest limit: transitive dependencies are not checked.

It also flags zero-width and bidi characters and text addressed to an AI reader
in package readmes and code, as WARN heuristics rather than verdicts.

## Quick start

```sh
cargo install dep-vet

dep-vet npm express@5.3.0
dep-vet pypi requests==2.31.0
dep-vet crates serde@1.0.229
dep-vet go github.com/gin-gonic/gin@v1.9.1
```

Every report ends in one verdict: `0` clean, `1` warnings, `2` high risk, `3`
could not check. Start with [[Installation]], then [[Usage]].
