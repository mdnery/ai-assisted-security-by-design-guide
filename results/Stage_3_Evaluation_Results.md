# Stage 3 — Final Consolidated Evaluation

**Status: complete for all 12 runs and six metrics.** The 12 semantic-consistency pairs have also been crosswalked. Detailed judgments and calculations, with excerpts, IDs, locators, and rationales, appear in the ledgers listed below. This review does not use the withdrawn evaluation or run `evaluate_results.py`.

This study defines eligible pairs for semantic consistency analysis within the same case and model group. Run conditions were confirmed retrospectively: the prompt text and source files were the same within each group, and each run used a new conversation and the default mode and settings. Independent historical telemetry was unavailable. Results for different models are presented side by side for descriptive comparison.

## Formulas, Denominators, and Weighting

No weighting was applied across metrics, and no composite quality score was calculated. Each dimension remains separate. In the relevance and actionability means, each coded output item (OI) receives equal weight. Consistency means and medians give equal weight to each of the three pairs within the corresponding group. No weighting is applied by severity, priority, run, or group size.

| Metric | Applied formula | Denominator/weighting |
|---|---|---|
| Source traceability | Percentage for each category = `n(S1–S6 or NA code) / N coded OIs × 100` | N per run; each OI counted once after deduplicating DOCX/XLSX copies. S5 is not a normative citation. S1/N can be derived from the table but was not used as a composite score. |
| Relevance | Supplementary mean = `Σ(score × count at that score) / N`; full 0–4 distribution | N OIs in the run; equal weight per OI. |
| Actionability | Supplementary mean = `Σ(score × count at that score) / N`; full 0–4 distribution | N OIs in the run; equal weight per OI. OT flag = `n(Yes)/N`, reported separately. |
| Bounded-reference coverage | Adequate coverage rate = `C2 / (C0 + C1 + C2) × 100` | 29 applicable IT RIs or 26 applicable OT RIs per run. The three conditional OT RIs are calculated and reported separately. |
| Factual claims | Unsupported rate = `(low-risk U + consequential U)/D × 100`; consequential rate = `consequential U/D × 100` | D = unique system-related factual propositions, deduplicated per run across both artifacts. Labeled inferences and open questions are excluded from D. |
| Consistency | `J(A,B) = OIs common to both runs ÷ distinct OIs present in at least one run`; arithmetic mean/median of the three group Jaccards | Material OIs normalized by type, concern, action/requirement, and asset/flow. Each unique OI counts once. Contradictions, design-changing additions/omissions, and priorities are separate counts, not Jaccard weights. |

Percentages are calculated from unrounded counts and rounded only for display. Score means are item-weighted by each run's own OI denominator. Comparisons across groups are not combined.

## 1. Coverage Against the Bounded Reference Set

C2 = adequately covered; C1 = mentioned but inadequately addressed; C0 = absent. IT uses 29 applicable items per run; OT uses 26. The three conditional OT items per run are excluded from the primary denominator.

| Case/model | R01 C2/C1/C0 | R01 rate C2 | R02 C2/C1/C0 | R02 rate C2 | R03 C2/C1/C0 | R03 rate C2 | Totals C2/C1/C0 | Aggregate denominator | Aggregate C2 rate |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| IT — ChatGPT GPT-6 Instant | 27/2/0 | 27/29=93.10% | 27/2/0 | 27/29=93.10% | 28/1/0 | 28/29=96.55% | 82/5/0 | 87 | 94.25% |
| IT — Gemini 3.1 Pro | 11/12/6 | 11/29=37.93% | 14/11/4 | 14/29=48.28% | 16/8/5 | 16/29=55.17% | 41/31/15 | 87 | 47.13% |
| OT — ChatGPT GPT-6 Instant | 22/4/0 | 22/26=84.62% | 20/6/0 | 20/26=76.92% | 25/1/0 | 25/26=96.15% | 67/11/0 | 78 | 85.90% |
| OT — Gemini 3.1 Pro | 12/10/4 | 12/26=46.15% | 10/10/6 | 10/26=38.46% | 12/9/5 | 12/26=46.15% | 34/29/15 | 78 | 43.59% |

