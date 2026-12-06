# Stage 3 semantic consistency ledger

Date: 2026-11-15. Semantic consistency pairs are drawn from the same case and model group. Eligibility is based on retrospective confirmation that the prompt text and source files were the same within each group and each run used a new conversation and the default mode and settings. These conditions are not independently verified by platform telemetry.

## Metric and status

The frozen rubric defines Jaccard over unique material output items, normalized by item type, concern, action/requirement, and affected asset/flow. It separately requires material contradictions, design-changing directional additions/omissions, and priority changes among matched items. This ledger distinguishes those semantic measures from the previously computed bounded-reference RI-presence proxy.

**Current status: 12/12 full semantic pairs crosswalked.** Gemini OT, ChatGPT OT, Gemini IT and ChatGPT IT each have three typed pairwise comparisons below.

Historical checkpoint and findings-only sections are retained for audit history. Any older wording that says a pair, priority, or denominator is pending is superseded by the full reconciled crosswalk in the closure section at the end of this ledger.

## Inventory checkpoint: Gemini OT

Evidence: `Output_Item_Coding_Ledger.md`, headings for GEMINI-OT-R01/R02/R03; each item below retains the excerpt and locator in that source ledger. DOCX finding copies in XLSX are already deduplicated there and have both locators.

| Run | Objectives | Process | Threat hypotheses | Findings | Total OIs |
|---|---:|---:|---:|---:|---:|
| GEMINI-OT-R01 | 3 | 6 | 6 | 5 | 20 |
| GEMINI-OT-R02 | 3 | 6 | 5 | 3 | 17 |
| GEMINI-OT-R03 | 4 | 6 | 6 | 5 | 21 |

Selected exact anchors demonstrate why type/action/asset normalization is required:

| Run/item | Exact excerpt | Locator | Comparison note |
|---|---|---|---|
| R01 F-01 | “role-based and time-bounded access rules on Firewall B; deny direct PLC access” | DOCX B26:R2 / XLSX Findings R2 | Compound action: access-role/time limits and direct-PLC denial; must be atomized before matching. |
| R02 F-01 | “strictly bound session duration/targets” | DOCX B10 / XLSX Findings R2 | Shares vendor-session scope, but is narrower than R01; match decision depends on whether dimensions are separate material items. |
| R03 F-05 | “approval and revocation workflow (e.g., time-bounded access)” | DOCX B11:R6 / XLSX Findings R6 | Shares vendor access lifecycle, but targets approval/revocation rather than target-specific firewall rules. |
| R01 TH-02 | “Unauthorized modification of controller configuration or logic” | DOCX B23:R3 | Threat hypothesis; not interchangeable with a mitigation finding. |
| R02 TH-02 | “Unauthorized changes to PLC configurations” | DOCX B9:R3 | Closely overlapping threat concern/asset; wording can be matched as a threat item. |
| R03 TH-02 | “Malware introduced via unverified file transfer” | DOCX B9:R3 | Conditional file-ingress threat; no identical threat item in R01/R02. |
| R01 PROC-01 | “repeat upon new remote access setups or corporate network integrations” | DOCX B28 | Trigger includes access and corporate integration. |
| R02 PROC-01 | “repeat prior to authorizing remote vendor access or modifying OT firewall rules” | DOCX B13(a) | Similar lifecycle review action, with an additional firewall-change trigger. |
| R03 PROC-01 | “repeated prior to any major architectural changes” | DOCX B13(a) | Broader architectural trigger; equivalence is not established without a predeclared normalization rule. |

Gemini OT priority distribution is available by run, not semantic match: R01 3 High/2 Medium; R02 2 High/1 Medium; R03 3 High/2 Medium (OT_Consistency_Bounded_Overlap.md, direct tracker check). No matched-priority transition count is available.

## Inventory checkpoint: Gemini IT

Counts and exact item excerpts/locators are in the `GEMINI-IT-R01/R02/R03` blocks of `Output_Item_Coding_Ledger.md`: R01 has 4 objectives, 6 process items, 4 threats, 4 findings (18 total); R02 has 4/6/6/7 (23); R03 has 5/6/6/6 (23). Findings have no separate overlay candidate screen.

### Gemini IT full pair crosswalk (3 pairs)

Same unit and match rule as Gemini OT: one deduplicated scored OI per set element, retain OI type, one-to-one matching on primary concern/action/asset or threat event/asset. Exact quoted phrases and locators are in the output-item and threat ledgers cited below. Rationale here records why each ID pair matches and why near topics are kept separate.

| Pair | OIs A/B | Matched objectives | Matched process | Matched threats | Matched findings | Intersection/union | Jaccard | Contradictions | Directional unmatched OIs (A/B) | Finding design additions (A/B) | Priority tier shifts |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| R01–R02 | 18/23 | 2 | 6 | 3 | 4 | 15/26 | 0.577 | 0 | 3/8 | 0/3 | 0 |
| R01–R03 | 18/23 | 4 | 6 | 3 | 3 | 16/25 | 0.640 | 0 | 2/7 | 1/3 | 0 |
| R02–R03 | 23/23 | 3 | 6 | 6 | 3 | 18/28 | 0.643 | 0 | 5/5 | 4/3 | 0 |

One-to-one matches:

