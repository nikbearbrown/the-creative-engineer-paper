# The Creative Engineer

**Is AI turning engineers into designers? A test of "handoff collapse" against its rivals in engineering job postings**

[Read the draft](paper/draft.md) · [Design note](paper/design-note.md) · [Evidence ledger](paper/evidence.md) · [Self-review](paper/review.md) · [Data plan](docs/DATA.md) · [Help with the paper](CONTRIBUTING.md)

Agentic AI tools may let specialists do rough versions of neighboring work themselves: an engineer sketches the interface a designer used to draw, a designer prototypes in code. We call this handoff collapse. If it is real, engineering jobs should be shifting from building toward specifying, designing and verifying. The current evidence fits that story, but it fits three others as well: entry-level cuts changing which jobs survive, employers raising requirements in a slack market, and new vocabulary in unchanged jobs. This paper sets out a test that can lose. This repository holds a rough protocol draft. Nothing has been collected, coded or estimated, and there are no results.

**We're inviting collaborators.** Code twenty postings into work phases, check one citation, challenge one design choice, or find out how far back Revelio's posting text goes. You don't need to review the whole draft to help.

## Abstract

*Working abstract. It describes a plan. Nothing here has been estimated.*

Agentic AI tools may let specialists do rough versions of neighboring work themselves instead of handing it to another specialist. We call this handoff collapse. If it is happening, engineering jobs should be shifting from building toward specifying, designing and verifying. The available evidence fits that story, but it fits three others as well. Entry-level build roles are being cut, which changes which postings survive. Employers raise stated requirements whenever labor is slack, and the 2022–2024 tech contraction was slack. And postings may add design and AI vocabulary without any change in the work. We define the *creative engineer* as a phase profile rather than a job title: an engineering role whose advertised work weights Specify, Design and Verify over Build while keeping Build-level technical requirements. We will code job-posting clauses into work phases, validated against human raters, and estimate an event study around November 2022 in which the shift is expected to scale with how concentrated each occupation's AI exposure is in Build tasks, measured before 2022. Matched firm-and-title pairs remove composition, a pre-AI slack window tests the cycle, and section-level parsing tests boilerplate. Hybrid-title counts and worker transitions test whether new roles are emerging. Predictions and failure conditions will be registered before any longitudinal data are pulled. The design measures what employers advertise, not how engineers spend their time.

## Where the draft is

The draft is [paper/draft.md](paper/draft.md): a rough protocol with a working abstract, hypotheses, measurement, the event study, a test aimed at each rival, failure conditions and limits. It was drafted on 2026-12-06 with the Paper Orchestrator workflow from the founding [design note](paper/design-note.md), an evidence audit written the same day. Each source was checked once by AI agents. Results are in the [evidence ledger](paper/evidence.md), and a self-review with ranked issues is in [paper/review.md](paper/review.md).

## What needs to be done

- **Confirm Revelio postings on WRDS: text, and from which year.** Every test of a *shift* depends on it. Without it the paper is descriptive. See the [data plan](docs/DATA.md).
- **Find a pre-AI slack window.** The cycle test needs postings from 2008–2012. Revelio may start in 2010.
- **Freeze the phase codebook** and report inter-rater reliability on the 794-description company pilot.
- **Build BuildConc** from a pre-2022 O\*NET release and task-level exposure labels.
- **Settle the author decisions** marked `[AUTHOR DECISION]` in the draft. The [self-review](paper/review.md) lists them.
- **Finish the source checks** marked partial, secondary or unverified in the [evidence ledger](paper/evidence.md), and search properly for prior work.
- **Pre-register** the hypotheses, codebook and failure conditions before any longitudinal pull.

## How to contribute

Start with [Getting started](CONTRIBUTING.md#getting-started) in the [contributor guide](CONTRIBUTING.md): read the draft, pick one thing to do, and email Nik to be added as a collaborator. The guide lists each kind of contribution with where to start and what to send, how to submit, and how credit and authorship work.

- **A quick contribution:** open an issue about one claim, source or design choice. You don't need to review the whole draft.
- **To become an author:** take on a component of the work, help write the paper, approve the final version and agree to be accountable for it. The guide explains each step.

## What is here

| Path | What it holds |
|---|---|
| [paper/draft.md](paper/draft.md) | The rough protocol draft |
| [paper/design-note.md](paper/design-note.md) | The founding evidence audit and paper plan, corrected after the source check |
| [paper/evidence.md](paper/evidence.md) | Each source, what was read, and whether it supports the claim |
| [paper/review.md](paper/review.md) | Self-review: ranked issues, repairs made and open decisions |
| [docs/DATA.md](docs/DATA.md) | The data the design needs, where it comes from, and what is confirmed |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Ways to help code, check, build and write the paper |

## Related papers

- [AI-Attributed Layoffs](https://github.com/nikbearbrown/ai-attributed-layoffs) asks the elimination question. This paper asks the reshaping question; the two share a rival table and a Revelio pull.
- [A New Shape for Work](https://github.com/nikbearbrown/a-new-shape-for-work) supplies the phase frame, O\*NET 31.0 task ratings and exposure layers.
- [AI Jobs Map](https://github.com/nikbearbrown/ai-jobs-map) has the three-company pilot and the rater protocol.
- [Reading Work Through Seven Facets](https://github.com/nikbearbrown/irreducibly-human-facets) can compare the phase profiles with course descriptions.
- [The Creative Engineer](https://github.com/nikbearbrown/the-creative-engineer) is the book and course this paper tests. The paper measures what employers advertise; the book says what engineers should do.

## Status and open decisions

- **Stage: rough protocol draft.** Nothing collected, coded or estimated.
- **Sources have had one AI-agent pass.** No person has reviewed it.
- **Blocking:** Revelio postings access and coverage years are unverified.
- **Conflict of interest:** the lead author teaches the thesis with Claude, and a key supporting study is by Anthropic. The design is pre-registered and adversarial for that reason.
- **Authorship and venue are not decided.**
- **Open for collaborators.** See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

Copyright (c) 2026 Humanitarians AI Incorporated.

- **Code:** MIT, in [LICENSE](LICENSE).
- **Documentation and the paper:** CC BY 4.0, in [LICENSE-CC-BY.md](LICENSE-CC-BY.md).
