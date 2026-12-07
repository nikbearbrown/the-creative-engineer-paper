# The Creative Engineer: Testing Handoff Collapse Against Its Rivals in Engineering Job Postings

*Rough protocol draft, 2026-12-06. Drafted with the Paper Orchestrator workflow from the [design note](design-note.md). Nothing here has been collected, coded or estimated. Future tense marks planned work. `[AUTHOR DECISION]`, `[DATA NEEDED]` and `[CITATION NEEDED]` mark what is still open. Sources are listed in the [evidence ledger](evidence.md).*

## Working abstract

*This abstract describes a plan. There are no findings.*

Agentic AI tools may let specialists do rough versions of neighboring work themselves instead of handing it to another specialist: an engineer sketches the interface a designer used to draw, a designer prototypes in code. We call this **handoff collapse**. If it is happening, engineering jobs should be shifting from building toward specifying, designing and verifying. The available evidence fits that story, but it fits three others as well. Entry-level build roles are being cut, which changes which postings survive. Employers raise stated requirements whenever labor is slack, and the 2022–2024 tech contraction was slack. And postings may add design and AI vocabulary without any change in the work. We propose a test that can lose. We define the *creative engineer* as a phase profile rather than a job title: an engineering role whose advertised work weights Specify, Design and Verify over Build while keeping Build-level technical requirements. We will code job-posting clauses into work phases, validated against human raters, and estimate an event study around November 2022 in which the shift is expected to scale with how concentrated each occupation's AI exposure is in Build tasks, measured before 2022. Matched firm-and-title pairs remove composition. A pre-AI slack window tests the cycle. Section-level parsing tests boilerplate. Hybrid-title counts and worker transitions test whether new roles are emerging. Predictions and failure conditions will be registered before any longitudinal data are pulled. The design measures what employers advertise, not how engineers spend their time, and it depends on historical posting text we have not yet confirmed access to.

## 1. Introduction

The claim that AI is turning engineers into designers is easy to illustrate and hard to test. Illustrations are everywhere: a back-end engineer who ships a working front end, a game designer who cleans and analyzes her own playtest data, a new job title such as "design engineer" at a well-funded startup. What is missing is evidence that separates this story from its rivals, each of which predicts that the average engineering job posting in 2026 will look more design-heavy than the average posting in 2021.

This paper sets out that test. It makes three moves. First, it splits the claim into one mechanism (handoff collapse, H1) and one observable consequence (role emergence, H2), and names one confound (composition, H3) and two rivals (cyclical upskilling, H4; language inflation, H5). Second, it defines the construct as a measurable profile of work phases instead of a title, so title fashion cannot carry the argument. Third, it fixes observations in advance that the hypotheses disagree about, and states what result would count against H1.

The paper also separates handoff collapse from **new production**: people making films, songs or software that nobody would have hired a specialist to make. New production shows that one person's reach has grown, but no handoff collapsed. It is outside the paper's scope except as a boundary.

