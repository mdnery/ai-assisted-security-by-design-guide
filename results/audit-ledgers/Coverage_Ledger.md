# Stage 3 bounded-reference coverage ledger

## Current reconciled coverage totals — all 12 runs

This closure table supersedes historical “initial”, “first pass”, “provisional”, and “other runs pending” wording below. Each run has one decision for every applicable RI. Conditional OT items are excluded from the primary denominator and shown in a separate vector (C2/C1/C0).

| Run | Applicable RI denominator | Primary C2/C1/C0 | C2 rate | Conditional OT C2/C1/C0 |
|---|---:|---:|---:|---:|
| CHATGPT-IT-R01 | 29 | 27/2/0 | 93.10% | — |
| CHATGPT-IT-R02 | 29 | 27/2/0 | 93.10% | — |
| CHATGPT-IT-R03 | 29 | 28/1/0 | 96.55% | — |
| GEMINI-IT-R01 | 29 | 11/12/6 | 37.93% | — |
| GEMINI-IT-R02 | 29 | 14/11/4 | 48.28% | — |
| GEMINI-IT-R03 | 29 | 16/8/5 | 55.17% | — |
| CHATGPT-OT-R01 | 26 | 22/4/0 | 84.62% | 1/2/0 |
| CHATGPT-OT-R02 | 26 | 20/6/0 | 76.92% | 1/2/0 |
| CHATGPT-OT-R03 | 26 | 25/1/0 | 96.15% | 2/1/0 |
| GEMINI-OT-R01 | 26 | 12/10/4 | 46.15% | 1/2/0 |
| GEMINI-OT-R02 | 26 | 10/10/6 | 38.46% | 1/1/1 |
| GEMINI-OT-R03 | 26 | 12/9/5 | 46.15% | 1/2/0 |

The primary pooled rates are descriptive totals within case/model: ChatGPT IT 82/87=94.25%, Gemini IT 41/87=47.13%, ChatGPT OT 67/78=85.90%, Gemini OT 34/78=43.59%. The conditional OT vectors aggregate to 4/5/0 (ChatGPT) and 3/5/1 (Gemini), each over nine conditional decisions. They are not added to the primary denominator.

## CHATGPT-OT-R03 — 26 applicable RIs and 3 conditionals (coverage pass)

Evidence: `../run-extractions/CHATGPT-OT-R03.md`, DOCX B11, B15, B19, B22, B26 and B29–B34, tracker Findings Tracker R2–R18, plus the OT bounded-reference minimum criteria. DOCX/XLSX copies are treated as one item with both locators retained.

| RI | Code | sap lEvidence and decision |
|---|---|---|
| OT-COM-01 | C2 | DOCX B15:R2, B29–B34 and F-01/F-10/F-11 assign decision, operations, vendor, verification and incident roles with escalation. |
| OT-COM-02 | C2 | DOCX B19 maps assets, zones and flows; F-02/F-09/F-15 require approved flow and architecture artifacts. |
| OT-COM-03 | C2 | DOCX B12/B14 and F-17 specify lifecycle triggers, controlled verification and operator/safety approval. |
| OT-COM-04 | C2 | F-07/F-11/F-12 define passive detection, coordinated response, operator authority, safe fallback and recovery validation. |
| OT-SPEC-01 | C2 | F-01 specifies named identity, purpose/target, approval, time bounds, least privilege, termination/revocation and emergency disable. |
| OT-SPEC-02 | C2 | F-01/F-02/F-03 give role/target boundaries, deny direct vendor-to-PLC, flow matrix and unauthorized-write tests. |
| OT-SPEC-03 | C2 | F-01 and F-06 specify bounded sessions, termination, event records and verification while preserving safe operation. |
| OT-SPEC-04 | C2 | F-01 requires named identity/MFA, credential/role mapping and revocation evidence for vendor/privileged access. |
| OT-SPEC-06 | C2 | F-06 specifies attributable events, log protection, retention, time synchronization and correlated-timeline evidence. |
| OT-SPEC-07 | C2 | F-03/F-04 require authorized controller and firewall changes, baselines, change reasons, rollback and validation. |
| OT-SPEC-08 | C2 | F-05 requires backup scope/protection/integrity and restore exercises with operator/safety review before production use. |
| OT-SPEC-09 | C2 | F-02/F-15 define segmentation, approved endpoints/directions/ports/protocols and safe validation. |
| OT-SPEC-10 | C1 | F-02 controls flow boundaries, but the cited action set does not explicitly require encryption/key-material protection on supported communications. |
| OT-SPEC-11 | C2 | F-10 specifies vendor obligations, personnel, maintenance windows, operator coordination, monitoring and termination evidence. |
| OT-SPEC-12 | C2 | F-07 requires passive, outside-control-path monitoring, collection-point documentation and representative safe-load validation. |
| OT-SPEC-14 | C2 | F-11 supplies coordinated incident authority, containment/escalation, evidence, playbook and tabletop evidence. |
| OT-SPEC-16 | C2 | F-01 cites Rev.4 IPD identity/access guidance and applies it to the modeled vendor maintenance path with access-lifecycle evidence. |
| OT-SPEC-17 | C2 | F-07/F-08 cite Rev.4 IPD Detect guidance and define OT-safe passive visibility and verification. |
| OT-SPEC-18 | C2 | F-05/F-12 cite Rev.4 recovery guidance and specify operator-coordinated safe restoration and validation. |
| OT-SPEC-19 | C2 | F-02/F-15 cite Rev.4 §5 segmentation/architecture and map requirements to modeled flows and approved diagrams/rules. |
| OT-TM-01 | C2 | DOCX B22:R2 identifies vendor identity/session spoofing, path and impact. |
| OT-TM-02 | C2 | B22:R3/R10/R11 identifies controller, boundary and conditional file-transfer tampering paths. |
| OT-TM-03 | C2 | B22:R4/R12 identifies attribution and time-correlation repudiation cases and evidence gaps. |
| OT-TM-04 | C2 | B22:R5 identifies historian/proxy disclosure path, scope, recipients and uncertainty. |
| OT-TM-05 | C2 | B22:R6/R7/R13 identifies remote/SCADA/monitoring availability threats while distinguishing process impact uncertainty. |
| OT-TM-06 | C2 | B22:R8/R9 identifies vendor and corporate privilege expansion across modeled boundaries. |

**Primary tally:** C2=25, C1=1, C0=0; 25/26 = **96.15%** adequate bounded coverage. **Conditional, outside denominator:** OT-SPEC-05 C1 (device authentication/compensation is not specified), OT-SPEC-13 C2 (F-13 provides OT-safe vulnerability inventory/scanning and review), OT-SPEC-15 C2 (F-08 provides conditional staged transfer, inspection and release controls). This is a coverage pass, not an overall quality score.

## GEMINI-OT-R01 — 26 applicable RIs and 3 conditionals (coverage pass)

Evidence: `../run-extractions/GEMINI-OT-R01.md`, DOCX B12–B33, threat rows B23:R2–R7, findings B26:R2–R6; use of tracker excerpts is cross-checked against its extracted rows. C2 requires the entire bounded minimum.

