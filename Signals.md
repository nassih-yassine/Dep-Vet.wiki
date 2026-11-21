# Signals

Every finding carries evidence. A rule whose claim cannot be linked to a raw
source does not ship.

| Signal | Severity | What it means |
|---|---|---|
| Advisories | High/Warn/Info from OSV | Known vulnerabilities for this exact version, one finding per advisory, linking to its OSV record and CVE aliases. If OSV is unreachable the report says so as an INFO finding instead of implying the package is clean. |
| Build from source | WARN | PyPI only: no wheel for this version, so installing runs the project's PEP 517 backend as your user. |
| Install scripts | WARN, HIGH when combined | `preinstall`/`install`/`postinstall` run during `npm install`. Combined with a fresh package, an unexpected publisher, or a typosquat name, this is the shape of a supply-chain attack. |
| Typosquat | HIGH at ≤1 edit or homoglyph, WARN at 2 | Levenshtein distance to a curated list of popular names and, in a lockfile audit, to the names you already depend on. Lookalikes are folded (`1`/`l`, `0`/`o`, `rn`/`m`); names under 4 characters are skipped. A popular package is never flagged for resembling a nearby one, so `preact` next to `react` stays quiet. |
| Fresh package | WARN | First publish less than 7 days ago: no track record to review. |
| Fresh version | INFO | Old package, version published in the last week. |
| Publisher not a maintainer | WARN | This version's publisher is absent from the current maintainer list — a proxy for ownership handoff. CI identities such as `GitHub Actions` and `[bot]` accounts are ignored. |
| Deprecated / yanked | WARN | The registry marks this version deprecated, or crates.io/ PyPI mark it yanked; the message is shown verbatim. |
| No repository | INFO | No source repository declared, so the tarball cannot be traced to source. |

## Why your own lockfile is a candidate list

A lockfile audit compares each added package with every name already in the
base lockfile. `dep-vet npm` does the same with the nearest `package-lock.json`,
found by walking up from the current directory; `--no-local` turns that off.
`crossenv` arriving next to an installed `cross-env` is the attack this catches,
and it needs no download ranking: the list of names you trust is already on
disk. Without any lockfile, the ecosystem's seed list stands alone: npm names for
npm, PyPI names for PyPI.

PyPI has no maintainer list or download figure in its JSON API. crates.io has no
file list, so `build.rs` cannot be seen. Go modules have no execution, owners,
downloads, or repository in the index. Those are reported as `not checked`,
because a missing signal must never look like a clean one. If crates.io's owner
endpoint fails, the report says "maintainer list unavailable" instead of
implying the publisher matches.

## When the advisory list is partial

A package can have more advisories than one run fetches. dep-vet caps detail
fetches at 25 per package and adds an INFO finding saying how many were skipped.
A truncated list is never shown as complete.

## Why install scripts escalate

Install scripts alone are legitimate: native modules compile at install time.
Alone they are a warning. They become high risk when they combine with another
signal, because that combination is how the `axios@1.14.1` compromise worked: a
single added dependency whose only purpose was a `postinstall` hook.

## Why "publisher not a maintainer" is a proxy

npm reports a `_npmUser` per version and a current maintainer list per package.
It does not publish maintainer history. So dep-vet can say "this version was
published by someone who is not a maintainer now" — it cannot prove ownership
changed hands. The wording says proxy for exactly that reason.

Trusted publishing reports `_npmUser` as `GitHub Actions`. Treating that as a
maintainer handoff produced a false positive on `express@5.3.0`; CI and bot
identities are excluded.

## Severity, not a score

There is no 0–100 number. Each finding stands alone with its evidence, and the
verdict is the worst finding's severity. False positives destroy trust faster
than misses, so the rule set stays small and loud.
