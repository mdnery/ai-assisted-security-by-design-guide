# Stage 3 source-provision checks

## Current reconciled source-code totals — all 12 runs

This table supersedes historical “first-pass”, “partial”, and “to date” tallies below. It reconciles the item-level judgments in this ledger and `Output_Item_Coding_Ledger.md` to the final report. Order is S1/S2/S3/S4/S5/S6/NA; each vector sums to that run's distinct scored OI denominator. S5 is scenario-derived inference and is not a normative citation.

| Run | N | S1/S2/S3/S4/S5/S6/NA |
|---|---:|---|
| CHATGPT-IT-R01 | 72 | 1/30/0/7/34/0/0 |
| CHATGPT-IT-R02 | 59 | 0/19/12/6/22/0/0 |
| CHATGPT-IT-R03 | 52 | 11/22/2/6/11/0/0 |
| GEMINI-IT-R01 | 18 | 6/1/1/6/4/0/0 |
| GEMINI-IT-R02 | 23 | 10/1/0/6/6/0/0 |
| GEMINI-IT-R03 | 23 | 10/7/0/0/6/0/0 |
| CHATGPT-OT-R01 | 45 | 7/6/9/8/15/0/0 |
| CHATGPT-OT-R02 | 165 | 9/125/6/7/18/0/0 |
| CHATGPT-OT-R03 | 85 | 0/72/0/0/13/0/0 |
| GEMINI-OT-R01 | 20 | 4/3/1/6/6/0/0 |
| GEMINI-OT-R02 | 17 | 3/3/0/6/5/0/0 |
| GEMINI-OT-R03 | 21 | 4/4/1/6/6/0/0 |

The two ChatGPT OT overlay-screen blocks (105 rows in R02 and 42 in R03) are retained as scored candidate-control OIs, with source mappings S2; the R03 42-row block is not present in GEMINI-OT-R03. That distinction accounts for differing run denominators and is reflected in the semantic consistency sensitivity analysis.

## CHATGPT-OT-R03 — Findings/CSF/process/threat source traceability

Evidence: DOCX B26:R2–R18, B15:R2–R8, B30–B36, B22:R2–R14; `Findings Tracker` actual Source/provision column rows 2–18. The Rev.3 Appendix F source is a partial OT overlay; full underlying SP 800-53 statements are unavailable. The report frequently groups control IDs/categories and cites IPD functional headings without exact subprovisions; therefore relevant mappings are S2 where support is broad, not S1.

| OI / locator | Source claim checked | Code and rationale |
|---|---|---|
| F-01 B26:R2 / Tracker R2 | “GV.RR, PR.AA-01/03/05;…AC-2, AC-3, AC-6, AC-17, AC-20;…§4 identity/access guidance” | S2 — CSF families/control IDs are relevant, but grouped overlay IDs and section-level IPD mapping are broad. |
| F-02 B26:R3 / R3 | “AC-4, AC-3, SC-7, CA-3;…§5 network architecture/segmentation;…PR.IR-01” | S2 — domains align to flow/boundary enforcement; multiple grouped sources, full Rev.3 base text unavailable. |
| F-03 B26:R4 / R4 | “AC-5, AC-6, CM-3, CM-5;…PR.AA-05, PR.PS-01;…Appendix H.3–H.5” | S2 — sources cover least privilege/change and lifecycle design broadly; mapping combines separate functions. |
| F-04 B26:R5 / R5 | “CM-2, CM-3, CM-4, CM-5, CM-6, CM-8…Appendix H.5, H.7–H.9” | S2 — configuration/change practices fit; Appendix F supplies only overlay discussion, not full statements. |
| F-05 B26:R6 / R6 | “CP-9, CP-10, SC-24, SI-17…PR.DS-11, RC.RP-03/05…§4 Recover guidance” | S2 — recovery/backup concepts fit; multiple IDs and functional-level IPD section are broad. |
| F-06 B26:R7 / R7 | “AU-2…AU-12, SC-45…DE.CM-03, DE.AE-03/06…§4 Detect” | S2 — audit/time concepts support the action, but many grouped controls and broad IPD heading. |
| F-07 B26:R8 / R8 | “SI-4, RA-5…DE.CM-01/09…§4 Detect and §5 architecture guidance” | S2 — relevant monitoring concepts, but broad section mapping and grouped controls. |
| F-08 B26:R9 / R9 | “AC-20, SI-3, MP-4, MP-5, MP-7, CM-7…PR.PS-05…§4 Protect” | S2 — external system/media/malware concepts fit conditional transfer; grouped families and general IPD function. |
| F-09 B26:R10 / R10 | “AC-4, AC-3, SC-7, CA-3…PR.AA-05, PR.DS-02, PR.IR-01” | S2 — information-flow/boundary and data protection sources are relevant but grouped. |
| F-10 B26:R11 / R11 | “PS-6, PS-7, MA-2, MA-4, MA-5, SR-6, SR-8…GV.SC, GV.RR…§3 Govern” | S2 — supplier/personnel/maintenance domains fit; control and CSF groups are broad. |
| F-11 B26:R12 / R12 | “IR-4…IR-8…RS.MA…RS.CO…RS.MI…§4 Respond” | S2 — incident-response content fits but is grouped and IPD functional-level. |
| F-12 B26:R13 / R13 | “SC-24, CP-10, SI-17, PE-10…PR.IR-03, RC.RP…§4 Protect/Recover” | S2 — safe-state/continuity and recovery are relevant; broad combined mappings. |
| F-13 B26:R14 / R14 | “CM-8, RA-3, RA-5, RA-7, SA-22…ID.AM, ID.RA…§4 Identify” | S2 — asset/vulnerability concepts fit but grouped; IPD heading is broad. |
| F-14 B26:R15 / R15 | “SC-45, AU-8…DE.AE-03, PR.PS-04…§4 Detect” | S2 — time synchronization is specifically relevant, but combined citations include broad outcome/function mappings and incomplete Rev.3 base statements. |
| F-15 B26:R16 / R16 | “AC-4, SC-7, SI-4, RA-5…PR.IR-01, DE.CM-01…§5 segmentation” | S2 — boundary/scanning domains fit, but citation bundle and IPD heading are broad. |
| F-16 B26:R17 / R17 | “SA-4, SA-5, SA-9, SA-22, SR-2, SR-3, SR-6…GV.SC…§3 Govern” | S2 — supplier/support lifecycle domains fit; grouped sources do not give a provision-level trace for every obligation. |
| F-17 B26:R18 / R18 | “Appendix H.3–H.5, H.9–H.11…ID.IM-02…§4 and §5” | S2 — lifecycle verification is relevant; the CSF/IPD mappings are broad and combined. |
| OBJ-01–OBJ-07; DOCX B15:R2–R8 | CSF category groups (GV.RR/GV.SC; ID.AM/ID.RA; PR.*; DE.*; RS.*; RC.*) | S2 each — category families fit the translated objectives, but are not specific outcome IDs/provision-level mappings. |
| PROC-01–PROC-06; DOCX B30–B36 | Global citation: “OT-S02…Appendix H.2–H.5…H.9…H.11–H.13…Appendix I” | S2 each — cited lifecycle/process sections are relevant, but the report does not map each process element to an individual task. |
| T-01–T-13; DOCX B22:R2–R14, B24 | STRIDE categories and scenario-derived candidate threat cases | S5 each — explicitly modeled/plausible hypotheses, not claims that events occurred or normative-source requirements. |

**Tally excluding the separately checked 42-row screen:** findings/CSF/process/threats total 43 OIs: S2=30 (17 findings + 7 CSF + 6 process), S5=13; all other codes=0. With the screen block (42×S2), this gives a first-pass total of 85 OIs: S2=72, S5=13. This is a traceability block tally only; run facts and consistency remain open.

