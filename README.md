<div align="center">

# Unicodely Software Factory

**Build web apps like cars in a factory: one standard flow, from idea to production, run by AI agents.**

![version](https://img.shields.io/badge/version-0.1.6--beta-orange)
![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-blueviolet)
![Conventional Commits](https://img.shields.io/badge/commits-conventional-blue)

</div>

```
claude plugin marketplace add unicodely/unicodely-software-factory && claude plugin install usf@unicodely
```

> Beta. Expect breaking changes until v1.0.

## How it works

```mermaid
flowchart LR
    brief["1. Brief"] --> design["2. Design"]
    design --> spec["3. Spec"]
    spec --> build["4. Build"]
    build --> deploy["5. Deploy"]
    deploy -. "next feature or fix" .-> spec
```

Brief and design happen once. Then every feature or fix is one loop: spec, build, deploy.

| Command | Step | Status |
|---------|------|--------|
| `/usf:brief` | Writes `docs/brief.md` with you, asking until nothing is missing | ✅ ready |
| `/usf:design` | Shows 3 style directions, then writes DESIGN.md and a style guide page | ✅ beta |
| `/usf:spec` | Writes a spec and creates GitHub issues | 🔜 soon |
| `/usf:build` | Builds one issue per PR | 🔜 soon |
| `/usf:deploy` | Checks the automatic deploy and closes the loop | 🔜 soon |
| `/usf:help` | Explains the flow and tells you what to run next | ✅ beta |

Every command ends with where you are and what comes next:

```
Flow: brief ✓ → design → [spec → build → deploy] ↺
Next: /usf:design
```

## Install

In Claude Code:

```
claude plugin marketplace add unicodely/unicodely-software-factory
claude plugin install usf@unicodely
```

Then, in your app's repo: `/usf:brief`.

## Stack

Angular 22 · Spring Boot 4.1 · Java 25 · PostgreSQL 18 · Docker · GitHub Actions. Full versions and rules in [MANIFEST.md](MANIFEST.md).

## Contributing

Commits follow [Conventional Commits](https://www.conventionalcommits.org). Enable the hook once per clone:

```
git config core.hooksPath .githooks
```

## Author

Made by Dominik Nuszkiewicz.

[Substack](https://nuszkiewicz.substack.com/) · [LinkedIn](https://www.linkedin.com/in/dominik-nuszkiewicz)