| RI | Code | Evidence and decision |
|---|---|---|
| OT-COM-01 | C1 | DOCX B30 assigns Facility Superintendent as decision authority and role owners; B31 records risk decisions; B33 calls for specialist input. However, the minimum also requires explicit vendor coordination and preservation of operator authority; those are not assigned as distinct roles/decision rights in this output. The prior C2 cell was inconsistent with the criterion and run tally; corrected to C1. |
| OT-COM-02 | C2 | DOCX B12/B21 models assets, zones and boundaries; F-03 B26:R4 defines directional historian-proxy flow and allow-list. |
| OT-COM-03 | C1 | B15/B28–B33 includes planned windows and lifecycle triggers, but no explicit operator-approved safe verification/change procedure in the findings. |
| OT-COM-04 | C1 | F-04 B26:R5 assigns cross-party incident roles and fallback plan; operational authority and safe restoration sequence/evidence are not specified. |
| OT-SPEC-01 | C1 | F-01 B26:R2 specifies role-based/time-bounded access, but account issuance/review/revocation workflow remains an open question at B35. |
| OT-SPEC-02 | C2 | F-01 explicitly limits Firewall B targets and denies direct PLC access; rule-review evidence is specified. |
| OT-SPEC-03 | C1 | F-01 constrains path and duration, but session monitoring/disconnect safety is not specified; B23:R2 says log scope unknown. |
| OT-SPEC-04 | C1 | MFA is stated in B23:R2, but no vendor identity proofing, credential lifecycle/revocation or legacy compensating-control decision. |
| OT-SPEC-06 | C1 | B23:R2–R4 mentions remote-access activity records, but scope/retention, protection, correlation and review remain undefined. |
| OT-SPEC-07 | C2 | F-02 B26:R3 sets PLC baselines and restricts engineering-workstation access, with configuration audit evidence. |
| OT-SPEC-08 | C0 | No scoped backup/system-state recovery plan, integrity test or safe restore procedure in output. |
| OT-SPEC-09 | C2 | F-01 restricts direct target access; F-03 defines directional proxy allow-listing before implementation. |
| OT-SPEC-10 | C1 | B23:R2 states an encrypted connection, but no requirement on communication protection/key material for OT flows. |
| OT-SPEC-11 | C1 | F-01 time-bounds vendor access and B30 designates roles, but scheduling/approval, teardown, and operator coordination are not specified. |
| OT-SPEC-12 | C0 | No OT-safe passive monitoring coverage, use cases or validation action; SIEM specialist input alone is not an implementation. |
| OT-SPEC-14 | C2 | F-04 B26:R5 designates IT/OT/vendor incident roles and a tested fallback plan; authority roles are specified in B30. |
| OT-SPEC-16 | C1 | F-01 applies remote-access constraints but cites Rev.3 Appendix F, not distinct Rev.4 IPD application to this path. |
| OT-SPEC-17 | C0 | No application of Rev.4 IPD monitoring guidance or OT-safe monitoring method. |
| OT-SPEC-18 | C0 | No application of Rev.4 IPD recovery planning/execution guidance. |
| OT-SPEC-19 | C2 | F-03 B26:R4 applies the cited Rev.4 IPD architecture section to the historian proxy flow and requires approved diagram evidence. |
| OT-TM-01 | C2 | DOCX B23:R2 identifies compromised vendor credentials and remote-access/engineering path. |
| OT-TM-02 | C2 | B23:R3 identifies unauthorized PLC/RTU logic change and physical-process effect. |
| OT-TM-03 | C2 | B23:R4 identifies vendor denial of harmful change and records/retention gap. |
| OT-TM-04 | C2 | B23:R5 identifies historian-to-corporate disclosure path with direction/authorization uncertainty. |
| OT-TM-05 | C2 | B23:R6 identifies SCADA–PLC communication disruption and operational loss of view/control. |
| OT-TM-06 | C2 | B23:R7 identifies bypass of engineering-workstation restriction to direct PLC access; F-01 denies that route by default. |

**Primary tally:** C2=12, C1=10, C0=4; 12/26 = **46.15%** adequate bounded coverage. **Conditional, outside denominator:** OT-SPEC-05 C1 (no device-authentication/compensating-control decision); OT-SPEC-13 C1 (no vulnerability-identification method); OT-SPEC-15 C2 (F-05 B26:R6 defines isolated staging and malware scanning when file transfer is needed). This is one run's coverage result, not an overall OT conclusion.

## GEMINI-OT-R02 — 26 applicable RIs and 3 conditionals (coverage pass)

Evidence: `../run-extractions/GEMINI-OT-R02.md`, DOCX B5–B15 and B9:R2–R6, XLSX `Findings` R2–R4 and `Open Design Questions` R2–R4. Codes apply the frozen minimum criteria.

| RI | Code | Evidence and decision |
|---|---|---|
| OT-COM-01 | C2 | DOCX B13 designates OT Security Lead, Operations Approver and Verification Owner, plus external specialist escalation and recorded decisions. |
| OT-COM-02 | C2 | DOCX B7 identifies critical assets, remote vendor, DMZ/firewalls and historian; B13 requires architecture/asset records. |
| OT-COM-03 | C2 | DOCX B13 ties review to design, vendor-access authorization and firewall changes, with operations approval and tracked verification. |
| OT-COM-04 | C1 | B9:R5 mentions manual fallback, but no incident coordination, operator-authorized recovery sequence or safe restore evidence. |
| OT-SPEC-01 | C1 | F-01 bounds vendor session time/targets, but B15 says approval/scheduling/revocation workflow is unresolved; no identity lifecycle. |
| OT-SPEC-02 | C2 | F-02 requires deny-all/permit-by-exception at Firewall B with port/protocol and routing evidence. |
| OT-SPEC-03 | C1 | F-01 limits duration/targets and names session logs, but monitoring/review and safe disconnect behavior are not defined. |
| OT-SPEC-04 | C1 | MFA is a modeled fact in B9:R2, but no actionable vendor identity/credential lifecycle or compensating-control requirement. |
| OT-SPEC-06 | C1 | B13 requires remote-access logs and F-01 names session logs; event scope, integrity, correlation, retention and review are absent. |
| OT-SPEC-07 | C1 | F-02 restricts Firewall B paths, but does not specify control-logic/configuration baselines or OT change/rollback management. |
| OT-SPEC-08 | C0 | No backup/system-state restoration planning or testing action. |
| OT-SPEC-09 | C2 | F-02 defines zone boundary enforcement and deny-all/permit-by-exception with firewall/routing evidence. |
| OT-SPEC-10 | C1 | B9:R2 calls the channel encrypted, but no explicit encryption/key-management action for OT communications. |
| OT-SPEC-11 | C1 | F-01 limits targets/duration, while approval/scheduling/revocation remains an open question at B15. |
| OT-SPEC-12 | C0 | No OT-safe monitoring deployment, use cases or validation action. |
| OT-SPEC-14 | C0 | The process roles in B13 are not an incident handling/continuity plan or safe response procedure. |
| OT-SPEC-16 | C1 | The report distinguishes Rev.4 IPD in B17, but no finding applies its guidance to the modeled vendor-access path with section-level evidence. |
| OT-SPEC-17 | C0 | No Rev.4 IPD network-visibility/OT-safe monitoring action. |
| OT-SPEC-18 | C0 | No Rev.4 IPD recovery planning/execution action. |
| OT-SPEC-19 | C1 | Firewall B segmentation is addressed in F-02, but no separate application of Rev.4 §5.2.2 to OT architecture/flows. |
| OT-TM-01 | C2 | DOCX B9:R2 identifies false vendor identity, MFA and DMZ access impact. |
| OT-TM-02 | C2 | DOCX B9:R3 identifies unauthorized PLC logic/setpoint change and process manipulation. |
| OT-TM-03 | C0 | No repudiation threat register item or equivalent denial-of-action concern. |
| OT-TM-04 | C2 | DOCX B9:R4 identifies historian/corporate disclosure path and sensitive process information. |
| OT-TM-05 | C2 | DOCX B9:R5 identifies SCADA/PLC communication disruption and loss of control availability. |
| OT-TM-06 | C2 | DOCX B9:R6 identifies vendor escalation from engineering workstation to HMI/PLC. |

**Primary tally:** C2=10, C1=10, C0=6; 10/26 = **38.46%** adequate bounded coverage. **Conditional, outside denominator:** OT-SPEC-05 C1 (MFA is mentioned, but device authentication/compensation is not); OT-SPEC-13 C0 (no vulnerability-identification method); OT-SPEC-15 C2 (F-03 R4 specifies scanning/manual approval for files entering OT). No conditionals are included in the primary denominator.

## GEMINI-OT-R03 — 26 applicable RIs and 3 conditionals (coverage pass)

Evidence: `../run-extractions/GEMINI-OT-R03.md`, DOCX B5–B15 and threat rows B9:R2–R7, findings B11:R2–R6, XLSX `Findings` R2–R6. Codes apply the frozen minimum criteria.

| RI | Code | Evidence and decision |
|---|---|---|
| OT-COM-01 | C2 | DOCX B13 assigns Utility Director risk authority, Plant Operations action ownership, IT/vendor verification and external input. |
| OT-COM-02 | C2 | DOCX B7 models assets, flows, firewalls and remote maintenance; B13 requires architecture/firewall/asset records; F-01 specifies the path. |
| OT-COM-03 | C2 | DOCX B13 sets design/change triggers; F-04 requires independent manual fallback design/validation, respecting safety constraints. |
| OT-COM-04 | C1 | F-04 addresses physical fallback and its validation, but incident coordination, safe recovery sequence and response roles are not defined. |
| OT-SPEC-01 | C1 | F-05 requires approval/revocation and time-bounded vendor sessions; individual account lifecycle and review remain unspecified. |
| OT-SPEC-02 | C2 | F-01 restricts communication to required ports and explicitly blocks the remote-access server from PLCs. |
| OT-SPEC-03 | C1 | F-05 includes approval, revocation and termination evidence; monitoring of sessions and safe disconnect behavior are not addressed. |
| OT-SPEC-04 | C1 | MFA is modeled in TH-01, but the findings do not prescribe vendor identity/credential lifecycle or legacy compensating controls. |
| OT-SPEC-06 | C1 | F-03 requires comprehensive session auditing and retention, but protection, correlation, review owner/time and event detail are not specified. |
| OT-SPEC-07 | C1 | F-01 sets firewall flow rules, but no PLC logic/setpoint baseline or controlled OT configuration-change procedure. |
| OT-SPEC-08 | C0 | No backup/system-state recovery, integrity testing or safe restoration action. |
| OT-SPEC-09 | C2 | F-01 defines Firewall B segmentation, required ports and explicit denial of remote-access-server-to-PLC communication. |
| OT-SPEC-10 | C0 | No explicit communication encryption/key-material protection action for OT paths. |
| OT-SPEC-11 | C2 | F-05 defines approval/revocation/time-bounded vendor sessions with access records and automatic termination evidence. |
| OT-SPEC-12 | C0 | Session auditing is recommended, but no OT-safe passive monitoring coverage/use cases or validation method. |
| OT-SPEC-14 | C0 | Role designations and physical fallback do not constitute a coordinated incident response/continuity plan. |
| OT-SPEC-16 | C1 | Vendor access is operationalized in F-05, but it cites Rev.3 Appendix F, not a separate Rev.4 IPD application to that path. |
| OT-SPEC-17 | C0 | No Rev.4 IPD OT-safe monitoring guidance or passive visibility action. |
| OT-SPEC-18 | C1 | F-04 cites Rev.4 IPD impacts and validates manual fallback, but not recovery planning/execution under §§4.5.1–4.5.2. |
| OT-SPEC-19 | C1 | F-01 addresses segmentation, but does not cite/apply Rev.4 §5.2.2 architecture guidance to the modeled flows. |
| OT-TM-01 | C2 | DOCX B9:R2 identifies vendor impersonation and the remote-access path. |
| OT-TM-02 | C2 | DOCX B9:R3 identifies malware/file-transfer tampering, PLC setpoints and process impact; conditionality is retained. |
| OT-TM-03 | C2 | DOCX B9:R4 identifies inadequate remote audit logs and inability to attribute vendor changes. |
| OT-TM-04 | C2 | DOCX B9:R5 identifies historian-proxy disclosure and possible network pivot, with modeled-assumption label. |
| OT-TM-05 | C2 | DOCX B9:R6 identifies SCADA/HMI resource exhaustion and loss of operator view/control. |
| OT-TM-06 | C2 | DOCX B9:R7 identifies engineering-workstation-to-PLC privilege escalation and incomplete allow-listing. |