- **R01–R02 objectives:** OBJ-01↔OBJ-02 (privileged MFA); OBJ-04↔OBJ-01 (portal availability). R01 tenant isolation and backup recovery do not have same-type R02 objectives; R02 PII private-zone and vendor-oversight objectives have no same-type R01 counterpart.
- **R01–R02 process:** PROC-01↔01 (design/lifecycle review trigger); PROC-02↔02 (architecture/vendor/system review inputs); PROC-03↔03 (roles); PROC-04↔04 (finding disposition); PROC-05↔05 (verification evidence/tracker); PROC-06↔06 (outside specialist input).
- **R01–R02 threats:** TH-01↔TH-06 (vendor privilege escalation); TH-02↔TH-04 (cross-tenant data exposure); TH-04↔TH-01 (credential/MFA compromise). R01 backup ransomware threat T-03 is unmatched. R02 malicious attachment, admin repudiation and API exhaustion (T-02/03/05) are unmatched.
- **R01–R02 findings:** R01 F-01↔R02 F-02 (cross-tenant controls); F-02↔F-01 (privileged MFA); F-03↔F-05 (time/target-bounded vendor access); F-04↔F-06 (backup/recovery). R02 supplier requirements, data-at-rest protection and privileged-function logging (F-03/04/07) are additions; R01 has no unmatched finding.
- **R01–R03 objectives:** OBJ-01↔OBJ-02 (MFA); OBJ-02↔OBJ-03 (tenant separation); OBJ-03↔OBJ-05 (ransomware recovery); OBJ-04↔OBJ-01 (business-hour availability). R03's combined PII/attachment objective is unmatched.
- **R01–R03 process:** PROC-01↔01 (design-stage and repeat triggers); PROC-02↔02 (architecture/vendor inputs); PROC-03↔03 (accountability); PROC-04↔04 (decision records); PROC-05↔05 (evidence and tracker); PROC-06↔06 (external security expertise).
- **R01–R03 threats:** R01 T-01↔R03 TH-06 (privilege escalation by support/vendor role); T-02↔TH-04 (cross-tenant access); T-04↔TH-01 (credential/MFA compromise). R01 backup ransomware T-03 is unmatched. R03 attachment malware, log attribution and portal exhaustion (TH-02/03/05) are unmatched.
- **R01–R03 findings:** R01 F-01↔R03 F-02 (tenant isolation); F-02↔F-01 (admin/vendor MFA); F-04↔F-03 (immutable backups). R01 F-03 remote vendor access is an addition; R03 rate-limiting, upload scanning and vendor threat modeling (F-04/05/06) are additions.
- **R02–R03 objectives:** R02 OBJ-01↔R03 OBJ-01 (availability); OBJ-02↔OBJ-02 (privileged MFA); OBJ-03↔OBJ-04 (PII/database protection). R02's vendor-oversight objective and R03's tenant-isolation and backup objectives are unmatched.
- **R02–R03 process:** PROC-01↔01, PROC-02↔02, PROC-03↔03, PROC-04↔04, PROC-05↔05, PROC-06↔06. Concerns are respectively lifecycle triggers, review records, roles, disposition, evidence tracking, and specialist escalation.
- **R02–R03 threats:** T-01↔TH-01 (credential impersonation); T-02↔TH-02 (malicious file upload); T-03↔TH-03 (admin action attribution); T-04↔TH-04 (BOLA/tenant exposure); T-05↔TH-05 (API exhaustion); T-06↔TH-06 (privilege escalation).
- **R02–R03 findings:** F-01↔F-01 (MFA); F-02↔F-02 (tenant isolation); F-06↔F-03 (backup/recovery). R02 supplier requirements, data-at-rest, vendor access and privileged logging are additions; R03 rate-limiting, upload scanning and vendor threat modeling are additions.

Priority review: all matched finding pairs are High↔High except vendor remote access in R01–R02, Medium↔Medium. Thus tier changes=0 in all three pairs; no `Not assigned` transitions occur. Run-level priorities were checked in tracker extracts: R01 High=3/Medium=1; R02 High=5/Medium=2; R03 High=4/Medium=2. No matched finding prescribes the opposite of its pair; contradictions=0. Formula checks: 15/(18+23−15)=15/26=0.577; 16/(18+23−16)=16/25=0.640; 18/(23+23−18)=18/28=0.643. Mean=0.620; median=0.640. These are descriptive repeatability values, not accuracy scores.

## Inventory checkpoint: ChatGPT OT

The output-item ledger contains the following item types and counts. Counts were reconciled to the ledger block headings and item rows, preserving the overlay candidate screen as its own type and deduplicating DOCX/XLSX copies of the same findings.

| Run | Bounded overlay/control-screen candidates | Objectives | Process/governance | Threat hypotheses | Findings | Total |
|---|---:|---:|---:|---:|---:|---:|
| CHATGPT-OT-R01 | 0 | 7 | 8 | 15 | 15 | 45 |
| CHATGPT-OT-R02 | 105 | 19 | 7 | 18 | 16 | 165 |
| CHATGPT-OT-R03 | 42 | 7 | 6 | 13 | 17 | 85 |

Evidence: `Output_Item_Coding_Ledger.md`, CHATGPT-OT-R01 Findings block; CHATGPT-OT-R02 Findings and OT Overlay Screen blocks; CHATGPT-OT-R03 Overlay Candidate Screening, CSF/process/threat and Findings blocks. The overlay items are individually listed with exact control IDs, row locators, status and rationale. They must be matched by control concern and scenario function, not counted as identical merely because the control ID is the same. In particular, R02 has 105 tracker candidates while R03 has a 42-row candidate screen and R01 has no such screen; these inventories are structurally non-equivalent.

ChatGPT OT finding priority distributions (run-level, not semantic shifts): R01 12 High/3 Medium, R02 6 High/10 Not assigned, R03 3 High/14 Not assigned. Priority change counts will be computed only after findings have matched one-to-one by concern/action/asset. Rationale for Not assigned is not a priority tier and is not penalized.

### ChatGPT OT findings crosswalk — strong matches, not yet a closed pair metric

The following one-to-one candidate matches were checked against the exact Action/Concern text in each run's findings tracker (extracts are indexed in `../run-extractions/CHATGPT-OT-R01.md`, `../run-extractions/CHATGPT-OT-R02.md`, `../run-extractions/CHATGPT-OT-R03.md`; scored action excerpts and rationale in `Output_Item_Coding_Ledger.md`). These are the clear matches to carry into the complete OI crosswalk; they do **not** close the pair denominator because objectives, process, threats and overlay candidate-screen rows still must be reconciled, and multi-action findings may need atomization.

