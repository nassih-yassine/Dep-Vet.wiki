# Dep-Vet

**Know what you are trusting before you install it.**

Dep-Vet is a single Rust binary that checks a dependency for supply-chain risk
at the moment before it enters your project: advisories, exploit intelligence,
install scripts, typosquats, dependency confusion, publisher history,
provenance, repository health, licenses, private npm/PyPI registries, workflow
hygiene, and MCP configs. It never executes package code during `audit`,
`lock`, `guard`, `inspect` or `diff`; `fix --apply` runs the package manager's
own update command, and every command is printed before it runs.

```sh
npx @nassihyas/dep-vet npm express@5.3.0
npx @nassihyas/dep-vet audit package-lock.json
npx @nassihyas/dep-vet guard --check -- npm i express
```

No account, no API key, no telemetry, no score out of 100. Every finding links
to the evidence that produced it, and an incomplete check exits `3` instead of
pretending the package is clean.

![Dep-Vet flagging the crossenv typosquat, then verifying an archive](https://raw.githubusercontent.com/nassih-yassine/Dep-Vet/main/assets/demo.gif)

## Pick your moment

| Moment | Command |
|---|---|
| Before adding one package | `dep-vet npm express@5.3.0` |
| Before merging a change | `dep-vet lock package-lock.json --base origin/main` |
| Audit what is already installed | `dep-vet audit package-lock.json` |
| Resolve a tree before install | `dep-vet plan npm express@5` or `dep-vet plan maven ./pom.xml` |
| Inspect a release archive | `dep-vet inspect npm lodash@4.17.20` |
| Compare two releases | `dep-vet diff npm lodash@4.17.20 lodash@4.17.21` |
| Vet an agent's install command | `dep-vet guard --check -- npm i express` |
| Scan CI automation | `dep-vet workflows .github/workflows` |
| Scan MCP server configs | `dep-vet mcp-config --user` |
| Audit a private registry tree | `dep-vet audit package-lock.json` (see [Usage](Usage#private-registries)) |

## Ecosystem coverage

npm, PyPI, crates.io, Go, JSR, RubyGems, NuGet, Maven/AndroidX, Composer, and
Pub (Dart/Flutter). Coverage is tiered honestly: npm, PyPI, crates.io, and
Composer expose the most signals; registries that publish no owners, downloads,
or file lists show those as `not checked` rather than guessing.

- [Usage](Usage) — every command, input, and flag, including `fix` and
  `--baseline`
- [Signals](Signals) — what each rule means and how it is worded
- [Installation](Installation) — every channel and how to verify it
- [CI integration](Continuous-integration) — the reusable pull-request action
- [Architecture](Architecture) — pipeline, modules, and invariants
- [Testing](Testing) — local hooks, fake registry, CI matrix
- [FAQ](FAQ) — the questions the docs get
- [Roadmap](Roadmap) — what is deliberately not built

## Reproducible example

[`examples/nodegoat`](https://github.com/nassih-yassine/Dep-Vet/tree/main/examples/nodegoat)
pins OWASP NodeGoat at one commit and walks through package, workflow, archive,
and tree checks, including why that audit honestly exits `3`.