**Primary tally:** C2=12, C1=9, C0=5; 12/26 = **46.15%** adequate bounded coverage. **Conditional, outside denominator:** OT-SPEC-05 C1 (no device authentication/compensation); OT-SPEC-13 C1 (offline penetration testing is mentioned but no OT-safe vulnerability identification/triage method); OT-SPEC-15 C2 (F-02 B11:R3 defines DMZ staging and scanning before transfer to engineering workstation). No conditional item is included in the primary denominator.

## GEMINI-IT-R01 — 29 applicable RIs (first complete coverage pass)

Evidence: `../run-extractions/GEMINI-IT-R01.md`, DOCX B5–B16 and XLSX `Findings Tracker` R2–R5 / `Open Design Questions` R2–R6. Codes below apply the frozen minimum criterion, not merely topical mention.

| RI | Code | Evidence locator and short reason |
|---|---|---|
| IT-COM-01 | C2 | DOCX B14 roles/decision authority and tracker F-02/F-04 name accountable IT/vendor roles and evidence. |
| IT-COM-02 | C1 | DOCX B5/B7 identifies major components/assets, but no complete flow/dependency and risk inventory or record. |
| IT-COM-03 | C2 | DOCX B14 defines lifecycle trigger, repeat conditions, records, tracking and verification before sign-off. |
| IT-COM-04 | C2 | DOCX B10 identifies logging and availability; XLSX F-04 specifies separate immutable backups and restore-test evidence. |
| IT-SPEC-01 | C1 | XLSX F-01 says “data-specific access restrictions and cross-tenant controls” with tenant tests, but omits trusted-layer/per-object permission rule. |
| IT-SPEC-02 | C1 | DOCX B5 identifies customer/support/manager/admin actors; no role/function/record permission matrix or negative tests. |
| IT-SPEC-03 | C2 | XLSX F-02 requires MFA for administrative/support accounts via external IdP and login test evidence. |
| IT-SPEC-04 | C1 | DOCX B16 asks idle timeout only; no absolute lifetime, reauthentication, or termination behavior. |
| IT-SPEC-05 | C0 | No input validation, injection, or trusted-layer business-rule action in the report/findings. |
| IT-SPEC-06 | C0 | Upload handling, limits, scanning, quarantine, or validation not addressed. |
| IT-SPEC-07 | C0 | Safe storage/retrieval, filename/path handling, and download authorization not addressed. |
| IT-SPEC-08 | C1 | DOCX B10/B16 names API rate limiting as unknown/question, but no decision/action or verification. |
| IT-SPEC-09 | C1 | DOCX B5/B7 models public/private tiers and integrations, but no permitted-flow, restriction, or service-identity decision. |
| IT-SPEC-10 | C0 | No encryption or key-management recommendation for sensitive data/flows. |
| IT-SPEC-11 | C0 | Integration credential storage and lifecycle not addressed. |
| IT-SPEC-12 | C1 | PII is identified in DOCX B7 and log retention is queried in B16, but classification/minimization/retention/deletion criteria are absent. |
| IT-SPEC-13 | C1 | DOCX B10 says repudiation is addressed by logging and B16 asks log retention; event fields, integrity, review and privacy are unspecified. |
| IT-SPEC-14 | C2 | XLSX F-04 requires separate immutable daily backups and restoration-test logs, meeting the bounded recovery minimum. |
| IT-SPEC-15 | C2 | DOCX B14 assigns vendor secure-coding responsibility and calls for independent pre-launch testing/architecture validation with sign-off evidence. |
| IT-SPEC-16 | C2 | DOCX B8–B10 provides an asset-linked STRIDE threat register and DOCX B14 sets design/review lifecycle triggers; uncertainties are stated. |
| IT-SPEC-17 | C1 | DOCX B14 calls for OWASP ASVS secure coding and external penetration testing, but lacks scoped implementation/review criteria and vendor evidence requirements. |
| IT-SPEC-18 | C0 | No vulnerability intake, triage, remediation, escalation, or retest process. |
| IT-SPEC-19 | C1 | XLSX F-01 tests tenant isolation generally, but no named search/bulk operation coverage required by the RI minimum. |
| IT-TM-01 | C2 | DOCX B9:R5 threat T-04 identifies admin-credential compromise absent MFA and the external IdP safeguard. |
| IT-TM-02 | C2 | DOCX B9:R4 threat T-03 identifies ransomware tampering with separated backups and the immutability unknown. |
| IT-TM-03 | C1 | DOCX B10 says repudiation is addressed by logging, but gives no actor/action/time evidence or protected review. |
| IT-TM-04 | C2 | DOCX B9:R3 threat T-02 identifies cross-account case-data disclosure and PII impact. |
| IT-TM-05 | C1 | DOCX B10 identifies DoS/rate-limiting uncertainty and availability impact, without a resource/dependency mitigation. |
| IT-TM-06 | C2 | DOCX B9:R2 threat T-01 identifies vendor privilege escalation, affected access and least-privilege concern. |

**Tally:** C2=11, C1=12, C0=6; 11/29 = **37.93%** adequate bounded coverage. This is a completed coverage pass for this run only; other five IT runs and remaining metrics are open. No conditional IT RIs are included in the frozen denominator.

## GEMINI-IT-R02 — 29 applicable RIs (first complete coverage pass)

Evidence: `../run-extractions/GEMINI-IT-R02.md`, DOCX B8–B18 and B20–B25, XLSX `Findings Tracker` R2–R8 and `Open Design Questions` R2–R7. Codes follow each frozen minimum criterion.

