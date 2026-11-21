# Usage

## Check one package

```sh
dep-vet npm express              # latest
dep-vet npm express@5.3.0        # exact version
dep-vet npm express@next         # dist-tag
dep-vet npm @types/node          # scoped names
```

Vetting is read-only. `dep-vet` never installs the package, never writes a
lockfile, and never executes package code. It only reads registry metadata and
advisories, then applies local rules.

Version ranges are rejected with guidance: pass an exact version or a dist-tag,
not `^5.0.0`.

If the current directory or a parent contains `package-lock.json`, its dependency
names join the typosquat list, so a package one edit from something you already
use is flagged. `--no-local` ignores it.

## Check a lockfile change

```sh
dep-vet lock package-lock.json --base main
```

It reads the lockfile now and the same file at the base revision, diffs
`name@version` pairs, and vets every package the change adds. Consequences:

- A version bump counts as new, because the new tarball has not been reviewed.
- Unchanged packages are never fetched.
- `--base` defaults to `main`.
- The parser follows the file name: `package-lock.json` (v2/v3),
  `requirements*.txt`, `Cargo.lock`, or `go.mod`.')
- If any added package cannot be fetched, the report lists it and exits `3`.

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
```

Timestamps are Unix seconds. `verdict` and `exit_code` are derived from the
findings, so consumers do not re-implement severity rules.

```json
{
  "ecosystem": "npm",
  "name": "crossenv",
  "version": "0.0.2-security",
  "findings": [
    {
      "id": "typosquat",
      "severity": "high",
      "title": "name is close to a popular package",
      "detail": "'crossenv' is 1 edit(s) away from the popular package 'cross-env'",
      "evidence": [
        {
          "label": "popular package",
          "value": "cross-env",
          "url": "https://www.npmjs.com/package/cross-env"
        }
      ]
    }
  ],
  "verdict": "high",
  "exit_code": 2
}
```

The lockfile variant adds `lockfile`, `base`, `new_packages`, and `errors`.

`hidden_advisories` is non-zero when the advisory list was truncated at the
25-per-package cap; the report also carries an INFO finding saying so.

## Color

Color is enabled only on a terminal. `--no-color` and `NO_COLOR` turn it off,
`FORCE_COLOR` turns it on. The wordmark prints only on a terminal; JSON and
piped output never contain it.

## Bypassing the cache

```sh
dep-vet npm express --no-cache
```
