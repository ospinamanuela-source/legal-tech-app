# CLAUDE.md

Guidance for Claude when working in this repo.

## What this is

"Unless You Do" is a class prototype (Cornell Tech legal tech final project) that helps young adults in New York discover what they have to leave and decide who gets it. It is **not legal advice**, and it covers **New York law only**. The app lives in `unless-you-do/`. See `unless-you-do/README.md` for the flow and `unless-you-do/docs/project-brief.md` for the persona, design principles and the New York rules it encodes.

## The `Max-Template` branch

This branch builds three connected pieces for the will portion of the project:

1. **Intake section:** questions that gather the facts the will needs (marital status, children, executor, guardian, beneficiaries and so on) and screen out estates the template doesn't fit.
2. **Interactive will template app:** a will that fills in and updates from the intake answers. Clauses appear or drop based on those answers, for example married vs. not married, or children vs. none.
3. **Explanation page at the end:** a page that explains why each article of the will is included, in plain language for the user.

The existing app already has a will draft (`function willParas`) with a live preview and a signing checklist. Extend or replace those parts rather than building alongside them, and keep the rest of the flow working.

Reference material: the "New York Basic Will Template (Draft for Attorney Review)" doc has the article-by-article text, the clause conditions, and a "Why this article" note for each article. Those notes are written for a drafter and attorney, so rewrite them in plain language for users before they go on the explanation page. Drafter notes and "verify" cites in that doc are internal and must not appear in the user's will or on the explanation page.

## Running it

No build step, no dependencies. Open `unless-you-do/index.html` in a browser. The landing page has a "See Maya's example" button that runs the full flow. Answers are stored only in the browser's localStorage.

## Code layout

Everything is in one file, `unless-you-do/index.html`. Find sections by searching for these names (the full table is in the README):

- `:root{` — colors and fonts
- `const STEPS` — the seven questions
- `default-rules engine` — legal default rules (intestacy, health care surrogate)
- `function buildDefaults` — "What happens now" cards
- `function buildPlan` — plan checklist
- `const KO` — knockout questions. Each has the answer that stops the flow (`stop`) or only adds a notice (`warn`), a plain-language `why`, and an optional statute `cite`
- `will intake: knockout screening` — intake steps, facts, review and the stop screen. `intakeCleared()` gates the will draft
- `const ART_TEXT` — the will text, one entry per article, following the Basic Will doc. `function articlePlan` picks which articles a will includes and in what order. `function willParas` assembles the will
- `const WHY` — plain-English explanation for each article, shown on the last page (`function renderWhy`)
- `Make it valid in New York` — signing checklist

Data: intake facts (name, address, family, executor, guardian, custodian) live in `S.intake.f` and the screening answers in `S.intake.a`. Choices that only matter in the will live in `S.will`. Don't copy intake facts into `S.will`.

When you change an article in `ART_TEXT`, change its explanation in `WHY` too, so the last page still describes what the clause says.

Keep it a single self-contained file with no build tooling unless the team decides otherwise. Edit only the section a task is about, because teammates share this one file and merge conflicts are the main risk.

## Legal content rules

- Every legal rule the app states should carry its New York statute cite (for example EPTL § 4-1.1, PHL § 2994-d, SCPA § 1406). When adding or changing a rule, update the cite and the "Legal sources" list in the README.
- Do not state a statute section from memory as settled. If a cite is unconfirmed, say so in the code comment or in your reply to the user, and add it to the open items in `docs/project-brief.md`.
- Keep the app on the information side of the line: it explains defaults and options and produces a draft, and it does not tell a user what they should do in their own situation.
- The will template is meant for an uncomplicated estate. Do not extend it to trusts, business interests, blended families, disinheriting a child, or beneficiaries with disabilities. These should lead to a "see an attorney" message.
- The will intake knockouts are the guardrail for that scope. Adding a question that lets a complicated estate through, or loosening a knockout, needs the person's say-so. The dollar cutoffs (`ESTATE_LIMIT`, `MINOR_LIMIT`) are prototype choices pending attorney review.
- A practitioner or professor has not yet reviewed the will template. Do not describe it as reviewed.

## Tone and design

Follow the principles in the project brief: lead with love, not loss ("Who gets your photos?"), start with quick wins, use curiosity rather than fear, and make it social ("your person").

## Git workflow

- Never push to `main`. Work on a branch (`your-name/feature`) and open a pull request.
- Pull before starting.
- Never commit secrets (API keys, `.env` files) or any client or confidential data. Use fictional examples, like Maya, in sample data.
