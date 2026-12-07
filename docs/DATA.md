# Data plan

*2026-12-06. What the design needs, where it comes from and what is confirmed. Checked against the [Humanitarians AI dataset catalog](https://github.com/nikbearbrown/hai-research/tree/main/datasets), which lists these sources in [its Creative Engineer section](https://github.com/nikbearbrown/hai-research/tree/main/datasets#the-creative-engineer), and its [WRDS guide](https://github.com/nikbearbrown/hai-research/blob/main/datasets/wrds-ai-exposure.md), metadata only. No file-level inventory has been run, and no data are in this repository.*

## What each part of the design needs

| Part of the design | Needs | Source | Status |
|---|---|---|---|
| Main event study (draft §5.1) | Posting text 2015–present with SOC, seniority, firm ID | Revelio job postings on WRDS | **Access unverified.** Only `revelio_samp` is confirmed visible. |
| Matched pairs (§5.2) | Same firm and title posted before 2022 and after 2025 | Revelio job postings | Unverified; number of pairs unknown |
| Cycle placebo (§5.3) | Posting text in a pre-AI slack window (2008–2012) | Revelio, if it reaches back; otherwise Lightcast (Burning Glass) | **Unknown.** Revelio may start in 2010; Lightcast access not checked |
| Worker transitions (§4.5) | Position histories by title | Revelio Individual (`revelio_individual`) | Unverified; same blocker as AI-Attributed Layoffs |
| Designer-to-engineer ratio (§5.5) | Firm headcount by role | Revelio Workforce Dynamics | Unverified |
| Occupational slack control (§5.1) | Unemployment or postings per unemployed by occupation and quarter | CPS microdata or BLS `[to choose]` | Not started |
| BuildConc (§4.3) | O*NET task ratings from a pre-2022 release; task-level exposure labels | O*NET archive; Eloundou et al. task labels | O*NET 31.0 ratings **imported** for A New Shape for Work (18,420 task pairs, 911 occupations). Pre-2022 release and Eloundou labels **not imported**. |
| Instrument validation (§4.2) | Coded clauses with human ratings | Three-company work-profile pilot (794 usable descriptions) | **Used in pilot**; reliability not yet reported |
| Cross-sectional profiles (§7 fallback) | Post-2022 posting text | LinkedIn snapshot, January 2024 (1,149,342 US rows before deduplication); employer-board snapshots | **Used** in A New Shape for Work; single snapshot |
| Title emergence (§5.6) | Normalized titles over time; firm funding status | Revelio postings; SEC Form D (collected for the Reallocation Engine) | Revelio unverified; Form D collected |
| Effort survey (§4.6, optional) | Consented responses | Northeastern co-op supervisors or alumni | Not started; needs IRB |

## Answers to the design note's inventory questions (from the catalog)

1. **Which datasets have observations both before November 2022 and after January 2025?** None that we hold. Only Revelio postings (unverified access) and Lightcast (unchecked) could.
2. **Which have posting text together with seniority?** The January 2024 LinkedIn snapshot (seniority field present per the A New Shape for Work manifest `[to confirm]`) and Revelio postings. The employer-board snapshots have text only on selected dates.
3. **Are O*NET Task Ratings imported? Is any task-level exposure file present?** Task ratings: yes, O*NET 31.0, for A New Shape for Work. Task-level exposure: AEI task penetration is used there; Eloundou et al.'s task labels are not imported.
4. **Which O*NET versions are present?** 31.0 (A New Shape for Work) and 30.2 (the Work Lexicon). No pre-2022 release.

## Decisions that change what we collect

- Whether WRDS gives us Revelio postings *with text*, and from which year. If not, the paper becomes descriptive (draft §7).
- Whether to pay for nothing: Lightcast is usually licensed separately. Under the "no fees" rule, the cycle test may need to use whatever Revelio covers.
- The WRDS and Revelio terms for publishing aggregates, and a minimum cell size.

## Rules

Never commit licensed records (Revelio, Lightcast), row-level posting text from licensed sources, or derived files that disclose them. Commit code, the codebook, and aggregate tables cleared under the vendor terms.