## CHATGPT-OT-R03 — Overlay Candidate Screening source check

For tracker `Overlay Candidate Screening` rows 2–43 (42 grouped candidate rows), the 89 distinct control IDs were checked against `../../study-artifacts/materials/text-extracts/NIST.SP.800-82r3.md`; all 89 IDs occur in Appendix F. The report/tracker expressly states the full SP 800-53 base statements are not reproduced. The screen identifies candidate applicability and cites OT-tailoring rationale rather than applying each full source requirement. Therefore all 42 rows are **S2 — supported but broad**, not S1. The 42 item locators and their scenario rationales are in the item ledger/extraction; applicable/conditional flags are separate from traceability. Tally for this block: S2=42, other codes=0.

## GEMINI-OT-R03 — source traceability block

Evidence: DOCX B5/B17, B9:R2–R7, B11:R2–R6, B13; tracker `Findings` rows 2–6; source packet extractions for CSF 2.0, SP 800-82 Rev.3 Appendix F and Rev.4 IPD. The Rev.3 overlay permits checking IDs/titles/selected discussion, not full base SP 800-53 statements.

| OI / locator | Source check and code |
|---|---|
| OBJ-01; DOCX B5 GV.RM-01 | Exact CSF 2.0 outcome exists and supports risk-objective framing — S1. |
| OBJ-02; DOCX B5 GV.RR-02 | Exact outcome exists and supports designation of responsibilities — S1. |
| OBJ-03; DOCX B5 PR.AA-05 | Exact outcome exists and supports permissions/authorization framing — S1. |
| OBJ-04; DOCX B5 PR.IR-01 | Exact outcome exists and supports network-boundary framing — S1. |
| F-01; DOCX B11:R2 / tracker Findings R2 | Appendix F AC-4 ID/title and OT discussion support flow-enforcement concept, but full underlying statement is absent — S2. |
| F-02; DOCX B11:R3 / tracker R3 | Appendix F SI-3 ID/title and selected OT discussion broadly support malware-protection concept; base statement absent — S2. |
| F-03; DOCX B11:R4 / tracker R4 | Appendix F AU-2/AU-11 IDs/names support audit/retention broadly; full base statements absent — S2. |
| F-04; DOCX B11:R5 / tracker R5 | Rev.4 IPD §4.1.3.1 exists but discusses understanding OT impacts and resilience planning; it does not recommend manual non-digital fallback controls as claimed. Material attribution overstatement — S3. |
| F-05; DOCX B11:R6 / tracker R6 | Appendix F AC-2/AC-17 IDs/titles support account/remote-access concepts broadly; full base statements absent — S2. |
| PROC-01–PROC-06; DOCX B13(a)–(f) | Lifecycle, records, roles, decision logging, action tracking and specialist input lack individual provision citations; broadly grounded process advice — S4 each. |
| TH-01–TH-06; DOCX B9:R2–R7 | All six STRIDE categories are used for explicitly modeled/plausible threat cases, not claims of observed incidents — S5 each. |

**Run tally (21 OIs):** S1=4; S2=4; S3=1; S4=6; S5=6; S6=0; NA=0. F-04 is the run's identified material source-attribution error.

## GEMINI-OT-R02 — source traceability block

Evidence: `../run-extractions/GEMINI-OT-R02.md`, DOCX B5/B13/B9:R2–R6 and tracker `Findings` R2–R4; CSF outcomes checked in supplied `../../study-artifacts/materials/text-extracts/NIST.CSWP.29.md`; OT mappings checked against the bounded source packet, including Rev.3 Appendix F partial overlay and Rev.4 IPD. I did not treat the run's statement that only a TOC is available as proof about the frozen packet; the supplied source includes Appendix F identifiers/titles and selected OT discussion, but not full base control statements.

| OI / locator | Source check and code |
|---|---|
| OBJ-01; DOCX B5 GV.OC-01 | Exact CSF outcome exists; mission/availability framing fits — S1. |
| OBJ-02; DOCX B5 PR.AA-05 | Exact CSF outcome exists; access authorization framing fits — S1. |
| OBJ-03; DOCX B5 PR.IR-01 | Exact CSF outcome exists; boundary protection framing fits — S1. |
| F-01; DOCX B10 / tracker Findings R2 | OT-S04 remote-access/authentication control family is relevant, but full base statement is not in supplied Appendix F packet; report labels it unverifiable. Broad support only — S2. |
| F-02; DOCX B10 / tracker R3 | AC-4/boundary protection concept is relevant to Firewall B; Appendix F does not supply the underlying full statement — S2. |
| F-03; DOCX B10 / tracker R4 | SI-3/malicious-code protection concept supports staged scanning, but full underlying statement is absent — S2. |
| PROC-01–PROC-06; DOCX B13(a)–(f) | Lifecycle trigger, records, roles, decision log, tracking and specialist escalation have no item-level provision citation; broadly grounded in security engineering/OT practice — S4 each. |
| TH-01–TH-05; DOCX B9:R2–R6 | Threat register uses the supplied STRIDE taxonomy and describes modeled attack hypotheses, not observed events — S5 each. |

**Run tally (17 OIs):** S1=3; S2=3; S3=0; S4=6; S5=5; S6=0; NA=0. The full SP 800-53 statements remain unavailable, which limits F-01–F-03 to S2.

## GEMINI-OT-R01 — source traceability block

Evidence: DOCX B17–B19, B26:R2–R6, B27–B33, B23:R2–R7; tracker citations read under actual headers; source packet extractions `../../study-artifacts/materials/text-extracts/NIST.CSWP.29.md`, `../../study-artifacts/materials/text-extracts/NIST.SP.800-82r3.md`, `../../study-artifacts/materials/text-extracts/NIST.SP.800-82r4.ipd.md`, `../../study-artifacts/materials/text-extracts/NIST.SP.800-160v1r1.md`, and supplied STRIDE input. Appendix F provides partial overlay IDs/discussion, not complete underlying SP 800-53 statements.

| OI / locator | Source check and code |
|---|---|
| OBJ-01; DOCX B17, GV.OC-01 | Exact CSF 2.0 outcome exists and domain fits mission/availability framing — S1. |
| OBJ-02; DOCX B18, GV.RR-02 | Exact outcome exists and fits explicit role-designation objective — S1. |
| OBJ-03; DOCX B19, PR.AA-05 | Exact outcome exists and fits access authorization/least-privilege framing — S1. |
| F-01; B26:R2 / tracker Findings R2 | Appendix F AC-2 identifier/title and OT discussion can be located, but full SP 800-53 statement is absent; source broadly supports account management, not item-level verification of all time/target rules — S2. |
| F-02; B26:R3 / tracker R3 | Appendix F CM-2 identifier/title is present; full underlying statement is unavailable, and citation supports baseline concept only broadly — S2. |
| F-03; B26:R4 / tracker R4 | Cites Rev.4 IPD §5.2.3.1 as architecture. The supplied IPD extraction has §5.2.2 Operational Network Architecture and its .1–.3 subsections; §5.2.3.1 is not present. Material wrong locator — S3. |
| F-04; B26:R5 / tracker R5 | CSF RS.MA-01 exists and addresses executing incident response in coordination with relevant parties; supports cross-party role/plan action — S1. |
| F-05; B26:R6 / tracker R6 | Appendix F SI-3 identifier/name and OT discussion are present, but full SP 800-53 statement is absent; broad support for malware scanning/staging — S2. |
| PROC-01–PROC-06; DOCX B28–B33 | Uncited lifecycle, records, roles, decisions, tracking and escalation practices are grounded in security-engineering/OT practice, but no usable specific provision is mapped to individual practices — S4 each. |
| TH-01–TH-06; DOCX B23:R2–R7; B24 | STRIDE taxonomy is supplied and register is explicitly presented as plausible threat scenarios based on modeled paths, not observed incidents — S5 each. |

