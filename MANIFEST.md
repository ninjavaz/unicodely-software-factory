# Unicodely Software Factory Manifest v0.1

2026-12-26 · v0.1.0-beta

> Beta. Expect breaking changes until v1.0.

## 0. What is it?

A repeatable flow for the whole SDLC of web apps with AI agents, from the first brief through development to deployment. In v0.1 it is a Claude Code plugin with one command per flow step.

## 1. Goal

Build web applications the way cars are built in a factory, in a standardized, repeatable way.

Every software solves different problem, but most web apps can share the same scaffold and ready-to-use building blocks. I assume that most problems a web app solves can be handled by production-grade software, built with specialized agent workflows designed by professional.

The scope is web applications only, greenfield, from an idea to a deployed production version.

## 2. Flow

Steps 1–2 run once at the start. Steps 3–5 are a loop: every feature or fix is one iteration, from spec to production. When the scope changes, go back and update the brief or the design first. Each step has its own command (see [Commands](#commands)), and tasks are tracked in GitHub Projects.

| # | Step | Input | Output | Gate |
|---|------|-------|--------|------|
| 1 | **Brief** | Idea | `docs/brief.md` with problem, target users, features with acceptance criteria, out of scope | Human approves |
| 2 | **Design** | Brief, a few words on the mood, optional screenshots or links | `DESIGN.md` (Google's format), tokens in `styles.css` and a style guide page at `/ui`, chosen from 3 directions | Human approves |
| 3 | **Spec** | Brief, design, current code | One spec file, `docs/specs/<nn>-<name>.md`: what we build, what not, when it is done, and the stages. After approval its tasks go to GitHub Issues, labelled by stage, on the GitHub Projects board | Human approves |
| 4 | **Build** | Spec and issues | Code and tests, one PR per stage that closes its issues. The agent updates the issue status in GitHub Projects | CI is green, PR reviewed |
| 5 | **Deploy** | Merged code on `develop` or `main` | Automatic deploy to dev or prod, see [Deployment](#deployment-initial-version) | Health check passes |

A change to something that already works is a new iteration that starts with Spec. A bug, where the code does not do what the spec says, skips Spec: it is an issue labelled `bug` that goes straight to Build. The test is simple: if the behavior changes, write a spec.

The first `/usf:spec` is a kickstart: it turns the whole approved brief and design into one spec, `docs/specs/01-kickstart.md`, with the work split into stages. One `/usf:build` builds all of it, stage by stage, with tests after each stage. After that, every new feature or change is its own spec → build → deploy. The command knows it is the first run when `docs/specs/` is empty. If the brief or the design is missing or not approved, it stops and names the command to run. Brief and design stay the reference for every change: update them only when the product or its look changes.

### Commands

| Command | Step | When |
|---------|------|------|
| `/usf:brief` | 1. Brief | Once at the start, again when the scope changes |
| `/usf:design` | 2. Design | Once at the start, again when the look changes |
| `/usf:spec` | 3. Spec | Start of every iteration |
| `/usf:build` | 4. Build | After the spec is approved, or for a bug |
| `/usf:deploy` | 5. Deploy | After merge; checks the deploy and closes the iteration |

Every command ends with a reminder of the whole flow and the next command:

```
Flow: brief ✓ → design → [spec → build → deploy] ↺
Next: /usf:design
```

In v0.1.0-beta only `/usf:brief` and `/usf:design` exist.

Install:

```
claude plugin marketplace add unicodely/unicodely-software-factory
claude plugin install usf@unicodely
```

### Stack versions

Fixed in v0.1, as of 2026-12-14. Based on the Talia App setup, checked against the current LTS releases.

| Area | Tool | Version |
|------|------|---------|
| Frontend | Angular | 22.x |
| Frontend | TypeScript | 6.0 |
| Frontend build | Node.js | 24 LTS |
| Backend | Spring Boot | 4.1.x |
| Backend | Java (Eclipse Temurin) | 25 LTS |
| Database | PostgreSQL | 18 |
| Containers | Docker Engine | 29.x |
| Web server | Caddy | 2 |
| Image registry | GitHub Container Registry (GHCR) | n/a |
| CI | GitHub Actions | n/a |
| Frontend UI | Spartan UI (brain + helm) | 1.11.x |
| Frontend styling | Tailwind CSS | 4.x |

### Deployment (initial version)

Dev and prod run on one server, both deployed automatically. A merge is the only human gate.

- Merge to `develop` deploys to dev, merge to `main` deploys to prod.
- GitHub Actions builds the images, pushes them to GHCR and runs `update.sh` on the server over SSH.
- `update.sh` backs up the database, pulls the images, restarts and waits for the health check. If it fails, it rolls back to the previous version.

## 3. Architecture

- The factory is a Claude Code plugin. Each flow step is a skill in `skills/`, with its prompt and template.
- Each stack preset is its own starter repo, starting with `unicodely-starter-angular-spring`. The database is always PostgreSQL from the starter.
- Every starter has an always-on `CLAUDE.md` with the rules: the stack, Conventional Commits, the flow, and no work outside the spec. It keeps agents on track even when someone skips a command.
- No spec framework. A spec is one markdown file per change in `docs/specs/`, and tasks live only in GitHub Issues, so nothing is tracked twice.

Repo structure:

```
.claude-plugin/   ← marketplace and plugin
.githooks/        ← commit-msg (Conventional Commits)
skills/           ← one folder per flow step: SKILL.md + template
MANIFEST.md       ← this document
README.md
```

## 4. Factory Rules

1. **Conventional Commits.** Every repo (factory, starter, app) has `.githooks/commit-msg`, enabled once per clone with `git config core.hooksPath .githooks`, and CI checks every commit of a pull request.
2. **One command per step.** Every command ends with a reminder of the whole flow and names the next command.
3. **Markdown only.** No scripts, databases or extra control files. The app's state is what the repo already shows: brief, design, specs, issues and PRs.

## 5. Open questions

- How to standardize hosting?
- Design output: test which works better, Figma or HTML.
- How much CPU and RAM does the server need for dev and prod? To be measured.
- Do we need our own dashboard for the factory's work, or are GitHub Projects views enough?
