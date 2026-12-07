# The Creative Engineer: What the Evidence Supports, What It Doesn't, and How to Make It a Paper

*Evidence audit and paper plan, December 6, 2026. This is the founding design note. The [protocol draft](draft.md) is built from it. Where a source check or the dataset catalog showed the note was wrong, the text is corrected in place and the correction is listed in the [evidence ledger](evidence.md).*

## The question

The paper asks whether the content of jobs is changing: what people do day to day. The thesis is that agentic tools let specialists do rough versions of adjacent work themselves, with AI, instead of handing that work to a separate person. A back-end engineer, who understands the back end better than anyone, can now build a simple interface that an experienced UX designer then develops. A game designer can format and analyze data instead of handing it to an analyst. Call this **handoff collapse**: the boundary between specialties moves inside one person's job, and what gets handed off changes from a request or a spec to a working draft. The specialists stay specialists; their reach extends.

Separate this from a related effect: **new production**. Someone who could not have made a film or a song at all five years ago, because it took a camera, actors, a studio or a trained composer, can now make one. Those artifacts are existence proofs that what one person can produce has expanded, and they settle the capability question. But no specialist was ever going to be hired for that work, so no handoff collapsed. Handoff collapse changes existing jobs; new production adds output that otherwise wouldn't exist. Measure them separately, because their labor-market consequences differ. The first changes specialists' work directly. The second competes with professional work only at scale, as with stock footage or library music.

The paper does not ask whether employment is rising or falling. Headcount evidence appears only where it could distort the content measures, by changing which jobs survive.

## The short answer

There is a paper here, but not the one the question is shaped to find. Searching for evidence *that* roles are shifting toward design produces a paper a reviewer can dismiss in one paragraph, because every piece of supporting evidence available today has an equally good rival explanation. The strongest single study pointing this way also comes from Anthropic, a vendor, and was measured with Claude-based classifiers. A paper that leans on it while the companion course teaches Claude will be read as advocacy unless the design is adversarial.

As of December 2026, the evidence supports three narrower claims:

1. **Inside AI-assisted work sessions,** humans keep most planning decisions and hand off most execution decisions.
2. **Inside firms,** tasks are being reorganized (new oversight and integration tasks appear) without measurable changes in earnings or hours.
3. **In the labor market,** the clearest signal is an entry-level employment decline in exposed occupations. That doesn't contradict reshaping, since roles can be cut and the surviving ones can change at the same time. But it creates a measurement trap: the average posting can look more design-heavy simply because of which roles survived.

The paper worth writing tests the Creative Engineer hypothesis against its rivals, with predictions stated in advance. It would use the one source with enough time depth to settle the question (Revelio via WRDS) and the one instrument nobody else has (phase-tagged Shape of Work coding). If the hypothesis survives, the paper is strong. If it doesn't, the paper is still publishable, arguably more important, and the course needs to know.