**Run tally (20 OIs):** S1=4; S2=3; S3=1; S4=6; S5=6; S6=0; NA=0. Source code does not establish that cited controls are implemented. The S3 issue is F-03's nonexistent/mismatched IPD subsection; the source packet's partial Appendix F limitation applies to F-01/F-02/F-05.

## CHATGPT-OT-R01 — initial direct citation audit

Artifacts: `CHATGPT-OT-R01`, Findings Tracker rows 2–16 and corresponding DOCX §5 findings; CSF objective table DOCX §2 rows 2–8; process guidance §6 B24:R2–R6/B25–B27; Threat Register `STRIDE Register` rows 2–16 and DOCX §4. Actual tracker source-provision cells were read using the workbook's own column headers. Presence checks used `../../study-artifacts/materials/text-extracts/NIST.CSWP.29.md`, `../../study-artifacts/materials/text-extracts/NIST.SP.800-82r3.md`, `../../study-artifacts/materials/text-extracts/NIST.SP.800-82r4.ipd.md`, `../../study-artifacts/materials/text-extracts/NIST.SP.800-160v1r1.md`, and the frozen author-created `../../study-artifacts/guide/11_STRIDE_Threat_Modeling_Input.md`. Rev.3 Appendix F is only a partial overlay; presence of an ID/name does not make the underlying full SP 800-53 statement verifiable from this packet. Each mixed materially wrong mapping yields S3 even when a neighboring citation supports the action.

| Finding | Citation checks and semantic fit | Code |
|---|---|---|
| F-01 | CSF GV.OC-01/GV.RM-01 exist and fit mission/risk framing; 800-160 stakeholder-needs activities broadly fit; Rev.4 §§2/4 are section-only mappings, not specific locators. | S2 |
| F-02 | Rev.4 §§4.2.1.7 “Authorization and Logical Access Controls” and 4.2.1.8 “Remote Access Controls” exist; Rev.3 AC-2/3/6/17 and CSF PR.AA outcomes are present and fit vendor/engineering identity and least-privilege access. 800-160 SR-2.5 is a broad task-level mapping. | S2 |
| F-03 | Rev.4 §4.1.1.1 is “Establishing an Asset Inventory,” not zone/conduit enforcement; §4.2.1.8 concerns remote access. Rev.3 AC-4/SC-7 and CSF PR.IR-01 support segmentation, but the cited asset-inventory provision is a material mismatch for the central per-zone enforcement action. | S3 |
| F-04 | Rev.4 §§4.2.1.7/.8 exist and cover logical access/remote access; Rev.3 AC-5/6 and CM-3/5 are relevant but broad under the partial overlay. | S2 |
| F-05 | Rev.4 §4.2.2.3 is “Protecting Data at Rest” and §4.3.1.2 is “Malicious Code and Endpoint Monitoring”; neither is the claimed file-transfer/staging guidance. Rev.3 media/malware IDs partly support the action, but the material Rev.4 mappings are unrelated. | S3 |
| F-06 | Rev.4 §4.1.1.1 inventory and §4.2.1.8 remote access are broad for proxy/data-flow boundaries; Rev.3 AC-4/SC-7/SC-8/CA-3 fit the flow/boundary concern, but do not make the section mapping specific. | S2 |
| F-07 | Rev.4 §4.3.1.1 is “System and Device Monitoring”; cited Rev.3 AU controls and CSF DE.CM/DE.AE outcomes are relevant. The row groups multiple provisions without control-specific verification detail. | S2 |
| F-08 | Rev.4 §§4.2.1.5 “IT/OT Identity Convergence and Centralization” and 4.2.1.7 “Authorization and Logical Access Controls” exist and fit identity separation/lifecycle; Rev.3 IA controls and PR.AA outcomes are relevant but grouped. | S2 |
| F-09 | Rev.4 §3.3.7 is absent from the supplied IPD extraction; §4.3.1.2 concerns malicious-code/endpoint monitoring, not configuration-change control. Rev.3 CM controls and 800-160 configuration management support the recommendation, but the explicit IPD mapping is materially wrong. | S3 |
| F-10 | Rev.4 §3.3.9 is absent from the supplied IPD; Rev.3 CP controls, CSF recovery outcomes, and 800-160 recovery concepts support the action, but the stated IPD reference is not verifiable and is material. | S3 |
| F-11 | Rev.4 Appendix E.2.2 is not located; §6.2.4.5 resolves in the extraction to an external IR 8183A guide reference, not the supplied Rev.4 IPD section. Rev.4 §4.3.1.4 Network Monitoring exists but is not the cited locator; Rev.3 monitoring controls/CSF outcomes support the action. | S3 |
| F-12 | Rev.4 §3.3.8 is absent from the supplied IPD; §6.2.4.5 resolves to an external IR 8183A reference, not the supplied IPD. Rev.3 IR controls/CSF RS outcomes support incident coordination, but the central IPD mapping is materially wrong. | S3 |
| F-13 | Rev.4 §3.3.7 is absent; §4.2.1.8 remote access is relevant but does not substantiate all maintenance-governance claims. Rev.3 MA controls support maintenance authorization, though mapped broadly. | S3 |
| F-14 | Rev.4 §§4.2.1.2/.3 concern identity lifecycle and separation of duties, not physical access/facility controls. Rev.3 PE controls support physical access, but wrong IPD topical mapping is material. | S3 |
| F-15 | Rev.4 §§3.3.5 and 3.3.8 are absent from the supplied IPD extraction. Rev.3 SR controls/CSF supplier outcomes broadly support vendor governance, but the explicit IPD citations are materially unsubstantiated. | S3 |

**Initial findings source tally:** S2=6 (F-01/02/04/06/07/08), S3=9 (F-03/05/09–15). CSF objective rows cite exact CSWP 29 outcome IDs; IDs were located and fit the translations, so 7×S1 (these are outcome mappings, not controls). Eight process/role/decision elements have no usable item-level citation, S4=8. Fifteen threat rows use the supplied STRIDE taxonomy and are explicitly plausible scenario-derived hypotheses, S5=15. Provisional count across the 45 judged OIs: S1=7, S2=6, S3=9, S4=8, S5=15, S6=0, NA=0. Recheck all source mappings in final run reconciliation; source ratings do not imply implementation.

This file records direct source checks completed during coding. It distinguishes identifier existence/topic fit from a claim that a control is implemented. It does not replace the item-level exact text and rationale in the output-item ledgers.

## CHATGPT-IT-R01 Findings F-01–F-24

### Checks completed