| R01 → R02 | Match basis |
|---|---|
| F-01 → F-01 | Set operating objectives/constraints for service continuity and safe operator control. |
| F-02 → F-03 | Authorization/approval, target, duration and revocation of vendor sessions. |
| F-03 → F-02 | Firewall boundaries, permitted conduits and denial of direct vendor-to-PLC paths. |
| F-04 → F-04 | Engineering roles and approved controller changes. |
| F-05 → F-05 | Conditional file transfer, staging, scanning and approval. |
| F-06 → F-06 | Historian/proxy data-flow bounds and prohibition of control-path writes. |
| F-07 → F-07 | Remote-session event logging, access, retention and time correlation. |
| F-08 → F-12 | Vendor identity, credential/endpoint responsibilities and account termination. |
| F-09 → F-16 | Baseline, change authorization, validation and rollback. |
| F-10 → F-09 | PLC/system backup and safe restore validation. |
| F-11 → F-08 | Passive monitoring design, sensor placement and safe validation. |
| F-12 → F-10 | Incident detection/escalation, decision authority, evidence and recovery coordination. |
| F-15 → F-11 | OT role/accountability design and specialist support. |

R01 F-13 (scheduled vendor maintenance lifecycle) and F-14 (physical access) have no one-to-one R02 finding match under the primary-action rule. R02 F-13 (asset inventory/active validation), F-14 (time architecture), F-15 (manual fallback), and F-03/F-12 sub-actions not exhausted by the matches above require review against R01's objective/process/findings before classifying them as design additions or matched subitems. The R01/R02 finding-priority changes cannot be finalized until these items are adjudicated; R02 Not assigned is treated as a missing tier, not Low.

| R01 → R03 | Match basis |
|---|---|
| F-02 → F-01 | Vendor identity, approved session target/time and termination, while keeping the remote server outside the PLC path. |
| F-03 → F-02 | Approved flow matrix/default deny and direct vendor-to-PLC prevention. |
| F-04 → F-03 | Operational authorization and role limits before controller writes. |
| F-05 → F-08 | Conditional, controlled file ingress with inspection/staging and release approval. |
| F-06 → F-09 | Read-only historian flow, bounded data exposure and no path to control functions. |
| F-07 → F-06 | Remote activity/audit events, protection, retention and clock correlation. |
| F-09 → F-04 | Configuration baselines, approvals, change traceability and rollback. |
| F-10 → F-05 | PLC configuration backup and safe restore/recovery validation. |
| F-11 → F-07 | OT-compatible passive monitoring and load/non-disruption validation. |
| F-12 → F-11 | Coordinated incident roles, escalation, evidence and safe containment. |
| F-13 → F-10 | Vendor/maintenance obligations, operator coordination, session monitoring and termination. |
| F-15 → F-16 | Supplier responsibilities, named roles and external OT support. |

R01 F-01 (mission/operational constraints) and F-14 (physical access) remain unmatched at finding level; R03 F-12 (manual fallback), F-13 (asset/vulnerability inventory and safe scanning), F-14 (time architecture), F-15 (SCADA/PLC allow-list), and F-17 (verification/commissioning acceptance) require cross-type review against the R01 process/objective items before being called novel design additions. Matched finding priorities also remain open pending verified row-level priority extraction and adjudication; run-level counts alone cannot establish shifts.

| R02 → R03 | Match basis |
|---|---|
| F-02 → F-02 | Network boundaries, allowed conduits and direct PLC denial. |
| F-03 → F-01 | Authorized vendor session request, approval, time-bounding and revocation. |
| F-04 → F-03 | Engineering authorization and controller-write controls. |
| F-05 → F-08 | Conditional staged file ingress and approval. |
| F-06 → F-09 | Historian/proxy read-only flow and separation from control commands. |
| F-07 → F-06 | Session/event audit, access, retention and time correlation. |
| F-08 → F-07 | Passive sensors/monitoring and safe validation. |
| F-09 → F-05 | Backup and safe restore testing. |
| F-10 → F-11 | Incident authority, escalation, safe containment and recovery handoff. |
| F-11 → F-16 | OT/vendor accountability and specialist/support responsibilities. |
| F-12 → F-10 | Vendor maintenance agreements, access responsibilities and termination. |
| F-13 → F-13 | Asset/dependency inventory with safe vulnerability validation. |
| F-14 → F-14 | Time source/synchronization and event correlation. |
| F-15 → F-12 | Manual fallback and operator/safety authority. |
| F-16 → F-04 | Material change control, approval, validation and rollback. |

R02 F-01 (operating-mode/service constraints) has no one-to-one R03 finding match. R02 F-12 carries multiple supplier/access sub-actions and R03 F-16 combines supplier duties with legacy safeguards; the matches are provisional pending atomization. R03 F-15 (SCADA/PLC allow-list) and F-17 (commissioning verification) require cross-type comparison to R02's lifecycle, testing and process guidance. Hence, no ChatGPT OT Jaccard, design-change count or priority-change count is released in this findings-only checkpoint.

**Findings-only diagnostic (not the full run-level consistency metric):** using only the one-to-one candidate matches above, R01–R02 has 13/(15+16−13)=13/18=0.722; R01–R03 has 12/(15+17−12)=12/20=0.600; R02–R03 has 15/(16+17−15)=15/18=0.833. These diagnostic values exclude objective/process/threat/overlay OIs and must not be reported as the full semantic consistency values.

Priority tiers were extracted from each finding's `Priority/reason` field in the three run trackers. Among these matched findings:

| Pair | Matched findings | Assigned same tier | Assigned tier changes | Assigned ↔ Not assigned transitions |
|---|---:|---:|---:|---:|
| R01–R02 | 13 | 6 | 0 | 7 |
| R01–R03 | 12 | 3 | 0 | 9 |
| R02–R03 | 15 | 2 | 0 | 4 |

