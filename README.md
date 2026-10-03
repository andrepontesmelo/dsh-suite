# dsh-suite

[![CI](https://github.com/andrepontesmelo/dsh-suite/actions/workflows/ci.yml/badge.svg)](https://github.com/andrepontesmelo/dsh-suite/actions/workflows/ci.yml)

Plugins and agent skills for [DSH](https://www.npmjs.com/package/@deepseek-ai/dsh), installable in one command. After a restart of the harness, the profile has virtual model ids with automatic failover, cold-start project context in every new session, and nine agent skills wired in — routes and credentials stay yours.

## What's inside

| Piece | Type | What it does |
|---|---|---|
| [`dsh-model-router`](https://github.com/andrepontesmelo/dsh-model-router) | plugin | Virtual model ids routed over real provider/model candidates — priority failover, round-robin rotation, sleep windows |
| [`deep-horizon`](https://github.com/andrepontesmelo/deep-horizon) | plugin | Injects the project's horizon (open gaps + about line) into every new session — cold-start project context shared across harnesses |
| strong-orchestrator | skill | Sequential implement → review-loop orchestration with a persistent implementer |
| dex / dex-plan | skills | Task hierarchies: epics, subtasks, verification via the dex CLI |
| ponytail (+ audit, debt, gain, help, review) | skills | Lazy-senior-dev output style family: shortest working diff wins |

Standalone siblings that don't ride in this bundle: [archloop](https://github.com/andrepontesmelo/archloop) (overnight architecture-improvement loop driver) and [hkrc](https://github.com/andrepontesmelo/hkrc) (Hermes Kanban blocker recovery controller).

## Install

Requires a DSH profile to install into. On pnpm 11.5.2, first set `blockExoticSubdeps: false` in the profile's `pnpm-workspace.yaml` — both dependencies install from `github:` refs and fail with `[ERR_PNPM_EXOTIC_SUBDEP]` without it; `allowExoticSubdeps: true` does not clear the error:

```bash
dsh plugin --profile <profile> add github:andrepontesmelo/dsh-suite
```

That command installs this package, pulls the plugin dependencies (`@andrepontesmelo/dsh-model-router` and `deep-horizon`), and registers the bundle patch, which points DSH skill discovery at the nine bundled skills. Restart the harness and every suite piece is live in that profile.

Both dependencies are pinned to release tags (`deep-horizon#v0.2.0`, `@andrepontesmelo/dsh-model-router#v0.2.1`), so what an install pulls cannot drift between installs — pin your install the same way (tag) rather than floating on a branch. This bundle registers nine agent skills into the target profile; audit a bundle you did not write before installing it.

It's working if, after a restart:

```bash
dsh --profile <profile> --dump-config
# shows the model-router, deep-horizon, and skill-suite patch rows
```

(`dsh plugin --profile <profile> list` shows only the dsh-suite row — the patch rows live in `--dump-config` output.)

## Develop

```bash
npm test   # structural gate: 9 skills present, valid names/frontmatter, bundle wiring intact
```

Docs: [docs index](docs/index.md) — [architecture](docs/architecture.md), [development](docs/development.md). Contributing: [CONTRIBUTING.md](CONTRIBUTING.md); security: [SECURITY.md](SECURITY.md).

## License

MIT — © 2026 André Pontes Melo