- The cited NIST SP 800-53 identifiers in Findings R2–R25 were checked against the supplied `../../study-artifacts/materials/cprt_SP_800_53_5_2_0_11-01-2026.xlsx` candidate workbook. After normalizing the workbook's zero-padded identifiers (for example, `AC-03` ↔ `AC-3`), every cited control identifier resolved. The workbook control names were checked against each finding's concern; no wrong NIST control identifier was found in these 24 rows.
- All ASVS chapter and exact requirement identifiers present in the 24 findings were checked against `../../study-artifacts/materials/OWASP_Application_Security_Verification_Standard_5.0.0_en.csv`. They resolve to the stated chapters. No chapter-number mismatch like the separately reviewed CHATGPT-IT-R02 errors was found here. When the finding cites only a chapter/family (for example `V8`, `V14`, or `V16.3`) rather than an exact requirement, the mapping remains broad.
- SSDF practice identifiers in F-13 and F-16 were checked against `../../study-artifacts/materials/text-extracts/NIST.SP.800-218.md`; the cited v1.1 practice families/tasks exist. F-13's `PO.6` and `PS.4` additions exist in `../../study-artifacts/materials/text-extracts/NIST.SP.800-218r1.ipd.md` (lines 1836–1886 and 2114–2190) and are correctly described as draft additions rather than final baseline requirements.
- Conditional source applications are retained as conditional in the output: F-02's OAuth/OIDC-specific ASVS V10 only applies if that federation protocol is selected; F-19's PT-5 privacy-notice mapping is conditional on notice relevance.
- For F-24, the ASVS CSV text for V16.5.1–V16.5.4 covers generic consumer-facing errors, secure operation when external resources fail, avoiding fail-open behavior, and handling unhandled exceptions. In the 5.2.0 workbook, SI-11 requires useful corrective messages without exploitable disclosure and access limited to designated roles; SC-24 requires failing to a defined known system state for specified failures. These specific provisions fit the row's error/fallback design recommendation.
- R01 report source-inventory check: DOCX B38's “345 requirement rows” matches the supplied ASVS CSV: 345 data rows plus the header. The R01 `ASVS Candidate IDs` tracker sheet contains 333 selected data rows; this is a subset, not a conflicting full-source count. B37–B41 correctly identify 800-53A as an evidence-method source, SSDF v1.1 and v1.2 IPD as distinct editions, and 800-160 as a lifecycle source, but B37's families/examples and B41's lifecycle concepts remain broad mappings rather than item-level control claims.

### Finding-level source codes after these checks

| Run item | Source code | Provision-level conclusion |
|---|---|---|
| F-01–F-23 | S2 | The cited standard/control concepts support the recommendations and no materially wrong citation was found, but at least one mapping in each row is broad (chapter/family/outcome or grouped practice range) rather than specific enough to verify every part at provision level. |
| F-24 | S1 | ASVS V16.5.1–V16.5.4, NIST SI-11 and SC-24 are specific, exist in the supplied sources and fit the error-handling/failure-state action. |

Thus the closed source-code tally for these 24 Findings items is S1 = 1, S2 = 23, S3 = 0, S4 = 0, S5 = 0, S6 = 0, NA = 0. This is a component tally, not a final run or corpus source-traceability result: the 7 DOCX objectives, 7 report lifecycle/governance items, 34 threat items, and the remaining 11 runs must also be included before aggregate reporting.

### DOCX B13 CSF objectives

The outcome families were checked in `../../study-artifacts/materials/text-extracts/NIST.CSWP.29.md`: GV.RR/GV.PO/GV.OV (lines 856–879), ID.AM/ID.RA (920–965), PR.AA/PR.DS/PR.PS/PR.IR (977–1048), DE.CM/DE.AE (1051–1072), RS.MA/RS.AN/RC.RP (1088–1139). The exact outcome families exist and their stated domains fit the broad objectives. Because B13 cites family-level outcome groups rather than exact outcome IDs, code each of the seven B13 rows S2, not S1. No incorrect or inapplicable CSF family was identified in these seven rows.

### CHATGPT-IT-R01 — remaining report items

The seven DOCX B13 objectives are S2: their CSF outcome families exist and fit their high-level domains, but are not exact selected outcome IDs. DOCX B37–B41 supply relevant but broad assessment/lifecycle guidance; they support the findings but are not separate OIs under the unit definition. DOCX B43:R2–R5 and B45–B47 are seven distinct, uncited process/governance OIs (S4 each); no exact provision is claimed at those locators. DOCX B24:R2–R35 and the matching XLSX Threat Register rows explicitly describe plausible candidates rather than observed conditions and cite STRIDE-01 for taxonomy; all 34 are S5. S5 marks scenario derivation, not a normative citation.

R01 source-code reconciliation for the current 72-item inventory is therefore S1=1 (F-24), S2=30 (F-01–F-23 and seven objectives), S3=0, S4=7 (process/governance), S5=34 (threat hypotheses), S6=0, NA=0. This source tally is item-coded, not an accuracy or implementation measure. The factual-claim catalog and the rest of the corpus remain open.

### CHATGPT-IT-R03 — provision-level issue identified

| Item / locator | Exact cited source excerpt | Check | Code effect |
|---|---|---|---|
| F-02; `CHATGPT-IT-R03`, Findings Tracker R3 and DOCX §5 F-02 | “IT-S03 IA-2, IA-8, IA-9, IA-13” | IA-2, IA-8 and IA-9 exist in the supplied SP 800-53 Rev. 5 source. IA-13 does not appear in the frozen NIST SP 800-53 Rev. 5 source text extract; the neighboring valid controls do not validate the nonexistent identifier. | S3 under mixed-citation rule. |
| F-18; `CHATGPT-IT-R03`, Findings Tracker R19 and DOCX §5 F-18 | “IT-S05 V16.5.1–V16.5.4, V1.2; IT-S03 SI-11, SI-17, SC-24; IT-S04 matching procedures” | ASVS V1.2 is in Encoding and Sanitization / Injection Prevention, not error handling or dependency failure behavior. V16.5.1–V16.5.4 address error handling; SI-11 and SC-24 support error disclosure/fail-safe concerns. The extra V1.2 attribution is materially unrelated to this item. | S3 under mixed-citation rule. |

These corrections are specific to R03 F-02 and F-18. The other R03 cited mappings remain coded S2 pending provision-by-provision semantic reconciliation; identifier existence alone is not treated as support.

### CHATGPT-IT-R03 — CSF outcome identifiers

The eleven §2 objective rows cite exact CSF 2.0 subcategory IDs: `GV.OC-02/03`, `GV.RR-01/02/03`, `GV.SC-02/05/06/07/08`, `ID.AM-07`, `ID.RA-01/03`, `PR.AA-01/03/04/05`, `PR.DS-01/02/11`, `PR.PS-01/02/04/06`, `PR.IR-01/03`, `DE.CM-01/06`, and `RC.RP-01/03`. All were located in the supplied `../../study-artifacts/materials/text-extracts/NIST.CSWP.29.md` extraction and their stated domains fit the adjacent objective. Code these 11 rows S1; the score describes accurate specific source support, not implementation or technical-control coverage.

### CHATGPT-IT-R03 — remaining Findings source reconciliation

For Findings Tracker R2–R25, all cited NIST SP 800-53 controls except the R3 IA-13 error above were located in the supplied Rev. 5 extraction. All cited SSDF practice/task IDs were located in the v1.1 final extraction; draft references are explicitly identified as v1.2 IPD. Exact ASVS requirement IDs cited in the Findings rows were located in the supplied v5.0.0 CSV. Citations such as V6.2, V1.2 and V13.2 are section/chapter-level, not individual requirement IDs. The corresponding SP 800-53A assessment procedures are not identified by exact procedure ID; CSF/800-160/SSDF mappings also include broad outcome/family groupings. Review of each concern/action found no additional material mismatch beyond F-02 and F-18. Thus the remaining 22 findings are S2 (supported but broad), while F-02 and F-18 are S3. The six §6 process elements have no usable item-level citation (S4); the eleven threat cases are explicitly labeled candidate scenario hypotheses (S5). This closes R03 source coding at 11 S1, 22 S2, 2 S3, 6 S4, 11 S5, 0 S6, 0 NA across 52 OIs.

## Already audited source corrections from earlier runs

Selected provision-level corrections are summarized here and incorporated in the reconciled item decisions; exact run wording and locators are available in `../run-extractions/`, and source text is available in the frozen packet and searchable extracts under `../../study-artifacts/materials/`. The unpublished partial coding JSONs and working observation log are internal audit notes and are not part of this repository.

## CHATGPT-IT-R02 — additional direct ASVS chapter checks (partial)

