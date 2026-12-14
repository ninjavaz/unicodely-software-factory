# Unicodely Software Factory Manifest v0.1

2026-12-14 · v0.1 draft

## 0. What is it?

A repeatable flow for the whole SDLC of web apps with AI agents, from the first brief through development to deployment. In v0.1 it is a set of docs, templates and prompts.

## 1. Goal

Build web applications the way cars are built in a factory, in a standardized, repeatable way.

Every software solves different problem, but most web apps can share the same scaffold and ready-to-use building blocks. I assume that most problems a web app solves can be handled by production-grade software, built with specialized agent workflows designed by professional.

The scope is web applications only, greenfield, from an idea to a deployed production version.

## 2. Flow

Steps 1–2 run once at the start. Steps 3–5 are a loop: every feature or fix is one iteration, from spec to production. When the scope changes, go back and update the brief or the design first. Each step has its own prompt in `prompts/`, and tasks are tracked in GitHub Projects.

| # | Step | Input | Output | Gate |
|---|------|-------|--------|------|
| 1 | **Brief** | Idea | `docs/brief.md` with problem, target users, features with acceptance criteria, out of scope | Human approves |
| 2 | **Design** | 2–5 references (screenshots, links) and a few words on the mood | `docs/design.md`, a short style guide (colors, typography, components) | Human approves |
| 3 | **Spec** | Brief, design, current code | One OpenSpec change (proposal, requirements with scenarios, technical design, tasks). Tasks go to GitHub Projects as issues | Human approves |
| 4 | **Build** | Spec and issues | Code and tests, one PR per issue. The agent updates the issue status in GitHub Projects | CI is green, PR reviewed |
| 5 | **Deploy** | Merged code on `develop` or `main` | Automatic deploy to dev or prod, see [Deployment](#deployment-initial-version) | Health check passes |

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

- The factory lives in a repo as documents, templates and prompts. It becomes a skill only after the flow has been proven on 1–2 apps.
- **Stack presets:** the base repo depends on the chosen preset. Start with **one** preset and add more only when a real app needs them.

Planned repo structure:

```
MANIFEST.md     ← this document
templates/      ← brief.md, design.md
prompts/        ← one prompt per flow step
presets/        ← starting stacks (one for now)
```

## 4. Factory Rules

To do, in progress.

## 5. Open questions

- How to standardize hosting?
- Design output: test which works better, Figma or HTML.
- How much CPU and RAM does the server need for dev and prod? To be measured.
