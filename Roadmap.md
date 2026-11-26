# Roadmap

> **Status: work in progress.** RSVP is under active development and the current release is 0.1.1, a pre-release. Every phase after Phase 0 is planned. None has a date, and the order inside a phase is not a promise.

## Phase 0: Foundation (current stage)

Phase 0 is done and is where RSVP stands today. Release 0.1.1 is the first release, the measurement core working end to end on a fictional example. RSVP has one version number, 0.1.1, for the method, the kit and the docs.

| **Area** | **Where it stands today** |
|---|---|
| Method | RSVP 0.1.1 documents seven measures and six reporting rules. |
| Kit | The kit validates a config, runs the daily plan, counts and codes mentions and citations, writes the report and keeps an append-only run log. It also has a dry run on fictional data, a second-analyst recode sample with agreement, and a change list for coding corrections. It uses only the Python standard library. |
| Engines | Adapters for the OpenAI Responses API and Perplexity, plus a fake engine for tests. Two modes of one product count as two engines. Location is declared, by an engine setting or a sentence added to the prompt. |
| Reports | A Markdown report: visibility, mention and citation rates with 95% Wilson bands, share of voice as counts with its denominator, and run spread. |
| Real-brand results | None published yet under 0.1.1. The sample report uses a fictional brand. |

## How the roadmap is organized

One test decides where an item belongs. If it changes how a measurement is taken, coded or reported, it belongs to RSVP itself. If it only runs or displays a measurement, it is a tool built on top of RSVP and can live in its own repo.

| **Track** | **What it covers** |
|---|---|
| RSVP method and kit | Changes to how a measurement is taken, coded or reported: engines, location, competitor rules, alias help, bands, citation and tone measures, and the scheduler, which only automates the daily plan the kit already defines. |
| Tools on top | Software that shows or passes on measurements without changing them: history views, alerts, dashboard, export. |
| Stays by design | Choices that keep claims honest. They are listed at the end with the reason, and are not planned changes. |

## Phases at a glance

| **Phase** | **Theme** | **Main track** |
|---|---|---|
| Phase 0: Foundation (current, 0.1.1) | Method, kit, two live engine adapters and a fake one, run log, reports, recode and agreement tools | RSVP method and kit |
| Phase 1: Reach | More engines, richer locations, an easier run | RSVP method and kit |
| Phase 2: Depth | Bands for more numbers, source-level citations, tone and accuracy | RSVP method and kit |
| Phase 3: Over time | Scheduler, history, alerts, dashboard, export | Kit and tools on top |
| Phase 4: Exploring | Research questions to answer before any commitment | Mixed |

```mermaid
flowchart LR
N["Phase 0<br/>Foundation, current"] --> P1["Phase 1<br/>Reach"]
P1 --> P2["Phase 2<br/>Depth"]
P2 --> P3["Phase 3<br/>Over time"]
P3 --> P4["Phase 4<br/>Exploring"]
```

*Figure: the phases, in order.*

## Phase 1: Reach

Planned. Run RSVP on more engines, in more places, with less manual work.

- **More engines.** New adapters for more assistants and search engines. The method stays the same, and a new engine mode counts as its own engine, as it does today.
- **Richer locations.** More declared locations for local prompts, and more ways to pass a location to an engine. The declared location stays part of the run log, because it changes what a run measures.
- **Competitor discovery.** Suggest candidate competitors from the brands named in answers to a pilot. The user chooses the two to four, and the set is locked before the first run, never changed mid-plan.
- **Alias and exclusion help.** Help building the alias list and exclusions before a plan locks, because name matching can miss or over-count. The second-analyst recode sample and agreement check already exist in the kit.

## Phase 2: Depth

Planned. Say more from the same data, and only where the claim can carry a band.

- **Prompt-clustered bands.** A bootstrap that resamples whole prompts, applied to the rates, because runs of different prompts share a brand and a market.
- **A band for share of voice.** Today share of voice is given as counts with no band, because mentions inside one run are not independent. The band would use the same prompt-level resampling.
- **Prompt-level reading.** Comparing prompts with each other, only once the sample is large enough to support it.
- **Source-level citations.** Resolve each cited source to its domain and page. Claims stay at brand and domain level until a page-level match is validated.
- **Tone and accuracy.** A measure of how a brand is described, validated against a human-coded sample before it is reported.

## Phase 3: Over time

Planned. Compare one measurement with the next. Most of this is tooling on top of the run logs.

- **Scheduler.** Today each call runs the next scheduled day, and the command is run once a day until the plan is done. A scheduler would do that automatically and resume after a stop. Part of the kit.
- **History comparison.** Two measurements side by side, with a band on the change.
- **Alerts.** Flag a rate that moves outside its band between re-measures.
- **Dashboard.** Charts and history built from the run logs. It adds no measurement, so it is planned as a separate tool.
- **Export.** Send results to a spreadsheet or an API.

## Phase 4: Exploring

These need research or a decision before any commitment. Being listed here is not a plan to build them.

- **Why a brand appears or does not.** Analysis of answers, with every suspected cause marked as a hypothesis.
- **Category and multi-brand comparison.** Running one prompt set across a category. The competitor set is two to four today, so this needs a method decision first.
- **Starter kits.** Ready-made prompt sets and coding rules for common categories.
- **Research use.** Using the pre-registered protocol for studies of how answers change.
- **Frequent monitoring.** Runs more often than the daily plan.
- **Team workspaces.** Shared access and permissions.

## What stays by design

These keep claims honest. They are not on the roadmap as fixes.

| **Choice** | **Reason** |
|---|---|
| No composite score | Mention, citation and position are reported separately. A single figure hides which part moved. |
| No traffic or revenue estimates | Clicks, visits and sales are outside the method. |
| No exact-URL claims | API answers only partly reproduce what an engine web page cites, so claims stay at brand and domain level. |
| No prompt ranking from small samples | Each cell holds too few runs for a band that could separate prompts, so prompts are listed in order and not ranked. |
| Single-shot runs, no multi-turn context | A follow-up would be shaped by the earlier answer, so the run would no longer be an independent sample of the prompt. |
| Inputs written down before the first run | Changing the prompt list, competitors or aliases after seeing answers would make the result describe the choices more than the engines. A change starts a new measurement. |
| User-owned prompts | The prompt list defines the market, so the report states it and the user owns it. |

See [Limitations](Limitations) for what the method does and does not claim today, and the [Docs changelog](Docs-changelog) for changes to these pages.

Previous: [Sample report](Sample-report) | Next: [Credits and references](Credits-and-references)

Last updated: November 27, 2026