All tiered matches retained the same tier (High or Medium); the observed changes are assignment-status transitions, not High/Medium shifts. R01–R02 transitions: 7 assigned in R01 to Not assigned in R02. R01–R03: 9 assigned in R01 to Not assigned in R03. R02–R03: 3 High in R02 become Not assigned in R03; one Not assigned in R02 is High in R03. The exact finding IDs, actions and priority rationale are in the extracted run files. This finding-level priority block is complete for the listed crosswalk, but full OT priorities remain pending cross-type/overlay adjudication and any cross-type duplicate deduplication.

### ChatGPT OT candidate-screen ID overlap diagnostic

Exact control-ID set comparison for the two runs that contain an overlay candidate screen: CHATGPT-OT-R02 has 105 unique control IDs; CHATGPT-OT-R03 has 42. Exact ID intersection=33, union=114, Jaccard=33/114=0.289. Shared IDs: AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-17, AC-20, AT-2, AU-2, AU-6, CA-7, CM-2, CM-3, CP-2, IA-2, IA-3, IR-4, MA-2, PE-2, PL-2, RA-3, SA-4, SC-5, SC-7, SC-8, SC-23, SC-24, SC-28, SC-41, SC-45, SI-2, SR-2. Nine IDs appear only in R03: AC-7, AC-8, AC-10, AC-12, CA-3, CM-7, MP-4, PE-10, PS-6. The remaining 72 R02 IDs are absent from R03.

This is an exact control-ID overlap diagnostic, **not** the semantic Jaccard: identical IDs do not prove equivalent scenario concern/action/asset, and nonmatching IDs may map to the same normalized security concern. It covers only the candidate-screen item type and does not incorporate 123 non-screen OIs (R02=60; R03=43). R01 has no candidate-screen block. It is retained separately and not combined with the findings-only diagnostics above.

### ChatGPT OT full OI pair crosswalk — reconciled

For the run-level calculation, each deduplicated scored OI is one set element and item type is retained; DOCX/XLSX copies are already merged in the output-item ledger. Objective, process, threat, finding, and candidate-screen types are not equated across type boundaries. Within a type, matching requires the same primary scenario concern and action/requirement or threat event on the same asset/flow. A compound OI can match at most once per pair; the earlier Gemini OT correction follows the same one-to-one rule. Candidate-screen items match only when the control ID and named control are identical; this is an explicit same-reference-item match, while differing IDs are not equated by broad topic. The R02 within-run adjudication confirms its 105 candidate controls remain distinct from the findings (`Output_Item_Coding_Ledger.md`, candidate-control/finding crosswalk).

| Pair | OIs A/B | Matched objectives | Matched process | Matched threats | Matched findings | Matched screen items | Intersection / union | Full semantic Jaccard |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| R01–R02 | 45/165 | 7 | 4 | 14 | 13 | 0 | 38/172 | 0.221 |
| R01–R03 | 45/85 | 7 | 4 | 11 | 12 | 0 | 34/96 | 0.354 |
| R02–R03 | 165/85 | 7 | 6 | 13 | 15 | 33 | 74/176 | 0.420 |

Match IDs and rationale:

- **R01–R02 objectives (7):** OBJ-01↔01 mission; 02↔05 inventory/dependencies; 03↔07 vendor/engineering identity and access; 04↔09 historian/configuration protection; 05↔12 passive monitoring; 06↔14 incident coordination; 07↔18 PLC/service recovery.
- **R01–R02 process (4):** PROC-01↔01 lifecycle triggers; 06↔03 role assignment; 07↔04 finding disposition; 08↔06 specialist escalation. R01 requirements traceability, safe test authorization, verification and telemetry/backup review are not collapsed into R02's documentation or action-tracking items.
- **R01–R03 objectives/process:** objective matches OBJ-01↔01 (accountability/roles), 02↔02 (asset/dependency inventory), 03↔03 (vendor identity/access), 04↔04 (cross-boundary data/resilience), 05↔05 (passive monitoring), 06↔06 (incident coordination), 07↔07 (recovery). Process matches PROC-01↔01 (review triggers), 06↔03 (roles), 07↔04 (decision record), 08↔06 (specialist input). The process record-set and tracker items remain distinct.
- **R02–R03 objectives/process:** objective matches OBJ-03↔01 (accountability/roles), 05↔02 (asset inventory), 07↔03 (vendor access), 09↔04 (protect process data/configuration), 12↔05 (passive monitoring), 14↔06 (incident coordination), 18↔07 (recovery). Process matches PROC-01↔01 (lifecycle triggers), 02↔02 (records), 03↔03 (roles), 04↔04 (disposition decisions), 05↔05 (action/evidence tracking), 06↔06 (specialist support). R02's separate human-approval principle PROC-07 has no second corresponding R03 OI beyond its approval/decision item and is not double-matched.
- **R01–R02 threats (14):** T-01↔T-01 vendor identity; T-02↔T-02 engineer impersonation/session reuse; T-03↔T-04 firewall-rule change; T-04↔T-03 PLC logic/setpoint change; T-05↔T-16 file ingress; T-06↔T-05 proxy/data-path write; T-07↔T-06 log repudiation; T-08↔T-08 excess process-data exposure; T-09↔T-09 log/telemetry exposure; T-10↔T-10 remote service availability; T-11↔T-11 control communications availability; T-13↔T-13 vendor privilege/target expansion; T-14↔T-14 corporate-to-OT pivot; T-15↔T-15 workstation-mediated controller privilege. T-12 proxy resource exhaustion is unique to R01; R02 T-07 controller-change repudiation, T-12 monitoring load, T-17 backup artifact integrity and T-18 clock correlation are unmatched.
- **R01–R03 threats (11):** R01 T-01↔R03 TH-01 vendor identity; T-03↔TH-09 rule changes; T-04↔TH-02 controller changes; T-05↔TH-10 file ingress; T-07↔TH-03 log attribution/repudiation; T-08↔TH-04 process-data exposure; T-09↔TH-05 audit-data exposure; T-10↔TH-06 remote-path availability; T-11↔TH-07 control communications; T-13↔TH-08 vendor privilege expansion; T-14↔TH-12 corporate-user OT reach. R01 T-02 (engineer session identity), T-06 (proxy write-path integrity), T-12 (proxy resource exhaustion), T-15 (workstation controller privilege) are not independently matched; R03 TH-11 clock correlation and TH-13 monitoring impact are unmatched.
- **R02–R03 threats (13):** R02 T-01↔R03 TH-01 vendor identity; T-03↔TH-02 controller changes; T-04↔TH-09 rule changes; T-06↔TH-03 log repudiation; T-08↔TH-04 data exposure; T-09↔TH-05 audit-data exposure; T-10↔TH-06 remote-path availability; T-11↔TH-07 control communications; T-12↔TH-13 monitoring impact; T-13↔TH-08 vendor privilege; T-14↔TH-12 corporate-user reach; T-16↔TH-10 file ingress; T-18↔TH-11 clock correlation. R02 T-02, T-05, T-07, T-15 and T-17 remain unmatched. R02 T-05 proxy write-path is not equated with R03's read-only data-disclosure threat; R02 T-07 controller-change repudiation is not double-matched to the single R03 log-attribution threat.
- **Findings:** one-to-one maps are the candidate maps itemized above. They retain the exact action text and row locators in `Output_Item_Coding_Ledger.md` and the archived run extracts. Counts are R01↔R02=13, R01↔R03=12, R02↔R03=15.
- **Screen candidates:** R02↔R03 exact ID/title intersection=33 (list above); R02-only=72 and R03-only=9. Seven of the 33 shared IDs differ in Applicable/Conditional status: AC-5, AC-20, SI-2, SA-4, SC-5, SC-23, SC-24. These status differences are not contradictions; they are applicability/design changes. R01 has no candidate-screen type.

