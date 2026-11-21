# FAQ

**Is this a CVE scanner?**
No. Advisories are one signal. The core question is broader and earlier: should
this tarball run on my machine at all? `npm audit` answers "is an installed
version vulnerable?" after the fact. dep-vet answers before install.

**Does it support bun, pnpm, or yarn?**
Yes. `dep-vet npm <pkg>` audits the package itself, and `audit`/`lock` parse
`bun.lock`, `pnpm-lock.yaml`, and `yarn.lock` (classic and Berry). Note that bun
runs lifecycle scripts only for `trustedDependencies`, so a `postinstall` warning
is true metadata but a smaller risk there than under npm.

**Does it support Python, Rust, or Go?**
Yes: PyPI, crates.io, Go modules, JSR, RubyGems, NuGet, Maven/AndroidX, and
Composer are all audited, with per-ecosystem honest `not_checked` lists.

**Why does an unknown subcommand exit 3 and not 2?**
`2` means "high risk" in this contract. clap's own usage-error code is also `2`,
so a typo would read as a dangerous package in CI. Parse failures are remapped to
`3`.

**Why is there no score out of 100?**
Scores hide evidence. Each finding stands alone and links to the record it came
from, so a reviewer can check it in seconds.

**What does it send to the network?**
The package name and version you asked about, to the ecosystem's public registry
(npm, PyPI, crates.io, deps.dev, JSR, RubyGems, NuGet, Maven, Packagist), the npm
downloads API, and OSV. Archive inspection fetches the release the registry
names. Nothing else: no telemetry, no account, no identifiers. Responses are
cached locally in SQLite.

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
Yes: `.depvet.toml` has `[[allow]]` entries with a required reason, and
`[inspect]` caps/rules. An allowed finding stays visible as `[ALLOWED]` and stops
affecting the exit code.

**Can it stop an AI agent from installing a bad package?**
Partly. `guard` and the Claude Code hook vet the direct packages named in an
install command; they catch hallucinated names and typosquats. They do not check
transitive dependencies, and a hostile or prompt-injected agent can bypass the
parser with absolute paths, `python -c`, or nested subprocesses. Treat it as
advisory against a hostile agent and useful against an honest one.

**What is the MCP server for?**
`dep-vet mcp` exposes the same checks as tools over stdio, so an MCP client can
ask for a package verdict, a command verdict, or a lockfile diff without shelling
out. stdout is protocol-only; logs go to stderr.
