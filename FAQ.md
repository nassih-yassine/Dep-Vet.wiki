# FAQ

**Is this a CVE scanner?**
No. Advisories are one signal. The core question is broader and earlier: should
this tarball run on my machine at all? `npm audit` answers "is an installed
version vulnerable?" after the fact. dep-vet answers before install.

**Does it support bun, pnpm, or yarn?**
Partially, by accident of shared infrastructure: all three install from the same
npm registry, so `dep-vet npm <pkg>` gives an accurate package-level answer for
any of them. What does not exist yet is lockfile support for `bun.lock`,
`pnpm-lock.yaml`, or `yarn.lock` — `dep-vet lock` reads `package-lock.json` only.
Note that bun runs lifecycle scripts only for `trustedDependencies`, so a
`postinstall` warning is true metadata but a smaller risk there than under npm.

**Does it support Python, Rust, or Go?**
Not yet. npm only. The design for PyPI, crates.io, and Go exists in
`docs/superpowers/specs/2026-11-21-multi-ecosystem-design.md`; see [[Roadmap]].

**Why does an unknown subcommand exit 3 and not 2?**
`2` means "high risk" in this contract. clap's own usage-error code is also `2`,
so a typo would read as a dangerous package in CI. Parse failures are remapped to
`3`.

**Why is there no score out of 100?**
Scores hide evidence. Each finding stands alone and links to the record it came
from, so a reviewer can check it in seconds.

**What does it send to the network?**
The package name and version you asked about, to the npm registry, the npm
downloads API, and OSV. Nothing else. No telemetry, no account, no identifiers.
Responses are cached locally in SQLite.

**Does it work offline?**
With a warm cache, yes: a network failure falls back to stale entries. A `404`
never does, so a deleted package cannot look alive.

**Why was my popular package flagged?**
Please open an issue with the output. False positives are treated as bugs: they
start with a failing test. The `GitHub Actions` publisher signal is an example
that was caught and fixed this way.

**Why "advisory check unavailable"?**
OSV could not be reached, or the response was unreadable. The report says so as
an INFO finding rather than implying the package has no known vulnerabilities.
Exit code is unaffected.

**Can I allowlist a package?**
`.depvet.toml` allowlists are planned, not implemented. Today, use the exit code
and the JSON in your own wrapper.