The paper does not ask whether employment is rising or falling. A companion paper, [AI-Attributed Layoffs](https://github.com/nikbearbrown/ai-attributed-layoffs), asks the elimination question. Headcount enters here only where it could distort the content measures by changing which jobs survive.

**Conflict of interest.** The lead author teaches a course built on this thesis using Anthropic's Claude, and one of the strongest supporting studies is by Anthropic. The design is adversarial for that reason: predictions, failure conditions and the codebook are fixed before the longitudinal data are pulled (§6).

## 2. Background and related work

*Draft. Each claim below has had one AI-agent source check; see the [evidence ledger](evidence.md). Synthesis is by question, not by author.*

**Is there a mechanism by which reach extends?** Hampole, Papanikolaou, Schmidt and Seegmiller (NBER WP 33509) find that higher average task exposure to AI lowers labor demand, but that exposure *concentrated* in a few tasks offsets the loss, because workers reallocate effort to the tasks AI does not touch. That is the theoretical engine of H1, and it suggests the treatment variable used here (§4.3). Acemoglu and Restrepo (2019) give the broader frame: automation displaces labor from some tasks and reinstates it in new ones.

**Do people reach across specialties when given AI?** In a preregistered field experiment at Procter & Gamble, Dell'Acqua, Ayoubi and colleagues ("The Cybernetic Teammate", *Organization Science* 2026) found that without AI, R&D and commercial professionals proposed solutions within their own specialty, while with AI both proposed balanced solutions, and individuals with AI matched two-person teams without it. The task was an innovation workshop, not shipped work, so it shows reach in proposals, not a change in jobs.

**What does the division of labor look like inside AI-assisted sessions?** Hitzig and colleagues at Anthropic (2026) classified about 400,000 Claude Code sessions and report that users made most planning decisions and a minority of execution decisions, that the session mix moved away from fixing code toward operating software, writing and data analysis, and that task expertise, more than a coding background, predicted success. These data describe sessions, not jobs; every label comes from a Claude classifier; the vendor sells the tool. They are context, not evidence for H1.

**Is work being reorganized inside firms?** Humlum and Vestergaard (NBER WP 33777) link surveys of Danish workers in exposed occupations to administrative records and find precise nulls on earnings and hours alongside new tasks, the single most common being integration of AI into workflows (about a quarter of new tasks). That is reshaping without repricing, and it explains why a wage premium for creative engineering need not appear (§8).

**What does the Verify phase predict?** Bainbridge (1983) argued that automating routine work leaves people the harder job of monitoring and handling exceptions, while eroding the practice that built the skill to catch failures. That predicts Verify grows, and it predicts a training problem for juniors.

**What do employers say they want?** In the Lumina Foundation and Gallup survey of US hiring decision-makers (2026), employers ranked communication first and the ability to use AI tools last of eight skills; on AI skills, employers asked for the ability to direct AI tools and verify their output, which are Specify and Verify in this paper's terms. The panel is opt-in and counts employers, not jobs.

**Why the average posting is the wrong comparison.** Brynjolfsson, Chandar and Chen ("Canaries in the Coal Mine?") find, in ADP payroll data through June 2026, that employment of workers aged 22–25 in the most AI-exposed occupations, software developers among them, sits about 19% below that of less-exposed peers, with adjustment through headcount rather than base pay. The authors describe the result as descriptive, not causal. Indeed Hiring Lab (Gallacher 2026) reports that the most AI-exposed occupations declined most in postings from 2022 to 2026 and that the 2025–2026 software rebound skewed senior; it presents both as correlations. Both are compatible with H1, but together they mean the post-2022 pool of postings is a different mix of jobs from the pre-2022 pool. A before-and-after comparison of averages compares different jobs.

**Why upskilling might be the cycle.** Hershbein and Kahn (2018) show that the Great Recession accelerated routine-biased change in vacancy postings, and Modestino, Shoag and Ballance (2020) show employers raise stated requirements when workers are plentiful. The 2022–2024 tech contraction was such a period, and it began within months of ChatGPT's release.

**Evidence that cuts the other way.** LinkedIn's Economic Graph reports that the top skills in US software engineering postings moved from web development (JavaScript, CSS, HTML) in 2016–2020 to Python, cloud and AI-adjacent tools in 2021–2025; it attributes the hiring slowdown mainly to macro conditions. If interface work were gaining weight in engineering jobs, that is not the pattern one would expect. Anthropic's 2025 coding data, in which front-end languages and UI component work were heavily represented (the report itself warns the HTML share may be inflated by its Artifacts feature), reads two ways: the build side of front-end work being automated, which leaves its design side, or front-end work going away.

**Precedent for the measurement.** Atalay, Phongthiengtham, Sotelo and Tannenbaum (2020) measured within-occupation task change from newspaper job ads; Autor, Chin, Salomons and Seegmiller (2024) measured new work through new job titles. This paper follows both: task change from posting text (H1), new work from titles (H2).

**The gap.** We found no systematic count over time of "design engineer", "creative technologist" or "design systems engineer" postings, only practitioner commentary and staffing-firm marketing `[CITATION NEEDED: a real search of SSRN, NBER, arXiv and Google Scholar, with a search log]`. Nor did we find a study that tests a design shift in engineering postings against composition, cycle and boilerplate together. Both gaps rest on one AI-agent search and need a manual check (review M6).

## 3. Construct and hypotheses

### 3.1 The creative engineer as a phase profile

A posting's work is divided into phases. For engineering occupations we use the software specialization of the Shape of Work frame — Specify, Design, Build, Verify, Operate — mapped onto the universal phases (Understand, Plan, Produce, Check, Sustain, Coordinate). Coordinate cuts across all phases and is reported separately, not folded into Design.

A **creative-engineer profile** is an engineering posting that meets two conditions together:

1. **Design weight:** the Specify + Design + Verify share of its phase-diagnostic clauses exceeds the Build share.
2. **Technical floor:** it keeps Build-level technical requirements `[AUTHOR DECISION: the operational test — e.g. at least one Build-diagnostic requirement clause, or a named language/framework requirement at a stated level]`.

Design weight without the floor describes a product designer; the floor without design weight describes a front-end developer. A profile definition can be applied to any title, and it makes title growth a separate test (H2).

**Design decisions versus asset production.** Interface decisions — flows, wireframes, rough mockups, layout, interaction and error states — are coded Design at any fidelity. Final asset production — icons, illustrations, brand and marketing graphics — is coded Build. Generative AI substitutes most directly for asset production; this rule keeps an engineer absorbing UX decisions distinct from one generating images.

### 3.2 Hypotheses

| ID | Hypothesis | Role in the paper |
|---|---|---|
| H1 | **Handoff collapse.** Specialists do rough versions of adjacent work themselves, with AI. In engineering postings: more Specify, Design and Verify relative to Build. | Mechanism under test |
| H2 | **Role emergence.** Hybrid titles grow as a share of engineering hiring. | Observable consequence, tested separately |
| H3 | **Composition.** Build-heavy entry roles disappear, so surviving postings look more design-heavy without any role changing. | Confound; can coexist with H1 |
| H4 | **Cyclical upskilling.** Employers raise stated requirements when labor is slack. | Rival |
| H5 | **Language inflation.** Design and AI vocabulary appears as boilerplate; the work is unchanged. | Rival |

The observations that separate them are in the [design note, Part 1](design-note.md#part-1-turn-the-claim-into-hypotheses-that-can-lose). H1 is supported only if, together: within-seniority phase shares move toward Specify, Design and Verify; the move scales with pre-2022 BuildConc; no comparable move appears in a pre-AI slack window; and the move sits in stated responsibilities rather than boilerplate.

### 3.3 Two versions of handoff collapse

On the specialist's side, handoff collapse can take two forms, and the paper will report which the data show:

- **Draft-then-refine:** specialist roles persist and their postings move toward higher-level work (research, design systems, refining others' drafts).
- **Draft-replaces:** specialist postings fall at the same firms where generalist postings gain the adjacent clauses.

## 4. Data and measurement

*All planned. See [docs/DATA.md](../docs/DATA.md) for what is confirmed.*

### 4.1 Posting source (unit: job posting)

The longitudinal tests need posting text before and after November 2022, with occupation, seniority and firm identifiers. The planned source is **Revelio Labs job postings via WRDS**, which Hampole et al. used back to 2010. Only Revelio's sample table is confirmed visible to Northeastern `[DATA NEEDED: confirm the postings module and its text field, coverage years, and the WRDS terms for publishing aggregates]`. Our own sources — the January 2024 LinkedIn snapshot, employer-board snapshots and the three-company pilot — are all post-2022 and support only the cross-sectional and instrument parts of the paper.

**Sample.** US postings in engineering occupations (SOC 15-1250 software and related, 17-2000 engineers `[AUTHOR DECISION: exact SOC list]`) and, for the designer-side traces, design occupations (27-1020 designers, 15-1255 web and digital interface designers). Window: 2015 Q1 to the latest quarter, plus the slack window in §5.3. Near-duplicate postings are collapsed before coding.

**Seniority.** Revelio's seniority field, cross-checked against title keywords and stated years of experience `[AUTHOR DECISION: which governs when they disagree]`.

### 4.2 Clause coding (unit: clause)

Each posting is split into sections (responsibilities, requirements, about-us/benefits) and clauses. A clause is coded into a phase only if it contains a **phase-diagnostic** concept; generic skills (a programming language alone, "communication", Excel) are not coded. The outcome for each posting is its phase shares among diagnostic clauses. We will report the share of clauses that qualify.

The codebook starts from the Shape of Work phases and the Irreducibly Human Work Lexicon's phase-diagnostic concepts. It is frozen before any longitudinal pull.

**Validation.** HAI volunteer raters code a stratified sample (by occupation, seniority, year and section). We report Krippendorff's α among humans and between the model and humans, against a threshold set in advance `[AUTHOR DECISION: threshold, sample size]`.

**Coding model.** Because the course and one key source are tied to Anthropic, the primary coder will not be a single Claude model. `[AUTHOR DECISION: a non-Claude model as primary with Claude as a check, or two models from different vendors with disagreements sent to humans]`. Agreement across models is reported.

### 4.3 Treatment intensity: Build-concentrated exposure (unit: occupation)

$$
\text{BuildConc}_o = \frac{\sum_{t \in \text{Build}} w_t \, e_t}{\sum_{t} w_t \, e_t}
$$

$e_t$ is task-level AI exposure (Eloundou et al.'s task labels as the primary measure `[CITATION NEEDED: Eloundou et al., "GPTs are GPTs", with the O*NET version their labels use]`); $w_t$ is O\*NET task importance. O*NET task ratings are already imported for *A New Shape for Work* (O*NET 31.0). Each task is phase-coded with the same codebook as the postings.

BuildConc must not respond to the outcome. O*NET 31.0 postdates 2022, so we will compute BuildConc on tasks present in a pre-2022 O*NET release `[AUTHOR DECISION: which release, e.g. 25.x]` and report the share of exposure labels that match. A robustness version uses AEI task penetration, labelled as a post-period measure.

### 4.4 Titles (unit: posting title)

H2 uses the Design Engineering course's Track 2 (Creative Engineer) title list `[DATA NEEDED: the frozen list]`, matched to normalized titles. The share of engineering postings with a Track 2 title is reported by quarter, overall and excluding venture-funded firms `[DATA NEEDED: firm funding status — e.g. SEC Form D, already collected for the Reallocation Engine]`.

### 4.5 Worker transitions (unit: job spell)

Revelio Individual position histories give transitions from build titles into hybrid titles and into exit, before and after 2022 `[DATA NEEDED: Revelio Individual access, also blocking AI-Attributed Layoffs]`.

### 4.6 Effort survey (optional; unit: person)

Postings measure emphasis, not effort. An optional survey of Northeastern co-op supervisors or alumni, repeated a year apart, would ask what share of interface work currently passes through a separate designer. It needs IRB review. We will ask Northeastern Co-op whether its posting archive is available for research; if it is, it may be the longest longitudinal record of entry-level engineering work available to us.

## 5. Design

### 5.1 Main test: event study by Build concentration

For occupation *o*, seniority band *s* and quarter *q*, let SDV be the Specify + Design + Verify share of phase-diagnostic clauses. We estimate

$$
\text{SDV}_{osq} = \sum_{k \neq -1} \beta_k \, \mathbf{1}[q - q_0 = k] \cdot \text{BuildConc}_o + \alpha_{os} + \gamma_{sq} + \varepsilon_{osq}
$$

where $q_0$ is 2022 Q4. Occupation-by-seniority effects absorb level differences; quarter-by-seniority effects absorb shocks common to a seniority band across occupations. H1 predicts $\beta_k \approx 0$ before $q_0$ and $\beta_k > 0$ after. A second break around agentic-tool diffusion (2025) is a secondary test. The design note gives a [code sketch](design-note.md#specification).

**Two problems the design note's version did not handle** (review C2, M2):

- *Tech-specific slack.* Quarter-by-seniority effects absorb economy-wide slack, but the 2022–2024 contraction hit software occupations hardest, and software occupations are likely to have high BuildConc. That would load the cycle onto $\beta_k$. We add an occupation-level slack control — postings per unemployed worker or the occupational unemployment rate, by quarter `[DATA NEEDED: source]` — and report the estimate with and without it.
- *Few clusters.* Restricting to engineering and design occupations may leave only 15–30 SOC codes. Standard errors clustered by occupation are unreliable with so few; we will use a wild cluster bootstrap and report the number of clusters.

**Weighting.** `[AUTHOR DECISION: cells weighted by posting count, or equally]`. Both are reported.

### 5.2 Composition (H3): matched firm-and-title pairs

Take firm-and-title pairs that posted the same role both before 2022 and after 2025. Compare each pair's phase mix with itself. Composition across firms and titles drops out, so any change is the role being rewritten. We report how many pairs exist and how they differ from unmatched postings, since firms that keep posting the same title are not a random sample. A reweighted version matches the pooled sample on occupation, seniority and firm size. Separately, Revelio profiles give the transition matrix in §4.5.

H3 explains the shift if the pooled phase mix moves but matched pairs do not.

### 5.3 Cycle (H4): a pre-AI slack window

We rerun the phase measure in a slack period with no generative AI. The design note proposes 2008–2010, but Revelio postings may begin only in 2010 (review C1). The candidates are 2010–2012, the tail of the Great Recession, if Revelio covers it, or Lightcast (formerly Burning Glass) postings from 2007, which Hershbein and Kahn used `[DATA NEEDED: whether Northeastern has Lightcast access]`. 2015–2019 serves as a calm baseline.

H4 wins if a shift of similar size appears in the slack window.

### 5.4 Boilerplate (H5)

Section parsing (§4.2) lets us test whether the change sits in stated responsibilities or in about-us and benefits text. Near-duplicate templates are removed first. H5 wins if the shift disappears once boilerplate and templates are removed.

### 5.5 Direct traces of handoff collapse

| Trace | Source | H1 predicts |
|---|---|---|
| Handoff phrasing ("implement designs from our UX team") versus ownership phrasing ("prototype and design the UX") | Matched engineering postings | Handoff falls, ownership rises |
| Build language in designer postings ("prototype in code", "ship to production") | Designer postings at the same firms | Rises |
| Designer-to-engineer headcount ratio | Revelio workforce composition | Falls where engineering postings gain UX clauses |

The paper is strongest if at least two traces move together. The third trace also distinguishes draft-then-refine from draft-replaces (§3.3).

**Adjacent-function share.** The same measure generalizes: define each occupation's home tasks from O*NET and measure the share of a role's clauses that falls in a neighboring specialty's home tasks. `[AUTHOR DECISION: whether the generalization is in this paper or a follow-up; review M4]`.

### 5.6 Role emergence (H2)

Track 2 title share by quarter, with and without venture-funded firms. H2 fails if the share stays flat or grows only at a small set of venture-funded firms.

### 5.7 Firms' public claims

Some firms say AI lets new graduates take on more complex work earlier. Each claim supplies a matched pair: the same firm's early-career engineering title, before and after. If the claim is true, responsibilities should shift toward Specify, Design and Verify. If stated requirements rise while responsibilities stay the same, that looks like H4. These are case studies, reported descriptively.

## 6. Pre-registration and decision rules

Before any longitudinal pull we will register on OSF `[AUTHOR DECISION: confirm OSF]`: the codebook, the BuildConc definition and O*NET release, the hypotheses table, the specifications in §5 and these failure conditions:

1. **H1 fails** if within-seniority SDV shares do not move after 2022 Q4, or move equally in high- and low-BuildConc occupations.
2. **H4 wins** if the pre-AI slack window shows a shift of similar size `[AUTHOR DECISION: "similar" as a numeric ratio]`.
3. **H5 wins** if the shift disappears once boilerplate and templates are removed.
4. **Composition explains the shift** if the pooled mix moves but matched pairs do not.
5. **H2 fails** if Track 2 title shares stay flat or grow only at venture-funded firms.

**Lag.** Posting text may lag the work. We will register how long a lag to allow `[AUTHOR DECISION]` and plan one repeat on 2027 postings before reporting a null as an absence.

## 7. Feasibility and what the paper becomes without Revelio

The longitudinal tests (§5.1–5.3, 5.5, 4.5) depend on historical posting text and worker histories. If Revelio postings are not available with text, or not before 2022, the paper becomes descriptive: the construct, the validated instrument, cross-sectional creative-engineer profiles from the 2024 LinkedIn snapshot and employer boards, and title counts going forward. That version suits a design venue (*She Ji*) and must not be titled as evidence of a shift.

Power is unknown until the number of matched pairs and the number of occupation-seniority cells are counted `[DATA NEEDED: counts from the Revelio sample table]`.

## 8. Limits and claim boundary

- **Emphasis, not effort.** Even a clean result supports "employers advertise more Specify, Design and Verify work", not "engineers spend more time designing". The abstract says so.
- **Pay.** Reshaped work may not be repriced; Humlum and Vestergaard and the Canaries paper both find no pay adjustment. A null on wages does not test H1.
- **Normative versus descriptive.** The course says what engineers *should* decide; this paper measures what employers advertise. The two are kept apart.
- **Profile data.** Revelio postings and profiles over-represent white-collar and tech work; that suits this paper's population but limits generalization.
- **New production** is out of scope.

## 9. Ethics, data access and disclosure

Only aggregates from licensed WRDS data will be published, after checking the vendor's terms; no row-level posting text or worker records go in this repository. The optional survey needs IRB review before any contact. The conflict of interest in §1 will be disclosed. AI assistance in drafting and coding will be disclosed; this draft was written with an AI assistant and checked once by AI agents.

## 10. Relation to other papers

- **[AI-Attributed Layoffs](https://github.com/nikbearbrown/ai-attributed-layoffs)** asks the elimination question; H3 here is its thesis. The two papers should share a rival table and a Revelio pull, and cite each other.
- **[A New Shape for Work](https://github.com/nikbearbrown/a-new-shape-for-work)** supplies the phase frame, O*NET 31.0 task ratings and exposure layers.
- **[AI Jobs Map](https://github.com/nikbearbrown/ai-jobs-map)** supplies the three-company pilot and the rater protocol.
- **[Reading Work Through Seven Facets](https://github.com/nikbearbrown/irreducibly-human-facets)** and the Irreducibly Human course comparison can use the phase profiles: if creative-engineer profiles rise, do Northeastern course descriptions show the same mix?

## Venue

Let the result pick the venue (design note, Part 7): *Work and Occupations* if the event study is clean and the rivals fail; *She Ji* if the paper is mainly construct, instrument and description. Preprint on arXiv and SSRN first. `[AUTHOR DECISION]`

## References

Sources, their identity as checked and what each supports are in the [evidence ledger](evidence.md). A formatted reference list will be built once the source checks are complete.