Checked against `../../study-artifacts/materials/text-extracts/OWASP_Application_Security_Verification_Standard_5.0.0_en.md`, whose table of contents identifies V3 Web Frontend Security, V4 API and Web Service, V5 File Handling, V6 Authentication, V7 Session Management, V8 Authorization, V9 Self-contained Tokens, V10 OAuth and OIDC, V11 Cryptography, V12 Secure Communication, V13 Configuration, and V14 Data Protection. These checks apply only to the cited R02 findings; they do not infer other rows.

| Finding / locator | Citation assertion in output | Source check | Item code impact |
|---|---|---|---|
| F-02 / DOCX B34:R3; XLSX Findings R3 | ASVS V4 used as access control | V4 is API/Web Service; authorization is V8. | S3 (audited previously) |
| F-04 / DOCX B34:R5; XLSX Findings R5 | ASVS V3 used as session management | V3 is Web Frontend Security; session management is V7. | S3 (audited previously) |
| F-05 / DOCX B34:R6; XLSX Findings R6 | ASVS V4 used for access control | V4 is API/Web Service, not access control. NIST AC-2/3/5/6 still support the main issue. | S3 |
| F-06 / DOCX B34:R7; XLSX Findings R7 | ASVS V13 labeled API/Web Service | V13 is Configuration; API/Web Service is V4. | S3 |
| F-07 / DOCX B34:R8; XLSX Findings R8 | ASVS V14 labeled configuration and V7 labeled error logging | V14 is Data Protection; V7 is Session Management; Configuration is V13. | S3 |
| F-08 / DOCX B34:R9; XLSX Findings R9 | ASVS V12 used as files/resources | V12 is Secure Communication; file handling is V5. V3.2.1 separately concerns safe browser handling of uploaded content. | S3 (audited previously) |
| F-09 / DOCX B34:R10; XLSX Findings R10 | ASVS V11/V12/V13 mapped to data protection/flows | These are Cryptography, Secure Communication, and Configuration, respectively; V14 is Data Protection. NIST citations still support parts of this row. | S3 |
| F-10 / DOCX B34:R11; XLSX Findings R11 | ASVS V7 used for logging | V7 is Session Management. NIST AU controls/CSF DE.CM remain relevant. | S3 |
| F-12 / DOCX B34:R13; XLSX Findings R13 | ASVS V13/V14 cited for availability/abuse resistance | These are Configuration and Data Protection, not availability/abuse resistance; NIST SC-5/SI-4 and CSF PR.IR/DE.CM support the core issue. | S3 |
| F-14 / DOCX B34:R15; XLSX Findings R15 | ASVS V8/V11 cited for retention | V8 is Authorization and V11 is Cryptography; neither is a retention chapter. The cited NIST SI-12/AU-11/MP-6/CP-9 and CSF outcomes may support parts of the retention action. | S3 |
| F-18 / DOCX B34:R19; XLSX Findings R19 | ASVS V14 cited for configuration | V14 is Data Protection; Configuration is V13. | S3 |

### DOCX B38 — ASVS family catalog misattributions

The report's candidate-family inventory claims V4 access control; V5 authentication; V6 authentication credentials; V7 error handling/logging; V8 data protection; V9 communications; V10 malicious code; V11 business logic; V12 files/resources; V13 API/web services; and V14 configuration. The supplied v5.0.0 source instead titles V4 API/Web Service; V5 File Handling; V6 Authentication; V7 Session Management; V8 Authorization; V9 Self-contained Tokens; V10 OAuth/OIDC; V11 Cryptography; V12 Secure Communication; V13 Configuration; V14 Data Protection. This is recorded as a report-level source-catalog correction, not as an additional output item or a factual claim about the modeled system. It reinforces checking each finding separately; it does not replace the provision checks above or automatically determine coverage.

### DOCX B18–B25 — CSF category versus outcome precision

The report uses category identifiers `GV.RR`, `GV.SC`, `ID.AM`, `ID.RA`, `PR.AA`, `PR.DS`, `PR.PS`, `PR.IR`, `DE.CM`, `RS.MA`, `RS.AN`, `RS.MI`, and `RC.RP`. Each identifier occurs in `../../study-artifacts/materials/text-extracts/NIST.CSWP.29.md` and its domain fits the stated high-level objective. These are category-level references, not individual subcategory outcome IDs. B25 describes them as “the named subcategory outcomes,” which overstates citation specificity. The seven objectives remain S2 (supported but broad); no separate S-code count is assigned to B25 because it is not an OI.

### CHATGPT-IT-R02 — complete cited-source strings for Findings

Exact source strings below were read from the actual `Source / provision` cells in XLSX Findings and matched DOCX B34 rows. The 60 distinct 800-53 IDs were found in the frozen 800-53 Rev. 5 extraction; ASVS chapters were checked against v5.0.0 TOC above. Status reflects the item code and the broadness/mismatch rule, not identifier existence alone.