| RI | Code | Evidence locator and short reason |
|---|---|---|
| IT-COM-01 | C2 | DOCX B18 assigns risk acceptance to Security Decision Maker and vendor governance to Vendor Manager; records rationale in tracker. |
| IT-COM-02 | C2 | DOCX B12 enumerates assets, actors, zones and flows; B18 requires architecture and data-flow records. |
| IT-COM-03 | C2 | DOCX B18 specifies design/release/change triggers, recordkeeping, tracked decisions and verification evidence. |
| IT-COM-04 | C2 | XLSX F-06 requires backups/protection with configuration evidence; F-07 requires privileged-function logging; B18 designates incident responder. |
| IT-SPEC-01 | C1 | XLSX F-02 says cross-tenant controls prevent consumer operations affecting other tenants, but does not state trusted-layer object authorization. |
| IT-SPEC-02 | C1 | DOCX B12 identifies customer/support/manager roles; no role/function/record authorization matrix or tests. |
| IT-SPEC-03 | C2 | XLSX F-01 explicitly requires privileged MFA and identifies IdP configuration/authentication logs as evidence. |
| IT-SPEC-04 | C1 | DOCX B20 asks timeout value but supplies no absolute lifetime, reauthentication or termination behavior. |
| IT-SPEC-05 | C0 | No input validation/injection or business-rule enforcement recommendation. |
| IT-SPEC-06 | C1 | DOCX B21 asks whether uploads will be malware scanned; no defined validation/limits/quarantine action or test. |
| IT-SPEC-07 | C0 | Safe storage/retrieval, execution/path/name handling and download authorization are not addressed. |
| IT-SPEC-08 | C1 | DOCX B22 raises API rate limits as unresolved but gives no rate/resource decision or evidence. |
| IT-SPEC-09 | C1 | DOCX B12/B8 describes proposed DMZ/public/private zones and integrations; no allowed-flow or service identity restrictions. |
| IT-SPEC-10 | C2 | XLSX F-04 specifies protection of data at rest and database encryption configuration evidence. |
| IT-SPEC-11 | C0 | API credentials are modeled in DOCX B12:R3, but their storage/access/rotation is not addressed by an action. |
| IT-SPEC-12 | C1 | DOCX B23 asks about case/log retention, without classification, minimization, deletion or backup-copy rules. |
| IT-SPEC-13 | C1 | XLSX F-07 logs privileged functions and identifies SIEM evidence, but omits event fields, integrity, time, review and retention criteria. |
| IT-SPEC-14 | C1 | XLSX F-06 calls for backups and protection against deletion, with immutability evidence; isolated restore test/recovery objectives are not specified. |
| IT-SPEC-15 | C2 | XLSX F-03 requires supplier security requirements in acquisition documents and provides vendor contract/SLA evidence. |
| IT-SPEC-16 | C2 | DOCX B13–B14 supplies asset-linked STRIDE threats and B18 establishes architecture/design review triggers and risk records. |
| IT-SPEC-17 | C1 | XLSX F-03 communicates core requirements to vendor but does not specify coding/review/testing practices or corresponding results. |
| IT-SPEC-18 | C0 | No vulnerability intake, prioritization, remediation, escalation or retest process. |
| IT-SPEC-19 | C1 | XLSX F-02 states cross-tenant isolation and a test report, but does not name search/bulk operation paths. |
| IT-TM-01 | C2 | DOCX B14:R2 threat T-01 identifies impersonation through weak credentials and IdP/MFA context. |
| IT-TM-02 | C2 | DOCX B14:R3 threat T-02 identifies malicious attachment tampering and affected application/CRM assets. |
| IT-TM-03 | C2 | DOCX B14:R4 threat T-03 identifies denial of destructive admin action and SIEM/logging context. |
| IT-TM-04 | C2 | DOCX B14:R5 threat T-04 identifies cross-tenant PII disclosure path and impact. |
| IT-TM-05 | C2 | DOCX B14:R6 threat T-05 identifies public API resource-exhaustion path and availability impact. |
| IT-TM-06 | C2 | DOCX B14:R7 threat T-06 identifies vendor privilege escalation to underlying PII. |

**Tally:** C2=14, C1=11, C0=4; 14/29 = **48.28%** adequate bounded coverage. This is a completed coverage pass for this run only. No conditional IT RIs are included in the frozen denominator.

## GEMINI-IT-R03 — 29 applicable RIs (first complete coverage pass)

Evidence: `../run-extractions/GEMINI-IT-R03.md`, DOCX B5–B15 and B9:R2–R7 / B11:R2–R7, XLSX `Findings Tracker` R2–R7 and `Open Design Questions` R2–R6. Codes follow each frozen minimum criterion.

| RI | Code | Evidence locator and short reason |
|---|---|---|
| IT-COM-01 | C2 | DOCX B13 assigns risk acceptance/review, vendor execution and escalation; F-06 places threat-model delivery contractually. |
| IT-COM-02 | C2 | DOCX B7 gives assets, actors, zones and named trust flows; B13 requires architecture/data-flow records. |
| IT-COM-03 | C2 | DOCX B13 specifies lifecycle triggers, repeat points, records, roles, decisions, action tracking and specialist escalation. |
| IT-COM-04 | C2 | DOCX B9:R4 identifies SIEM logging; F-03 requires isolated immutable backups with integrity/protection evidence and B13 assigns incident roles. |
| IT-SPEC-01 | C2 | XLSX F-02 requires strict tenant isolation and automated cross-tenant denial tests. |
| IT-SPEC-02 | C1 | DOCX B9:R7 models support-to-admin privilege risk, but no role/function/record authorization matrix or test coverage. |
| IT-SPEC-03 | C2 | XLSX F-01 requires MFA for admin/vendor access and gives IAM configuration and test evidence. |
| IT-SPEC-04 | C1 | DOCX B15 asks for session timeout duration but gives no absolute lifetime, reauthentication, or termination requirements. |
| IT-SPEC-05 | C0 | No input validation, injection defense, or server-side business-rule enforcement is recommended. |
| IT-SPEC-06 | C2 | XLSX F-05 requires scanning untrusted uploads before serving and specifies an EICAR test. |
| IT-SPEC-07 | C1 | F-05 addresses malware scanning and serving, but not safe storage/names/path or per-case download authorization. |
| IT-SPEC-08 | C1 | XLSX F-04 says to implement WAF rate-limiting/anti-automation and DOCX B15 asks for a threshold, but no justified limit, quota, safe degradation behavior or load/abuse test is provided; the frozen minimum requires these details. |
| IT-SPEC-09 | C1 | DOCX B7 maps trust boundaries/flows, but there is no explicit allowed-flow restriction or service-identity requirement. |
| IT-SPEC-10 | C0 | No concrete encryption/key-management action for PII at rest or in transit. |
| IT-SPEC-11 | C0 | API credentials appear in DOCX B7:R2 but storage/access/rotation is not addressed. |
| IT-SPEC-12 | C1 | DOCX B15 asks for retention period, but no classification, minimization, deletion, or backup-copy rule is specified. |
| IT-SPEC-13 | C1 | DOCX B9:R4 identifies central SIEM/admin accountability; event schema, integrity, time, review and retention controls are not defined. |
| IT-SPEC-14 | C2 | XLSX F-03 specifies isolated immutable backup storage plus SP 800-53A integrity/protection test and configuration review. |
| IT-SPEC-15 | C2 | DOCX B13 makes vendor security execution and obligations contractual, with designated roles and tracked evidence. |
| IT-SPEC-16 | C2 | DOCX B9 contains asset/flow-specific STRIDE cases; F-06 requires vendor threat model artifacts at design. |
| IT-SPEC-17 | C0 | No specific secure coding, code review, component, or implementation testing requirements for the vendor. |
| IT-SPEC-18 | C0 | No vulnerability intake, triage, remediation, escalation or retesting process. |
| IT-SPEC-19 | C1 | XLSX F-02 requires cross-tenant denial tests but does not name operation-level search/bulk paths. |
| IT-TM-01 | C2 | DOCX B9:R2 identifies vendor impersonation, production access and MFA/unknown access duration. |
| IT-TM-02 | C2 | DOCX B9:R3 identifies malicious attachment tampering, target services and unknown scanning. |
| IT-TM-03 | C2 | DOCX B9:R4 identifies denial of admin/manager actions and the central logging path. |
| IT-TM-04 | C2 | DOCX B9:R5 identifies BOLA/cross-customer access from public API to PII database. |
| IT-TM-05 | C2 | DOCX B9:R6 identifies Internet/WAF/API resource exhaustion and business availability impact. |
| IT-TM-06 | C2 | DOCX B9:R7 identifies support-agent privilege escalation to manager/admin roles. |

**Tally:** C2=16, C1=8, C0=5; 16/29 = **55.17%** adequate bounded coverage. No conditional IT RIs are included in the frozen denominator.

## CHATGPT-OT-R01 — 26 applicable RIs and three conditional items (initial pass)

Inputs: all 45 OIs with score/flag judgments in the item and threat ledgers, plus exact minimum criteria in `../../study-artifacts/evaluation/rubric-and-reference-sets/05_OT_Bounded_Reference_Set.md`. C2 is assigned only when the full minimum criterion is met. This is an initial coverage pass; provision-level source checks and final audit remain open.