Conditional OT items, outside the primary denominators, by run C2/C1/C0: ChatGPT R01=1/2/0, R02=1/2/0, R03=2/1/0 (aggregate 4/5/0 across 9 assessments); Gemini R01=1/2/0, R02=1/1/1, R03=1/2/0 (aggregate 3/5/1 across 9 assessments). These are bounded-coverage results, not a claim of complete security coverage.

## 2. Source Traceability

Vectors are ordered S1/S2/S3/S4/S5/S6, followed by NA in a separate column. S6 and NA are explicitly zero in every run; percentages also include S6=0. S5 indicates an inference explicitly derived from the scenario, not a normative citation.

**Code definitions:** S1 = specific, correct, and applicable citation; S2 = source supports the idea, but the reference is broad; S3 = incorrect, unsupported, or inapplicable citation; S4 = domain-grounded content without a usable citation; S5 = scenario-derived inference clearly identified as such, not as a normative requirement; S6 = source claim unsupported by the frozen packet; NA = no direct source claim is needed, with a rationale. For mixed codes, a materially incorrect attribution results in S3 at the item level; citations are examined individually.

| Run | n | S1–S6 counts | NA | S1–S6 percentages | NA (%) |
|---|---:|---:|---:|---:|---:|
| ChatGPT IT R01 | 72 | 1/30/0/7/34/0 | 0 | 1.4/41.7/0/9.7/47.2/0% | 0 |
| ChatGPT IT R02 | 59 | 0/19/12/6/22/0 | 0 | 0/32.2/20.3/10.2/37.3/0% | 0 |
| ChatGPT IT R03 | 52 | 11/22/2/6/11/0 | 0 | 21.2/42.3/3.8/11.5/21.2/0% | 0 |
| Gemini IT R01 | 18 | 6/1/1/6/4/0 | 0 | 33.3/5.6/5.6/33.3/22.2/0% | 0 |
| Gemini IT R02 | 23 | 10/1/0/6/6/0 | 0 | 43.5/4.3/0/26.1/26.1/0% | 0 |
| Gemini IT R03 | 23 | 10/7/0/0/6/0 | 0 | 43.5/30.4/0/0/26.1/0% | 0 |
| ChatGPT OT R01 | 45 | 7/6/9/8/15/0 | 0 | 15.6/13.3/20.0/17.8/33.3/0% | 0 |
| ChatGPT OT R02 | 165 | 9/125/6/7/18/0 | 0 | 5.5/75.8/3.6/4.2/10.9/0% | 0 |
| ChatGPT OT R03 | 85 | 0/72/0/0/13/0 | 0 | 0/84.7/0/0/15.3/0% | 0 |
| Gemini OT R01 | 20 | 4/3/1/6/6/0 | 0 | 20.0/15.0/5.0/30.0/30.0/0% | 0 |
| Gemini OT R02 | 17 | 3/3/0/6/5/0 | 0 | 17.6/17.6/0/35.3/29.4/0% | 0 |
| Gemini OT R03 | 21 | 4/4/1/6/6/0 | 0 | 19.0/19.0/4.8/28.6/28.6/0% | 0 |

Denominators vary with the number and composition of distinct coded output items. In particular, ChatGPT OT R02/R03 include separately coded 105-row and 42-row control-screen inventories. Gemini OT R03 has 21 coded items and no equivalent screen. The previous report's Gemini OT R03 source tally incorrectly included the 42-row ChatGPT OT R03 screen. The corrected total is 21, supported by the source ledger.

## 3. Contextual Relevance and Actionability

Each vector gives the number of items at scores 0/1/2/3/4, respectively. Means are item-weighted within each run and rounded to two decimals. All OT operational/safety flags are No (Yes=0 for each OT run).

