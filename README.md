# ❄️ winter-canon

The **Canon**: universal conventions for agent-facing context, true of *every* agentic harness whatever its language,
project, or workflow, for a harness to adopt as its bottom layer and build its own conventions on.

📚 **Documentation:** <https://paul-gross.github.io/winter-docs/conventions/canon/>

## ✨ Features

- **Authoring and organization rules**: how any agent-facing markdown file is written, placed, and split, so a cold
  agent finds the one fact it needs
- **Harness-design rules**: what makes a harness extensible by agents, which parts it has, and when each is read
- **Verification and enforcement**: the verifiability matrix every harness declares, a behavioral evaluation for harness
  changes, and the channels a standard binds through
- **Citable ids**: every rule has a stable `canon:<slug>` id for a review or another rule to cite

[routing.md](./routing.md) lists every rule and when to read it.

## 🚀 Installation

Add to the workspace's `.winter/config.toml`:

```toml
[[standalone_repository]]
name = "winter-canon"
url  = "git@github.com:c5xlabs/winter-canon.git"
path = ".winter/ext/canon"
```

Then run `winter workspace setup`.

Outside a Winter workspace, vendor the repository or add it as a submodule; the canon depends on nothing.

## 🎯 Scope

The canon owns only what is true of *every* harness. Language-specific code standards, project-specific architecture,
and one team's workflow methodology are **not** canon — they live in the consuming harness and build on this substrate.

## Contributing

winter-canon is built by its maintainers and the agents they run. Ideas and suggestions are very welcome.
[CONTRIBUTING.md](./CONTRIBUTING.md) says how a change lands here.

## License

Source-available under the Functional Source License 1.1 (FSL-1.1-ALv2). Each version converts to Apache License 2.0 two
years after it is made available. See [LICENSE](./LICENSE).
