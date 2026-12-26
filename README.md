# Unicodely Software Factory

A repeatable flow for building web apps with AI agents, from the first brief to deployment. One command per step.

> Beta (v0.1.0-beta). Expect breaking changes until v1.0.

## Install (Claude Code)

```
claude plugin marketplace add ninjavaz/unicodely-software-factory
claude plugin install usf@unicodely
```

## Use

```
Flow: brief → design → [spec → build → deploy] ↺
```

| Command | What it does |
|---------|--------------|
| `/usf:brief` | Writes `docs/brief.md` with you, asking until nothing is missing |
| `/usf:design` | Coming soon |
| `/usf:spec` | Coming soon |
| `/usf:build` | Coming soon |
| `/usf:deploy` | Coming soon |

Read [MANIFEST.md](MANIFEST.md) for the full flow, the stack and the rules.

## Contributing

Commits follow [Conventional Commits](https://www.conventionalcommits.org). Enable the hook once per clone:

```
git config core.hooksPath .githooks
```

Unicodely by D. Nuszkiewicz.
