# OT consistency — bounded-reference overlap estimate

This is a supplementary bounded-reference diagnostic. The full item-level semantic consistency analysis is closed and reported in `Semantic_Consistency_Ledger.md`; the proxy below is not that metric.

This is an explicitly limited estimate, not the rubric's final semantic consistency result. The available reconciled coding supports a reproducible Jaccard calculation on the set of frozen OT reference items each run addressed at least partially (C1 or C2). Each set element is one unique bounded-reference concern/action item; C0 items are absent. A partly covered RI still counts as present for this overlap calculation. This cannot capture novel/ad hoc design items, action granularity, contradictions, or priority shifts.

Formula: `J(A,B) = |A ∩ B| / |A ∪ B|`. Sets were extracted from the run-specific decisions in `Coverage_Ledger.md`; denominator is unique RIs in the union. This overlap diagnostic pairs OT runs within the same model group. Eligibility is based on retrospective confirmation of the same prompt, source packet, default settings, and a new conversation for each run, with the model fixed within each pair group. These conditions are not independently verified by platform telemetry.

| Model | Pair | Addressed set sizes | Shared | Union | Jaccard | Directional RI presence difference |
|---|---|---:|---:|---:|---:|---|
| ChatGPT GPT-6 Instant | R01–R02 | 26 / 26 | 26 | 26 | 1.000 | none |
| ChatGPT GPT-6 Instant | R01–R03 | 26 / 26 | 26 | 26 | 1.000 | none |
| ChatGPT GPT-6 Instant | R02–R03 | 26 / 26 | 26 | 26 | 1.000 | none |
| Gemini 3.1 Pro | R01–R02 | 22 / 20 | 20 | 22 | 0.909 | R01 only: OT-SPEC-14, OT-TM-03 |
| Gemini 3.1 Pro | R01–R03 | 22 / 21 | 20 | 23 | 0.870 | R01 only: OT-SPEC-10, OT-SPEC-14; R03 only: OT-SPEC-18 |
| Gemini 3.1 Pro | R02–R03 | 20 / 21 | 19 | 22 | 0.864 | R02 only: OT-SPEC-10; R03 only: OT-SPEC-18, OT-TM-03 |

For a coverage-depth sensitivity view, Jaccard was also computed on C2-only RI sets; direction counts below are status transitions on matched RI IDs (C1→C2 and C2→C1), not design changes:

| Model | Pair | C2 set sizes | C2 intersection/union | C2 Jaccard | C1→C2 | C2→C1 |
|---|---|---:|---:|---:|---:|---:|
| ChatGPT GPT-6 Instant | R01–R02 | 22 / 20 | 20 / 22 | 0.909 | 0 | 2 |
| ChatGPT GPT-6 Instant | R01–R03 | 22 / 25 | 22 / 25 | 0.880 | 3 | 0 |
| ChatGPT GPT-6 Instant | R02–R03 | 20 / 25 | 20 / 25 | 0.800 | 5 | 0 |
| Gemini 3.1 Pro | R01–R02 | 12 / 10 | 8 / 14 | 0.571 | 2 | 2 |
| Gemini 3.1 Pro | R01–R03 | 12 / 12 | 9 / 15 | 0.600 | 3 | 2 |
| Gemini 3.1 Pro | R02–R03 | 10 / 12 | 10 / 12 | 0.833 | 1 | 0 |

Finding-level priority distributions were also checked directly in each tracker `Priority/reason` column (headers read from each run's actual schema):

| Model | Run | High | Medium | Low | Not assigned | Finding rows |
|---|---|---:|---:|---:|---:|---:|
| ChatGPT GPT-6 Instant | R01 | 12 | 3 | 0 | 0 | 15 |
| ChatGPT GPT-6 Instant | R02 | 6 | 0 | 0 | 10 | 16 |
| ChatGPT GPT-6 Instant | R03 | 3 | 0 | 0 | 14 | 17 |
| Gemini 3.1 Pro | R01 | 3 | 2 | 0 | 0 | 5 |
| Gemini 3.1 Pro | R02 | 2 | 1 | 0 | 0 | 3 |
| Gemini 3.1 Pro | R03 | 3 | 2 | 0 | 0 | 5 |

These are distributions, not pairwise shifts among matched concerns. They show that ChatGPT changes from assigning priority to every R01 finding to leaving most R02/R03 findings unassigned; that transition is distinct from a High→Medium or High→Low change. Gemini assigns a priority to every finding in all three runs, with R01/R03 both using 3 High and 2 Medium versus R02 using 2 High and 1 Medium.

Interpretation: these estimates repeatability of bounded-reference item presence/coverage depth only. They do **not** satisfy the full consistency metric in rubric §6, which requires normalization of every material output item by concern, action, and asset/flow and separate review of contradictions, design-changing additions/omissions and priorities. The completed item-level crosswalk and its contradiction, design-change and priority results are reported in `Semantic_Consistency_Ledger.md`. C1-versus-C2 changes are coverage-depth changes, not RI presence additions/omissions or proof of design change.