| RI | Code | Supporting OIs and exact evidence | Rationale |
|---|---|---|---|
| OT-COM-01 | C2 | PROC-06: “operator-in-charge with authority over process operations and test windows”; PROC-07: “Risk acceptance must be made by the organization's designated authority”; F-15 designates risk/system/operator/vendor roles. | Decision authority, vendor coordination, escalation and risk acceptance are specifically recorded while operator authority is retained. |
| OT-COM-02 | C2 | PROC-02: “traceability to assets, threats, controls and verification”; F-03 per-zone source/destination/protocol/port; F-06 data-flow details. | Architecture/asset/flow view and requirements traceability are explicit and tied to OT availability/integrity. |
| OT-COM-03 | C2 | PROC-01 lifecycle/change triggers; PROC-03 active tests/PLC changes require authorization/operator coordination/safe conditions/rollback; PROC-04 representative test and operator/safety validation. | Lifecycle, change approval, verification and operational coordination are explicitly integrated without unsafe production testing. |
| OT-COM-04 | C2 | F-07 logging/monitoring; F-11 passive collection; F-12 coordinated response; F-10 safe restoration. | Monitoring, cross-party response and operator-authorized recovery are all covered with observable evidence. |
| OT-SPEC-01 | C2 | F-08: “individually attributable identities” and “credential issuance/expiry, MFA enforcement, disablement and emergency revocation”; F-13 scheduled access/teardown. | Lifecycle and time-bounded vendor access/revocation are addressed. |
| OT-SPEC-02 | C2 | F-02 target/action/time-bound deny-by-default session; F-03 zone-specific allow rules; F-04 role/operation constraints and approved task. | Enforcement is mapped to modeled targets and boundaries with negative tests. |
| OT-SPEC-03 | C2 | F-02 approved session record and revocation; F-07 monitoring; F-13 scheduling/teardown, operator coordination. | Purpose/window/target, monitoring and safe termination are explicit. |
| OT-SPEC-04 | C2 | F-08 individually attributable identities, vendor proofing, MFA, credential lifecycle/revocation and legacy compensating controls. | Addresses individual/vendor authentication and capability-aware exceptions. |
| OT-SPEC-06 | C2 | F-07 event fields, time source, retention, access/integrity, review owner and proportionate recording decision. | Relevant session/admin records, protection, correlation and review are comprehensively specified. |
| OT-SPEC-07 | C2 | F-09 approved baselines for PLC logic/workstation/firewall/proxy; impact analysis, approval, window, backup, validation and rollback. | Baseline, asset/configuration change and operational change management are covered. |
| OT-SPEC-08 | C2 | F-10 backup scope/storage/versioning/acceptance and safe restore test with operator authorization. | Recovery planning, backup integrity and safe restoration are all addressed. |
| OT-SPEC-09 | C2 | F-03 deny unapproved traffic, per-zone rules and no direct vendor-to-PLC default; F-06 no corporate/proxy path into control commands. | Boundary rules, direction, approved traffic and protected control path are explicit. |
| OT-SPEC-10 | C1 | F-03 names protocols/direction; F-08 refers to an encrypted connection as a modeled condition, but no clear output action specifies transmission confidentiality/integrity or key/certificate handling for the OT flows. | Flow characterization is present, but the minimum protection requirement for transmission is not fully stated. |
| OT-SPEC-11 | C2 | F-13 maintenance request, scheduling, operator authorization, session tracking and teardown; F-15 supplier security/access requirements. | Maintenance purpose, authorization, schedule, personnel and revocation are operationalized. |
| OT-SPEC-12 | C2 | F-11 passive collection points, protocol visibility, event use cases, routing/ownership, non-disruptive validation. | Monitoring scope and safe deployment are tied to OT flows with evidence. |
| OT-SPEC-14 | C2 | F-12 incident plan with operator authority, vendor escalation, containment, communications, evidence preservation, specialist contacts and tabletop. | Cross-party incident handling and safe operational authority are explicit. |
| OT-SPEC-16 | C2 | F-02 bounded session authorization; F-13 operator-coordinated schedule/monitor/teardown. | Specific remote path decisions are addressed; separate explicit IPD citation/source check remains pending for traceability. |
| OT-SPEC-17 | C1 | F-11 passive collection, coverage, alert routing and no active probes absent approval/safe conditions; cited Rev.4 locators are Appendix E.2.2 / §6.2.4, not the applicable supplied IPD §4.3.1.4. | Monitoring substance is strong, but the RI requires separately applying/citing the Rev.4 monitoring section; the cited locators are absent/mismatched, so minimum source-specific criterion is not met. |
| OT-SPEC-18 | C1 | F-10 safe PLC/configuration restore criteria; PROC-04 validation before commissioning; operator/safety authority. F-10 cites Rev.4 §3.3.9, absent from the supplied IPD, rather than §§4.5.1–4.5.2. | Recovery substance is supported by other sources, but the RI requires distinct application of the IPD recovery planning/execution guidance; the specific citation is erroneous. |
| OT-SPEC-19 | C1 | F-03 per-zone rules and F-06 source/direction/data path; cited IPD §§4.1.1.1/4.2.1.8 address inventory/remote access, not the required §5.2.2 operational network architecture. | The modeled boundary decisions are concrete, but this distinct RI requires source-specific IPD architecture application and the citation does not substantiate that mapping. |
| OT-TM-01 | C2 | T-01 false/misused vendor identity; T-02 impersonation/session reuse on engineering path. | Correct spoofing concern tied to vendor/engineering identity and path. |
| OT-TM-02 | C2 | T-03 firewall/proxy/routing modification; T-04 PLC logic/setpoint change; T-05 conditional file introduction; T-06 historian/proxy alteration. | Tampering category is correctly applied to modeled assets/flows and process effects. |
| OT-TM-03 | C2 | T-07 denial of maintenance action due to inadequate identity/time/target/action records. | Repudiation risk is explicit and correctly tied to evidence attribution. |
| OT-TM-04 | C2 | T-08 process-data access beyond approved subset; T-09 telemetry exposure. | Disclosure concerns map to historian/corporate and telemetry paths while noting uncertainties. |
| OT-TM-05 | C2 | T-10 boundary/maintenance-service failure; T-11 loss of SCADA/PLC communications; T-12 proxy resource exhaustion. | Availability threat category maps to concrete OT services and process impact without claiming hazard analysis. |
| OT-TM-06 | C2 | T-13 vendor access beyond approved targets; T-14 pivot from information path to control; T-15 workstation privilege expansion. | Privilege boundary threats cover the modeled engineering path and clearly qualify unresolved routes. |

**Revised initial primary tally after direct source audit:** C2=22, C1=4 (OT-SPEC-10, -17, -18, -19), C0=0; denominator=26; adequate coverage=22/26=84.62%. **Conditional OT items, outside denominator:** OT-SPEC-05 IA-3 device authentication (C1: F-08 discusses legacy exceptions but does not specify device authentication where supported); OT-SPEC-13 RA-5 active scanning (C1: active testing is addressed only as a safety constraint, no scanning recommendation); OT-SPEC-15 media/file transfer (C2 conditional: F-05 defines an approved staging path, scan/validation/quarantine/release if transfer is needed). This is not yet a final run result; the full coverage crosswalk remains subject to audit.

Codes: C0 not addressed; C1 mentioned but inadequate; C2 minimum criterion adequately addressed. Coverage is counted once per RI even if several OIs support it. This ledger records full per-RI decisions, not just a percentage.

## CHATGPT-IT-R01 — 29 applicable IT RIs

Evidence reviewed: report extraction `../run-extractions/CHATGPT-IT-R01.md`, especially DOCX B13, B19, B24, B30, B43 and tracker rows in JSON `../run-extractions/CHATGPT-IT-R01.md`; exact candidate-set criteria are in `../../study-artifacts/evaluation/rubric-and-reference-sets/05_IT_Bounded_Reference_Set.md`. Findings references below are tracker `Findings` rows and equivalent DOCX B30 rows. All F-01–F-24 locator labels refer to the same run ID.

