# Continuous integration

## Reusable workflow

Add one job to the repository that adds dependencies:

```yaml
name: dependency review
on: pull_request

jobs:
  dep-vet:
    uses: nassih-yassine/Dep-Vet/.github/workflows/dep-vet.yml@main
    permissions:
      contents: read
      pull-requests: write
```

It checks out with full history, installs dep-vet, diffs the lockfile against
`origin/<base branch>`, and keeps **one** comment updated on the pull request —
editing the previous comment instead of adding a new one on every push.

| dep-vet exit | Job result |
|---|---|
| `0` clean | pass |
| `1` warnings | pass, findings shown in the comment |
| `2` high risk | fail |
| `3` could not check | fail |

The action downloads the prebuilt installer for `ref` (default `v0.14.0`), so a
run starts in seconds. When that ref has no release it falls back to compiling
from source; a `vX.Y.Z` ref uses `--tag`, other refs use `--branch`.

Optional inputs: `lockfile` (default `package-lock.json`), `base` (defaults to
the pull request base branch), and `ref` (default `v0.14.0`). They are passed to
the script as quoted environment values, so paths with spaces work.

**`uses:` pins the workflow file, not the binary.** The install step follows the
`ref` input, so a moving `main` would run as the tool; keep `ref` on a tag you
reviewed. The job replaces `.depvet.toml` with the base revision's copy (or
removes it) before `dep-vet lock`, so a pull request cannot allowlist or loosen
its own policy. Very long reports are truncated in the comment (GitHub rejects
bodies over 65,536 characters); the full output always lands in the job log and
the step summary. A read-only token (Dependabot or fork PRs) prints a warning
and keeps the summary instead of failing the audit.

## Dogfooding

CI also runs `dep-vet audit Cargo.lock` on dep-vet itself. Any finding, warnings
included, fails the build. Real risks get fixed or recorded in `.depvet.toml`
with a reason; false positives get a rule fix and a regression test. That job
replaced an unmaintained transitive dependency (`unsafe-libyaml`) rather than
allowlisting it, and pinned legitimate neighbour names (`inotify`/`notify`,
`rustix`/`rustls`, `shlex`/`sqlx`).

## Weekly data refresh

`.github/workflows/refresh-popular.yml` regenerates the download-ranked npm
candidate list every Monday at 04:00 UTC, or on demand. It refuses a diff over 200 lines or a seed that
lost an `ANCHORS` entry, validates the data with `cargo test`, pushes a `bot/refresh-popular-npm` branch, opens or updates a
PR, enables auto-merge, and approves the bot PR's parked CI run so the required
check exists. The PR merges itself when the check is satisfied.

## Roll your own job

If you prefer to own the workflow, run the binary yourself:

```yaml
name: dependency review
on: pull_request

jobs:
  dep-vet:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0
      - run: cargo install --git https://github.com/nassih-yassine/Dep-Vet.git
      - run: dep-vet lock package-lock.json --base "origin/${{ github.base_ref }}"
```

Notes that save debugging time:

- `fetch-depth: 0` is required. `dep-vet lock` reads the base revision with
  `git show`; a shallow clone cannot resolve it.
- Compare against `origin/<base>`, not the local branch name, in PR builds.
- Exit `2` fails on a high-risk package. Exit `3` fails when a check could not
  run, which is intentional: an incomplete audit is not a pass.
- Set `DEPVET_CACHE_DIR` and cache the directory between runs if the job adds
  many dependencies; otherwise every added package is a cold fetch.

## SARIF and SBOM

For GitHub Code Scanning, keep the exit code and upload the SARIF file:

```sh
dep-vet audit package-lock.json --format sarif -o dep-vet.sarif
```

```yaml
      - uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: dep-vet.sarif
```

For an inventory, write CycloneDX or SPDX JSON:

```sh
dep-vet sbom package-lock.json --format cyclonedx -o bom.cdx.json
dep-vet sbom package-lock.json --format spdx -o bom.spdx.json
```

`-o` leaves stdout empty and keeps the audit exit code. SBOMs contain only
lockfile data; missing licenses/provenance are omitted or `NOASSERTION`.

## Any CI

```sh
dep-vet lock package-lock.json --base origin/main --json > dep-vet.json
```

The JSON contains `verdict` and `exit_code`, so a wrapper does not need to
re-implement the severity rules.