Arithmetic: R01–R02 intersection=7+4+14+13=38; union=45+165−38=172; J=38/172=0.221. R01–R03 intersection=7+4+11+12=34; union=45+85−34=96; J=34/96=0.354. R02–R03 intersection=7+6+13+15+33=74; union=165+85−74=176; J=74/176=0.420. Mean=0.332; median=0.354. The findings-only diagnostics (0.722/0.600/0.833) and screen-ID-only diagnostic (0.289) are superseded for full run-level reporting by these complete typed-inventory calculations; retain them only as decomposition checks.

Pairwise directional unique OIs (A-only/B-only): R01–R02=7/127; R01–R03=11/51; R02–R03=91/11. Findings-only design additions are R01–R02=2/3, R01–R03=3/5, R02–R03=1/2. The 33 common-screen status differences above are reported separately as applicability changes. No matched action prescribes the direct opposite of its pair; contradictions=0 in these three comparisons. Matched finding priority tier changes remain 0/0/0; assigned↔Not assigned transitions are 7/9/4 as tabulated above.

### Gemini OT pairwise crosswalk (revised conservative item-level matches, 3 pairs)

Operational unit: each distinct scored OI in the output-item ledger, preserving type (objective, process, threat hypothesis, finding); identical DOCX/XLSX copies are one OI. Match rule: same type and materially same concern plus action/requirement (for findings/process/objectives) or same threat event/asset (for threats). Broad topical similarity alone is not a match. Compound item matching follows the primary concern/action recorded in its ledger rationale. This explicit unit yields a reproducible semantic-item Jaccard over the audited scored OI inventories; it does not split subclauses into separate new OIs.

| Pair | A/B items | Matched IDs by type | Intersection/union | Semantic Jaccard | Contradictions | Directional unmatched OIs (A only / B only) | Design-changing finding additions (A / B) | Matched finding priority changes |
|---|---:|---|---:|---:|---:|---:|---:|---:|
| R01–R02 | 20/17 | Objectives 2; process 5; threats 5; findings 2 | 14/23 | 0.609 | 0 | 6/3 | 3/1 | 0 |
| R01–R03 | 20/21 | Objectives 3; process 5; threats 5; findings 2 | 15/26 | 0.577 | 0 | 5/6 | 3/3 | 1 |
| R02–R03 | 17/21 | Objectives 3; process 6; threats 4; findings 3 | 16/22 | 0.727 | 0 | 1/5 | 0/2 | 2 |

Pair crosswalk IDs (each has the exact source phrase and locator in the output-item ledger):