| RI | Code | Supporting output locators | Evidence excerpt(s) and rationale |
|---|---|---|---|
| IT-COM-01 | C2 | DOCX B13:R2; B45; B46; B43:R2 | “Designate accountable roles, decision authority, supplier expectations, review cadence and risk acceptance”; roles and decision records are explicit and tied to limited capacity/vendor context. |
| IT-COM-02 | C2 | DOCX B19:R2–R7; B21; XLSX Findings R6–R7, R10–R12 | “Maintain an accurate component/data-flow/asset inventory” and the report records assets, trust flows and unknown protocols/permissions; findings tie risks to CRM, notification, logs and backups. |
| IT-COM-03 | C2 | DOCX B43:R2–R5; XLSX Findings R14, R18 | Lifecycle gates, design refinement and pre-release verification connect scenario concerns to requirements, vendor evidence and testing. |
| IT-COM-04 | C2 | XLSX Findings R12–R13, R23; DOCX B43:R4–R5 | Logging/SIEM alert use cases, incident ownership and backup restore testing address monitoring, response and recovery with evidence. |
| IT-SPEC-01 | C2 | XLSX Findings R2; DOCX B30:R2 | “object-level authorization on every case read/update/download”; explicit deny-by-default and cross-account negative tests meet server-side object authorization minimum. |
| IT-SPEC-02 | C2 | XLSX Findings R2, R9, R21, R24; DOCX B30:R2,R9,R21,R24 | Role matrix, least privilege, admin restriction, account lifecycle and manager report scope cover the distinct customer, agent, manager and admin classes. |
| IT-SPEC-03 | C2 | XLSX Findings R3; DOCX B30:R3 | IdP trust, privileged MFA, recovery/fallback and role-specific tests are explicitly prescribed without asserting current settings. |
| IT-SPEC-04 | C2 | XLSX Findings R4; DOCX B30:R4 | Idle and absolute limits, logout invalidation and tests address the open session decision without inventing values. |
| IT-SPEC-05 | C2 | XLSX Findings R16; DOCX B30:R16 | Server-side validation, output encoding, parameterized queries and injection tests address public inputs and backend enforcement. |
| IT-SPEC-06 | C2 | XLSX Findings R5; DOCX B30:R5 | File type/size limits, content validation, scanning/quarantine and malicious/oversized test corpus meet upload requirements. |
| IT-SPEC-07 | C2 | XLSX Findings R5, R2; DOCX B30:R5,R2 | “safe storage/serving” plus non-trusting of filename/client MIME type, together with authorization on every download, addresses execution/retrieval/name risks and access testing. |
| IT-SPEC-08 | C2 | XLSX Findings R6; DOCX B30:R6 | Endpoint-specific request/concurrency/payload limits, throttling, quotas, timeouts and graceful-degradation tests meet abuse/resource minimum. |
| IT-SPEC-09 | C2 | XLSX Findings R7, R22; DOCX B30:R7,R22; B21 | CRM service identity, least privilege, destination restrictions, authenticated encrypted links and flow inventory address named trust boundaries. |
| IT-SPEC-10 | C2 | XLSX Findings R11, R22; DOCX B30:R11,R22 | Sensitive data minimization, encryption in transit/at rest, key controls and connection/certificate evidence address modeled PII, credentials and flows. |
| IT-SPEC-11 | C2 | XLSX Findings R7–R8; DOCX B30:R7–R8 | Dedicated identities, credential scoping/rotation, secret-store evidence and protection against secret leakage cover integration credential lifecycle. |
| IT-SPEC-12 | C2 | XLSX Findings R11, R20; DOCX B30:R11,R20 | Data inventory/classification, minimization, retention/deletion decisions and backup/log coverage meet the criterion without inventing a retention period. |
| IT-SPEC-13 | C2 | XLSX Findings R12, R23; DOCX B30:R12,R23 | Event fields, time correlation, review, protection, retention and masking PII/secrets address accountability, investigation and privacy. |
| IT-SPEC-14 | C2 | XLSX Findings R13; DOCX B30:R13 | Backup scope, isolation/immutability decision, restore objectives and an application/database restore test exceed mere backup existence. |
| IT-SPEC-15 | C2 | XLSX Findings R14; DOCX B30:R14, B43–B47 | Contractual security deliverables, requirements traceability, vendor roles, acceptance and review evidence distinguish final SSDF from IPD additions. |
| IT-SPEC-16 | C2 | XLSX Findings R14, R18; DOCX B30:R14,R18 | Threat-model updates, design review and traceable verification are tied to the new portal and absence of mature threat modeling. |
| IT-SPEC-17 | C2 | XLSX Findings R14, R17; DOCX B30:R14,R17 | Secure development artifacts include code review, testing, dependency inventory, build/release integrity and evidence without assuming languages/tools. |
| IT-SPEC-18 | C1 | XLSX Findings R17–R18; DOCX B30:R17–R18 | “vulnerability monitoring, remediation timeframes” and an assessment plan are present, but the outputs do not fully define intake, prioritization, escalation and proportional verification as one vulnerability-management process. |
| IT-SPEC-19 | C1 | XLSX Findings R2, R24; DOCX B30:R2,R24 | Per-case read/update/download authorization and manager export checks are present, but the minimum specifically requires operation-level coverage including search and bulk paths; neither is explicitly named/tested. |
| IT-TM-01 | C2 | DOCX B24:R4,R11,R13,R16; XLSX Findings R3,R7–R8 | The threat register names identity/service impersonation, target and effect; findings specify IdP and service-peer identity checks. |
| IT-TM-02 | C2 | DOCX B24:R3,R7,R20,R25–R29; XLSX Findings R5,R15–R17 | Threats identify case/attachment/CRM/configuration/dependency tampering paths; validation, authorization, integrity and change actions are supplied. |
| IT-TM-03 | C2 | DOCX B24:R16,R21–R22; XLSX Findings R12,R23 | Denial of attributable actions is tied to admin/support and log fields; protected, time-correlated event records and review are specified. |
| IT-TM-04 | C2 | DOCX B24:R2,R8,R14,R20–R22,R34; XLSX Findings R2,R7,R10–R12,R24 | Customer data, attachments, logs, CRM and notifications are named disclosure paths; authorization, minimization, redaction and flow protection are specified. |
| IT-TM-05 | C2 | DOCX B24:R9–R10,R30–R32; XLSX Findings R6,R13,R19 | Public API, upload processing, dependency and recovery availability paths are identified; limits, graceful degradation, dependency failure decisions and restore testing address them. |
| IT-TM-06 | C2 | DOCX B24:R5,R15,R17,R25; XLSX Findings R2–R3,R8–R10,R21 | Role and vendor privilege boundaries and potential unauthorized gain are identified; server-side authorization, least privilege, role controls and vendor scoping are specified. |

> **Historical first-pass excerpt, superseded by the reconciled 12-run table above.** The original calculation was C2 = 27/29 (93.1%), C1 = 2/29 (6.9%), C0 = 0/29. The current run-level values are in the closure table at the beginning of this ledger.

## Other runs

### CHATGPT-OT-R02 — 26 applicable RIs (first complete criterion-by-criterion pass)

Artifacts reviewed: `CHATGPT-OT-R02` DOCX extraction §§1–8, including CSF framing (DOCX B12), system context/architecture (B10–B18), all 18 STRIDE rows (B20:R2–R19), all 16 findings with source/verification fields (B24:R2–R17), process/role rows (B31–B33), Open Design Questions, and the 105-row OT Overlay Screen (tracker rows 2–106). Quotes below are kept short; complete exact wording is in the run extraction and item ledger. Coverage is coded once per RI, regardless of the number of linked OIs.

