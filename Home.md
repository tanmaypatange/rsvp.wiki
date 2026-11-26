# Repeated Sampling of Visibility and Position (RSVP)

**An open framework for measuring how visible a brand is in AI answers.**

> **Status: work in progress.** RSVP is under active development. The current release is 0.1.1, a pre-release, and the current stage is Phase 0: Foundation. See the [Roadmap](Roadmap) for what is planned.

## About RSVP

RSVP takes a brand, a competitor set and a list of buyer questions, runs every question many times on each AI engine, and reports visibility as a range with a 95% confidence band instead of a single number. It answers the question a client asks: when buyers ask an AI assistant about our category, do we come up, where in the answer, and how sure are we?

```mermaid
flowchart LR
A["Inputs fixed<br/>before the<br/>first run"] --> B["Every run in<br/>a fresh context"]
B --> C["Run log:<br/>answer, sources,<br/>time, errors"]
C --> D["Code each run:<br/>mention, citation,<br/>position"]
D --> E["Rates with<br/>95% Wilson<br/>bands"]
E --> F["One-page<br/>report"]
```

*Figure: how one RSVP measurement runs, from fixed inputs to the report.*

## The Seven Measures

1. [Mention](Measure-1-Mention). The brand name appears in the answer text.
2. [Citation](Measure-2-Citation). The brand's domain is among the cited sources.
3. [Position](Measure-3-Position). Where the brand sits among the brands named.
4. [Visibility Rate](Measure-4-Visibility-rate). The share of runs with a mention or a citation.
5. [Confidence Bands](Measure-5-Confidence-bands). How sure the rate is.
6. [Share of Voice](Measure-6-Share-of-voice). The client's share of mentions against named competitors.
7. [Run Spread](Measure-7-Run-spread). How much the answer changes between runs.

Read the [Overview](Framework-overview) for all seven on one page.

**Tidewater Ledger example.** The kit's sample report measures a made-up brand, Tidewater Ledger, on three made-up engines. Its visibility rate is 71% on Engine C (63 of 89 valid runs, band 61 to 79), 28% on Engine A (25 of 89, band 20 to 38) and 27% on Engine B (24 of 88, band 19 to 37). The bands show Engine C above the other two and no difference between A and B. The same example runs through every page of this doc.

## What the Research Shows

- **0.33 to 0.48.** The overlap between the brands named in two runs of the same prompt within 24 hours, where 1.0 means identical ([Schulte et al., 2026](https://arxiv.org/abs/2604.07585), four engines, mean per vertical across three verticals).
- **57.8%.** The share of ChatGPT repetitions that did not activate web search in that study's setup ([Schulte et al., 2026](https://arxiv.org/abs/2604.07585)).
- **67.0%.** Adjacent-day source turnover on a benchmark of 15 commercial prompts ([Tannenbaum, 2026](https://arxiv.org/abs/2609.22655)).

These figures describe their studies, not any one brand. See [Why do AI answers vary?](Why-do-AI-answers-vary).

## Why RSVP?

A single check records one draw from a noisy process. If the brand appears, the check cannot say whether it appears most of the time or once in a while. RSVP treats each answer as one sample, so the result shows both the typical outcome and how much it moves.

## RSVP vs a Single Check

| **Aspect** | **Single check** | **RSVP** |
|---|---|---|
| Sample | One answer | Many runs per prompt, engine and declared location |
| Result | Appears or does not | A rate with a 95% band |
| Engines | Usually one | Reported separately, never pooled |
| Competitors | Chosen as you go | A set of two to four, fixed before the first run |
| Stability | Hidden | Reported as run spread |

## Roadmap

RSVP is a work in progress. The current release is 0.1.1, a pre-release, and the current stage is **Phase 0: Foundation**. Next come Phase 1: Reach, Phase 2: Depth, Phase 3: Over time and Phase 4: Exploring. All of them are planned, and none has a date. See the [Roadmap](Roadmap) for each phase.

## Start Here

- [What is RSVP?](What-is-RSVP) for the definition.
- [Quickstart](Quickstart) to run a first measurement.
- [Install and run the kit](Install-and-run-the-kit) to set up the kit and try the dry run.
- [The RSVP kit](https://github.com/tanmaypatange/rsvp#the-rsvp-kit) on the repository front page, with the code, the config and the tests.
- [Sample report](Sample-report) for the one-page report format.
- [Limitations](Limitations) for what RSVP cannot tell you yet.
- [Roadmap](Roadmap) for what is planned next.

## All Pages

### Guide

- [What is RSVP?](What-is-RSVP)
- [RSVP vs single checks and share of voice](RSVP-vs-single-checks)
- [Why do AI answers vary?](Why-do-AI-answers-vary)
- [How does RSVP work?](How-RSVP-works)
- [How to Run Your First RSVP Measurement: The Quickstart](Quickstart)
- [Install and run the kit](Install-and-run-the-kit)
- [What does an RSVP measurement need as input?](Inputs)
- [Prompt list and intent](Prompt-list-and-intent)
- [Engines and location](Engines-and-location)
- [Runs and sample size](Runs-and-sample-size)
- [Reading results](Reading-results)
- [What are the limitations of RSVP?](Limitations)
- [RSVP FAQ](FAQ)

### Framework: the seven measures

- [Overview](Framework-overview)
- [1. Mention](Measure-1-Mention)
- [2. Citation](Measure-2-Citation)
- [3. Position](Measure-3-Position)
- [4. Visibility Rate](Measure-4-Visibility-rate)
- [5. Confidence Bands](Measure-5-Confidence-bands)
- [6. Share of Voice](Measure-6-Share-of-voice)
- [7. Run Spread](Measure-7-Run-spread)

### Reference

- [RSVP Reporting Rules: Draft Specification](Reporting-rules-v01)
- [RSVP report: Tidewater Ledger](Sample-report)

### About

- [Roadmap](Roadmap)
- [Credits and References](Credits-and-references)
- [Docs changelog](Docs-changelog)

Next: [What is RSVP?](What-is-RSVP)

Last updated: November 27, 2026