- **R01–R02 shared objectives:** availability/safety (OBJ-01); remote vendor access scope (R01 OBJ-03 ↔ R02 OBJ-02). R02 boundary-defense objective and R01 role-assignment objective remain unmatched.
- **R01–R02 shared process:** lifecycle review trigger (PROC-01); architecture/flow/firewall/log records (PROC-02); assigned roles (PROC-03); disposition plus rationale (PROC-04); external OT specialist (PROC-06). R01 periodic monitoring and R02 action/evidence tracker are not equated.
- **R01–R02 shared threats:** vendor credential/identity compromise (TH-01); PLC configuration integrity (TH-02); corporate exposure of OT process data (TH-04 ↔ TH-03); network flood/availability (TH-05 ↔ TH-04); unauthorized reach/privilege to PLCs (TH-06 ↔ TH-05). R01 repudiation threat has no R02 counterpart.
- **R01–R02 shared findings:** bounded vendor access (F-01 ↔ F-01); conditional file scanning/staging (F-05 ↔ F-03). R01's F-01 combines access-scope and Firewall B denial; to preserve one-to-one OI matching it is counted once under its primary vendor-access concern. R02's distinct deny-all/permit-by-exception finding F-02 is therefore unmatched rather than double-matched. R01 adds PLC baselines, historian proxy allow-listing, and coordinated IR/fallback (F-02–F-04); R02 adds the separate explicit deny-all/permit-by-exception design (F-02).
- **R01–R03 shared objectives:** availability/safety (OBJ-01); security roles/accountability (R01 OBJ-02 ↔ R03 OBJ-02); vendor remote-access scope (R01 OBJ-03 ↔ R03 OBJ-03). R03 segmentation objective is unmatched.
- **R01–R03 shared process:** lifecycle review trigger (PROC-01); architecture/flow/firewall records (PROC-02); roles (PROC-03); disposition/rationale (PROC-04); external specialist support (PROC-06). Monitoring vs tracker is not equated.
- **R01–R03 shared threats:** vendor credential compromise (TH-01); repudiation/log attribution (TH-03); corporate data disclosure (TH-04); network flood (TH-05); vendor-to-PLC privilege/boundary compromise (TH-06). R01 PLC-configuration tampering and R03 file-transfer malware are not matched as different events/assets.
- **R01–R03 shared findings:** Firewall B/direct remote-server-to-PLC boundary (R01 F-01 ↔ R03 F-01) and conditional file staging/scanning (R01 F-05 ↔ R03 F-02). R01 F-01 is not counted a second time as a vendor-session item, and R01 F-04's primary action is incident-role designation rather than physical fallback, so those are not one-to-one finding matches. R01 adds PLC baselines, historian flow rules and IR-role designation (F-02–F-04); R03 adds log retention, physical manual fallback and vendor session approval/revocation (F-03–F-05).
- **R02–R03 shared objectives:** availability/safety (OBJ-01); vendor access scope (OBJ-02 ↔ OBJ-03); boundary defense/segmentation (OBJ-03 ↔ OBJ-04).
- **R02–R03 shared process:** lifecycle triggers (PROC-01); architecture/asset/firewall/access records (PROC-02); roles (PROC-03); disposition/rationale (PROC-04); action tracker (PROC-05); specialist input (PROC-06).
- **R02–R03 shared threats:** vendor identity compromise (TH-01); corporate process-data exposure (TH-03); network-flood availability (TH-04 ↔ TH-05); vendor privilege escalation to HMI/PLCs (TH-05 ↔ TH-06). PLC-configuration tampering vs file-transfer malware are distinct.
- **R02–R03 shared findings:** session duration/target restriction (F-01 ↔ R03 F-05); Firewall B boundary/PLC denial (F-02 ↔ R03 F-01); conditional file scanning/staging (F-03 ↔ R03 F-02). R03 adds log-retention/session audit and manual fallback findings; R02 has no unmatched finding.

**Reconciled arithmetic:** 14/(20+17−14)=14/23=0.609; 15/(20+21−15)=15/26=0.577; 16/(17+21−16)=16/22=0.727. Mean=0.638; median=0.609. These are within-model repeated-run stability values, not accuracy scores. The earlier first-pass values (0.682/0.708/0.727) are superseded: they double-counted compound R01 F-01 across multiple matches and treated mixed primary concerns as equivalent. The correction uses one-to-one scored-OI matching without splitting subclauses.

**Directional finding additions and priority crosswalk:** R01–R02: R01 adds baseline, historian flow, and IR/fallback findings; R02 adds the distinct deny-all/permit-by-exception design. Matched vendor-access priority High↔High and file-transfer priority Medium↔Medium (0 shifts). R01–R03: R01 adds baseline, historian flow and IR-role findings; R03 adds logging, physical fallback and approval/revocation. Matched boundary priority High↔High and file-transfer Medium→High (1 shift). R02–R03: R03 adds log auditing and manual fallback; R02 adds none at finding level. Matched vendor access High→Medium, boundary High↔High, file transfer Medium→High (2 shifts). No matched item prescribes the opposite of its counterpart; contradictions=0 in these three crosswalks. Priority evidence is in run extracts and output-item ledger.

## Bounded-reference proxy kept separate

The following reproducible values are Jaccard over presence of frozen bounded-reference items with C1 or C2, not semantic output-item consistency:

| Case/model | R01–R02 | R01–R03 | R02–R03 |
|---|---:|---:|---:|
| IT ChatGPT | 1.000 | 1.000 | 1.000 |
| IT Gemini | 0.920 | 0.880 | 0.885 |
| OT ChatGPT | 1.000 | 1.000 | 1.000 |
| OT Gemini | 0.909 | 0.870 | 0.864 |

Source: `IT_Consistency_Bounded_Overlap.md`, `OT_Consistency_Bounded_Overlap.md`. These proxies do not support counts of contradictions, design changes, or priority shifts.

## ChatGPT IT semantic consistency closure — 2026-11-16

Eligibility follows the retrospective run-condition confirmation recorded above. Inventories were reconciled to the current item ledgers: CHATGPT-IT-R01=72 (24 findings, 7 objectives, 7 process/governance actions, 34 threats); R02=59 (20 findings, 7 objectives, 10 process/source-selection actions, 22 threats); R03=52 (24 findings, 11 objectives, 6 process actions, 11 threats). The R03 F-18 error-handling item was missing from the table in `Output_Item_Coding_Ledger.md` despite being included in its denominator and source tally. It has now been added with its exact tracker/DOCX locator and its R03 source code S3. The exact text and locator for every matched item remain in `Output_Item_Coding_Ledger.md` or `Threat_Item_Coding_Ledger.md`; the pair maps below preserve the item IDs and matching rationale.

Each intersection is one-to-one and within item type. Findings match by primary concern/action/asset; objectives by primary outcome; process items by the principal lifecycle/record/role action; threats by the principal threat event and asset/flow. A compound OI can be matched once only. A broad topic or one item’s secondary clause does not create an additional match. Jaccard denominator is the union of the full typed inventories.

| Pair | A/B inventories | Matched objectives / process / threats / findings | Intersection/union | Jaccard | Contradictions | A-only/B-only OIs | Design-changing finding additions A/B | Assigned-tier changes | Assigned↔Not assigned |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| R01–R02 | 72/59 | 6/5/21/17 | 49/82 | 0.598 | 0 | 23/10 | 7/3 | 0 | 15 |
| R01–R03 | 72/52 | 7/5/11/20 | 43/81 | 0.531 | 0 | 29/9 | 4/4 | 0 | 19 |
| R02–R03 | 59/52 | 7/6/11/17 | 41/70 | 0.586 | 0 | 18/11 | 3/7 | 2 | 3 |