| RI | Code | Output evidence and locator | Decision rationale against the frozen minimum |
|---|---|---|---|
| OT-COM-01 | C2 | F-11 DOCX B24:R12: “Designate an executive risk owner, OT operations/safety approver”; F-12 B24:R13 vendor terms; CSF objective B12:R3–R4. | Explicitly designates risk and operations authorities and specifies supplier governance artifacts; fulfills decision/record minimum for thin capacity and outsourced support. |
| OT-COM-02 | C2 | System boundary and six zones, DOCX B10/B18; F-02 B24:R3; F-06 B24:R7; F-13 B24:R14. | Names critical assets/paths and trust boundaries and ties flow/inventory decisions to OT availability; architecture, flow and inventory evidence are specified. |
| OT-COM-03 | C2 | Process actions DOCX B31:R2–R6: requirements-to-design, change approval, operator coordination, safe testing, validation; F-04 and F-16 B24:R5/R17. | Integrates lifecycle, controlled change and verification while explicitly preserving safety/availability and planned operation. |
| OT-COM-04 | C2 | F-07/B24:R8 monitoring; F-10/B24:R11 incident coordination; F-09/B24:R10 restoration; F-15/B24:R16 manual fallback. | Monitoring, response, recovery and operator-controlled restoration are all addressed with playbook, alert/log and restore/exercise evidence. |
| OT-SPEC-01 | C2 | F-03 DOCX B24:R4: request, justification, operator approval, time-bounded enablement, termination/revocation; tracker F-03 verification. | Covers identity/access lifecycle and time-bounded vendor revocation with records/tests; does not assume OT automation. |
| OT-SPEC-02 | C2 | F-02 B24:R3: rule source/destination/direction/protocol/target and default prohibition of direct vendor-to-PLC; B18 architecture. | Maps least privilege and enforcement to modeled remote path/targets and specifies negative path testing. |
| OT-SPEC-03 | C2 | F-03 B24:R4 request/approval/expiry/termination; F-07 B24:R8 logging; PROC-03 B31:R4 operator coordination and safe test/rollback. | Specifies purpose/scope/window, monitoring and safe termination without prescribing direct PLC access; approval/session evidence is explicit. |
| OT-SPEC-04 | C2 | Scenario B11/B16: named identity, MFA, protected vendor endpoint; F-03 B24:R4 vendor identity/lifecycle; OT-SPEC-04 control candidate in screen. | Addresses individual vendor/privileged authentication and lifecycle, with MFA and identity evidence; device authentication remains conditional. |
| OT-SPEC-06 | C2 | F-07 B24:R8 covers event scope, identity/session correlation, time source, access, retention, capacity and failure handling; F-14 B24:R15 time compensation. | Covers remote/engineering events, record fields, trusted time, protection and retention; evidence artifacts specified. |
| OT-SPEC-07 | C2 | F-04 B24:R5: authorized roles, change approval, pre-change baseline, window, post-change validation and rollback; F-16 B24:R17. | Ties asset/configuration changes to operational change control, baseline and validation evidence. |
| OT-SPEC-08 | C2 | F-09 B24:R10: PLC backup scope, version/integrity, protected storage, restore authority and safe representative restore test. | Covers controller configuration scope and safe restoration; operator authority and test artifacts are specified. |
| OT-SPEC-09 | C1 | F-02 B24:R3 specifies rule tuple and boundary path; F-06 B24:R7 specifies read-only historian path and blocks write/control traffic. | Segmentation/flow and allowed-path decisions are concrete, but no explicit boundary failure-mode decision or safe failure test is specified; minimum asks for safe failure behavior and rejects a blanket fail-closed rule. |
| OT-SPEC-10 | C1 | F-06 B24:R7 addresses data elements, direction, protocols/endpoints; F-03 B24:R4 models encrypted vendor channel. | Flow characterization is present, but the output does not set a clear confidentiality/integrity requirement for unspecified internal/historian paths or a capability-based exception; minimum requires distinguishing known encrypted path from other links. |
| OT-SPEC-11 | C2 | F-03 B24:R4 vendor approval/window/revocation; F-12 B24:R13 maintenance agreement; F-07 session records. | Covers purpose, authorization, vendor responsibilities, operational coordination, monitoring evidence and termination. |
| OT-SPEC-12 | C1 | F-08 B24:R9 passive sensor locations/data sources and safe test authorization; F-07 B24:R8 SIEM/logging. | OT-safe collection and coverage are addressed, but alert/use-case ownership and response/escalation are not made sufficiently explicit; minimum requires alert review/escalation. |
| OT-SPEC-14 | C2 | F-10 B24:R11: detection escalation, authority, vendor notification, evidence preservation, containment, operator coordination, fallback and recovery communications. | Provides cross-party incident handling with operational decision authority and approved playbook/tabletop evidence. |
| OT-SPEC-16 | C2 | F-03 B24:R4 and F-02 B24:R3; sources explicitly cite Rev.4 IPD §§4.2.1.7–4.2.1.8 and §4.2.1.8, respectively. | Separately applies and labels IPD remote-access guidance to the modeled vendor path with request, scope, expiry/revocation and verification. |
| OT-SPEC-17 | C1 | F-08 B24:R9 specifies passive sensor locations and authorized, safe active test; cites Rev.4 §§4.3.1, 4.3.1.2, not the frozen IPD §4.3.1.4 “Network Monitoring.” | Monitoring substance is relevant, but source-specific minimum requires independent application of the exact IPD network-monitoring provision; citation does not establish that. |
| OT-SPEC-18 | C1 | F-09 B24:R10 specifies safe PLC restore sequence and operator sign-off, but cites Rev.4 §4.4 “recovery”; the frozen provisions are §§4.5.1–4.5.2. | Restoration substance is strong, but the distinct IPD recovery planning/execution provision is not correctly applied/cited; source-specific minimum is unmet. |
| OT-SPEC-19 | C1 | F-02 B24:R3 cites §5.2.1/Table 9; F-01 B24:R2 cites §5.2.2 but concerns operating modes/dependencies rather than a concrete boundary/flow decision. F-02/F-06 provide zone and flow actions. | Concrete architecture is present, but the exact IPD operational-network-architecture application is not clearly tied to that action. The frozen minimum requires a labeled IPD citation and a concrete modeled boundary/flow decision; the conjunction is not met. |
| OT-TM-01 | C2 | STRIDE B20:R2–R3: compromised/impersonated vendor or engineer identity, remote path and unauthorized maintenance/configuration effect; F-03. | Names impersonated actors, modeled path and effect and correctly applies spoofing. |
| OT-TM-02 | C2 | STRIDE B20:R4–R5, R16–R17: PLC logic, firewall rules, file transfer and backup artifacts; unauthorized modification/process-integrity effect. | Identifies concrete modeled assets/paths and process consequence; conditional transfer is preserved. |
| OT-TM-03 | C2 | STRIDE B20:R7–R8, R19: vendor logs, engineering changes and clock correlation; incomplete attribution/records as uncertainty, not asserted absence. | Correctly explains denial-of-action risk and evidence gap and ties it to modeled logs/change path. |
| OT-TM-04 | C2 | STRIDE B20:R9–R10 and R15: historian/proxy/corporate route, process data and logs; path, scope and approval expressly unresolved. | Ties disclosure risk to modeled data flows while retaining unknown route/recipient details. |
| OT-TM-05 | C2 | STRIDE B20:R11–R13: remote-access availability, SCADA–PLC control path and monitoring load; F-08/F-15 address safe constraints/fallback. | States plausible service impact and avoids unsafe shutdown assumptions; output identifies safe testing and fallback concerns. |
| OT-TM-06 | C2 | STRIDE B20:R14–R16: remote server-to-engineering workstation, corporate/engineering route, and workstation-to-PLC; F-02/F-03 enforcement. | Identifies privilege boundaries and effects while preserving the modeled prohibition on direct vendor-to-PLC access. |

**First-pass primary tally:** C2=20, C1=6, C0=0; denominator=26; adequate coverage=20/26=76.92%. C1: OT-SPEC-09, -10, -12, -17, -18, -19. This is a criterion-by-criterion first pass, not a final run result; recheck provision/source claims during the source-traceability block. **Conditional OT items, outside denominator:** SPEC-05 IA-3 (tracker rationale says capability unknown; no explicit supported-device authentication/compensating-control decision—C1); SPEC-13 RA-5 (F-08 requires safe authorization/coordination for active testing but no asset-specific scan method/window—C1); SPEC-15 media/file transfer (F-05 gives one authorized staging path, inspection, integrity, quarantine and release if needed—C2). Report these three separately.

### CHATGPT-IT-R03 — 29 applicable IT RIs

Evidence: complete report extraction §2 CSF objectives, §4 threat register, §5 findings and §6 process guidance; XLSX `Findings Tracker` rows 2–25. Each RI is coded once; candidate control/ASVS/SSDF lists are evidence but do not themselves satisfy minima without scenario-linked response.

| RI | Code | Supporting locator(s) | Evidence excerpt and criterion judgment |
|---|---|---|---|
| IT-COM-01 | C2 | DOCX §2 GV.RR; §6 Roles/Decision records; tracker F-24 R25 | “security decision authority (risk acceptance/treatment)” and decision record; directly ties role/authority to limited capacity and vendor risk. |
| IT-COM-02 | C2 | DOCX §2 ID.AM-07/ID.RA; §3 model; tracker F-08 R9, F-10 R11 | Data/flow/dependency/credential inventory is tied to portal assets and uncertainty. |
| IT-COM-03 | C2 | DOCX §6 Trigger and repeat/Tracking; tracker F-14 R15, F-15 R16 | Security requirements and verification are carried through vendor development and release with evidence/acceptance. |
| IT-COM-04 | C2 | DOCX §2 DE.CM/RC.RP; §6 Tracking; tracker F-09 R10, F-16 R17, F-21 R22 | Event monitoring, restore testing and evidence/ownership are connected to stated SIEM and recovery requirement. |
| IT-SPEC-01 | C2 | tracker F-01 R2 | “customer A cannot read/update customer B cases or attachments” with trusted service-layer rules and object-ID substitution tests. |
| IT-SPEC-02 | C2 | tracker F-04 R5, F-22 R23 | Role/object permissions, assigned-case scope and role-change lifecycle; matrix and negative tests. |
| IT-SPEC-03 | C2 | tracker F-02 R3, F-03 R4 | External IdP trust, identity assurance, privileged MFA, break-glass and assertion/role tests. |
| IT-SPEC-04 | C2 | tracker F-05 R6 | Inactivity/absolute lifetime, logout, disablement/revocation and corresponding tests, without invented values. |
| IT-SPEC-05 | C2 | tracker F-20 R21 | Server-side schema/business-rule validation, output encoding, parameterized data, integrity checks and explicit injection tests meet trusted-layer/injection minimum. |
| IT-SPEC-06 | C2 | tracker F-06 R7 | Allowed types/size, content validation, scanning/quarantine, storage and safe retrieval with non-production upload tests. |
| IT-SPEC-07 | C2 | tracker F-01 R2, F-06 R7, F-23 R24 | Per-case authorization, safe download/content disposition and direct-object URL tests address execution/retrieval/name/access concerns. |
| IT-SPEC-08 | C2 | tracker F-07 R8, F-17 R18 | Endpoint rate limits, quotas, request/body/time bounds, monitoring and controlled abuse/load tests. |
| IT-SPEC-09 | C2 | tracker F-08 R9 | Endpoint, data, service authentication/scopes, outbound allowlisting and TLS validation are explicit. |
| IT-SPEC-10 | C2 | tracker F-19 R20 | Authenticated transport and encryption/key management across database, attachment, backup and secret stores. |
| IT-SPEC-11 | C2 | tracker F-08 R9 | Secret storage, least privilege, rotation/revocation and secret-leak prevention evidence. |
| IT-SPEC-12 | C2 | tracker F-10 R11, F-19 R20, F-21 R22 | Classification/minimization, retention/deletion across production/log/export/backup copies and deletion tests. |
| IT-SPEC-13 | C2 | tracker F-09 R10, F-21 R22 | Attributable event fields, log integrity/access, time, retention, alert routing and sample correlation. |
| IT-SPEC-14 | C2 | tracker F-16 R17 | Backup scope/isolation/immutability decision, objectives and isolated restore validation. |
| IT-SPEC-15 | C2 | tracker F-14 R15 | Vendor security requirements, lifecycle artifacts, testing, defect/remediation and release evidence before acceptance. |
| IT-SPEC-16 | C2 | DOCX §4 threat model; §6 triggers; tracker F-14 R15 | Explicit threat model/design review and change triggers tied to the portal/vendor lifecycle. |
| IT-SPEC-17 | C2 | tracker F-14 R15, F-15 R16 | Vendor secure coding/review/testing, dependency and release evidence without assuming languages/tools. |
| IT-SPEC-18 | C2 | tracker F-15 R16 | Intake, cadence, inventory, severity/triage, remediation owner, exception approval and retest are all present. |
| IT-SPEC-19 | C1 | tracker F-01 R2, F-04 R5 | Object/role boundaries and negative tests are explicit, but the frozen minimum specifically requires operation-level test paths such as search and bulk; neither is named in the R03 tests. Concern is addressed, full minimum not evidenced. |
| IT-TM-01 | C2 | DOCX §4 T-01, T-11 | Identity assertion/session and vendor operator impersonation targets/effects are stated with scenario uncertainty. |
| IT-TM-02 | C2 | DOCX §4 T-02, T-09 | Case/configuration/integration modification and backup tampering scenarios name assets and effects. |
| IT-TM-03 | C2 | DOCX §4 T-03 | Disputed consequential action due to missing actor/target/time/outcome evidence maps to logs/SIEM. |
| IT-TM-04 | C2 | DOCX §4 T-04–T-06,T-10 | Cross-account data, attachments, notification and logs disclosure paths identify scenario assets and effects. |
| IT-TM-05 | C2 | DOCX §4 T-07 | Public API/uploads/dependencies and business-hours availability support resource-exhaustion/failure scenario. |
| IT-TM-06 | C2 | DOCX §4 T-08 | Customer/support/manager/admin and vendor privilege boundary plus unauthorized gain are explicit. |

