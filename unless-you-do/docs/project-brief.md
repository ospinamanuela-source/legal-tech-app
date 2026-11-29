# Unless You Do — project brief (Legal Tech final project)

## Problem framing
- **POV:** Young adults like Maya have more to leave and more to decide than they think: photos, messages, accounts, even a 401(k). They don't see it as "property," so by default it's locked away or handled by rules they never chose.
- **HMW:** How might we help young adults who think they have "nothing to leave" discover what they really have, from their 401(k) to their camera roll, and decide who gets it, so that the people they care about aren't left out or locked out?
- **Access angle:** The barrier isn't price (FreeWill is free). It's procrastination and "I don't have enough assets" (Caring.com 2025: 45% procrastination, 27% not enough assets).

## Persona
Maya, 24, first full-time job in NYC, lives with boyfriend Jordan (not married), has a cat (Mochi), enrolled in 401(k) and work life insurance without reading the forms, thinks wills are "for rich old people."

## Design principles
Embed, don't disguise. Lead with love not loss ("Who gets your photos?"). Quick wins first (2-minute legacy settings). Curiosity, not fear. Make it social (name "your person").

## App flow (v1)
1. Landing: rotating "Who ___?" prompts → final frame "Who decides all this? Right now, New York law. Unless you do." → **You decide**
2. Seven quick questions (relationship, family, pets/special items, money, digital accounts, who gets your stuff, who talks to your doctors)
3. "What happens by default": your choice vs. New York's default, with status and statute for each
4. Right-sized plan: Google/Apple/Meta legacy settings, account list, beneficiary forms, health care proxy, will, organ donation
5. Simple NY will draft with live preview, copy button, signing checklist

## New York rules encoded
- **Intestacy — EPTL § 4-1.1:** spouse + kids → spouse $50,000 + ½, kids rest; spouse only → all; kids → all; then parents, siblings, more distant relatives, then the State. Unmarried partners get nothing.
- **Medical decisions without a proxy — PHL § 2994-d (FHCDA):** guardian → spouse or domestic partner → adult child → parent → adult sibling → close friend. "Domestic partner" is defined in PHL § 2994-a.
- **Health care proxy:** any adult; two adult witnesses (agent can't witness); no lawyer or notary.
- **Digital assets — EPTL Art. 13-A:** platform online tool > will > terms of service; without consent, fiduciary gets the catalogue (who/when), not content.
- **Beneficiary forms** control 401(k) and life insurance, not the will.
- **Will execution — EPTL § 3-2.1:** sign at end; sign/acknowledge before each witness; declare it's your will; two witnesses sign with addresses within 30 days. Gift to a witness can be void (EPTL § 3-3.2). Self-proving affidavit: SCPA § 1406.
- **E-wills:** NY Electronic Wills Act signed Dec 2025, effective Dec 12, 2027 (as amended Feb 2026); e-wills must be filed with the court system within 30 days.
- **Pets:** property; pet trusts allowed (EPTL § 7-8.1).

## Will intake and knockout questions
Before the will draft, a six-step intake (step 6 is a review) checks that a simple will fits. Answering a knockout question the "wrong" way ends the flow with a plain-language reason, a "see a New York estates lawyer" message, and a locked will draft. Other pages stay open. Knockouts: under 18, New York is not the permanent home, a guardian or capacity question, leaving a spouse little or nothing (EPTL § 5-1.1-A), blended family, leaving a child out, a deceased child with children, a beneficiary with a disability or on benefits, a large gift to someone under 21, a business, real estate outside New York, a large estate, and trusts or conditional gifts. Joint or beneficiary-designated accounts, and an executor outside New York, only add a notice.

## Will template and explanation page
The will follows the "New York Basic Will" draft: an opening, then Articles for family, debts and taxes, tangible property, specific gifts (optional), residuary estate, property for beneficiaries under 21 (if any), executor, guardian (if minor children), survivorship, and general provisions, then an attestation clause and an optional self-proving affidavit. Optional articles drop out and the numbering closes up. Facts come from the intake. The few choices that only matter in the will (backup beneficiary, gifts, pets, digital accounts, affidavit) are on the will page. "Everything else" has three versions: married (spouse first, then descendants by branch), unmarried with children (descendants by branch), and neither (named people, then heirs at law).

The last page explains each article in plain words, with the user's own names filled in. It leaves out drafter notes and unconfirmed statute cites.

## Open items
- Attorney to review the pets and digital-assets articles. They are not in the Basic Will draft. They were carried over from the first version of the app
- Attorney to confirm what should happen to "everything else" for married users and users with children if the spouse and all descendants die first (the draft names no final taker for those two versions; it falls to the default rules)
- Attorney to confirm the plain-English explanations on the last page say what the clauses do
- Attorney to confirm how the tangible-property clause reads when the user has a spouse and/or children (the wording was adjusted so the backup beneficiary reads correctly in each case)
- Attorney to confirm the intake cutoffs: estate over $1 million and gifts to under-21s over $50,000 are prototype choices, not statutory numbers
- Attorney to confirm the knockout list, especially the capacity question and the deceased-child question, which are our additions
- Attorney to confirm the wording of the intake questions stays on the information side of the line
- Test landing headlines with 4–5 classmates (which would they tap?)
- Swap illustrated backgrounds for real photos if wanted
- Have a T&E professor or practitioner sanity-check the will template
