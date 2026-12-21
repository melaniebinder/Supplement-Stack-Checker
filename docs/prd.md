# Product requirements (short version)

## Goal

Help adults who take several supplements make their stack **safer and simpler**, using graded evidence, with food and habits ahead of new supplements.

## Not in scope

- Diagnosing or treating conditions
- Dosing for pregnancy, breastfeeding, children, or kidney or liver disease
- Selling, ranking or linking to brands
- Lab results, health records or wearables

## The experience

One page to enter what you take, then results grouped by **what to do**.

**Inputs:** your supplements (with an optional "why do you take it?"), your medications from a short list in everyday language, and an optional "about you". Results don't run until you add a medication or confirm you take none, because a check that silently skips medications would be misleading.

**Results, in this order:**

1. **Talk to a pharmacist first:** major interactions and every supplement and medication flag
2. **Your daily schedule:** all timing rules combined into one realistic day, with the reason for each gap
3. **You may be getting too much:** totals across products, compared with the upper limit
4. **You probably don't need this:** what food or a habit could replace
5. **Checked, no issues:** everything else, so you can see the whole stack was reviewed

## Key user stories

| As a… | I want to… | It's done when… |
|---|---|---|
| supplement user | see interactions between my supplements | each flag shows severity, a plain-language reason, an evidence grade and a source |
| person on medication | pick my medication in everyday words | every hit says to talk to a pharmacist, and "other medication" says it can't be checked |
| multivitamin user | see overlapping nutrients across products | totals are added up and compared with the upper limit |
| anyone | get one schedule that settles all timing conflicts | every rule is met, or the one that can't be is shown |
| anyone | see what food or habits could replace | both evidence grades are shown, and nothing appears for "my doctor told me to" |
| skeptic | open the source behind any claim | every claim links to at least one source |
| anyone | use it without an account | the stack stays on the device |

## Rules the product can't break

- Food and habits always come before a supplement.
- A supplement with weak evidence for a goal is never recommended for it.
- The app never tells anyone to stop taking something.
- Copy says "supports" or "is associated with", never "treats", "cures" or "prevents".

## Success metrics

The targets are hypotheses, set before any user testing.

| Type | Metric | Definition | Target |
|---|---|---|---|
| North star | Safer or simpler stacks | Share of checks where, two weeks later, the user acted on a flag, dropped something redundant, or adopted a habit | 25% |
| Activation | Stack completed | Share of visitors who enter two or more items and see results | 40% |
| Engagement | Evidence opened | Share of results sessions where a source is opened | 20% |
| Trust | "Would show my doctor" | Share rating it 4 or 5 out of 5 | 60% |
| Guardrail | Source coverage | Share of published claims with a source | 100% |
| Guardrail | Food and habits first | Share of sessions where they come before a supplement | 100% |
| Guardrail | Content errors | Confirmed errors per 1,000 checks | under 1 |
