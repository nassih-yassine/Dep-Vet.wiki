# Continuous integration

The dedicated GitHub Action with a sticky PR comment is on the [[Roadmap]]. In
the meantime, `dep-vet lock` is designed to run in CI as a plain binary.

## GitHub Actions

```yaml
name: dependency review

on: pull_request

jobs:
  dep-vet:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: dtolnay/rust-toolchain@stable
      - run: cargo install --git https://github.com/nassih-yassine/Dep-Vet.git

      - name: Vet new dependencies
        run: dep-vet lock package-lock.json --base "origin/${{ github.base_ref }}"
```

Notes that save debugging time:

- `fetch-depth: 0` is required. `dep-vet lock` reads the base revision with
  `git show`; a shallow clone cannot resolve it.
- Compare against `origin/<base>`, not the local branch name, in PR builds.
- Exit `2` fails the job on a high-risk package. Exit `3` fails it when a check
  could not run, which is intentional: an incomplete audit is not a pass.
- Set `DEPVET_CACHE_DIR` and cache the directory between runs if the job adds
  many dependencies; otherwise every added package is a cold fetch.

## Any CI

```sh
dep-vet lock package-lock.json --base origin/main --json > dep-vet.json
```

The JSON contains `verdict` and `exit_code`, so a wrapper does not need to
re-implement the severity rules.
