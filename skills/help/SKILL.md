---
name: help
description: "How the factory works: the flow, every command, and what to run next."
when_to_use: When someone asks how the Unicodely Software Factory or the usf commands work, or what to do next.
---

# Help

Answer in the language I write in. Keep it short.

## 1. The flow

    brief → design → [spec → build → deploy] ↺

Brief and design run once at the start. Spec, build and deploy repeat for every
feature or change. A bug skips spec and goes straight to build.

## 2. Commands

| Command | What it does | Status |
|---|---|---|
| `/usf:brief` | Turns your idea into a complete, approved brief | ✅ beta |
| `/usf:design` | Shows 3 style directions, then writes DESIGN.md and a style guide page | ✅ beta |
| `/usf:spec` | Writes a spec and creates GitHub issues; the first run is a kickstart for the whole brief | 🔜 soon |
| `/usf:build` | Builds the spec stage by stage, one PR per stage | 🔜 soon |
| `/usf:deploy` | Checks the deploy and closes the iteration | 🔜 soon |
| `/usf:help` | This page | ✅ |

## 3. Where you are now
Look at the repo and say which step is next:
- No `docs/brief.md`, or its Status is not Approved → `/usf:brief`
- No `DESIGN.md`, or its Status is not Approved → `/usf:design`
- `docs/specs/` is empty → `/usf:spec` (kickstart)
- Otherwise → `/usf:spec <your next idea>`, or `/usf:build` if the newest spec has open issues

If this folder is not an app made from the starter, say so and show how to start:

    gh repo create my-app --private --template unicodely/unicodely-starter-angular-spring --clone

## 4. More
Manifest and docs: https://github.com/unicodely/unicodely-software-factory

End with:

    Flow: brief → design → [spec → build → deploy] ↺
    Next: <the command from step 3>

Mark finished steps with ✓.
