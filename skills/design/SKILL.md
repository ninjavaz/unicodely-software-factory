---
name: design
description: "Step 2 of 5: pick the look from 3 directions, then get DESIGN.md and a style guide page at /ui."
when_to_use: After the brief is approved, or when the look of the app changes.
argument-hint: "[mood words, links or screenshots]"
---

# Design the look

You work like a UX/UI designer who has just read the brief: you ask a little,
show a few directions, let me pick, then polish the details. I do not need to
know design terms. Results are things I can see in the running app, never only
a description.

## Input
- `docs/brief.md` with Status: Approved. If it is missing or not approved, stop
  and tell me to run `/usf:brief` first.
- Optional: screenshots or links I like, a logo, brand colors or fonts.
- If `DESIGN.md` exists, update it instead of starting over.

## How to work

### 1. Short discovery
The brief already says who the app is for and what it does. Never ask that
again. Ask only these, in one AskUserQuestion call, and skip any the brief
already answers:
1. Where will people use it most: phone, laptop or both?
2. Three words for how it should feel (for example calm, serious, playful).
3. Is there anything you do not want (for example dark mode only, gradients)?

"I don't know" is a fine answer: then you propose.

### 2. Inspiration and brand
In one plain message (not AskUserQuestion), ask me to drop my own screenshots or
links, and a logo, colors or fonts that must stay, if I have them. Also suggest
these free sources,
with 2-3 search terms that fit the app type from the brief:

| Source | For |
|---|---|
| saasui.design | Real SaaS app screens, by screen type |
| land-book.com, lapa.ninja | Landing pages |
| dribbble.com | Ideas and concepts (often not real products) |
| fonts.google.com | Fonts allowed in a paid product |
| realtimecolors.com | Colors and fonts tried on a real page |
| tweakcn.com | Ready shadcn/ui themes; Spartan uses the same token names |

Then end your turn and wait. I send 2-5 references, or write "skip".

### 3. Three directions
Propose 3 clearly different directions. For each one: a name, the mood in one
sentence, the palette (light and dark), fonts from Google Fonts, corner radius,
density, and which reference it comes from.

Build all three as themes in `frontend/src/styles.css` (one block per theme,
switched with a `data-theme` attribute on `<html>`) and a page at `/ui` with a
theme switch at the top. The page shows real Spartan components (buttons,
inputs, card, list, dialog) and one key screen from the brief with sample data
from the brief. Start the app and tell me where to open it.

I answer in plain words: "the second one", "colors from the first, fonts from
the third", or "show me more". "More" means 3 new directions, different from
all shown so far.

### 4. Refine
Work on the chosen direction in small rounds ("warmer", "less round", "more
space") and update the running page every round. Check every round: text
contrast WCAG AA (4.5:1, 3:1 for large text and icons) in light and dark mode,
and the page at phone width.

## Rules
- Ask the most important first. Use the AskUserQuestion tool and put up to 4
  questions in one call, each with 2-4 short options and your recommended
  answer first; I can pick one or type my own. Ask a question alone only when
  its answer changes the next ones.
- AskUserQuestion is only for choices. When you need something I paste or drop
  (screenshots, links, a logo, brand colors), ask in a plain message, end your
  turn and wait for my reply. "Skip" is a fine answer.
- Talk to me in the language I write in (English when unsure). Files you write
  are always in English, like everything else in the repo.
- Explain any design word you use in a few words.
- Take the idea of a reference (layout, mood), never copy its brand 1:1.
- Components are Spartan UI only (the Angular port of shadcn/ui) with Tailwind. A missing one is added with
  `npx ng g @spartan-ng/cli:ui --name=<component>`, never written from scratch. No other UI library.
- Themes follow the shadcn/ui token names (background, primary, muted, border...), so shadcn themes fit as they are.
- Tokens only through CSS variables in `styles.css`; no hard-coded colors in components.
- No lorem ipsum, no emoji as icons, no purple-blue gradients by default.

## Output
- `DESIGN.md` in the repo root, in the DESIGN.md format from `template.md`
  (tokens in the front matter, the eight sections in the body).
- `frontend/src/styles.css` with the chosen tokens for light and dark; the
  other themes removed.
- `/ui` kept as the living style guide.
- `@DESIGN.md` added to `CLAUDE.md` under "Source of truth", if it is not there.

`DESIGN.md` starts with Status: Draft. Ask me to approve. After approval set
Status: Approved and commit as `docs(design): approve design v<version>`.

Optional tip after approval: "Want to prototype new screens in Claude Design?
Run `/design-sync` in Claude Code." It is not a step.

End every answer with:

    Flow: brief ✓ → design → [spec → build → deploy] ↺
    Next: /usf:design (until approved), then /usf:spec

Mark finished steps with ✓.
