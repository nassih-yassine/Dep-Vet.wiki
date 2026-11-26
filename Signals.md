# Signals

Every finding carries severity, confidence, and evidence. Severity is how bad it
would be; confidence is how sure the rule is. Both appear in JSON.

## Package and release

| Signal | Severity | What it means |
|---|---|---|
| Advisories | High/Warn/Info from OSV | Known vulnerabilities for this exact version, one finding per issue, merged by alias (PYSEC/GHSA/CVE), with fixes when published |
| Known exploited | WARN | CISA KEV lists a CVE behind this advisory as exploited in the wild; includes date added and ransomware use |
| EPSS | evidence | Probability and percentile for the CVE; context only, never changes a severity or creates a finding |
| Exploit data unavailable | INFO | The advisory had a CVE but EPSS/KEV could not be fetched; the advisory is still reported |
| Install scripts | WARN; HIGH when combined | npm `preinstall`/`install`/`postinstall`, or a PyPI sdist that runs a build backend |
| Typosquat | HIGH at ≤1 edit or homoglyph, WARN at 2 | Damerau–Levenshtein against popular names and your local lockfile names; digits, `rn`, Cyrillic/Greek/fullwidth folded |
| Fresh package | WARN | First publish under 7 days ago: no track record |
| Fresh version | INFO | Old package, version published in the last week |
| Publisher not a maintainer | WARN (INFO on crates.io) | This version's publisher is absent from the current maintainer list |
| Publisher changed | INFO | A different listed maintainer shipped this version; says whether the account ever published it before, or when it last did |
| Deprecated / yanked | WARN | The registry marks the version deprecated or yanked; the message is shown verbatim |
| No repository | INFO | No source repository declared |
| Repository changed | INFO | The repository differs from the previous release |
| Release burst | INFO | Five or more releases in 30 days on a package with history |
| Release after dormancy | INFO | A release after a long gap; never escalates on its own |
| Install scripts changed | WARN; HIGH for risky commands | Hooks differ from the previous release; curl/wget/eval/shell patterns escalate |
| Dependencies added | INFO; WARN on a lookalike | Names added by this release; never for crates `dev` or Composer platform packages, and an added name under five characters is never escalated |
| Dependency confusion | HIGH when the public copy is the same or newer, WARN when older only | A privately routed name that also exists on the public registry; the public copy is what an unpinned resolver would install |
| Confusion probe unchecked | INFO | The public lookup for a routed name failed; never silence |
| Provenance dropped | WARN | The previous release carried an attestation and this one does not |
| Provenance | evidence | Presence, and for npm a claimed builder/source; audits never claim verification |
| Attestation subject mismatch | HIGH | npm's in-toto subject digest does not match the published tarball digest |
| Attestation source mismatch | INFO | The claimed source repository differs from the package repository |
| No repository scorecard | `not checked` | deps.dev has no Scorecard for this repository |
| Low scorecard | INFO | Overall score under 5/10 **and** a publisher change in the same release |
| License / policy | WARN, HIGH when denied | License outside `allowed_licenses`, or on `denied_licenses`; thresholds for age, downloads, provenance, advisory severity |
| Invisible characters | WARN | Zero-width/bidi characters in text that hide content from a reviewer |
| Text aimed at a model | WARN | Prompt-injection phrasing in package text; treated as data, never followed |

## Archive (`inspect`, `diff`)

| Rule | Severity | What it means |
|---|---|---|
| Network + credentials | HIGH | One file reaches the network and reads credentials |
| Encoded payload to `eval` | HIGH | A decoded/obfuscated string is passed to `eval` |
| Lone API call | WARN | A single network/process signal; medium confidence |
| Shell pipe / download | WARN | Pipe-to-shell or download-and-run patterns |
| Prompt injection / invisible text | WARN | Heuristics over every text file, capped at five hits |
| Checksum mismatch | HIGH | The archive does not match the registry digest |
| Decompression bomb | HIGH | The stream crosses the decompressed cap |
| Partially scanned | WARN/INFO | A cap skipped paths or entries; the gap is disclosed |
| Diff: new script | WARN | A shell/shebang file added between releases |
| Diff: install scripts | WARN/HIGH | npm hooks changed; risky commands escalate |
| Diff: new binary | INFO | A binary file added, never scanned as text |

## Automation

Workflow rules: unpinned action, `pull_request_target` checkout, script
injection, `write-all`, pipe-to-shell, secret echo, persisted credentials,
`workflow_run` artifact download, self-hosted PR, `secrets: inherit`,
`$GITHUB_ENV`/`$GITHUB_PATH` writes.

MCP config rules: remote launch, unpinned package, plaintext secret, insecure
URL, unknown script host, prompt injection, invisible text, unreadable server.

## Honesty rules

- Registry signals a platform does not expose appear under `not checked`, never
  as clean.
- An advisory that cannot be read still surfaces as an advisory.
- A typosquat needs a candidate; names under four characters are skipped, and an
  established package is not flagged for resembling a nearby one.
- Scores are never the verdict, and no LLM is in a finding.
