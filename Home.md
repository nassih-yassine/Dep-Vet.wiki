# Welcome to the Dep-Vet wiki!

**`dep-vet` checks a package's risk before it enters your lockfile.**

`npm install` runs code. `dep-vet` reads public registry metadata and OSV
advisories, then answers the question you actually have at that moment: what
will this package do when it runs on my machine?

It covers npm, PyPI, crates.io, Go modules, JSR, RubyGems, NuGet, Maven, and Composer: install-time execution, name proximity to packages you
trust, package age, who published the version you are about to install, known
advisories, and deprecation — each finding linked to the raw evidence it came
from. No account,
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

## Quick start

```sh
cargo install --git https://github.com/nassih-yassine/Dep-Vet.git

dep-vet npm express@5.3.0                  # before adding a package
dep-vet pypi requests==2.31.0              # same check for PyPI
dep-vet crates serde@1.0.229               # and for crates.io
dep-vet go github.com/gin-gonic/gin        # and for Go modules
dep-vet jsr @std/assert                    # and for JSR
dep-vet gem rack                           # and for RubyGems
dep-vet nuget Newtonsoft.Json              # and for NuGet
dep-vet maven org.slf4j:slf4j-api          # and for Maven
dep-vet composer monolog/monolog           # and for Composer
dep-vet audit gradle.lockfile              # Gradle dependency locking
dep-vet inspect npm lodash@4.17.20         # scan the release archive
dep-vet diff npm lodash@4.17.20 4.17.21    # compare two releases
dep-vet lock package-lock.json --base main # before merging a lockfile change
dep-vet npm crossenv --json                # for CI
```

Exit codes: `0` clean, `1` warnings, `2` high risk, `3` the check could not run.

## Where to go next

- [[Installation]] — build from source, prebuilt binaries, cache location
- [[Usage]] — every command, every flag, JSON output
- [[Signals]] — what each finding means and when it escalates
- [[Architecture]] — how the code is organized and why
- [[FAQ]] — is it a CVE scanner? does it support bun? why exit 3?
- [[Roadmap]] — what is built and what comes next

The product brief and the multi-ecosystem design are kept locally by the
maintainer and are not published.