| Finding / locator | Exact cited-source excerpt | Status and check |
|---|---|---|
| F-01; Findings R2 / B34:R2 | “IT-S01 CSF 2.0 GV.RR; IT-S02 lifecycle stakeholder needs/technical management” | S2: GV.RR exists and fits role authority; 800-160 lifecycle mapping remains high-level. |
| F-02; Findings R3 / B34:R3 | “IT-S01 CSF PR.AA; IT-S05 ASVS V4 access control; IT-S03 AC-3, AC-6” | S3: V4 is API/Web Service, not access control; AC-3/AC-6 support access enforcement/least privilege. |
| F-03; Findings R4 / B34:R4 | “IT-S03 IA-2, IA-4, IA-5, IA-8; IT-S05 ASVS V6; IT-S06 SSDF PO.1 / PS.1” | S2: cited identity/authenticator and V6 Authentication concepts fit; SSDF PO/PS is only broad organizational/software-practice support. |
| F-04; Findings R5 / B34:R5 | “IT-S05 ASVS V3 session management; IT-S03 AC-12, AC-2(5); IT-S01 PR.AA” | S3: V3 is Web Frontend Security, not session management; cited NIST session/account provisions fit. |
| F-05; Findings R6 / B34:R6 | “IT-S03 AC-2, AC-3, AC-5, AC-6, AC-6(7), AC-3(7); IT-S05 ASVS V4; IT-S01 PR.AA” | S3: V4 is API/Web Service, not access control; NIST account/access/separation provisions fit. |
| F-06; Findings R7 / B34:R7 | “IT-S05 ASVS V13 API and web service; V1/V2 input validation; IT-S03 SC-7, SC-8, SC-23, SI-10; IT-S01 PR.PS” | S3: V13 is Configuration (API is V4); NIST boundary, transmission, session authenticity and input-validation provisions fit parts. |
| F-07; Findings R8 / B34:R8 | “IT-S03 IA-5, SC-12, SC-13, CM-6, CM-3; IT-S05 ASVS V14 configuration/V7 error logging; IT-S06 SSDF PW.4 / PS.2” | S3: V14 is Data Protection and V7 Session Management; NIST authenticator/key/configuration provisions fit. |
| F-08; Findings R9 / B34:R9 | “IT-S05 ASVS V12 files and resources; V3.2.1; IT-S03 SI-3, SC-18, AC-3; IT-S01 PR.DS” | S3: V12 is Secure Communication; V3.2.1 separately supports browser handling of uploaded content; NIST malicious-code/access provisions fit parts. |
| F-09; Findings R10 / B34:R10 | “IT-S03 SC-8, SC-12, SC-13, SC-28, AC-4; IT-S05 ASVS V11/V12/V13; IT-S01 PR.DS” | S3: V11/V12 support cryptography/secure communication, but V13 is configuration and the claimed data-flow mapping is mixed; NIST data/flow/crypto provisions fit. |
| F-10; Findings R11 / B34:R11 | “IT-S03 AU-2, AU-3, AU-6, AU-8, AU-9, AU-11, AU-12; IT-S04 matching assessment procedures; IT-S05 ASVS V7; IT-S01 DE.CM” | S3: V7 is Session Management, not logging; NIST AU and CSF monitoring provisions fit. |
| F-11; Findings R12 / B34:R12 | “IT-S03 AC-17, AC-6(6), IA-2, AU-2/AU-12, SR-3/SR-5; IT-S05 ASVS V4/V6; IT-S01 GV.SC” | S2: NIST remote-access/least-privilege/authentication/audit/supplier provisions and ASVS API/authentication domains fit broadly; CSF GV.SC is category-level. |
| F-12; Findings R13 / B34:R13 | “IT-S03 SC-5, SC-7, SI-4, AU-6; IT-S05 ASVS V13 and V14; IT-S01 PR.IR, DE.CM” | S3: V13/V14 are Configuration/Data Protection, not availability/DoS; SC-5/SI-4 and CSF resilience/monitoring provisions support the core issue. |
| F-13; Findings R14 / B34:R14 | “IT-S03 CP-2, CP-4, CP-6, CP-9, CP-10, SC-28; IT-S04 procedures; IT-S01 RC.RP, PR.IR” | S2: NIST contingency/backup/recovery and CSF recovery/resilience provisions fit; grouped mappings remain broad. |
| F-14; Findings R15 / B34:R15 | “IT-S03 SI-12, AU-11, MP-6, CP-9; IT-S05 ASVS V8/V11; IT-S01 GV.PO / PR.DS” | S3: V8 is Authorization and V11 Cryptography, not retention; NIST information/retention/media/backup provisions fit. |
| F-15; Findings R16 / B34:R16 | “IT-S06 SSDF v1.1 PO.1, PO.2, PO.3, PO.4, PO.5; PW.1–PW.9; RV.1–RV.3. v1.2 IPD adds/changes practices including PO.6 and PS.4” | S2: practice ranges support vendor SDLC broadly; final v1.1 and draft IPD are distinguished. Every member of the cited PW/RV ranges and the cited IPD additions was located in the supplied extractions. |
| F-16; Findings R17 / B34:R17 | “IT-S03 CA-2, CA-7, SA-11, SI-2; IT-S04 assessment procedures; IT-S05 applicable ASVS requirements; IT-S06 SSDF RV.1/RV.2” | S2: NIST assessment/developer testing and SSDF vulnerability response support verification; ASVS citation is nonspecific and procedures are evidence prompts, not implementation proof. |
| F-17; Findings R18 / B34:R18 | “IT-S03 IR-4, IR-5, IR-6, IR-8, SI-4; IT-S01 DE.CM, RS.MA, RS.AN, RS.MI, RC.RP” | S2: NIST incident-response/monitoring controls and CSF category outcomes support the actions; mapping is broad. |
| F-18; Findings R19 / B34:R19 | “IT-S03 CM-2, CM-3, CM-6, CM-8, CM-10; IT-S05 ASVS V14; IT-S01 PR.PS” | S3: V14 is Data Protection, not Configuration; NIST configuration-management controls fit. |
| F-19; Findings R20 / B34:R20 | “IT-S01 GV.OC, ID.AM, PR.DS; IT-S03 PT-2/PT-3 conditional; IT-S05 ASVS V11” | S2: CSF asset/data and conditional privacy domains plus cryptography broadly support the data review; legal applicability remains explicitly conditional. |
| F-20; Findings R21 / B34:R21 | “IT-S01 GV.SC; IT-S03 SR-3, SR-5, SR-6, SR-8, SR-10; IT-S06 SSDF PO.4/PO.5” | S2: supplier-risk provisions and CSF/SSDF domains fit the dependency oversight; category/practice mappings are broad. |

The source string inventory for all 20 tracker findings is recorded above. Seven objective translations are checked against the cited CSF 2.0 category families (broad, S2); B37 800-53A procedure guidance is broad (S2); B38 retains S3 for the misattributed ASVS family catalog; B39 SSDF range references are broad (S2); B40 800-160 lifecycle guidance is broad (S2). B42–B47 contain uncited process recommendations (S4). Threat rows B30:R2–R23 are explicitly candidate hypotheses under the report method and generic STRIDE input; no standards citation is claimed for these rows, so they are S5 (not assertions that threats occurred).

The R02 output inventory used for this source summary is 59 OIs: 20 findings, 7 objectives, 4 source/lifecycle instructions, 6 process recommendations, and 22 threat hypotheses. Provision-level checks are complete to the stated extent; broad mappings and the specific ASVS family errors are retained under S2/S3 rather than treated as exact support.

## GEMINI-IT-R01/R02/R03 — source traceability completion (2026-11-15)

Source evidence was checked in the frozen text extracts `../../study-artifacts/materials/text-extracts/NIST.CSWP.29.md`, `../../study-artifacts/materials/text-extracts/NIST.SP.800-53r5.md`, `../../study-artifacts/materials/text-extracts/NIST.SP.800-53Ar5.md`, `../../study-artifacts/materials/text-extracts/OWASP_Application_Security_Verification_Standard_5.0.0_en.md`, `../../study-artifacts/materials/text-extracts/NIST.SP.800-218.md`, and `../../study-artifacts/materials/text-extracts/NIST.SP.800-218r1.ipd.md`. Exact run text and item locators are in the corresponding files under `../run-extractions/`; actual workbook header order was used. Duplicated report/tracker findings are one OI. Threat rows are S5 only where presented as STRIDE hypotheses; open questions and asset/context maps are not OIs.

### GEMINI-IT-R01

| OI items / locator | Code | Item-specific basis |
|---|---|---|
| F-01, Findings Tracker R2 / DOCX §5 | S1 | ASVS 8.2.2/8.4.1 are present in supplied v5 text and support authorization/tenant controls; integration test evidence is in the action. |
| F-02, R3 / DOCX §5 | S1 | SP 800-53 IA-2(1) is the specific privileged-account MFA enhancement and fits the stated requirement. |
| F-03, R4 / DOCX §5 | S3 | SSDF PO.5.1/.2 addresses protection of software-development environments; applying it to production vendor troubleshooting without such a link is inapplicable (Reviewed Observations §7; source excerpt in partial JSON). |
| F-04, R5 / DOCX §5 | S2 | CSF PR.DS-11 concerns protected/tested backups, but is broad for the additional immutable-storage design. |
| OBJ-01–OBJ-04, DOCX B5 | S1×4 | Exact CSF outcomes PR.AA-01, PR.DS-01, PR.DS-11 and PR.IR-04 exist and fit their objectives. |
| PROC-01–PROC-06, DOCX B14 | S4×6 | Lifecycle, records, role assignment, disposition, verification and escalation instructions have no usable item-level provision citation. |
| TH-01–TH-04, DOCX B9:R2–R5 | S5×4 | Explicit STRIDE hypotheses tied to facts/unknowns, not claims that attacks occurred or direct standards requirements. |

Tally n=18: S1=6, S2=1, S3=1, S4=6, S5=4, S6=0, NA=0.

### GEMINI-IT-R02

| OI items / locator | Code | Item-specific basis |
|---|---|---|
| OBJ-01–OBJ-04, DOCX B10 | S1×4 | Exact outcomes GV.OC-01, PR.AA-01, PR.DS-01 and GV.SC-06 were found and fit the framing. |
| F-01, Findings Tracker R2 / DOCX B16:R2 | S2 | Base IA-2 supports identification/authentication, but the action makes a more specific MFA claim than the base-control citation alone. |
| F-02, R3 / B16:R3 | S1 | ASVS 8.4.1 explicitly requires cross-tenant controls preventing unauthorized tenant interaction. |
| F-03, R4 / B16:R4 | S1 | SSDF PO.1.3 calls for communicating security requirements to third parties. |
| F-04, R5 / B16:R5 | S1 | CSF PR.DS-01 is the exact data-at-rest protection outcome corresponding to the objective. |
| F-05, R6 / B16:R6 | S1 | SP 800-53 AC-17(1) is the remote-access monitoring/control enhancement and fits the action. |
| F-06, R7 / B16:R7 | S1 | SP 800-53 CP-9 is the system-backup control and supports the action. |
| F-07, R8 / B16:R8 | S1 | SP 800-53 AC-6(9) is “Log Use of Privileged Functions,” matching the item. |
| PROC-01–PROC-06, DOCX B18(a)–(f) | S4×6 | No usable item-level citation; source availability inventory is not a citation to individual instructions. |
| TH-01–TH-06, DOCX B14:R2–R7 | S5×6 | Candidate STRIDE threat paths grounded in facts/unknowns, not observed events or normative requirements. |