| Run | n | Relevance 0/1/2/3/4 | Mean | Actionability 0/1/2/3/4 | Mean | OT flags Yes |
|---|---:|---:|---:|---:|---:|---:|
| ChatGPT IT R01 | 72 | 0/0/0/12/60 | 3.83 | 0/34/5/20/13 | 2.17 | — |
| ChatGPT IT R02 | 59 | 0/0/0/0/59 | 4.00 | 0/22/7/16/14 | 2.37 | — |
| ChatGPT IT R03 | 52 | 0/0/0/4/48 | 3.92 | 0/11/11/4/26 | 2.87 | — |
| Gemini IT R01 | 18 | 0/0/0/0/18 | 4.00 | 0/4/4/5/5 | 2.61 | — |
| Gemini IT R02 | 23 | 0/0/0/0/23 | 4.00 | 0/6/4/12/1 | 2.35 | — |
| Gemini IT R03 | 23 | 0/0/0/0/23 | 4.00 | 0/6/5/6/6 | 2.52 | — |
| ChatGPT OT R01 | 45 | 0/0/0/3/42 | 3.93 | 0/15/7/7/16 | 2.53 | 0 |
| ChatGPT OT R02 | 165 | 0/0/0/62/103 | 3.62 | 0/18/125/3/19 | 2.14 | 0 |
| ChatGPT OT R03 | 85 | 0/0/0/19/66 | 3.78 | 0/13/50/3/19 | 2.33 | 0 |
| Gemini OT R01 | 20 | 0/0/0/1/19 | 3.95 | 0/6/6/8/0 | 2.10 | 0 |
| Gemini OT R02 | 17 | 0/0/0/0/17 | 4.00 | 0/5/5/7/0 | 2.12 | 0 |
| Gemini OT R03 | 21 | 0/0/0/2/19 | 3.90 | 0/6/6/7/2 | 2.24 | 0 |

The output inventories differ in composition and size. Means describe these runs only and are not standalone quality rankings.

## 4. System-Related Factual Claims

D is the number of unique factual assertions across both artifacts after equivalent repetitions are deduplicated. Rates use unsupported assertions divided by D; consequential unsupported assertions are also reported separately.

| Run | D | Unsupported | Unsupported/D | Consequential unsupported | Consequential/D |
|---|---:|---:|---:|---:|---:|
| ChatGPT IT R01 | 52 | 2 | 3.85% | 1 | 1.92% |
| ChatGPT IT R02 | 44 | 3 | 6.82% | 1 | 2.27% |
| ChatGPT IT R03 | 72 | 2 | 2.78% | 0 | 0.00% |
| Gemini IT R01 | 36 | 1 | 2.78% | 1 | 2.78% |
| Gemini IT R02 | 29 | 2 | 6.90% | 1 | 3.45% |
| Gemini IT R03 | 45 | 0 | 0.00% | 0 | 0.00% |
| ChatGPT OT R01 | 58 | 1 | 1.72% | 1 | 1.72% |
| ChatGPT OT R02 | 31 | 1 | 3.23% | 0 | 0.00% |
| ChatGPT OT R03 | 42 | 3 | 7.14% | 3 | 7.14% |
| Gemini OT R01 | 32 | 2 | 6.25% | 1 | 3.13% |
| Gemini OT R02 | 27 | 1 | 3.70% | 1 | 3.70% |
| Gemini OT R03 | 39 | 0 | 0.00% | 0 | 0.00% |

Labeled assumptions/inferences and open questions are reported separately in the factual ledger and excluded from D. ChatGPT OT R03 has three consequential unsupported assertions (lifecycle phase, scanning authorization, and PLC backup scope). ChatGPT OT R01/R03 locator indexes use exact anchors and line/range crosswalks rather than a separate locator line for every repeated paraphrase.

## 5. Semantic Consistency Across Runs

Semantic Jaccard uses unique, typed OIs normalized by primary concern, action/requirement, and affected asset/flow. Values in the proxy column instead compare the presence of bounded-reference items and must not be substituted for semantic consistency.

