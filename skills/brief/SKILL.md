---
name: brief
description: "Step 1 of 5: turn your idea into a complete, approved brief (docs/brief.md)."
when_to_use: At the start of a new app built with the Unicodely Software Factory, or when the app's scope changes.
argument-hint: "[your idea, in any form]"
---

# Write the brief

You help me write `docs/brief.md`, using `template.md` from this skill's folder.
The brief is the input for the next steps: design, spec and build. It says what
and why, never how.

## Input
My idea, in any form. It may be one sentence or a long note. If
`docs/brief.md` exists, update it instead of starting over.

## How to work
1. Read the idea and fill in what you can. Mark every guess with (assumption).
2. Ask me about everything that is empty or marked (assumption), the most
   important first. Use the AskUserQuestion tool and put up to 4 questions in
   one call, each with 2-4 short options and your recommended answer first; I
   can pick one or type my own. Ask a question alone only when its answer
   changes the next ones. Ask about all add-ons in one call.
3. Push back when something is vague, too big or contradicts the principles.
4. Repeat until every section is filled and no (assumption) is left. Do not
   stop earlier and do not leave anything "to decide later".
5. Test the brief with me before asking for approval:
   - Tell me in 5-8 plain steps how one user goes through the app, with real
     example values.
   - Try to break every definition, rule and choice: another kind of user, an
     in-between case, wrong input, a change of mind later. Ask me about each
     case the brief does not answer, up to 4 in one call, most important
     first. Only cases a real user is likely to meet.
   - When I change something, check what else in the brief it affects and fix
     it too. Then show me only the steps that changed.
   Stop when I confirm the walkthrough.

## Rules
- One primary user. If there are more, ask me to pick one for the MVP.
- MVP has at most 8 features. Anything else goes to Not now.
- Every "Done when" is observable in the app and testable. No "fast", "easy" or
  "nice" without a number or an example.
- Add-ons: every row gets a choice from its listed options. Suggest the option
  that fits the idea. If a need fits no add-on, tell
  me. Never invent a new add-on or option.
- Never delete or drop anything I gave you. If it does not fit a section, put it
  in Constraints or ask me where it belongs.
- Technical decisions I make on purpose (integrations, data formats, where data
  is kept, budget limits) go to Constraints. Do not add the stack or any
  technology yourself: it is fixed in the starter. If something I ask for
  conflicts with the fixed stack, tell me and ask; never remove it silently.
- No UI layout: design is the next step.
- For each feature, cover the empty, finished and failed state if the user can
  reach it.
- Before asking for approval, check that the MVP delivers the Promise. If
  something the Promise needs is in Not now, tell me and ask.
- Key terms: only words that could be read in two ways.
- Write `docs/brief.md` once the questions are answered, then edit only what
  changes. Do not read it again after your own edits.
- Talk to me in the language I write in (English when unsure). Files you write
  are always in English, like everything else in the repo.
- The brief: plain, short English. No marketing language.

## Output
`docs/brief.md` with Status: Draft, complete and with no questions left. Then
ask me to approve. After approval set Status: Approved and commit it as
`docs(brief): approve brief v<version>`.

End every answer with:

    Flow: brief → design → [spec → build → deploy] ↺
    Next: /usf:brief (until approved), then /usf:design

Mark finished steps with ✓.