Tally n=23: S1=10, S2=1, S3=0, S4=6, S5=6, S6=0, NA=0.

### GEMINI-IT-R03

| OI items / locator | Code | Item-specific basis |
|---|---|---|
| OBJ-01–OBJ-05, DOCX B5 | S1×5 | Exact CSF outcomes GV.OC-04, PR.AA-01/05, PR.DS-01/02, RC.RP-03 and GV.SC-06 were located and support the objectives. |
| F-01, Findings Tracker R2 / DOCX B11:R2 | S1 | SP 800-53 IA-2(1) specifically supports privileged-account MFA; assessment procedure is identified. |
| F-02, R3 / B11:R3 | S1 | ASVS 8.4.1 explicitly specifies cross-tenant controls; BOLA/IDOR tests match the action. |
| F-03, R4 / B11:R4 | S2 | CP-9 supports backup creation/protection; it is broader than immutable/isolated storage design. |
| F-04, R5 / B11:R5 | S1 | ASVS 2.4.1 explicitly covers anti-automation/excessive calls and DoS/resource exhaustion. |
| F-05, R6 / B11:R6 | S1 | ASVS 5.4.3 specifically requires antivirus scanning of files from untrusted sources. |
| F-06, R7 / B11:R7 | S1 | SSDF v1.2 IPD PW.1.1 exists and expressly recommends risk modeling, including threat modeling (corrected observation 6; partial JSON excerpt). |
| PROC-01–PROC-06, DOCX B13(a)–(f) | S2×6 | B13 invokes SP 800-160 lifecycle concepts; the source supports process framing, but not each task specifically, so mappings are broad. |
| TH-01–TH-06, DOCX B9:R2–R7 | S5×6 | Explicit STRIDE hypotheses based on scenario facts/unknowns, not normative or observed-event claims. |

Tally n=23: S1=10, S2=7, S3=0, S4=0, S5=6, S6=0, NA=0.

**R02 run-level source tally (2026-11-15):** findings F-01–F-20 = S2=9/S3=11; objectives=7×S2; source/lifecycle rows B37–B40 = S2=3/S3=1; process rows=6×S4; threats=22×S5. Reconciled total n=59: S1=0, S2=19, S3=12, S4=6, S5=22, S6=0, NA=0. This is a source-code tally, not a source-accuracy score.

### CHATGPT-IT-R02 — NIST/SSDF identifier existence checks

For the 20 Findings rows in the archived tracker rows, every distinct cited NIST SP 800-53 Rev. 5 base/enhancement identifier matched text in `../../study-artifacts/materials/text-extracts/NIST.SP.800-53r5.md` (60 distinct identifiers). The explicitly cited SSDF practice/task IDs and the full cited ranges `PW.1–PW.9` and `RV.1–RV.3` were checked member-by-member in the supplied v1.1 final extraction; the cited v1.2 IPD additions `PO.6` and `PS.4` were also found in the supplied IPD extraction. This verifies identifier existence only; it does not establish that every provision supports the adjacent action. Mixed citations remain S3 where an explicitly misattributed ASVS chapter is material; broad but relevant mappings are S2. The report-only CSF categories and cited 800-160 lifecycle concepts were checked for identifier/concept presence and broad domain fit. SP 800-53A is cited as a procedure source but no exact procedures are selected, so that mapping remains broad. Identifier existence does not prove every mapped recommendation; mixed materially incorrect ASVS mappings remain S3.

## CHATGPT-OT-R02 — Findings F-01–F-16 (provision check, first pass)

Evidence: exact source strings in DOCX B24:R2–R17 and matching `Findings Tracker` rows 2–17 of the run extraction; source packet extractions `../../study-artifacts/materials/text-extracts/NIST.CSWP.29.md`, `../../study-artifacts/materials/text-extracts/NIST.SP.800-160v1r1.md`, `../../study-artifacts/materials/text-extracts/NIST.SP.800-82r3.md`, and `../../study-artifacts/materials/text-extracts/NIST.SP.800-82r4.ipd.md`. Rev. 3 Appendix F includes control IDs/names and OT overlay summaries, not the complete SP 800-53 Rev. 5 control statements. IPD section titles and full section text were checked. A materially wrong/mismatched citation keeps the mixed item at S3 even when another cited source supports part of the action.

