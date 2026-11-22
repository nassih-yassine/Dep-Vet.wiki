# Testing

```sh
cargo test                              # unit + end-to-end
cargo test signals::                    # one module
cargo test --test cli fresh_package     # one end-to-end case
cargo clippy --locked --all-targets -- -D warnings
cargo fmt --check
```

The suite is 587 unit tests and 199 end-to-end tests. CI runs it on Ubuntu,
macOS, and Windows; shell- and inotify-dependent tests are gated to Unix/Linux.

## Tests never touch the network

Outbound URL tests cover private/loopback/transition IPs, redirect loops and
hops, relative locations, DNS filtering, Composer metadata context, and the
dev-override gate. `tests/cli.rs` starts a local `TcpListener`, serves a routes table, and points
the binary at it through `DEPVET_REGISTRY_BASE`, `DEPVET_DOWNLOADS_BASE`, and
`DEPVET_OSV_BASE`. The cache is disabled with `DEPVET_NO_CACHE=1` except in the
cache tests, which use a temporary `DEPVET_CACHE_DIR`. Nothing reads or writes
`~/.cache/dep-vet`.

Proof, not a promise:

```sh
unshare -rn sh -c 'ip link set lo up && cargo test'
```

This runs the suite in a network namespace with only loopback up. It passes.

## What the tests cover

- Package spec parsing: scoped names, versions, dist-tags, and rejection of
  anything that could escape the registry path.
- Registry parsing against fixtures: missing fields, string-vs-object
  repositories, boolean deprecation, malformed JSON.
- OSV: severity labels, aliases, detail-fetch fallback, adversarial payloads.
- Cache: TTL boundary, overwrite, reopen, stale fallback, and that `404` never
  falls back.
- Signals: every escalation path, future timestamps, ordering, and "every
  finding cites evidence".
- Lockfiles: v2/v3 flattening, v1 rejection, diff semantics, git ref errors.
- End to end: exit codes, JSON shape, color gating, cache reuse, `--no-cache`,
  and a lockfile diff against a real temporary git repository.

## Pre-push gate

```sh
git config core.hooksPath .githooks
```

Runs fmt, clippy, and tests before anything leaves the machine. It checks the
working tree, so an unformatted scratch edit blocks the push too.

## Bug workflow

A bug starts with a failing test, watched failing, then a fix. The CI-publisher
false positive on `express@5.3.0` and the empty-`parent()` crash in
`lockfile::at_ref` both shipped that way.

## Agent and MCP tests

- The hook tests feed pinned PreToolUse JSON on stdin, assert the decision and
  exit code, and cover typosquat/deny, clean/allow, WARN/ask, strict deny,
  malformed input, non-Bash tools, a broken `.depvet.toml`, registry overrides,
  a stalled registry (deadline), and a 70 KiB command (pipe drain).
- MCP tests spawn the binary and speak newline-delimited JSON: initialize
  negotiation, notifications without responses, oversized lines, the three
  schemas, structured package verdicts, unchecked installs, path escape, and an
  added lockfile package.
- Settings tests merge into empty/existing files, are idempotent, preserve
  unknown keys, refuse malformed JSON without writing, and uninstall only our
  handler.

`DEPVET_HOOK_TEST_BASE` is a debug-build-only seam so hook tests can point the
child at the fake registry without weakening release binaries.