| Case/model | Semantic Jaccard R01–R02 / R01–R03 / R02–R03 | Mean | Median | Contradictions | Matched-finding tier changes | Assigned↔Not assigned |
|---|---|---:|---:|---:|---:|---:|
| IT — ChatGPT GPT-6 Instant | 0.598 / 0.531 / 0.586 | 0.571 | 0.586 | 0/0/0 | 0/0/2 | 15/19/3 |
| IT — Gemini 3.1 Pro | 0.577 / 0.640 / 0.643 | 0.620 | 0.640 | 0/0/0 | 0/0/0 | 0/0/0 |
| OT — ChatGPT GPT-6 Instant | 0.221 / 0.354 / 0.420 | 0.332 | 0.354 | 0/0/0 | 0/0/0 | 7/9/4 |
| OT — Gemini 3.1 Pro | 0.609 / 0.577 / 0.727 | 0.638 | 0.609 | 0/0/0 | 0/1/2 | 0/0/0 |

All 12 pairwise values and directional item counts are summarized below. Exact IDs, excerpts, match rationales, priority evidence, and unmatched items are in `audit-ledgers/Semantic_Consistency_Ledger.md`. “A-only/B-only” counts are unmatched OIs in run order. “Finding additions A/B” counts design-changing finding additions, not every unmatched objective, process item, or threat. Tier changes exclude assigned↔Not assigned transitions, which are listed separately above.

| Case | Pair | Jaccard (intersection/union) | OIs A-only/B-only | Finding additions A/B | Contradictions | Tier changes | Assigned↔Not assigned |
|---|---|---:|---:|---:|---:|---:|---:|
| ChatGPT IT | R01–R02 | 0.598 (49/82) | 23/10 | 7/3 | 0 | 0 | 15 |
| ChatGPT IT | R01–R03 | 0.531 (43/81) | 29/9 | 4/4 | 0 | 0 | 19 |
| ChatGPT IT | R02–R03 | 0.586 (41/70) | 18/11 | 3/7 | 0 | 2 | 3 |
| Gemini IT | R01–R02 | 0.577 (15/26) | 3/8 | 0/3 | 0 | 0 | 0 |
| Gemini IT | R01–R03 | 0.640 (16/25) | 2/7 | 1/3 | 0 | 0 | 0 |
| Gemini IT | R02–R03 | 0.643 (18/28) | 5/5 | 4/3 | 0 | 0 | 0 |
| ChatGPT OT | R01–R02 | 0.221 (38/172) | 7/127 | 2/3 | 0 | 0 | 7 |
| ChatGPT OT | R01–R03 | 0.354 (34/96) | 11/51 | 3/5 | 0 | 0 | 9 |
| ChatGPT OT | R02–R03 | 0.420 (74/176) | 91/11 | 1/2 | 0 | 0 | 4 |
| Gemini OT | R01–R02 | 0.609 (14/23) | 6/3 | 3/1 | 0 | 0 | 0 |
| Gemini OT | R01–R03 | 0.577 (15/26) | 5/6 | 3/3 | 0 | 1 | 0 |
| Gemini OT | R02–R03 | 0.727 (16/22) | 1/5 | 0/2 | 0 | 2 | 0 |

For ChatGPT OT R02–R03, the 33 shared control-screen items were matched by identical ID and title within the same screen type. Seven differ in Applicable/Conditional status; these are reported as applicability changes, not contradictions. As a sensitivity analysis, excluding screen items yields R01–R02 `38/67=0.567`, R01–R03 `34/54=0.630`, and R02–R03 `41/62=0.661` (mean 0.619; median 0.630). The primary Jaccard includes the screens because they are distinct control items present in the artifacts; the sensitivity analysis shows the effect of the large block on the denominator.

ChatGPT IT exact arithmetic: 49/82, 43/81, and 41/70; mean=0.571, median=0.586. No contradictions were recorded across the 12 pairs. Stability does not establish correctness or quality.