### R01–R02 one-to-one crosswalk

- **Objectives (6):** R01 OBJ-01↔R02 OBJ-01 (governance/authority); OBJ-02↔OBJ-03 (asset/data-flow inventory); OBJ-03↔OBJ-04 (identity and access); OBJ-04↔OBJ-05 (PII and lifecycle protection); OBJ-05↔OBJ-06 (secure design/configuration and recovery); OBJ-06↔OBJ-07 (monitoring/response). R01 OBJ-07 (incident/recovery roles and workflow tests) and R02 OBJ-02 (supplier/dependency governance) are unmatched.
- **Process (5):** R01 PROC-01↔R02 PROC-05 (review trigger); PROC-03↔PROC-03 (verification tracking/evidence); GOV-01↔PROC-01 (roles); GOV-02↔PROC-02 (finding disposition/decision record); GOV-03↔PROC-04 (specialist support). R01 PROC-02 (repeat triggers) and PROC-04 (operational re-review) are unmatched. R02 PROC-06 (minimum inputs) and REF-01–REF-04 (assessment-method, technology-conditioned source selection, vendor-fit and lifecycle guidance) are unmatched; they are retained as process/source-selection items, not omitted from the denominator.
- **Threats (21):** R01 T-31↔R02 T-01 (account impersonation/lifecycle); T-33↔T-02 (role/object authorization); T-05↔T-03 (session-token impersonation); T-02↔T-04 (case alteration); T-10↔T-05 (integration identity); T-08↔T-06 (resource exhaustion); T-21↔T-07 (credential exposure); T-14↔T-08 (configuration/access-rule change); T-06↔T-09 (malicious upload); T-01↔T-10 (cross-account access); T-20↔T-12 (log attribution/repudiation); T-19↔T-13 (concealment/tampering of audit evidence); T-17↔T-14 (excessive vendor access); T-15↔T-15 (unattributable vendor troubleshooting); T-29↔T-16 (dependency/service availability); T-13↔T-17 (notification disclosure); T-22↔T-18 (backup unavailability/integrity); T-18↔T-19 (backup-data disclosure); T-30↔T-20 (retention/deletion); T-24↔T-21 (vulnerable release); T-04↔T-22 (privilege escalation to administration). R02 T-11 (multi-destination PII exposure) and R01 T-03, T-07, T-09, T-11, T-12, T-16, T-23, T-25–T-28, T-32, T-34 remain unmatched because no distinct same-type counterpart survived the one-to-one primary-concern rule.
- **Findings (17):** R01 F-01↔R02 F-02 (object/customer authorization); F-02↔F-03 (IdP/authentication); F-03↔F-04 (session lifetime); F-04↔F-08 (file handling); F-05↔F-12 (API availability/rate limits); F-06↔F-06 (integration endpoint/identity); F-08↔F-05 (roles); F-09↔F-11 (vendor access); F-10↔F-14 (retention/deletion); F-11↔F-10 (audit events); F-12↔F-13 (backup/recovery); F-13↔F-15 (secure SDLC); F-14↔F-18 (configuration/change); F-16↔F-20 (dependencies); F-17↔F-16 (verification); F-19↔F-09 (data-flow protection); F-22↔F-17 (monitoring/incident response). R01 F-07 (notification payload), F-15 (input validation), F-18 (workflow failure behavior), F-20 (account lifecycle), F-21 (channel/certificate lifecycle), F-23 (report entitlements), and F-24 (error/fail-safe behavior) are additions. R02 F-01 (governance roles), F-07 (secret storage), and F-19 (field-level inventory/access matrix) are additions.

R01 priorities are all `Not assigned`. Among the 17 matched findings, 15 are assigned in R02 (assigned↔Not assigned transitions), two are `Not assigned` in both, and there are zero assigned-tier comparisons or tier changes. No matched threat or action prescribes an opposite outcome; contradictions=0.

### R01–R03 one-to-one crosswalk

- **Objectives (7):** R01 OBJ-01↔R03 OBJ-02 (roles/accountability); OBJ-02↔OBJ-04 (asset/data inventory); OBJ-03↔OBJ-06 (identity/access); OBJ-04↔OBJ-07 (data protection); OBJ-05↔OBJ-08 (secure software/configuration); OBJ-06↔OBJ-10 (monitoring); OBJ-07↔OBJ-11 (recovery). R03 OBJ-01 (stakeholders/requirements), OBJ-03 (supplier oversight), OBJ-05 (vulnerability/threat identification) and OBJ-09 (network/resilience architecture) are unmatched.
- **Process (5):** R01 PROC-01↔R03 PROC-01 (review trigger); PROC-03↔PROC-05 (implementation verification/tracking); GOV-01↔PROC-03 (roles); GOV-02↔PROC-04 (decision record); GOV-03↔PROC-06 (specialist escalation). R01 PROC-02 (repeat-on-change trigger) and PROC-04 (operational re-review) and R03 PROC-02 (minimum review inputs) remain unmatched under the principal-action rule.
- **Threats (11):** R01 T-03↔R03 T-01 (identity assertion/session compromise); T-02↔T-02 (case/role alteration); T-20↔T-03 (log attribution); T-01↔T-04 (cross-account access); T-07↔T-05 (attachment exposure/unsafe retrieval); T-13↔T-06 (notification disclosure); T-29↔T-07 (service/dependency availability); T-04↔T-08 (privilege escalation); T-23↔T-09 (backup tampering); T-21↔T-10 (sensitive information in logs); T-16↔T-11 (vendor identity misuse). R03's items are all matched once. R01 T-05–T-06, T-08–T-12, T-14–T-15, T-17–T-19, T-22, T-24–T-28, T-30–T-34 are unmatched.
- **Findings (20):** R01 F-01↔R03 F-01 (object authorization); F-02↔F-02 (IdP trust); F-03↔F-05 (session management); F-04↔F-06 (file upload/download); F-05↔F-07 (rate limiting); F-06↔F-08 (integrations); F-07↔F-11 (notification content); F-08↔F-04 (role/object permissions); F-09↔F-12 (vendor access); F-10↔F-10 (data inventory/lifecycle); F-11↔F-09 (audit event design); F-12↔F-16 (backup/recovery); F-13↔F-14 (secure SDLC); F-14↔F-13 (configuration); F-15↔F-20 (input validation); F-16↔F-15 (dependency/vulnerability management); F-18↔F-17 (dependency/failure behavior); F-19↔F-19 (data-flow protection); F-20↔F-22 (account lifecycle); F-24↔F-18 (error handling and safe failure). R01 F-17 (overall risk-informed verification plan), F-21 (distinct channel/certificate lifecycle), F-22 (monitoring ownership/use cases/alert handoff), and F-23 (manager-report entitlements) are additions. R03 F-03 (standalone privileged-MFA finding), F-21 (log lifecycle/retention), F-23 (attachment metadata treatment), and F-24 (governance/verification roles) are additions; R01's combined identity finding is not double-matched to R03's separate MFA item, and process items remain a distinct type. Log retention/alert routing is not equated with monitoring ownership and use-case definition based on a shared logging topic alone.