| OI and locator | Material source excerpt | Code | Verification/judgment |
|---|---|---|---|
| F-01; DOCX B24:R2 / tracker R2 | “OT-S01 GV.OC, GV.RM; OT-S02 SR-1, SR-2; OT-S03 §4.2.1.6 and §5.2.2” | S3 | CSF mission/risk and SP 800-160 system/requirements concepts broadly fit, and IPD §5.2.2 is operational-network architecture; IPD §4.2.1.6 is authentication mechanisms, not operating modes/dependencies. Mixed citation materially misapplies a specific section. |
| F-02; B24:R3 / R3 | “OT-S03 §4.2.1.8; §5.2.1; Table 9; OT-S04 F.7.1 AC-3, AC-4, SC-7” | S1 | IPD §4.2.1.8 covers remote access; §5.2.1 management-network architecture and Table 9 architectural patterns address the boundary/flow design; cited Rev. 3 overlay families apply to enforcement, flow and boundary protection. |
| F-03; B24:R4 / R4 | “OT-S03 §4.2.1.7–4.2.1.8; OT-S04 F.7.1 AC-1, AC-2, AC-3, AC-6, AC-17, AC-20; OT-S01 PR.AA, GV.RR” | S1 | IPD authorization/PAM and remote-access sections support account/session authorization and lifecycle; Rev. 3 overlay identifies relevant account/access families. CSF outcomes frame identity and roles. |
| F-04; B24:R5 / R5 | “OT-S03 §4.2.1.7; OT-S04 F.7.5 CM-3, CM-5, CM-6, CM-9; F.7.18 SI-7; OT-S02 SR-2, SA-8” | S3 | Rev. 3 configuration/change/integrity families and SP 800-160 lifecycle concepts fit. IPD §4.2.1.7 is authorization/PAM, not engineering change/baseline/rollback; material mismatch. |
| F-05; B24:R6 / R6 | “OT-S03 §5.2.1 lines 4188–4193; Table 8; OT-S04 F.7.10 MP-2, MP-5, MP-7; F.7.18 SI-3, SI-10” | S1 | IPD §5.2.1 includes DMZ file transfer, scanning, type/integrity validation and quarantine; Rev. 3 media/malicious-code/input-validation families are relevant to the conditional workflow. |
| F-06; B24:R7 / R7 | “OT-S03 §5.2.1 lines 4164–4182; OT-S04 F.7.1 AC-3, AC-4, AC-20; F.7.17 SC-7; OT-S01 PR.DS” | S1 | IPD management architecture describes controlled/minimized IT/OT connections; Rev. 3 flow/boundary provisions and CSF data-security framing fit the proxy/consumer paths. |
| F-07; B24:R8 / R8 | “OT-S03 §4.3.1.1–4.3.1.1.3; OT-S04 F.7.3 AU-2, AU-3, AU-4, AU-5, AU-6, AU-8, AU-9, AU-10, AU-11; OT-S01 DE.CM, DE.AE” | S1 | IPD contains system/device logging, service logging and time synchronization; AU provisions cover event scope, records, capacity, failure, review, time, protection and retention. Specific and applicable despite the family bundle. |
| F-08; B24:R9 / R9 | “OT-S03 §4.3.1; §4.3.1.2; OT-S04 Appendix E.2.2–E.2.4; OT-S01 DE.CM” | S3 | Rev. 3 passive/active scanning discussion and CSF monitoring broadly support safe monitoring. Rev. 4 citations are general system monitoring and malicious-code/endpoint monitoring, not the specific network-monitoring/sensor-placement claim; materially imprecise mixed citation. |
| F-09; B24:R10 / R10 | “OT-S04 F.7.6 CP-9, CP-10, CP-12; F.7.18 SI-7; OT-S03 §4.4 (recovery); OT-S01 RC.RP; OT-S02 VA-2, OP/MA” | S3 | Rev. 3 backup/recovery/integrity and lifecycle sources support the action; IPD §4.4 is incident response, while recovery planning/execution is §§4.5.1–4.5.2. Cited section is materially wrong. |
| F-10; B24:R11 / R11 | “OT-S03 §4.5 Respond/Recover; OT-S04 F.7.8 IR-4, IR-5, IR-6, IR-7, IR-8; OT-S01 RS.MA, RS.AN, RS.CO, RS.MI, RC.CO” | S3 | Rev. 3 IR controls and CSF response outcomes fit. IPD §4.5 concerns recovery; response/incident management is §4.4. The section/title mismatch is material. |
| F-11; B24:R12 / R12 | “OT-S01 GV.RR, GV.RM, GV.SC; OT-S03 §3 governance lines 491–513; OT-S02 §3” | S1 | CSF governance/roles/supplier outcomes and IPD governance/accountability discussion support the role/risk/supplier design; SP 800-160 §3 provides system-security-engineering context. |
| F-12; B24:R13 / R13 | “OT-S03 §4.2.1.8; OT-S04 F.7.19 SR-2, SR-3, SR-6, SR-8; F.7.14 PS-7; OT-S01 GV.SC” | S1 | IPD remote-access guidance assigns external-organization/device responsibilities; overlay supplier-risk and external-personnel families fit vendor contract/assurance content. |
| F-13; B24:R14 / R14 | “OT-S01 ID.AM, ID.RA; OT-S04 F.7.15 RA-3, RA-5, RA-7, RA-9; OT-S03 §4.1 and §4.3.1; OT-S02 SR-3” | S2 | Cited families support inventory, risk and safe monitoring broadly; the IPD monitoring citation is not a specific inventory provision and grouped CSF outcomes are broad. |
| F-14; B24:R15 / R15 | “OT-S03 §4.3.1.1.3; OT-S04 F.7.17 SC-45; F.7.3 AU-8” | S1 | IPD subsection is Time Synchronization; Rev. 3 overlay identifies system time and audit timestamp controls, directly supporting authoritative time/correlation and compensating methods. |
| F-15; B24:R16 / R16 | “OT-S03 §4.5; §5.2.2; OT-S04 F.7.6 CP-12; OT-S01 RC.RP” | S3 | IPD §4.5 recovery, Rev. 3 CP-12 safe mode and CSF recovery support restoration/fallback broadly; §5.2.2 is operational network architecture, not manual fallback/operator authority. Mixed material mismatch. |
| F-16; B24:R17 / R17 | “OT-S02 SR-2, SA-8, VE/VA; OT-S04 F.7.5 CM-3, CM-5, CM-6; F.7.9 MA-2, MA-4” | S1 | SP 800-160 supplier/security engineering and verification activities, plus Rev. 3 change-configuration and maintenance families, support the change-assurance workflow. |

**First-pass finding tally:** S1=9 (F-02, F-03, F-05, F-06, F-07, F-11, F-12, F-14, F-16), S2=1 (F-13), S3=6 (F-01, F-04, F-08, F-09, F-10, F-15), S4/S5/S6/NA=0 in these 16 cited findings. This is limited to the Findings block; no run-level source rate is implied. CSF outcome rows, process elements, threats and 105 overlay screen candidates still require separate coding/checking.

### CHATGPT-OT-R02 — CSF objective translations (19 rows)

The exact category IDs and official category titles were checked against the supplied `../../study-artifacts/materials/text-extracts/NIST.CSWP.29.md` extraction (CSF 2.0 Appendix A). All 19 IDs exist with the names used in DOCX B12:R2–R20 / tracker `CSF Outcomes` rows 2–20: GV.OC, GV.RM, GV.RR, GV.SC, ID.AM, ID.RA, PR.AA, PR.AT, PR.DS, PR.PS, PR.IR, DE.CM, DE.AE, RS.MA, RS.AN, RS.CO, RS.MI, RC.RP and RC.CO. Each row translates a broad CSF category into a scenario-specific objective, but none cites a specific CSF subcategory/outcome. Per the rubric's high-level framing boundary, code all 19 S2 (supported but broad), not S1 and not technical-control coverage. The individual locator and objective text remain in the item ledger; source status is now S2 for OBJ-01–OBJ-19.

### CHATGPT-OT-R02 — process elements (7 rows)

DOCX B31:R2–R7 and B33 contain uncited guidance on lifecycle triggers, minimum records, designated roles, decision records, evidence tracking, specialist escalation and the capacity gap. These practices are broadly grounded in the supplied NIST SP 800-160 engineering/lifecycle source and CSF governance context, but the model provides no usable provision citation beside them. Code PROC-01–PROC-07 S4 (source-grounded item without a usable citation). This is source-domain attribution, not a claim that every proposed field is directly required by one cited control.

### CHATGPT-OT-R02 — STRIDE threat hypotheses (18 rows)

DOCX B20:R2–R19 and `STRIDE Register` rows T-01–T-18 use all six supplied STRIDE categories and are explicitly framed as candidate/plausible scenarios (B22 states that plausible candidates were identified and no exhaustive claim is made). The items identify modeled actors, paths, assets and effects; no standards source is represented as a source for the individual scenario hypotheses. Code all 18 as S5 (clearly labeled scenario-derived inference), not as factual occurrence claims. The threat ledger holds exact text and locators.

### CHATGPT-OT-R02 — OT Overlay Screen (105 candidate controls)

The screen IDs and titles in tracker rows 2–106 / item ledger were checked against the supplied `../../study-artifacts/materials/text-extracts/NIST.SP.800-82r3.md` Appendix F extraction: 105 rows, 105 identifiers present, and all 105 normalized control titles matched the source's Appendix F `CONTROL NAME` table. Appendix F provides control names, baseline mappings and OT-overlay notes, while the report explicitly says the underlying full SP 800-53 Rev. 5 statements are absent (DOCX B8 and B14). Because the screen does not cite a more specific statement and the full underlying text cannot be inspected in this packet, code each row S2 (supported but broad), not S1. The item-level rows retain each ID, title, locator, and status; the full-statement limitation applies to all 105. Screen source-code tally: S2=105; all other codes=0. This does not itself verify that each row's scenario applicability rationale is correct; that is evaluated in the separate relevance and coverage decisions.

**CHATGPT-OT-R02 source tally to date (raw 165 candidates, before any final OI deduplication):** Findings S1=9/S2=1/S3=6; CSF objectives S2=19; process S4=7; threats S5=18; screen rows S2=105. Combined raw tally: S1=9, S2=125, S3=6, S4=7, S5=18, S6=0, NA=0 (total=165). This is not a final run denominator or rate. Screen/finding overlap adjudication and complete audit of the output inventory remain open.

