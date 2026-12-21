# Supplement Stack

**Find out which supplements you actually need: what the evidence says, what food or habits could replace, and how to take the rest safely together.**

**[Try the demo →](https://melaniebinder.github.io/supplement-stack-case-study/)** Click an example to see results instantly.

![Results for an example user who takes thyroid medication and an antidepressant: three flags to discuss with a pharmacist, one opened to its source quote, and a daily schedule](images/results.png)

> **Not medical advice.** This is a product concept and prototype. Always talk to a doctor or pharmacist before you start, stop or combine supplements or medications.

## Why I built this

Everywhere I looked, someone was selling one more supplement, when for most people, food already covers what they need. Then I started taking thyroid medication, and my pharmacist warned me that some of the supplements I took could interfere with it, something no supplement label or app had ever mentioned.

So I built the tool I wanted: one that checks supplements *and* medications together, tells you plainly when you probably don't need something, and shows the evidence behind every answer instead of asking you to trust it.

## The problem

In a US national survey, [57.6% of adults had taken a dietary supplement in the past 30 days](https://www.cdc.gov/nchs/products/databriefs/db399.htm), and about a quarter of adults 60 and over had taken four or more. Yet it is hard to find out how those products work together, or with your medication.

- **Interactions are hard to see.** They sit in papers and clinical databases, not on labels.
- **Evidence quality is invisible.** A claim backed by large trials looks the same as one backed by a single small study.
- **The default answer is "add another pill."** Most advice comes from companies that sell supplements.

More in [the problem](docs/problem.md).

## The product bets

| Bet | What it means in the product |
|---|---|
| **"Do you actually need this?" comes first** | The results say which supplements food or a habit could replace, not only which ones conflict |
| **Food and habits before supplements** | A fixed product rule, not a setting |
| **No source, no claim** | Every flag opens to the exact quote it rests on, with a link and the date it was checked |
| **Curated facts, not generated ones** | The app never asks an AI model for health facts. Every answer comes from a structured dataset |
| **Nothing to sell** | No affiliate links, no brands, no private label |
| **Your data stays with you** | No account. Your stack stays on your device |

The reasoning, including what I chose against, is in [selected decisions](docs/decisions.md).

## What exists today

| Area | Status |
|---|---|
| Web prototype | Working: stack check, daily schedule, upper limits, food and habit swaps, evidence quotes, calendar export |
| iOS app (Expo) | Working in development: your own stack, reminders, a PDF for your pharmacist, label scan. Not on the App Store |
| Dataset | 40 supplements, 39 interactions and 24 medication classes, backed by 208 stored quotes from 113 checked sources |
| Professional review | Not done yet. Everything is labeled draft until a pharmacist and a dietitian sign off |
| User research | [Interview guide](docs/interview-guide.md) written, interviews not started |

![The iOS app: home, results with a major interaction, its sources, the daily schedule, and the About screen](images/ios-app.png)

## How I'd measure success

- **North star:** the share of checked stacks that end up safer or simpler, because someone acted on a flag, dropped something redundant, or chose a habit over a new supplement.
- **Guardrails:** no claim without a source, and food or habits always shown before a supplement.

Targets and definitions are in the [product requirements](docs/prd.md#success-metrics).

## How it's built

React and TypeScript on the web, React Native (Expo) on iOS. Both use the same engine and dataset, so they always give the same answer. A validator blocks any change to the data that breaks the evidence rules. The code was written with Claude Code as a coding assistant.

## About this repository

This is the public case study. The app's code and full dataset are in a private repository, and I'm happy to walk through them in an interview. The demo runs on a sample of 10 of the 40 supplements; for those, it gives the same answers as the full app.

**Read more:** [Problem](docs/problem.md) · [Product requirements](docs/prd.md) · [Selected decisions](docs/decisions.md) · [Evidence model](docs/evidence-model.md) · [Interview guide](docs/interview-guide.md)

© 2026 Melanie Binder. All rights reserved. See [LICENSE](LICENSE).