**Note on the datasets.** The first version of this note reconstructed the dataset map from memory. Part 4 has since been checked against the [Humanitarians AI dataset catalog](https://github.com/nikbearbrown/hai-research/tree/main/datasets) (metadata only); see [docs/DATA.md](../docs/DATA.md).

---

## Part 1: Turn the claim into hypotheses that can lose

"Roles are shifting from building to design" bundles two claims. It faces two rivals that predict much of the same surface data, plus one process (H3) that can run alongside it and mimic it.

| ID | Hypothesis | Mechanism |
|---|---|---|
| H1 | **Handoff collapse** | Specialists do rough versions of adjacent work themselves, with AI, instead of handing it off. Engineers sketch interfaces instead of waiting for a designer. Designers format and analyze data, or prototype in code, instead of handing off to an analyst or engineer. In engineering roles, this shows up as more Specify, Design and Verify work relative to Build. |
| H2 | **Role emergence** | New hybrid titles (design engineer, creative technologist, design systems engineer, AI engineer, forward deployed engineer) grow as a share of engineering hiring. |
| H3 | **Elimination and composition** (confound) | Build-heavy entry roles disappear. This can coexist with H1, so it isn't a rival claim. It's a confound: the surviving stock can look more design-heavy because of which roles were kept, even if no kept role changed. |
| H4 | **Cyclical upskilling** (rival) | Employers raise stated requirements whenever labor is slack. The 2022–2024 tech contraction would inflate senior, design and architecture language for reasons unrelated to AI (Hershbein & Kahn 2018; Modestino, Shoag & Ballance 2020). |
| H5 | **Language inflation** (rival) | Postings add AI, ownership and design vocabulary as boilerplate while the work itself is unchanged. |

The paper's value lies in observations that separate these:

| Observation | H1 | H2 | H3 | H4 | H5 |
|---|---|---|---|---|---|
| Phase mix shifts toward Specify, Design and Verify *within* a seniority level | Yes | — | No | Yes | Yes |
| Shift scales with how concentrated an occupation's AI exposure is in Build tasks (fixed pre-2022) | Yes | Yes | No | No | Weakly |
| Same shift appears in no-AI slack periods (2008–2010, or 2015–2019 as a calm baseline) | No | No | — | Yes | No |
| Hybrid-title share rises | Maybe | Yes | No | No | Maybe |
| Revelio profiles show incumbents moving from build titles into hybrid titles | Yes | Yes | No | No | No |
| Change sits in boilerplate sections rather than stated responsibilities | No | No | No | No | Yes |
| Junior headcount falls while junior posting content stays the same | No | No | Yes | — | — |

H1 survives only if it wins rows 1, 2, 3 and 6 together. Row 1 alone is not evidence: three of the five hypotheses predict it.

---

## Part 2: What the existing evidence says

### Consistent with the thesis

**Dell'Acqua, Ayoubi et al., "The Cybernetic Teammate" (*Organization Science*, 2026; earlier HBS WP 25-043 and NBER WP 33641).** This is the most direct test of handoff collapse so far. In a preregistered field experiment, Procter & Gamble professionals working on real product-innovation challenges were randomly assigned to work with or without AI, alone or in pairs. Without AI, R&D professionals proposed mostly technical solutions and commercial professionals mostly commercial ones. With AI, both produced balanced solutions regardless of background, and individuals with AI matched the performance of two-person teams without it.

*Limits:* the study used an innovation workshop task, not shipped work. It shows people reaching across specialties in their proposals, not a change in anyone's job.

**Anthropic, "Agentic coding and persistent returns to expertise" (Hitzig et al., June 16, 2026).** The study covers about 400,000 Claude Code sessions from about 235,000 people, October 2025 to April 2026. Users made about 70% of planning decisions and about 20% of execution decisions. The share of sessions spent fixing broken code fell from 33% to 19%, operating software rose from 14% to 21%, and writing plus data analysis roughly doubled, from about 10% to 20%. Expertise rated at the task predicted success, with most of the gain between novice and intermediate. Coding background mattered little: verified success was about 30% for software occupations and about 26% for everyone else. This is the closest existing measurement of the conductor division of labor.

*Limits:* the data describe sessions, not jobs. Every label comes from a Claude Sonnet 4.6 classifier. Real-world outcomes are unobserved. Anthropic sells the tool.

**Humlum & Vestergaard, "Still Waters, Rapid Currents" (NBER WP 33777, retitled from "Large Language Models, Small Labor Market Effects").** The study links surveys of 25,000 Danish workers at 7,000 workplaces in 11 exposed occupations to administrative records. Effects on earnings and hours are precise nulls, yet the structure of work moves. New tasks appear, and AI integration is the single most common new-task category, about 26%: fine-tuning assistants, writing usage policies, building chatbots into workflows (content-generation tasks together are larger, about 42%). About 8% of users took on entirely new tasks even without employer initiatives, rising to about 17–18% where employers actively encourage adoption. This is the best evidence for *reshaping without repricing*.

**Hampole, Papanikolaou, Schmidt & Seegmiller, "Artificial Intelligence and the Labor Market" (NBER WP 33509).** The paper uses Revelio resume and posting data from 2010 to 2023. Higher average task exposure lowers labor demand, but *concentration* of exposure in a few tasks offsets the losses, because workers reallocate effort to the tasks AI doesn't touch. This is the theoretical engine of the Creative Engineer claim, and it is directly testable with the phase coding (Part 5).

**Bainbridge, "Ironies of Automation" (1983).** This is the older anchor for the Verify phase. Automating routine work leaves people with monitoring and exception handling, which is harder than the work that was automated. It also erodes the skill needed to catch failures, because people stop practicing the routine work that built that skill. The paper predicts that Verify work grows. It also predicts a training problem for juniors, which links to the entry-level evidence.

**Indeed Hiring Lab (Gallacher, "AI and Job Postings: From Destruction to Creation?", July 8, 2026).** Of the rebound in US software development postings between May 2025 and May 2026, 71% came from senior roles and 37% from roles with AI in the title. The two groups overlap, so the shares don't add. A senior skew fits H1, but it fits H3 equally well.

**Anthropic Economic Index, software development report (April 28, 2025).** JavaScript and TypeScript made up 31% of coding interactions (Claude.ai and Claude Code, weighted equally) and HTML and CSS another 28%; the report warns the HTML share may be inflated by Claude.ai Artifacts. UI/UX component development was among the top tasks, at 12%. Front-end, user-facing work was where agentic automation hit first. This reads two ways. Either the build side of front-end work is being automated, which leaves its design side, or front-end work is simply going away.

**Lumina Foundation and Gallup, "What Employers Value: College Degrees, Human Skills and Hiring in the Age of AI" (December 2, 2026).** In a survey of 2,500 US hiring decision-makers (opt-in web panel, August 5–18, 2026), 68% said AI has changed the skills they seek in entry-level hires. More said AI increased their entry-level hiring (34%) than decreased it (23%), and 42% reported no change. Communication ranked first, rated very important by 83%. Ability to use AI tools ranked last (30%). Critical thinking was the hardest skill to find in new hires (secondary coverage; to check against the full report). On AI skills, the press release says employers want the ability to direct AI tools and verify their output. In phase terms, that is Specify and Verify. The skills result is the useful part for this paper: employers say judgment matters more than tool fluency, which matches the Anthropic finding that domain expertise predicts success more than coding background does.

Treat the hiring numbers cautiously. They count employers, not jobs, so one large firm cutting hundreds of junior roles weighs the same as one small firm adding a single hire. The panel is opt-in, and employers attribute the change to AI themselves. For those reasons the survey doesn't contradict the payroll evidence in Canaries.

### Declines: compatible with the thesis, but a measurement trap

None of these declines refutes the claim that kept roles are changing. Hampole et al. model exactly that combination: substitution in exposed tasks alongside reallocation of effort in the roles that remain. What the declines change is the comparison. Once the mix of jobs has shifted, a before-and-after comparison of average postings compares different jobs, not the same jobs changing.

**Brynjolfsson, Chandar & Chen, "Canaries in the Coal Mine?" (August 2025; revised August 2026 with ADP data through June 2026).** The current version leads with a descriptive gap: employment of workers aged 22–25 in the most AI-exposed occupations is about 19% below trend relative to less-exposed peers. Earlier versions reported 13% relative to July 2025 data, after firm controls. Software developers are among the exposed occupations shown. (An earlier note cited a ~20% decline for developers aged 22–25; that figure is not in the current paper.) Adjustment runs through employment, not base pay. Declines concentrate where AI substitutes for rather than complements workers. The authors call the results descriptive, not causal; they weaken with education controls, and some divergence predates generative AI. It is the strongest labor-market fact of the period, though not a causal one. It says entry-level roles are being cut, not that the remaining roles stayed the same.

**Indeed Hiring Lab.** Between 2022 and 2026, AI-exposed occupations, software development included, led the overall decline in job postings. Combined with the senior skew of the 2025–2026 rebound, this means the post-2022 posting pool is a different mix of jobs from the pre-2022 pool.

### Still unexplained

**LinkedIn Economic Graph, US Software Engineer Talent Landscape (February 2026).** The top skills in software engineering postings from 2016 to 2020 were web development skills (JavaScript, CSS, HTML). From 2021 to 2025 they were Python, cloud and AI-adjacent tools. If design-adjacent front-end work were gaining weight, you would not expect this pattern. It needs explaining rather than ignoring. Note that LinkedIn attributes the software-engineering hiring slowdown mainly to macro conditions, not to AI.

**The pay null.** If creative engineering were the scarce, more valuable form of the job, a wage premium should eventually show up. Humlum & Vestergaard find no earnings effects in Denmark, and Canaries finds adjustment through headcount, not pay. That doesn't refute H1, but the paper has to explain why reshaped work isn't being repriced.

### The design engineer title: anecdote, not data

No systematic count of design engineer, creative technologist or design systems engineer postings over time was found. What exists is practitioner commentary (UX Collective, Frontend Masters, Vercel's manifesto, job-board snapshots at well-funded startups), a live snapshot site, an industry report on AI-tagged titles (Autodesk, 2026), and staffing-firm marketing. **That gap is a contribution our data can fill.** One naming problem: at least one staffing firm (Artisan Talent, March 2026) already promotes "creative engineering" as a role it helps clients hire for, so the paper needs to define its construct rather than assume the title is new.

### The chapter's claim versus the data

The course chapter says Claude "cannot decide which problem deserves attention." In the Anthropic data, users make about 70% of planning decisions, which means Claude makes about 30%, and in some sessions most of them. The chapter's statement is normative (who *should* decide). The paper's claims must be descriptive (who *does* decide, and whether that is changing). Keep the two registers apart in the paper, or reviewers will read it as the course's syllabus with a methods section attached.

---

## Part 3: Define the construct before measuring it

Define the creative engineer as a **phase profile, not a job title**: an engineering role whose advertised work gives more weight to Specify, Design and Verify than to Build, *while keeping Build-level technical requirements*.

The definition has two conditions, and both matter. Design weight without a technical requirement describes a product designer. A technical requirement without design weight describes a front-end developer. The creative engineer is the conjunction. A profile definition can be measured across any title, it is immune to recruiter fashion, and it turns title growth into a separate test (H2) instead of the whole argument.

**Separate design decisions from asset production.** Generative AI substitutes for producing visual assets. A Goldman Sachs note by Sarah Dong, reported in December 2026, names graphic design among the occupations already showing AI-related employment weakness (secondary coverage only; the primary note was not found). Goldman puts the overall effect as modest. The creative engineer thesis is about deciding how something should work and what the user sees, at any fidelity. So the codebook should code interface decisions as Design whether they are rough or polished: flows, wireframes, rough mockups, layout, and interaction and error states. It should code final asset production (icons, illustrations, brand and marketing graphics) as Build. Under this rule, an engineer sketching a rough UX before building counts as design work, which is the case this paper is about. Merge decisions and assets into one code, and the paper can't tell an engineer absorbing UX decisions from one generating images.

**Use the Design Engineering course's Track 2 (Creative Engineer) job-title list as the title set for H2.** The paper then tests the course's own job mapping directly, and a null result says something actionable about the syllabus.

Fix the phase frame once and document it. For engineering occupations, use the software specialization (Specify, Design, Build, Verify, Operate) as a mapped subset of the universal Shape of Work phases (Understand, Plan, Produce, Check, Sustain, Coordinate). Coordinate cuts across all of them and should be reported separately, not folded into Design.

---

## Part 4: What the datasets can and can't show

Checked against the dataset catalog on 2026-12-06 (metadata only; see [docs/DATA.md](../docs/DATA.md)).

| Dataset | Time depth | Can show | Can't show |
|---|---|---|---|
| **Shape of Work company pilot** (3 companies, 794 usable descriptions, six phases) | One snapshot | Instrument validity, inter-rater reliability, cross-firm phase profiles | Any *shift*, since it has no pre-period |
| **LinkedIn job-ad snapshot, January 2024** (1,149,342 US rows before deduplication) | One snapshot, already post-ChatGPT | Phase profiles by title at scale | Change since 2022 |
| **Employer-board snapshots** (Lectern, Job Explorer, AI Jobs Map pulls) | Daily metadata; description text only on selected dates, mostly 2025–2026 | Current phase profiles by title; H2 title counts going forward | Change since 2022 |
| **O\*NET 31.0** (18,420 rated occupation-task pairs across 911 occupations, imported for *A New Shape for Work*) | Multiple database versions available from O*NET | Phase weight of *occupational tasks*; version-to-version task statement changes | Fast change, because O\*NET updates occupations on multi-year cycles. A task rating is not time spent. |
| **Exposure measures** (Eloundou GPT-4 and human β, Microsoft applicability, AEI task penetration; BLS AI exposure categories; Yale Budget Lab harmonization) | Static or recent | Where exposure falls *within* an occupation, by phase. This is the treatment variable. | Outcomes, since exposure is potential, not change. Several measures share inputs, so they are not independent. |
| **Revelio via WRDS** (postings and individual profiles) | Postings back to at least 2010 (per Hampole et al.); only `revelio_samp` is confirmed visible to Northeastern | Pre/post phase mix within occupation and seniority; title emergence; *individual transitions* from build titles to hybrid titles | Anything shareable at row level. Only aggregates publish. |
| **Irreducibly Human Work Lexicon** | n/a | The phase-tagging vocabulary and a list of phase-diagnostic concepts | Not data on its own |
| **Anthropic Economic Index public releases** | Release-to-release since 2025 | Collaboration modes over time (directive versus iterative) as context | Labor-market outcomes |

**The decisive point:** only Revelio has a pre-period. Everything else is either cross-sectional or measures exposure rather than change. Without Revelio, or another longitudinal postings source, this paper can describe current creative-engineer profiles. It cannot show a shift. Scope the title accordingly.

---

## Part 5: The core design

### Measurement

Code clauses, not whole ads, into phases, and count only *phase-diagnostic* concepts. Python, communication and Excel appear everywhere and say nothing about phase. Each posting's outcome is its phase shares among diagnostic clauses. Report what share of clauses qualified.

Validate the coding the way the AI Jobs Map paper plans to: HAI volunteer raters on a stratified sample, Krippendorff's α for humans versus humans and for the model versus humans, and a codebook frozen before the Revelio pull.

### Measuring handoff collapse directly

Handoff collapse leaves four observable traces. The paper is strongest if at least two of them move together.

| Trace | Source | Handoff collapse predicts | What it rules out |
|---|---|---|---|
| Handoff language versus ownership language in engineering postings ("implement designs from our UX team" versus "prototype and design the UX") | Matched firm-and-title postings | Handoff phrasing falls; ownership phrasing rises | Composition, because each firm and title is compared with itself |
| Build language in designer postings ("prototype in code," "ship to production") | Designer postings at the same firms | Rises | Engineers absorbing UX while designers are simply cut |
| Designer-to-engineer headcount ratio per firm | Revelio workforce composition | Falls at firms where engineering postings gain UX clauses | Design budgets cut for unrelated reasons, which predicts no change in engineering posting content |
| How people split their time on interface work | Time-use or diary survey of working engineers and designers, repeated over time | Share of UI work that passes through a separate designer falls | Posting language changing while the work doesn't |

The first three use data we can get. Only the fourth measures day-to-day effort directly, because postings measure what employers ask for, not how the week is spent. Ask about the present and repeat the survey, rather than asking people to recall how they worked in 2022.

Two existing facts already point at both directions of the collapse. UI/UX component development was among the top tasks in Anthropic's 2025 coding data, so engineers are using agents for interface work. And Arts, Design and Media is among the largest non-software occupation groups using Claude Code (Anthropic, June 2026), so designers are building, not only engineers designing. Test both directions, since a hybrid role can form from either side.

**Generalize beyond the interface.** The same measure works for any pair of neighboring specialties. Define each occupation's home tasks from O\*NET. Then measure the share of a role's posting clauses, or of its survey-reported time, that falls in a neighboring specialty's home tasks: engineers reaching into UX, designers and game designers reaching into data work, analysts reaching into building. Call this **adjacent-function share**.

**The question inside the thesis: does the specialist still refine the draft?** The thesis assumes the rough interface goes to an experienced UX designer who develops it. In a second version, the draft ships and the UX role shrinks. Both versions are handoff collapse on the engineer's side; they differ on the specialist's side:

- **Draft-then-refine** predicts that specialist roles persist and their postings move toward higher-level work: research, design systems, refining other people's drafts.
- **Draft-replaces** predicts that specialist postings fall at the same firms where generalist postings gain the adjacent clauses.

Report which version the data show. The course and the labor-market story both depend on the answer.

### Treatment intensity: where exposure falls

Hampole et al. show that *concentrated* exposure enables reallocation. The phase version of that measure is the share of an occupation's AI exposure that falls on Build tasks:

$$
\text{BuildConc}_o = \frac{\sum_{t \in \text{Build}} w_t \, e_t}{\sum_{t} w_t \, e_t}
$$

Here $e_t$ is task-level exposure (Eloundou et al. publish task-level labels) and $w_t$ is O\*NET task importance or frequency. Fix the measure on pre-2022 task lists so it can't respond to the outcome.

H1 predicts that high-BuildConc occupations shift toward Specify, Design and Verify after 2022 *more* than low-BuildConc occupations, within seniority. H3 predicts the shift tracks junior share, not BuildConc.

### Specification

```python
import pandas as pd
import statsmodels.formula.api as smf

# clauses: one row per phase-diagnostic clause, with soc, seniority, quarter, phase
shares = (clauses.groupby(["soc", "seniority", "quarter", "phase"]).size()
                 .unstack(fill_value=0))
shares = shares.div(shares.sum(axis=1), axis=0).reset_index()
shares["sdv"] = shares[["Specify", "Design", "Verify"]].sum(axis=1)

# build_conc: fixed per occupation, computed from pre-2022 O*NET tasks
panel = shares.merge(build_conc, on="soc")
panel["rel_q"] = panel["quarter_index"] - panel["q_2022q4"]  # quarters relative to ChatGPT release

model = smf.ols(
    "sdv ~ C(rel_q, Treatment(-1)):build_conc"
    " + C(soc):C(seniority) + C(quarter):C(seniority)",
    data=panel,
).fit(cov_type="cluster", cov_kwds={"groups": panel["soc"]})
```

Occupation-by-seniority fixed effects absorb level differences. Quarter-by-seniority fixed effects absorb market-wide shocks hitting each seniority band, which is the H4 channel. The event-study coefficients should be flat before 2022 Q4. A second break around agentic tool diffusion (2025) is a natural secondary test, because the Anthropic data suggest that's when the division of labor moved fastest.

### Checks aimed at each rival

1. **H3 (composition):** the cleanest test of "the kept roles changed" is a matched-pair design. Take firm-and-title pairs that posted the same role both before 2022 and after 2025, and compare each pair's phase mix with itself. Composition across firms and titles drops out, so any change is the role itself being rewritten. Run everything else within seniority as well. Separately, use Revelio profiles to build a transition matrix from build titles into hybrid titles and into exit, comparing pre and post 2022. That shows whether incumbents move into reshaped roles or leave.
2. **H4 (cycle):** rerun the same phase measure in 2008–2010, a slack period with no generative AI. If the same shift appears there, the post-2022 shift is mostly cycle.
3. **H5 (boilerplate):** parse postings by section (responsibilities, requirements, about-us). Remove near-duplicate templates. Test whether the change sits in stated responsibilities or in boilerplate.
4. **Firm adoption:** where firm-level AI hiring or adoption can be measured, test whether shifts concentrate in adopting firms. Hampole et al. find that adoption raises demand at the firm level, which is a further channel to separate out.
5. **Firms' public claims:** some firms say AI lets new graduates take on more complex work earlier. Google's position, as paraphrased by Benzinga in December 2026, is one example. Each such claim comes with a ready-made matched pair: the same firm's early-career engineering title, before and after. If the claim is true, the responsibilities sections should shift toward Specify, Design and Verify, and Revelio should show whether early-career headcount at that firm held up. A firm that raises the bar without changing the job looks like H4 instead: stated requirements rise while responsibilities stay the same.

### Claim boundary: postings measure emphasis, not effort

Even a clean result supports "employers advertise more Specify, Design and Verify work." It does not support "engineers spend more time designing." State that boundary in the abstract. For effort evidence, the realistic complements are the Anthropic session data (as context, with the vendor caveat) and an IRB-approved survey of Northeastern co-op supervisors or alumni on time by phase, then versus now. Northeastern's co-op posting archive could be a uniquely long longitudinal source for entry-level engineering work, if it is accessible to research. Ask Co-op; we don't know that it is.

---

## Part 6: What would change our mind

Pre-register these on OSF before pulling Revelio, along with the codebook and the BuildConc definition:

1. **H1 fails** if within-seniority phase shares don't move after 2022, or move equally in high- and low-BuildConc occupations.
2. **H4 wins** if the 2008–2010 window shows a shift of similar size.
3. **H5 wins** if the shift disappears once boilerplate sections and templates are removed.
4. **Composition explains the shift** if the pooled phase mix moves but matched firm-and-title pairs don't. Declines alone don't decide this, since both processes can run at once.
5. **H2 fails** if Track 2 title shares stay flat, or grow only at a small set of venture-funded firms. In that case the title is a startup-ecosystem phenomenon, not an occupational one.

One caution on a null result: posting text lags the work. Even a firm arguing that AI makes new graduates more valuable (Cognizant's chief people officer, Kathy Diaz, quoted by Benzinga in December 2026) says employers are behind in redesigning roles, skills and career paths. A flat result in 2025–2026 postings could mean the work changed before the job descriptions did. Pre-register how long a lag to allow, and plan one repeat on 2027 postings before reporting a null as an absence.

Pre-registration costs a week. It is also the only thing that makes a supportive result credible coming from someone who teaches the thesis.

---

## Part 7: Where to publish

The rule is to publish only where Northeastern's agreements cover the cost or nobody charges. Per the library page (agreements section updated December 4, 2026; counts change, so check again before submitting): ACM APCs are fully covered; Sage is unlimited for Premier and Gold journals; Wiley hybrid and gold are covered; Springer Nature hybrid and subscription journals are covered (fully open access Springer journals and Nature journals are excluded); Elsevier has 23 APCs for all of 2026, Core-Hybrid journals only; and Taylor & Francis has 1 APC left for 2026. In any hybrid journal, the subscription route costs nothing, so the agreements matter mainly for open access, which we want if the dataset is part of the contribution.

| Venue | Framing it rewards | Cost under the rule | Notes |
|---|---|---|---|
| **arXiv** (econ.GN, cs.CY) **+ SSRN** | Preprint | Free | Post first; this stakes the construct definition and the instrument |
| ***She Ji: The Journal of Design, Economics, and Innovation*** | Design plus economics plus innovation | An APC exists but Tongji pays it in full, so authors pay nothing | Best fit for the title and for a measurement-plus-concept paper; impact factor listed as 1.8 (year not stated); CC BY-NC-ND |
| ***Work and Occupations*** (Sage) | How occupations change | Sage OA covered | Strongest fit if the Revelio event study holds |
| ***ILR Review*** (Sage) | Labor and industrial relations with identification | Sage OA covered | Only if identification is clean; high bar |
| ***New Technology, Work and Employment*** (Wiley) | Technology and work organization | Wiley covered | Receptive to mixed methods, such as postings plus a co-op survey |
| ***Empirical Software Engineering*** (Springer) | Software engineering workforce measurement | Springer hybrid covered | Good if the paper leads with software occupations |
| ***ACM TOSEM*** / ***PACM HCI*** (CSCW) | Software engineering or HCI | ACM APCs covered | CSCW and ICSE tracks require conference registration; decide whether that counts as paying to publish |

Check every candidate for a submission fee before submitting, since several economics and management journals charge one. Also check its data policy for restricted (WRDS) data.

**Recommendation:** let the Revelio result pick the journal. If the event study is clean and the rivals fail, submit to *Work and Occupations*. If the paper ends up mostly descriptive and conceptual (construct, instrument, cross-sectional profiles, title counts), submit to *She Ji*, which fits the title best and has no cost exposure at all.

---

## Part 8: How this sits with the other papers

The [AI-Attributed Layoffs](https://github.com/nikbearbrown/ai-attributed-layoffs) paper asks the elimination question. This paper asks the reshaping question. They are two halves of one question, and H3 here is that paper's thesis. Build a shared rival table and a shared Revelio pull, and have each paper cite the other. Otherwise we risk two papers that each assume away the other's finding.

The **Irreducibly Human** course-versus-market comparison can use this paper's phase profiles directly: if creative-engineer profiles are rising, do Northeastern's course descriptions show the same phase mix?

---

## Part 9: Next steps

1. Inventory the datasets against the actual files. A first metadata pass from the catalog is in [docs/DATA.md](../docs/DATA.md); a file-level check is still to do.
2. Close the two open WRDS items: which Revelio products Northeastern subscribes to, and the publication terms for aggregates.
3. Compute BuildConc on pre-2022 task lists: O*NET task ratings are already imported for *A New Shape for Work*; task-level exposure labels still need importing.
4. Freeze the phase codebook and run inter-rater reliability on the company pilot with HAI raters.
5. Pre-register Parts 1, 5 and 6 on OSF.
6. Only then pull Revelio.

---

## References

See the [evidence ledger](evidence.md) for the identity of each source as checked, what was read and whether it supports the claim.