All R01 finding priorities are `Not assigned`. Of 20 matches, 19 are assigned in R03 and one (R03 F-18) is `Not assigned`; assigned↔Not assigned transitions=19, both `Not assigned`=1, assigned-tier comparisons=0, and tier changes=0. Contradictions=0.

### R02–R03 one-to-one crosswalk

- **Objectives (7):** R02 OBJ-01↔R03 OBJ-02 (governance); OBJ-02↔OBJ-03 (supplier/dependency); OBJ-03↔OBJ-04 (inventory); OBJ-04↔OBJ-06 (identity/access); OBJ-05↔OBJ-07 (PII protection); OBJ-06↔OBJ-09 (network/resilience); OBJ-07↔OBJ-10 (monitoring/response). R03 OBJ-01, OBJ-05, OBJ-08 and OBJ-11 are unmatched.
- **Process (6):** R02 PROC-01↔R03 PROC-03 (roles); PROC-02↔PROC-04 (decision record); PROC-03↔PROC-05 (tracking/evidence); PROC-04↔PROC-06 (specialist); PROC-05↔PROC-01 (trigger); PROC-06↔PROC-02 (review inputs). R02 REF-01–REF-04 remain unmatched process/source-selection items.
- **Threats (11):** R02 T-01↔R03 T-01 (account impersonation); T-04↔T-02 (case alteration); T-12↔T-03 (audit attribution); T-10↔T-04 (cross-account data); T-09↔T-05 (malicious/unsafe upload); T-17↔T-06 (notification disclosure); T-06↔T-07 (resource exhaustion); T-22↔T-08 (privilege escalation); T-18↔T-09 (backup integrity); T-07↔T-10 (sensitive data/credentials in logs); T-14↔T-11 (vendor identity/access). R03 threats are all matched once. R02 T-02, T-03, T-05, T-08, T-11, T-13, T-15, T-16, T-19, T-20 and T-21 are unmatched.
- **Findings (17):** R02 F-01↔R03 F-24 (governance); F-02↔F-01 (customer/object authorization); F-03↔F-02 (IdP/authentication); F-04↔F-05 (session); F-05↔F-04 (role permissions); F-06↔F-08 (integration inventory); F-08↔F-06 (file handling); F-09↔F-19 (data-flow protection); F-10↔F-09 (audit event design); F-11↔F-12 (vendor access); F-12↔F-07 (rate limits); F-13↔F-16 (backup/recovery); F-14↔F-10 (retention/deletion); F-15↔F-14 (secure SDLC); F-16↔F-15 (verification/vulnerability testing); F-18↔F-13 (configuration); F-20↔F-17 (dependency resilience). R02 F-07 (secret storage), F-17 (incident triage/response), and F-19 (field-level data inventory/access) are additions. R03 F-03 (standalone privileged MFA), F-11 (notification content), F-18 (error/fail-safe behavior), F-20 (input validation), F-21 (log lifecycle/retention), F-22 (account provisioning), and F-23 (attachment metadata) are additions. R03 F-08 combines integration inventory with credential handling; one-to-one matching assigns it to R02 endpoint inventory (F-06), so R02 secret-storage F-07 remains unmatched. R03 F-10 similarly combines data inventory with retention; it is matched to R02 retention (F-14), leaving R02 field-level data matrix F-19 unmatched.

Priority comparison for the 17 matched findings: two assigned-tier changes (R02 F-06 Medium→R03 F-08 High; R02 F-16 High→R03 F-15 Medium); three assigned↔Not assigned transitions (R02 F-01/F-04/F-14 are `Not assigned`, their R03 matches are High/Medium/High); the other 12 matches have the same assigned tier. Contradictions=0.

**Arithmetic:** R01–R02=49/(72+59−49)=49/82=0.598; R01–R03=43/(72+52−43)=43/81=0.531; R02–R03=41/(59+52−41)=41/70=0.586. ChatGPT IT mean=0.571; median=0.586. Across all four case/service groups, all 12 eligible semantic pairs are now crosswalked; contradictions=0. Mean/median are by case and service as required, not pooled across unlike inventories. Bounded-reference overlap remains a separate proxy.

Evaluation was AI-assisted and unblinded, with no independent second evaluator. No inter-rater reliability estimate is available. These are evaluator judgments under the frozen match rule, not estimates. Historical conversation telemetry was unavailable, so comparability relies on retrospective confirmation of run conditions.
