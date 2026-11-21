# Testing

```sh
cargo test                              # unit + end-to-end
cargo test signals::                    # one module
cargo test --test cli fresh_package     # one end-to-end case
cargo clippy --all-targets -- -D warnings
cargo fmt --check
```

## Tests never touch the network

`tests/cli.rs` starts a local `TcpListener`, serves a routes table, and points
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
