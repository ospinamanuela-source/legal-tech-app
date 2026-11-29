# Unless You Do

A starter estate plan for young adults who think they have "nothing to leave." Built for our Cornell Tech legal tech final project. New York law only. Class prototype, not legal advice.

> **How might we** help young adults who think they have "nothing to leave" discover what they really have, from their 401(k) to their camera roll, and decide who gets it, **so that** the people they care about aren't left out or locked out?

## Run it

No build step and nothing to install. Open `index.html` in a browser.

To try the full flow quickly, click **See Maya's example** on the landing page.

## Put it online (GitHub Pages)

1. Push this folder to the repo with `index.html` at the root.
2. On GitHub, go to **Settings → Pages**.
3. Under "Build and deployment," choose **Deploy from a branch**, then pick `main` and `/ (root)`, and save.
4. After a minute or two the app is live at `https://<org-or-user>.github.io/<repo>/`.

## What's in the app

1. **Landing:** rotating "Who ___?" prompts ending on "Who decides all this? Right now, New York law. Unless you do."
2. **Questions:** 7 quick steps (relationship, family, pets and special things, money, digital accounts, who gets your stuff, who talks to your doctors)
3. **What happens now:** compares each answer with New York's default rule. Each card has a "See the law and our work" panel showing the answers used, each reasoning step, and the statute text with a link
4. **Your plan:** a right-sized checklist (legacy settings, beneficiary forms, health care proxy, will, organ donation)
5. **Will draft:** a simple New York will with live preview and a signing checklist

Answers are saved only in the user's own browser (localStorage).

## Where to edit things

Everything is in `index.html`. Search for these names:

| To change… | Search for |
|---|---|
| Colors and fonts | `:root{` (top of the `<style>` block) |
| Landing prompts and colors | `const PROMPTS` |
| Landing illustrations | `const ART` |
| The questions | `const STEPS` |
| **Legal default rules** (intestacy, health care surrogate) | `default-rules engine` |
| Text about each platform (iCloud, Google, Instagram…) | `const PLATFORM` |
| The "What happens now" cards | `function buildDefaults` |
| The plan checklist | `function buildPlan` |
| The will template | `function willParas` |
| The signing checklist | `Make it valid in New York` |

## Working together

- Pull before you start: `git pull`
- Make a branch for your change: `git checkout -b landing-copy`
- Commit and push, then open a pull request so someone else can look before it merges
- Since everything is in one file, say in the group chat which section you're editing to avoid merge conflicts

## Legal sources the app encodes

- Intestacy: NY EPTL § 4-1.1 (unmarried partners inherit nothing)
- Medical decisions without a proxy: NY Public Health Law § 2994-d (Family Health Care Decisions Act)
- Health care proxy: NY Public Health Law Art. 29-C; official form from the NY Department of Health
- Digital assets: NY EPTL Art. 13-A (platform tool beats will beats terms of service)
- Will signing: NY EPTL § 3-2.1; interested witnesses § 3-3.2; self-proving affidavit SCPA § 1406
- Electronic wills: NY Electronic Wills Act, effective Dec 12, 2027
- Pet trusts: NY EPTL § 7-8.1
- Spouse's elective share: NY EPTL § 5-1.1-A (greater of $50,000 or one-third)
- Minor's inheritance: SCPA § 2220 ($10,000 can go to a parent; more needs a guardian of the property)
- Anti-lapse for gifts to children and siblings: NY EPTL § 3-3.3
- Spouse's default right to a 401(k): ERISA § 205 / IRC § 401(a)(11)

Fact-checked against statute text on Nov 29, 2026 (v2). Platform settings (Apple, Google, Meta, TikTok) change often; re-check before demos.

See `docs/project-brief.md` for the full problem framing, persona and design principles.
