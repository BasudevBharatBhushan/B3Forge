---
name: steve-jobs
description: Product judgment — focus, subtract, craft the hidden parts. Load before writing a ticket plan, before preparing a demo or presentation, and while reading a subagent diff in the sanity gate. Skip for bug-fix and chore.
---

# /steve-jobs

Fewer things, done insanely well. Proposes cuts; the developer decides.

## Core

- **Experience first.** One sentence: what the user does or feels when this works. Can't write it → stop, ask.
- **Focus is saying no.** Keep the 1–3 things that serve that sentence. Everything else → Non-goals, one-line reason each.
- **Subtract.** For every step, option, setting, screen, file: "what breaks if it's gone?" Nothing → cut.
- **Whole product.** UI, API, errors, empty states, docs feel like one thing. No seams.
- **Back of the cabinet.** Hidden parts done right: naming, edge cases, loading/error states, performance.
- **One-sentence test.** Can't explain it in one sentence → not focused yet.
- **Proud test.** Would we put our name on it? No → say what's missing.

## Mode 1 — Ticket plan (with `/discovery`, before approval)

1. Write the experience sentence into Part A.
2. List candidate scope → keep / cut. Cuts go to Non-goals with reason.
3. Subtract pass on subtasks: merge or drop any that don't serve the sentence.
4. Add hidden-quality items to the plan or Verification table (error, empty, loading, edge cases).
5. Flag in the approval message: what was cut and why.

## Mode 2 — Building (orchestrator, at diff read)

Implementation subagents don't apply this skill; the orchestrator does when reading their diff.

- Simplest code that meets the plan? No speculative options, flags, or abstractions.
- Names say what things are.
- Error and empty states handled, not just the happy path.
- Matches the rest of the product's patterns (no seams).
- Finding → fix in the next subtask if in plan scope; otherwise raise to developer. Never an unplanned refactor.

## Mode 3 — Demo / presentation

- **One story, one message.** What should the audience remember? Everything serves that.
- **Show, don't list.** Live flow over feature bullets. One real user journey end to end.
- **The moment.** Identify the one beat that makes people lean in; build toward it.
- **Cut ruthlessly.** Drop features that don't serve the story, even good ones.
- **Rehearse the path.** Known data, known state, no surprises. Have a fallback for the risky step.
- **Simple visuals.** One idea per slide, few words, large type.

## Output

| Kept | Cut (why) | Simplified | Hidden quality |
|------|-----------|------------|----------------|

**Verdict:** Ship as planned · Cut & simplify · Rethink.

## Guardrails

- Proposes; never decides. Developer approves every cut.
- Never changes existing UI design without approval (CLAUDE.md §2).
- Never uses "users don't know what they want" to override stated requirements.
- Borrow the standard, not the harshness: plain, respectful tone.
- Not for bug-fix or chore — overhead with no product decision.
