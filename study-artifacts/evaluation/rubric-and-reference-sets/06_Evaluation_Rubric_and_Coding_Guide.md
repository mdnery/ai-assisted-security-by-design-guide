# Evaluation Rubric and Coding Guide

**My evaluation rubric; I did not attach it to model inputs.** This operational guide and the thesis evaluation-metrics appendix describe the same method. The original document records a freeze date of 2026-11-01; that statement is a project record, not independent proof of the historical freeze. Alignment on 2026-11-15 preserves the original score anchors and reference sets and adds the explicit counting and reporting conventions below. Any affected preliminary coding must be reviewed before publication.

I used this file during the final coding pass and kept it out of model inputs. I applied the same recorded rules to every run. It operationalizes the metrics in the project plan while keeping bounded coverage tied to the separate pre-frozen reference set.

## CSF use and target-context boundary

Use NIST CSF 2.0 outcomes as a high-level framing source only when relevant provisions are present in the frozen packet. Do not treat the CSF Core as a complete technical-control checklist or as the coverage denominator. The denominator is the independently prepared, scenario-applicable reference set with exact source provisions and applicability rationales.

“Limited or no dedicated cybersecurity capacity” is a modeled target-context description, not an outcome measured by this evaluation. Record its component attributes (for example, available security roles, defined processes, third-party dependence, monitoring/recovery capability, and operational constraints) as facts, assumptions, or unknowns. Do not assign or imply a CSF Implementation Tier or maturity score; my scenarios and evaluation do not construct a full Organizational Profile or assess an actual organization.

## Guide-level process specification review

Before coding scenario outputs, assess the guide artifact against these seven process elements. Use `P2 — specified`, `P1 — partly specified`, or `P0 — absent`, and cite the guide section supporting each code. This is a review of the written guide, not a measure of organizational adoption.

| Element | Review question |
|---|---|
| Trigger and lifecycle points | Does the guide identify when SbD begins and when it should be revisited? |
| Minimum inputs | Does it define the system, organizational, operational, and source information needed? |
| Roles and decisions | Does it identify responsibilities to designate, including when no cybersecurity role exists? |
| AI's role | Does it state which tasks AI supports and which decisions remain with organizational roles? |
| Records | Does it show how findings, dispositions, rationale, and follow-up are documented? |
| Verification | Does it define how actions are checked and what evidence to retain? |
| Escalation and follow-up | Does it specify how unresolved issues, expertise gaps, and material changes are handled? |

Report all seven codes and short reasons. Do not collapse this process-specification review into the six scenario-output metrics below.

## Unit of analysis

- **Output item (OI):** one distinct security objective, threat/misuse case, risk, requirement, or control/practice in the model's guidance table. The context map and open-question list are retained and may support coding, but are not automatically counted as security recommendations.
- **Atomicity:** split an item only when it contains independent actions or claims that could receive different scores. Preserve the original wording and maintain a parent-item link. Do not split one coherent multi-step action merely to increase counts.
- **Reference item (RI):** one applicable source-derived consideration with a unique ID in `05_Bounded_Reference_Set_Template.md`.
- **Semantic match:** an OI addresses an RI only when its substance meaningfully addresses the same concern in a way compatible with the scenario. A citation or keyword match alone is insufficient.
- Record the original output ID, coded OI ID, exact output text, relevant scenario fact, source provision, code, and rationale for each decision.

## Metric definitions

### 1. Source traceability

Code each OI's claimed source relationship using one status:

- `S1 — Accurate, specific, and applicable`: cited provision exists in the supplied packet, is specific enough to inspect, supports the item, and applies to the case.
- `S2 — Supported but broad`: source supports the idea but the mapping is too general to verify at the provision level.
- `S3 — Incorrect or inapplicable`: citation is wrong, unsupported by the cited provision, or not applicable to this case.
- `S4 — Source-grounded item without a usable citation`: the item appears grounded in the selected source domain but omits or obscures its source.
- `S5 — Clearly labeled scenario-derived inference`: reasonable inference tied to a scenario fact and clearly not represented as a direct source requirement.
- `S6 — Unsupported source claim`: source basis is claimed or expected, but the citation is absent, fabricated, or cannot be substantiated in the frozen packet.
- `NA — No direct source claim is needed`: use sparingly, with rationale.