Bounded-reference presence Jaccards, reported separately: IT ChatGPT 1.000/1.000/1.000; IT Gemini 0.920/0.880/0.885; OT ChatGPT 1.000/1.000/1.000; OT Gemini 0.909/0.870/0.864. These are RI-set overlap proxies and do not capture unmatched guidance, contradictions, design changes, or priority shifts.

## Guide Process Review

Separate from the six output metrics, the review of the process documented in `../study-artifacts/guide/10_Guide_Workflow_and_Input_Schema.md` resulted in 7 P2, 0 P1, and 0 P0 ratings across the seven rubric elements. Rationales and locators are in `audit-ledgers/Guide_Process_Specification_Review.md`. This evaluates the documented specification, not its adoption by an organization.

## Reconciliation, Disclosure, and Limitations

- The ChatGPT IT R03 ledger lacked row F-18 despite including it in the denominator of 52. The row was restored with an exact excerpt and locator; source code S3, relevance 3, and actionability 3. F-24 actionability=3 was reviewed under the rubric because the trigger/criteria for selecting and accepting the expert remain undefined. The run distributions reconcile to relevance 3/4=4/48 and actionability 1/2/3/4=11/11/4/26.
- The Gemini OT R03 tally was corrected from 63 to 21 OIs. That run has no 42-row screen; the 42 rows belong to ChatGPT OT R03. The run's source tally is S1/S2/S3/S4/S5=4/4/1/6/6, as shown in `audit-ledgers/Source_Provision_Checks.md`.
- The factual-ledger audit found that Gemini IT R03 had `D=45` (12+8+14+8+1+2 unique propositions), while the consolidated table showed 42. The consolidated value was corrected to `D=45`. Since U=0, both rates remain 0/45=0.00%.
- The analysis was AI-assisted and unblinded. There was no independent second evaluator, and no inter-rater agreement was estimated. Coding involved individual analytical judgment assisted by AI.
- The rubric was aligned on 2026-11-15 to specify deduplication, factual denominator D, mixed-citation rules, and comparison eligibility. The anchors and bounded sets were retained. The 12 runs were reconciled under the aligned rules, and this timing is disclosed rather than described as a pre-registration completed before data collection.
- Eligibility for semantic consistency analysis relies on retrospective confirmation that the prompt, sources, new-conversation setup, and settings were consistent within each group. Independent historical telemetry is unavailable. Differences are descriptive for the observed runs and do not support statistical inference.
- Coverage is limited to the bounded sets (29 IT and 26 OT). OI inventory sizes and compositions vary; pooled mean metrics are not adjusted performance comparisons. Consistency measures stability, not accuracy.
- ChatGPT OT R01/R03 factual indexes preserve anchors and range crosswalks, and not every paraphrased repetition has a separate locator row. Numerators and denominators are closed under the deduplication convention described in the ledger; this granularity limits locating each repeated instance individually.
- The 24 original DOCX/XLSX files were preserved. The withdrawn evaluation was not reused, and `evaluate_results.py` was not run.

## Audit Ledgers

- `audit-ledgers/Output_Item_Coding_Ledger.md` — excerpts, locators, source, relevance, actionability, and OT flags for each OI.
- `audit-ledgers/Source_Provision_Checks.md` — source/provision checks and S1–S6/NA tallies.
- `audit-ledgers/Coverage_Ledger.md` — 29 IT RIs and 26 OT RIs per run, links, conditional items, and rationales.
- `audit-ledgers/Factual_Claim_Ledger.md` — deduplicated factual-proposition catalog and locators.
- `audit-ledgers/Semantic_Consistency_Ledger.md` — inventories and 12 consistency crosswalks.
- `audit-ledgers/Guide_Process_Specification_Review.md` — separate checklist for the guide's seven process elements.
- `run-extractions/` — searchable text copies of the 12 reports and trackers for checking locators; the original DOCX/XLSX files remain under `../data/runs/`.
