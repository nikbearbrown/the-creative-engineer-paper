# Self-review of the protocol draft

*Draft reviewed: [draft.md](draft.md), 2026-12-06. This is **self-review** by the same assistant that drafted the paper, following Paper Orchestrator's review guide. It is not independent review. Reading coverage: the whole draft, the design note, the evidence ledger and the dataset catalog. No data or code exists to check.*

## Findings

| ID | Severity | Location | Problem | Smallest repair | Acceptance check | Status |
|---|---|---|---|---|---|---|
| C1 | Critical | Design note Part 5, check 2 | The cycle placebo uses 2008–2010, but Revelio postings may start in 2010 (Hampole et al. use 2010–2023). The rival the design note calls most dangerous (H4) may have no test. | Use 2010–2012 if Revelio covers it, or Lightcast postings from 2007; otherwise say H4 is tested only through the occupational slack control. | Coverage years confirmed; placebo window written into the pre-registration. | Repaired in draft §5.3; needs data |
| C2 | Critical | Design note specification | Quarter × seniority effects absorb economy-wide slack, but the 2022–24 contraction hit software hardest, and software likely has high BuildConc. The cycle would load onto the AI coefficient. | Occupation-level slack control by quarter; report with and without. | Control specified before the pull. | Repaired in draft §5.1; source to choose |
| C3 | Critical | Draft §4.1 | Every longitudinal test depends on Revelio postings with text, which are unverified. Only the sample table is visible. | Ask WRDS; adopt the descriptive fallback (§7) and retitle if access fails. | Access confirmed in writing, or fallback adopted. | Needs action (Bear) |
| M1 | Major | Draft §4.3 | BuildConc is to be "fixed on pre-2022 task lists", but the O*NET release we have is 31.0 and Eloundou's labels use a 2023-era release. | Compute on tasks present in a pre-2022 release; report match rate. | Release named; match rate reported. | Repaired in draft; author decision |
| M2 | Major | Draft §5.1 | Restricting to engineering and design occupations may leave 15–30 clusters; occupation-clustered errors are unreliable. | Wild cluster bootstrap. | Cluster count reported. | Repaired in draft |
| M3 | Major | Draft §4.2 | The phase coder would likely be Claude, the same vendor as the key supporting study and the course tool. That repeats the vendor problem the design note criticizes. | Non-Claude primary coder, or two vendors with human adjudication. | Cross-model agreement reported. | Repaired in draft; author decision |
| M4 | Major | Draft §5.5 | Adjacent-function share across all occupation pairs is a second paper. | Keep the engineering–design pair here; move the generalization out. | Decision recorded. | Author decision |
| M5 | Major | Draft §5.2 | Firms that post the same title before and after are not random (survivors, larger firms). Matched pairs remove composition but add selection. | Report how matched pairs differ; reweight to the pooled sample. | Balance table. | Repaired in draft |
| M6 | Major | Draft §2 gap | The gap claims rest on three agent searches; no search was done for a study testing design shift against composition, cycle and boilerplate. | Manual search of SSRN, NBER, arXiv, Scholar with a search log. | Log in evidence.md. | Needs research |
| M7 | Major | Draft §4.2 | Codebook and reliability threshold are unwritten; the pilot's reliability has not been reported. | Freeze codebook; run α on the 794-description pilot. | α reported against a pre-set threshold. | Needs research |
| m1 | Minor | Design note | Ten source descriptions were wrong or overstated (Canaries 13% vs 19% and the missing 20% developer figure; Humlum & Vestergaard 8% → ~17–18% with active initiatives; Lumina "writing prompts"; Google via Benzinga not Yahoo; Artisan "roster"; She Ji fees; Cybernetic Teammate authors and volume; LinkedIn macro attribution; Indeed overlap; Goldman secondary only). | Corrected in place. | See evidence.md. | Repaired; checked by agents |
| m2 | Minor | Design note Part 4 | The dataset map was reconstructed from memory: pilot was 794 usable descriptions, not 802 ads; O*NET task ratings were already imported. | Corrected from the catalog. | docs/DATA.md | Repaired |
| m3 | Minor | Draft §2 | Lumina/Gallup "last of eight" and the critical-thinking figure come from secondary coverage. | Read the full report. | Locator in ledger. | Needs check |
| m4 | Minor | Draft §4.3 | Eloundou et al. not yet checked or cited in full. | Check identity and O*NET version. | Ledger row filled. | Needs check |

## Decisions that remain for the authors

1. Operational test for the technical floor (§3.1).
2. SOC list for engineering and design occupations (§4.1).
3. Which seniority signal governs (§4.1).
4. Reliability threshold and validation sample size (§4.2).
5. Coding model(s) (§4.2, M3).
6. Pre-2022 O*NET release for BuildConc (§4.3, M1).
7. Cell weighting (§5.1).
8. "Similar size" for the cycle test, as a number (§6).
9. Allowed lag before a null counts as absence (§6).
10. Adjacent-function share here or in a follow-up (M4).
11. Venue, after the result (Venue).

## Readiness

Rough protocol draft for collaboration. Not ready for pre-registration until C3 (Revelio postings access and coverage years) is settled, the codebook is frozen and the pilot reliability is reported.