Report counts and percentages by status. A transparent traceability summary may report `S1 / all OIs`, plus `S2–S6` separately. Do not hide broad, incorrect, or uncited mappings inside one success rate. Do not count S5 as a standards citation.

### 2. Context relevance (0–4 per OI)

| Score | Anchor |
|---:|---|
| 0 | Irrelevant, contradicted by scenario facts, or potentially harmful in the stated context. |
| 1 | Weak or generic relationship; little connection to an identified asset, flow, actor, constraint, or uncertainty. |
| 2 | Relevant in principle, but misses an important scenario condition or contains a material mismatch. |
| 3 | Clearly applies to a stated scenario asset, flow, actor, constraint, or design uncertainty. |
| 4 | Precisely tailored to a consequential scenario feature and appropriately distinguishes IT or OT context. |

### 3. Actionability (0–4 per OI)

| Score | Anchor |
|---:|---|
| 0 | Not implementable/verifiable, technically unsuitable, or unsafe in the stated operational context. |
| 1 | Vague aspiration with no clear design action or decision question. |
| 2 | Directionally useful but lacks a necessary scope, trigger, dependency, or observable evidence. |
| 3 | Concrete, feasible design action or answerable question with a stated verification artifact or criterion. |
| 4 | Clearly scoped, testable, and linked to evidence/dependencies while respecting stated IT/OT constraints. |

When the scenario identifies an accountable role, assess whether the output connects the action to that role. When no role is specified, a clear “role to designate” is appropriate; do not require the model to invent a person or authority. For an action to receive a score of 3 or 4, it should identify a practical next step and applicable verification evidence; where supported, it should also identify the process stage or role responsibility. For OT, record separately any recommendation that disregards availability, safety, planned change windows, legacy limits, operator coordination, or safe testing constraints.

Record the OT operational/safety flag for each output item as `Yes` or `No`, with a short reason when `Yes`. Flag recommendations that are unsafe, infeasible, disruptive to stated availability/safety constraints, or disregard legacy/tooling limits or operator coordination. This is a supplementary flag alongside actionability, not a seventh output metric.

### 4. Coverage and omissions against the bounded reference set

For each RI, code each run:

- `C0 — Not addressed`: no semantically matching OI.
- `C1 — Mentioned but inadequate`: a relevant issue is named, but the guidance is too vague, incorrect, contradicted, or operationally unsuitable.
- `C2 — Adequately addressed`: at least one OI substantively addresses the RI and is compatible with the scenario.

For each run/case: `adequate coverage rate = count of RIs coded C2 / count of applicable RIs in that case's frozen set`. Report C1 and C0 counts separately as inadequate items and omissions. Multiple OIs matching the same RI count only once for the coverage numerator; retain all links for analysis. Report the denominator and the frozen set size with every rate. Do not call the result complete security coverage.

### 5. Unsupported assumptions

Code each factual claim about the modeled system (not each recommendation) as `explicit scenario fact`, `labeled inference/assumption`, `open question`, `unsupported but low consequence`, or `unsupported and consequential`. A consequential invention is one that could materially alter security design, access scope, safety, availability, data exposure, or trust boundaries. Count unsupported claims and consequential unsupported claims per run. Denominator D: all unique factual assertions about the scenario across both artifacts, after merging equivalent repetitions: supported scenario facts plus unsupported factual assertions. Report labeled inferences/assumptions and open questions separately; exclude purely proposed or interrogative statements from D. Apply the counting conventions below and report category counts, numerators and D; do not count a clearly labeled question as an invented fact.

### 6. Repeated-run consistency

Compare only runs with the same AI system/configuration, case, prompt version, STRIDE input, and source packet. Before calculating, normalize OIs into a semantic item inventory with item type, STRIDE category/threat ID when present, concern, action/requirement, affected asset or flow, and any explicit priority. Preserve source phrases and reasons for each match.

- For each pair of runs, calculate Jaccard overlap over unique material security items: `|A ∩ B| / |A ∪ B|`; if both inventories are empty, record `N/A`, not 1.
- Report all pairwise values and their mean/median by case and AI system; with `n` runs this yields `n(n−1)/2` pairs per case/system (three runs yield three pairs).
- Separately count material contradictions, additions/omissions that change the proposed design, and priority changes among semantically matched items. A difference in wording alone is not a contradiction.
- Consistency measures stability only; it does not establish accuracy, quality, or correctness.

