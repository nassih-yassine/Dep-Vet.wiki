# Installation

## Prebuilt binary

Linux and macOS:

```sh
curl --proto '=https' --tlsv1.2 -LsSf \
  https://github.com/nassih-yassine/Dep-Vet/releases/latest/download/dep-vet-installer.sh | sh
```

Windows (PowerShell):

```powershell
irm https://github.com/nassih-yassine/Dep-Vet/releases/latest/download/dep-vet-installer.ps1 | iex
```

Releases are checksummed (`sha256.sum`) and cover Linux and macOS on aarch64
and x86_64, plus Windows x86_64.

## From source

```sh
cargo install --git https://github.com/nassih-yassine/Dep-Vet.git
```

Requires a Rust toolchain. The result is one binary with no runtime
dependencies: it does not need Node, does not shell out to npm, and works on a
machine that has never installed a JavaScript package.

Prebuilt binaries and `cargo-dist` releases are on the [[Roadmap]].

## Verify it works

```sh
dep-vet npm express
```

This makes three kinds of request: the npm packument, the weekly download
count, and the OSV advisory list. If you are offline and have a warm cache, it
still works (see below).

## Cache

Responses are cached in SQLite so repeated runs are instant and offline-capable:

| Variable | Effect |
|---|---|
| `DEPVET_CACHE_DIR` | Where the cache database lives |
| `DEPVET_CACHE_TTL_SECONDS` | Entry lifetime, default `86400` (24h) |
| `DEPVET_NO_CACHE` | Disable the cache entirely |

Default location: `~/.cache/dep-vet/http-cache.db`, or `$XDG_CACHE_HOME/dep-vet`
when that variable is set.

Entries expire after 24 hours and are deleted after 30 days, so the database
stays bounded. A stale entry is used when the network fails or the server
returns 5xx or 429. A `404` never falls back to a stale entry, because a deleted
package must not look alive. A cache written by an older schema is dropped, not
misread.

## Registry overrides

Useful for mirrors, corporate proxies, and the test suite:

```sh
DEPVET_REGISTRY_BASE=https://registry.npmjs.org dep-vet npm express
DEPVET_DOWNLOADS_BASE=https://api.npmjs.org/downloads/point dep-vet npm express
DEPVET_OSV_BASE=https://api.osv.dev dep-vet npm express
```
