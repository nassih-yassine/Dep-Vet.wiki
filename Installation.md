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

Releases are checksummed (`sha256.sum`) and carry SLSA provenance attestations.
They cover Linux glibc and static musl, macOS aarch64 and x86_64, and Windows
x86_64.

## npm

```sh
npx @nassihyas/dep-vet audit package-lock.json
npm install --global @nassihyas/dep-vet
```

The package bundles all five platform binaries and selects one at runtime. It
has no install script and downloads nothing during install.

## Scoop (Windows)

```powershell
scoop bucket add nassih-yassine https://github.com/nassih-yassine/scoop-bucket
scoop install nassih-yassine/dep-vet
```

## Homebrew

```sh
brew tap nassih-yassine/tap
brew trust nassih-yassine/tap   # newer Homebrew refuses untrusted taps
brew install dep-vet
```

## Docker

```sh
docker run --rm -v "$PWD:/work" -w /work \
  ghcr.io/nassih-yassine/dep-vet:v0.16.0 audit package-lock.json
```

The image supports `linux/amd64` and `linux/arm64`, runs as non-root, and
contains only the static binary.

## From source

```sh
cargo install dep-vet
```

Crate page: https://crates.io/crates/dep-vet

Requires Rust 1.88 or newer. The result is one binary with no runtime
dependency: it does not need Node, does not shell out to npm, and does not need a
Python or JVM runtime.

## Verify it works

```sh
dep-vet npm express
```

This makes three kinds of request: the npm packument, the weekly download count,
and the OSV advisory list. If you are offline with a warm cache, it still
answers; advisories older than 24 hours are refused and reported as unchecked.

## Shell completion and color

`dep-vet --help` prints the banner and command list; pipes and CI never see the
banner. Color is on for a terminal only; `--no-color` and `NO_COLOR` turn it off,
`FORCE_COLOR` turns it on.
