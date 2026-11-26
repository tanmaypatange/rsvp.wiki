# Changelog

RSVP has one version number, MAJOR.MINOR.PATCH, for the method, the kit and the docs. The [kit changelog](https://github.com/tanmaypatange/rsvp/blob/main/CHANGELOG.md) lists the same releases.

## Versioning Policy

| **Bump** | **When** | **Example** |
|---|---|---|
| MAJOR | A measure is renamed or removed, or a reporting rule changes so that old reports are not comparable | The visibility rate is redefined |
| MINOR | A counting or reporting rule changes, or a new measure or report format is added | A new measure page is added |
| PATCH | Pages, checks or fixes are added without changing a definition or a rule | A new section on edge cases |

A wording or correction change does not raise the number and is recorded under the same version with its date.

## 0.1.1: November 27, 2026

Headline: the first release, a pre-release. RSVP is a work in progress.

### Added

- **Getting Started.** What is RSVP?, RSVP vs Single Checks and Share of Voice, Why Do AI Answers Vary?, How Does RSVP Work?, Quickstart, Install and Run the Kit, Inputs, Prompt List and Intent, Engines and Location, Runs and Sample Size, Reading Results, Limitations, FAQ.
- **The RSVP Framework.** Overview and seven numbered measures: Mention, Citation, Position, Visibility Rate, Confidence Bands, Share of Voice, Run Spread.
- **Specifications.** Reporting Rules (draft).
- **Reports.** Sample report.
- **Roadmap.** The current stage, Phase 0: Foundation, and the planned phases after it, with no dates.
- **About.** Credits and References.
- **Status line.** The home page and the repository README say RSVP is a work in progress.

### Method Decisions Recorded

- 95% Wilson confidence bands
- Three intent labels
- Share of voice and the word "score"
- The mention rule with a pre-listed alias list
- Declared location
- Run counts chosen by band width
- A fixed competitor set of two to four
- Three exclusive position bands
- The visibility rate with bounds
- Six reporting rules

Previous: [Credits and references](Credits-and-references)

Last updated: November 27, 2026