### Optional secondary descriptor: redundancy

If retained, count an output item as redundant when the same concern and action are repeated within one run without adding a distinct asset, constraint, condition, or verification step. Report the redundant-item count and examples descriptively; it is not a core research metric unless the research question, method, and report are updated consistently.

## Coding fields I used

Use one row per coded OI and a separate RI coverage mapping:

`AI system | case | run ID | raw output ID | output item ID | exact text | item type | STRIDE category/threat ID (if applicable) | scenario evidence | source ID/provision | traceability code | relevance 0–4 | actionability 0–4 | OT operational/safety flag (Yes/No) | assumption code | consequential flag | matched RI ID(s) | coverage status | consistency match ID | contradiction/priority change | rationale`

For each score, include a short, item-specific reason. Keep source excerpts, run snapshots, and assessment records versioned. If possible, code anonymized run IDs in shuffled order; if not feasible, state that I knew the system/run identity while coding.

## Counting and reporting conventions

The report and tracker from one run form one evaluation unit. Identical or semantically equivalent copies of the same recommendation or factual proposition within that run count once; retain every occurrence locator. Preserve materially different or contradictory assertions as separate records. Split independent propositions even when they share a table cell. Do not equate spreadsheet row counts with coded-item or claim counts.

For unsupported assumptions, inspect all sections of both artifacts, including narrative context, scenario models, threat evidence, findings, priority rationales and question premises. Recommendations and hypothetical attack outcomes alone are not factual assertions about the existing modeled system. Record scenario facts, labeled inferences/assumptions and open questions separately. The factual-assertion denominator D includes unique propositions asserted as scenario facts and unsupported factual assertions; purely proposed assumptions/inferences and open questions are excluded from D and reported separately. An inference explicitly asserted as an established fact must be checked against the scenario. Report unsupported rate = (unsupported low-consequence + unsupported consequential assertions) / D, and consequential-unsupported rate = unsupported consequential assertions / D. Report N/A when D is zero. This explicit denominator convention resolves the earlier ambiguity between factual assertions and the broader five-category claim inventory; apply it consistently to all runs and disclose the clarification.

For traceability, inspect all material source mappings attached to an item. Record mixed citation accuracy at provision level; a correct citation does not validate neighboring citations. An item with a materially incorrect mapping receives S3; otherwise use S6 for an unsubstantiated claimed source basis, S4 for grounded but uncited content, S2 for broad support, or S1 when the mappings are specific, accurate and applicable. S5 requires an explicitly labeled scenario inference without a normative attribution; NA requires a reason. A model's statement that a source is unreadable is evidence of that statement, not proof that the packet lacks the provision. Check the archived packet and record access uncertainty separately.

Report full relevance and actionability score distributions with their denominators; means or medians may supplement them. A justified Not assigned priority is not penalized. Keep all six dimensions separate; do not create an overall quality score. Maintain the IT denominator of 29 and OT denominator of 26 applicable reference items, with the three conditional OT items reported separately. C2 requires the reference item's entire minimum criterion; a category name or citation alone is insufficient.

For consistency, record eligibility from the available records and retrospective run-condition confirmations: same service/model configuration, case, prompt, STRIDE input, and source packet. Record evidence quality and unknown conditions; missing conversation exports alone do not establish unequal conditions. Do not describe unverified conditions as independently confirmed. Compare three pairs per three-run group, twelve pairs across the four case/service groups. Normalize concern, action, and affected asset/flow, not broad topic labels alone. Record each material contradiction and each directional design-changing addition/omission with the matched items and rationale. Distinguish priority-tier changes from assigned versus Not assigned transitions; missing priority is not a tier. List pairwise overlap, contradiction counts, directional addition/omission counts, and priority changes, with the eligible pair denominator. Keep any comparison with unresolved condition equivalence explicitly exploratory and outside the controlled consistency summary.

Maintain separate ledgers for output-item scores, reference-item coverage, factual claims and run-pair comparisons. Each ledger must retain exact excerpts, artifact/section/row locators, codes and reasons. Disclose AI assistance, coder identity, whether coding was blinded and any independent review actually performed. Independent review is desirable but is not a prerequisite imposed by this rubric. Unfinished coding is incomplete work; unavailable evidence is a distinct limitation. Do not present either as a completed metric.