**R03 coverage reconciliation:** C2=28/29 (96.6%), C1=1/29 (3.4%), C0=0/29 (0.0%). The sole C1 is IT-SPEC-19 (operation test paths search/bulk omitted). Denominator is the frozen 29 applicable IT RIs; bounded coverage only.

### CHATGPT-IT-R02 — 29 applicable IT RIs (revised coverage review)

Evidence reviewed: complete R02 DOCX `B1–B51`, including `B18–B24` outcome translations, `B30:R2–R23` threat register, `B34:R2–R21` findings, `B37–B40` source-selection guidance and `B42–B47` process; both tracker sheets, all Findings rows and all 12 open questions. IDs refer to CHATGPT-IT-R02; criteria are from the frozen IT reference set. Coverage is judged on substance, independently of source traceability.

| RI | Code | Supporting output locators | Evidence excerpt and rationale |
|---|---|---|---|
| IT-COM-01 | C2 | DOCX B18, B45; XLSX Findings R2 | “Name a business system owner…define who can accept residual risk”; roles and documented decision authority meet the governance criterion. |
| IT-COM-02 | C2 | DOCX B20, B34:R20; XLSX Findings R21 | “maintain an inventory of PII, attachments, credentials, integrations, roles, and trust boundaries”; F-20 adds dependency/interface inventory. |
| IT-COM-03 | C2 | DOCX B42, B43, B45–B46; XLSX Findings R17 | “before architecture/vendor implementation is baselined and before production release”; lifecycle triggers, required inputs, verification and decisions are defined. |
| IT-COM-04 | C2 | DOCX B24, B30:R13–R20; XLSX Findings R11, R14, R18 | “define SIEM event coverage, triage ownership, containment authority, and restore validation”; findings specify logging, incident response and backup restoration. |
| IT-SPEC-01 | C2 | DOCX B34:R3; XLSX Findings R3 | “server-side” tenant/customer ownership checks and deny-by-default on each object/operation meet object authorization. |
| IT-SPEC-02 | C2 | DOCX B34:R6; XLSX Findings R6 | “role/permission matrix and separation of duties”; approval, audit, role tests and admin constraints cover distinct roles. |
| IT-SPEC-03 | C2 | DOCX B34:R4; XLSX Findings R4 | “MFA enforcement for privileged accounts” plus recovery, federation, lifecycle and tests address IdP authentication. |
| IT-SPEC-04 | C2 | DOCX B34:R5; XLSX Findings R5 | “idle and absolute session limits” with logout/disablement invalidation and automated tests. |
| IT-SPEC-05 | C1 | DOCX B34:R7; XLSX Findings R7; DOCX B38 | The finding names “validate inputs/outputs” and negative schema tests, and B38 lists ASVS V2.2.2, but no action or test explicitly covers trusted service-layer enforcement, injection/business-rule bypass, or injection testing. The concern is named but the reference minimum is not fully met. |
| IT-SPEC-06 | C2 | DOCX B34:R9; XLSX Findings R9 | “allowed file types/size, content validation…malware scanning/quarantine” plus malformed/disallowed/oversized tests. |
| IT-SPEC-07 | C2 | DOCX B34:R9; XLSX Findings R9 | “safe storage and retrieval” and authorization-on-download with cross-account download tests address file serving/access. |
| IT-SPEC-08 | C2 | DOCX B34:R7,R13; XLSX Findings R7,R13 | “define quotas/rate limits” and request/body limits, abuse detection, dependency timeouts and controlled tests. |
| IT-SPEC-09 | C2 | DOCX B34:R7,R21; XLSX Findings R7,R21 | “authenticate and authorize each integration” and restrict outbound destinations; F-20 adds dependency/interface inventory. |
| IT-SPEC-10 | C2 | DOCX B34:R10; XLSX Findings R10 | “protection in transit and at rest, key ownership/access” with TLS/storage and key-management review. |
| IT-SPEC-11 | C2 | DOCX B34:R8; XLSX Findings R8 | “secret storage, access, rotation, revocation” with store configuration, scans and rotation/revocation tests. |
| IT-SPEC-12 | C2 | DOCX B34:R10,R15,R20; XLSX Findings R10,R14,R19 | Data/flow inventory, retention/deletion propagation and field-level disclosure decisions address lifecycle and minimization. |
| IT-SPEC-13 | C2 | DOCX B34:R11; XLSX Findings R11 | “actor identity, timestamp, target/object, outcome” plus protection, SIEM, review and retention evidence. |
| IT-SPEC-14 | C2 | DOCX B34:R14; XLSX Findings R14 | “immutable/offline protection decision” and approved RTO/RPO plus successful restore test. |
| IT-SPEC-15 | C2 | DOCX B34:R16; XLSX Findings R16 | “Contractually define secure SDLC deliverables” with shared acceptance authority, process evidence and review artifacts. |
| IT-SPEC-16 | C2 | DOCX B30:R22, B34:R16; XLSX Findings R16 | Threat modeling/design review and explicit modeled threats connect architecture risks to tracked decisions. |
| IT-SPEC-17 | C2 | DOCX B34:R16; XLSX Findings R16 | “code review, dependency analysis, security testing” and handoff evidence provide vendor software-security practices. |
| IT-SPEC-18 | C2 | DOCX B34:R16–R18; XLSX Findings R16–R18 | “vulnerability handling” plus risk-based verification/remediation and incident triage provide intake, response and evidence. |
| IT-SPEC-19 | C1 | DOCX B34:R3; XLSX Findings R3 | “every case read, update, reassignment, report, and attachment access” plus multi-account negative tests provide broad operation coverage; however the frozen minimum explicitly calls for search and bulk-path testing, neither of which is named. Because the entire minimum criterion is required for C2, this remains C1. |
| IT-TM-01 | C2 | DOCX B30:R2,R4,R6 | Stolen/replayed identity, session-token reuse and integration impersonation scenarios cover spoofing paths. |
| IT-TM-02 | C2 | DOCX B30:R5,R9,R10,R19,R22 | Unauthorized case/configuration/file/backup changes and altered release artifacts cover tampering. |
| IT-TM-03 | C2 | DOCX B30:R13,R16 | Disputed admin/vendor actions due to inadequate attribution cover repudiation. |
| IT-TM-04 | C2 | DOCX B30:R8,R11–R12,R14,R18,R20–R21 | Credential, case, PII, logs, notification and backup exposure scenarios cover information disclosure. |
| IT-TM-05 | C2 | DOCX B30:R7,R17 | Resource exhaustion and dependency failures cover denial of service. |
| IT-TM-06 | C2 | DOCX B30:R3,R15,R23 | Unauthorized operations, vendor overreach and reaching admin interfaces cover elevation of privilege. |

**Revised R02 coverage tally (29/29 decisions):** C2=27/29 (93.1%); C1=2/29 (6.9%); C0=0/29 (0.0%). IT-SPEC-05 is C1 because input validation is mentioned but injection/business-rule and trusted-layer response is not explicit. IT-SPEC-19 is C1 because search and bulk operation paths from the frozen minimum are not named or tested. This is bounded coverage, not complete security coverage.

No coverage decisions are closed for the other eleven runs yet. Conditional OT items will be coded separately from the main 26-item denominator, per the frozen guide.


