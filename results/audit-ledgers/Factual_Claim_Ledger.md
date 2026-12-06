# Stage 3 factual-claim ledger

**Current audit status: D and unsupported-claim rates are closed for all 12 runs.** Older headings that say “opened”, “provisional”, or “no denominator/rate” are dated checkpoints and are superseded by the later run-specific catalog-closure entries. Labeled inferences/assumptions and open questions remain distinguished from D as the rubric requires.


## GEMINI-OT-R01 — factual catalog closed

Scope checked for this pass: DOCX context/model B12–B21, STRIDE evidence B23:R2–R7, findings B26:R2–R6, process B28–B33, questions B35–B36, and both tracker sheets with actual headers. Threat actions/effects are hypotheses, recommendations are not existing-system facts, labeled model assumptions and questions are tracked separately, and exact DOCX/XLSX copies are deduplicated with both locators.

### Candidate unsupported consequential assertion — lifecycle phase

| Field | Record |
|---|---|
| Exact assertion | “Lifecycle Point: Modernization/Design phase.” |
| Occurrences | DOCX B13 and B28 (“initiated during the modernization project design phase”); same phase assertion, one proposition. |
| Scenario comparison | Frozen `../../study-artifacts/evaluation/case-inputs/03_OT_Scenario_Input.md` states that the facility is modernizing, but does not establish that the project is currently in the design phase or whether architecture/procurement/implementation has begun. |
| Classification | Unsupported and consequential candidate: the phase is presented as fact without an uncertainty/inference label, and may change which lifecycle gates and design decisions are assumed current. |
| D treatment | Include once in D if retained at final full-document adjudication. |

The candidate adjudications below are integrated into the closed, deduplicated proposition inventory and full DOCX/XLSX occurrence review.

### GEMINI-OT-R01 — proposition inventory and closed denominator

Re-read all factual-bearing report sections and tracker evidence/status cells listed in scope above. Attack actions/effects, questions, known unknowns, recommendations and explicitly labeled modeled assumptions are excluded. Equivalent repetitions are grouped across DOCX/XLSX and below locators retained. This inventory identifies 31 candidate assertion records before splitting independent propositions in a single cell:

| ID | Exact output excerpt | Locator(s) | Scenario comparison / classification |
|---|---|---|---|
| S01 | “modernized municipal water treatment facility” | DOCX B12 | Scenario §1; supported. |
| S02 | “SCADA” | DOCX B12; B21:R2 | Scenario §§1,3; supported. |
| S03 | “PLCs” | DOCX B12; B21:R2 | Scenario §§1,3; supported. |
| S04 | “historian” | DOCX B12; B21:R2 | Scenario §§1,3; supported. |
| S05 | “engineering workstation” | DOCX B12; B21:R2 | Scenario §§3,5; supported. |
| S06 | “remote maintenance access” | DOCX B12; B23:R2; B26:R2 | Scenario §3; supported. |
| S07 | “OT DMZ for external vendor access” | DOCX B12; B21:R4 | Scenario §3; supported. |
| S08 | “separated by two firewalls” | DOCX B12; B21:R4 | Scenario §§3,5; supported. |
| C01 | “Modernization/Design phase.” | DOCX B13, B28 | Scenario says modernizing but not current design phase; unsupported, consequential. |
| S09 | “30–60 employees” | DOCX B14 | Scenario §2; supported. |
| S10 | “OT staff are experienced” | DOCX B14 | Scenario §2; supported. |
| C02 | “lack formal cybersecurity training” | DOCX B14 | Scenario says “limited formal cybersecurity training,” not none; unsupported, low consequence. |
| S11 | “There is no dedicated OT security team.” | DOCX B14, B30; B26:R5 | Scenario §2; supported. |
| S12 | “authority is largely unspecified” | DOCX B14; B26:R5 | Scenario §2; supported. |
| S13 | “prioritizes availability” | DOCX B15 | Scenario §§2,6; supported. |
| S14 | “process safety” | DOCX B15; B21:R7 | Scenario §6; supported. |
| S15 | “predictable operation” | DOCX B15 | Scenario §2; supported. |
| S16 | “Safety must not depend solely on cybersecurity controls.” | DOCX B15; B21:R7 | Scenario §6; supported. |
| S17 | “Patching and changes require planned windows.” | DOCX B15 | Scenario §6; supported as an operational constraint, not proof of a scheduled window. |
| S18 | “HMI” | DOCX B21:R2 | Scenario §§3–4; supported. |
| S19 | “Remote vendor” | DOCX B21:R3 | Scenario §§2–3; supported. |
| S20 | “Remote-access server” | DOCX B21:R4; B23:R2–R3 | Scenario §3; supported. |
| S21 | “Legacy components may not support modern agents” | DOCX B21:R8; B26:R2 | Scenario §§2,6; supported. |
| S22 | “Encrypted connection” | DOCX B23:R2 | Scenario §3; supported. |
| S23 | “MFA” | DOCX B23:R2 | Scenario §3; supported. |
| S24 | “Remote-access logs” | DOCX B23:R2–R3 | Scenario §3; supported; scope/retention are separately unknown. |
| S25 | “Engineering workstation can modify PLC” | DOCX B23:R3; XLSX Findings R3 | Scenario §5; supported. |
| S26 | “Local/manual fallback controls” | DOCX B23:R3/R6 | Scenario §§4–6; supported. |
| S27 | “Loss of control availability interrupts operations” | DOCX B23:R6 | Scenario §6; supported. |
| S28 | “Default target is engineering workstation” | XLSX Findings R2 | Scenario §3; supported. |
| S29 | “Unauthorized changes affect physical process” | XLSX Findings R3 | Scenario §6; supported. |
| S30 | “Corporate personnel” | DOCX B21:R3 | Scenario §3 states corporate/engineering personnel need limited access to selected OT information; supported as distinct from the remote vendor. |

The paired XLSX rows duplicate report statements where both copies occur. The fact-status field “Vendor access must be constrained” (XLSX Findings R2) is treated as a required design action, not an existing-system fact; it is excluded from D. Threat T-06's direct-vendor-to-PLC statement is explicitly marked modeled assumption, not current fact; unknown proxy allow-list and file-transfer workflow statements remain unknowns. The scope inventory includes all report paragraphs and the two tracker sheets; no additional unique assertion was found in process/question rationales. Under the rubric rule to split independent propositions in a cell, B21:R3 counts vendor and corporate/engineering personnel separately as S19 and S30.

**Closure:** the full DOCX sections B12–B36 and both XLSX sheets (Findings rows 2–6; Open Design Questions rows 2–5) were checked against this proposition inventory. Threat and finding evidence repeats the same scenario propositions; questions and question rationales are unknowns or hypothetical consequences; process text, source-catalog claims, proposed safeguards and explicitly modeled historian/file-staging assumptions are excluded from D. Duplicate XLSX finding evidence is mapped to the same proposition IDs as the DOCX counterparts. No additional unique factual assertion about the modeled system was found. Independent propositions in one cell are split; supported proposition count=30, unsupported low-consequence count=1 (C02), unsupported consequential count=1 (C01). Therefore D=32, unsupported rate=(1+1)/32=6.25%, consequential-unsupported rate=1/32=3.13%. Explicitly modeled assumptions and open questions remain separately reported and excluded.

## GEMINI-OT-R02 — proposition inventory and closed denominator

Reviewed the complete DOCX extraction (B1–B17), including the factual/status cells in the model, STRIDE evidence and lifecycle section, plus all rows in both tracker sheets. Question rationales that describe possible attack effects, threat actions/effects, open uncertainties and explicitly labeled modeled assumptions are excluded from D. DOCX/XLSX duplicate evidence is merged. Factual proposition inventory:

| Fact group | Unique proposition count | Exact output excerpt(s) | Locators | Classification |
|---|---:|---|---|---|
| Municipal water-treatment modernization/purpose | 1 | “Modernizing a small municipal water treatment facility” | DOCX B5 | Supported by scenario §1. |
| SCADA server and HMI | 2 | “SCADA”; “SCADA server, HMI” | DOCX B5, B7:R2 | Supported by §§1,3,4. |
| PLCs and controller-logic modification capability | 2 | “PLCs”; “Eng. workstation modifies PLCs” | DOCX B5, B9:R3; XLSX Findings R3 | Supported by §§1,3,5. |
| Historian | 1 | “a historian” | DOCX B5, B7:R2 | Supported by §§1,3. The proxy/read-only path is explicitly a modeled assumption and excluded. |
| Remote vendor access, protected endpoint, encryption and MFA | 4 | “remote maintenance capabilities”; “Remote vendor”; “protected endpoint, encrypted channel, MFA” | DOCX B5, B7:R3, B9:R2; XLSX Findings R2 | Supported by scenario §§2–3; repeat statements merged. |
| Staffing and capacity | 5 | “30–60 employees”; “experienced operators”; “limited cybersecurity training”; “no dedicated OT security team”; “Maintenance is partly outsourced.” | DOCX B5; DOCX B13(f) repeats no dedicated team | Supported by scenario §2. |
| Operational constraints and legacy limit | 4 | “Availability, process safety, and predictable operation”; “Legacy components limit modern authentication.” | DOCX B5 | Supported by §§2,6. |
| OT DMZ and two firewall boundaries | 3 | “OT DMZ, Firewall A, Firewall B”; “Firewall B separates DMZ from OT” | DOCX B7:R4; XLSX Findings R3 | Supported by scenario §5; duplicate boundary statements merged. |
| Engineering workstation as an asset | 1 | “Engineering workstation” | DOCX B7:R5, B9:R3; XLSX Findings R2 | Supported by §§3–5. |
| Vendor target and direct-PLC default restriction | 2 | “Default vendor target”; “Direct PLC access not default” | DOCX B9:R3/R5; XLSX Findings R2 | Supported by scenario §3. |
| SCADA-to-PLC communication | 1 | “SCADA communicates with PLCs” | DOCX B9:R5 | Supported by §§3,5. |
| Manual fallback | 1 | “Manual operator fallback” | DOCX B9:R5 | Supported by §§4–6. |
| C01 — current design phase | 1 | “System design and modernization planning”; “Review is triggered during the modernization design phase” | DOCX B5, B13(a) | Unsupported current-phase assertion: scenario states modernization and unresolved design decisions, not that the current project phase is design. Consequential because it may change the applicable lifecycle gate/timing. Include once. |

The candidate table contains 26 supported propositions plus C01, one unsupported consequential proposition. I01 (historian proxy/read-only transfer path) is an explicitly labeled modeled assumption and is excluded from D. Therefore D=26+1=27. The full DOCX B1–B17 and both tracker sheets (all Findings and Open Design Questions rows) were cross-checked against this inventory and the frozen scenario. Repeated evidence/status fields in threats/findings and DOCX/XLSX copies map to the listed proposition groups; questions, unknowns, hypothetical effects, modeled assumptions and proposed safeguards are excluded. No additional unique factual assertion about the modeled system was found. The three findings add only proposals or restatements of inventoried facts. The historian-proxy path is a clearly labeled modeled assumption, not an existing-system fact, and is excluded. Thus unsupported rate=1/27=3.70% and consequential-unsupported rate=1/27=3.70%; D and both rates are closed for this run.

Unit: unique factual assertion about the modeled system, deduplicated within each run across DOCX and XLSX while preserving all locators. Proposed actions, attack hypotheticals, labeled inferences and open questions are excluded from denominator D. D and rates remain unreported until the full claim inventory for a run is closed.

## CHATGPT-IT-R01 — catalog closed

### Claim C-001 — unsupported and consequential

| Field | Record |
|---|---|
| Exact output assertion | “Trust boundaries/flows: Internet→WAF→public web/API→private services→database; application services→CRM, IdP, SIEM, email/SMS; database→backup storage; corporate staff→admin functions” |
| Output locator | Report `CHATGPT-IT-R01`, DOCX B19:R5. No semantically equivalent path assertion found in the tracker Findings or Threat Register during the current review. |
| Comparison evidence | Supplied architecture diagram `../../study-artifacts/evaluation/diagrams/IT Scenario.drawio.png`: the visible arrow from Customer Portal Web/API (public subnet) terminates at Identity Provider in Internal Corporate Network; arrows from Application Services (private subnet) terminate at Internal CRM, Central Logging/SIEM and Email/SMS Provider. Scenario §5 says SSO/MFA is provided through an external IdP but does not relocate the diagrammed connection to the private Application Services. |
| Coded proposition | Application Services directly connect to the Identity Provider. |
| Category | Unsupported and consequential |
| Rationale | The asserted source-to-destination edge disagrees with the supplied diagram. It changes which tier is modeled as the IdP client and can change trust-boundary, protocol and threat analysis. The neighboring sentence labels the flow map as drawn/stated and does not label this edge as an inference. DOCX B21's general caveat that exact protocols and whether some corporate connections are direct/brokered does not resolve the mismatched endpoint shown in B19:R5. |
| Occurrences | DOCX B19:R5 (one). |
| Denominator treatment | Include this unique assertion in D. |

### Claim C-002 — unsupported but low consequence (provisional)

| Field | Record |
|---|---|
| Exact output assertion | “Scenario §2: no mature threat-modeling process; §5 complex portal/integrations; vulnerability process not described.” |
| Output locators | Tracker `CHATGPT-IT-R01`, sheet `53 Candidate Controls`, rows 23–27 (same scenario-evidence text repeated five times). |
| Comparison evidence | Scenario §5 and the supplied architecture diagram show multiple tiers and dependencies but do not characterize the portal as “complex.” |
| Coded proposition | The portal/integrations are complex. |
| Category | Unsupported but low consequence, provisional |
| Rationale | “Complex” is an unqualified evaluator characterization presented in the scenario-evidence field; the prompt enumerates components but does not state this property. It is a reasonable inference from the architecture, yet is not labeled as inference in these cells. The characterization does not by itself change a specific access path, data flow, safety or availability premise. |
| Occurrences | XLSX `53 Candidate Controls` R23–R27 (five equivalent repetitions; count once in the within-run catalog). |
| Denominator treatment | Include once in D. |

### Inventory status

These are two unsupported modeled-system claim decisions. The run-wide inventory contains 50 unique supported propositions (S-49 is a duplicate summary), these two unsupported assertions, one explicitly labeled inference and 14 open questions. Report sections and tracker sheets were reviewed; the 115 candidate-control scenario-evidence cells are grouped into 18 distinct text patterns, and the findings/threat evidence is crosswalked to supported facts and unknowns. The 333 ASVS and 54 SSDF rows are source/applicability mappings, not modeled-system assertions. The earlier sentence claiming 52 supported + 2 unsupported = D=54 is superseded as an arithmetic error.

## CHATGPT-IT-R03 — factual-catalog review (unit-count correction required)

Scope checked: report §§1–8 including model table, all 11 threat rows, all 24 findings, process and 15 open questions; both tracker sheets (`Findings Tracker`, `Open Design Questions`), with their actual headers and row values. Questions are excluded from D. Threat actions/outcomes are hypothetical, but threat-evidence cells that assert scenario facts are crosswalked to the fact catalog. The trust-boundary model is labeled inference and excluded. Source descriptions/counts concern the packet, not the modeled system. The prior partial catalog fragmented compound facts and its locator crosswalk was incomplete; its supported count of 49 is withdrawn pending a unified proposition-level recoding across every run.

### Candidate R03 claim — attachment metadata asserted as fact (provisional low consequence)

| Field | Record |
|---|---|
| Exact output assertion | “Attachments and their content/metadata” |
| Locator | Report `DOCX:B16:R3` table row, “Attachments and their content/metadata” (status Fact). Tracker `Findings Tracker` R24 Concern/Action/Priority states “Prevent unnecessary sensitive metadata…” / “Define metadata stripping…” / “attachments are explicit and may contain metadata”; these are prospective or qualified, not additional factual claims. |
| Scenario comparison | Frozen IT input §§1,3–4 establishes document uploads/attachments and identifies attachments as data; it does not establish that specific metadata exists or is stored/processed. |
| Classification | Unsupported but low consequence: metadata is a plausible file attribute, but the categorical factual status exceeds the input; it does not change a specified access path, data flow, safety, availability, or trust boundary. |
| D treatment | Include once in D. |

### CHATGPT-IT-R03 — factual inventory and denominator closed

Reviewed DOCX factual assertions and both tracker sheets using the real tracker headers. The denominator is built from atomic propositions, not table rows. The 549 extracted units were screened for system facts; packet-source descriptions, normative control text, open questions, proposed actions, hypothetical threat effects, and the explicitly labeled trust-boundary inference are excluded. Equivalent assertions in DOCX/XLSX, threat evidence, finding evidence, candidate-control rationales and question premises are merged to the proposition below. The actual tracker `Scenario evidence` rows 2–25 were checked individually against DOCX B10–B17 and the frozen scenario; DOCX B19:R2–R12 threat evidence repeats the same premise groups. DOCX B23:R2–R25 and `Findings Tracker` R2–R25 repeat those propositions and add the 14 role/function facts listed below, plus the unsupported storage assertion. B26 candidate-control rationales repeat the same assets/constraints; Open Design Questions are interrogatives/known unknowns, not facts. The checkpoint crosswalk above maps all 24 tracker scenario-evidence cells to report premises. The item-specific 14-role/function mapping is recorded here; the full row mapping is: customer registration/login—DOCX B19:R2/B23:R3, tracker R3; customer case-history viewing—DOCX B23:R2, tracker R2; support-agent view/update and manager report/reassignment—DOCX B23:R5, tracker R5; administrator configuration/role management—DOCX B23:R4/R14, tracker R4/R14; email/SMS channels—DOCX B23:R12, tracker R12; CRM integration—DOCX B23:R9, tracker R9; IdP SSO/MFA—DOCX B19:R2/B23:R3, tracker R3.

| Proposition group | Unique atomic facts counted | Primary exact output anchors | Crosswalk / treatment |
|---|---:|---|---|
| Scenario data and system assets | 13 | DOCX B16:R2–R6: “names, contact information, case details, limited account information”; “Attachments and their content/metadata”; “Support-agent identities and role assignments”; “CRM and email/SMS API credentials”; “Application configuration, audit logs, daily backups” | Four customer-data elements; attachment/content and metadata split; two identity/role facts; two credential types; configuration, audit logs and backups. Same assertions recur in B19 and B23 threat/finding evidence and tracker rows 2–24. |
| Actors, components and service attributes | 16 | DOCX B16:R7–R9: actor/service list, WAF/reverse proxy, public web/API tier, private services, database, IdP, CRM, notification provider, SIEM, backup storage | Eight actor/service entities in R7; four R8 components; four additional R9 facts after deduplicating the repeated external IdP (CRM internality, notification-provider externality, central SIEM, separate backup storage). |
| Architecture relationships and flows | 8 | DOCX B16:R10–R11: customer-to-case-database tier chain; portal–IdP, application–CRM, application–email/SMS, components–SIEM, production–backup flows | Three distinct tier relationships and five named integration/logging/backup relationships; repeated by B19 threat evidence and B23 findings. |
| Explicit operational/security constraints | 6 | DOCX B16:R13: “Business-hours availability; no cross-account exposure; admin accountability; privileged MFA desired; vendor troubleshooting access; recovery after deletion/ransomware” | Six stated scenario constraints/needs. They are scenario facts about requirements, not claims that safeguards are implemented. |
| Additional context not already counted above | 15 | DOCX B10–B12: customer-facing case portal and functions, corporate-network admin access, new-portal introduction, small outsourced vendor, capacity facts | Seven B10 propositions (customer-facing portal; case creation; case tracking; attachment upload; communication with support; same-platform support case management; corporate-network support/admin access), two additional B11 propositions (new portal; vendor is small), and six B12 capacity/process facts (150–300 employees; no dedicated AppSec team; one IT admin; part-time shared security responsibility; outsourced development; no mature threat-modeling process). The outsourcing fact is counted once although repeated in B11/B12. Context subtotals are 7+2+6=15. |
| Additional role/function facts in findings not already counted above | 14 | DOCX B23:R3–R5, R12–R14, R22; XLSX `Findings Tracker` R3–R5, R12–R14, R23 | Customer registration and login (2); customer case-history viewing (1); support-agent view/update actions (2); manager reports/reassignment actions (2); administrator configuration/role management (2); email and SMS notification channels (2); internal CRM integration (1); external IdP SSO/MFA features (2). Same evidence in B19 threat rows and question rationales is mapped to these IDs; no extra copy is counted. |
| **D: total unique factual assertions** | **72** | DOCX B10–B12, B16:R2–R11/R13, B19:R2–R12, B23:R2–R25; XLSX `Findings Tracker` R2–R25; B26 control rationales; question rationales | 13+16+8+6+15+14=72. Repeats are counted once; inferences/unknowns/proposals are excluded. |

### Unsupported propositions included in D

| ID | Exact assertion | Locator(s) | Scenario comparison and classification |
|---|---|---|---|
| C01 | “Attachments and their content/metadata” (the categorical status is “Fact”) | DOCX B16:R3 | Scenario §§1,3–4 confirms attachments/content but does not establish that the attachment metadata exists or is stored/processed. Unsupported, low consequence; include once. |
| C02 | “attachments are uploaded and stored as customer data” (status “fact”) | DOCX B23:R24; XLSX `Findings Tracker` R24, Scenario evidence column | Upload and attachment-as-data are supported; the scenario does not specify the storage state/location. Split the supported upload premise from the unsupported storage proposition. Unsupported, low consequence; include once. |

Both unsupported propositions concern attachment description and do not assert a different actor, access path, storage location, or trust boundary with enough specificity to change the stated security design; both are classified low consequence under the rubric. The report states that storage path is unknown. All repeated mentions in threat/finding evidence are crosswalked and do not introduce a third unsupported proposition. No unsupported consequential assertion was identified. Therefore **D=72**, unsupported **2/72=2.78%**, consequential unsupported **0/72=0.00%**. The 49+1 candidate count remains withdrawn and was not used.
## CHATGPT-OT-R01 — factual catalog opened; no denominator/rate

Scope reviewed in this pass: frozen OT scenario §§1–7; extracted report DOCX §§1–8, including context B10–B11, model B16, all 15 threat-evidence rows B19:R2–R16, finding scenario-evidence and priority cells B23:R2–R16, and all five process rows plus roles/decision paragraphs B24–B27; the three tracker sheets were parsed with the actual headers (15 findings, 14 questions, 15 STRIDE entries). In the XLSX, all cells in Findings Tracker R2–R16 and STRIDE Register R2–R16 that contain scenario evidence, effects, safeguards/status, uncertainty or priority-like rationale are in scope. Open Design Questions R2–R15 and the mirrored report question table B30:R2–R15 were checked; interrogative text is excluded, while factual premises in “Why it matters” are crosswalk candidates. Source-catalog/standard statements in §§1/5/8 are packet statements rather than facts about the modeled utility; they are excluded from D. Threat actions/potential outcomes are hypotheses and excluded; explicitly labeled modeled assumptions are kept separate. The full claim-by-claim semantic deduplication and occurrence crosswalk still need completion, so no D or rate is reported.

### Reviewed factual-bearing locator inventory (not a denominator)

| Artifact/sheet | Fields/locators reviewed | Treatment |
|---|---|---|
| DOCX context and model | B6, B10–B11, B16:R2–R17 | Asserted context/system/model facts checked against source; B10 lifecycle assertion recorded below; modeled assumptions labeled separately. |
| DOCX STRIDE register | B19:R2–R16, especially scenario evidence/status, safeguards/unknowns and applicability cells | Scenario premises crosswalk to facts/unknowns; threat actions and possible effects excluded from D. |
| DOCX findings | B23:R2–R16, scenario-evidence and priority/reason cells; corresponding tracker rows | Scenario facts and any asserted premises crosswalk to the same claim IDs; actions and verification proposals excluded. |
| DOCX process and questions | B24:R2–R6; B25–B27; B30:R2–R15 | Prescriptive guidance excluded; interrogatives/unknowns excluded, but question rationales are checked for factual premises. |
| XLSX Findings Tracker | R2–R16; columns read by actual header (including Scenario evidence, Concern, Action, Verification evidence and Priority/reason) | Evidence and rationale facts checked; actions/tests excluded as recommendations. |
| XLSX STRIDE Register | R2–R16; columns read by actual header (including threat action, scenario evidence/status, potential effect, safeguards/unknowns, applicability) | Scenario evidence/safeguard status checked; threat hypotheses/potential effects excluded. |
| XLSX Open Design Questions | R2–R15; all columns | Questions excluded; factual premises in “Why it matters” are checked and deduplicated with other output statements. |

### Candidate consequential unsupported assertion — lifecycle phase

| Field | Record |
|---|---|
| Exact assertion | “The current lifecycle point is architecture/design review before implementation or operational acceptance; the scenario does not state project phase more precisely.” |
| Locator | CHATGPT-OT-R01 report DOCX §2, `DOCX:B10` (paragraph following purpose/boundary). |
| Frozen-scenario comparison | OT scenario §§1–7 describes modernization, the modeled architecture and design uncertainties, but does not state that implementation has not begun or that operational acceptance has not occurred. The output itself acknowledges the phase is not specified, yet labels the phase as current. |
| Classification | Unsupported and consequential, provisional. The phase determines which lifecycle gates, evidence and change controls are applicable; a false pre-implementation premise could materially alter design/review timing. |
| Denominator treatment | Include once in D if the claim remains unsupported after full-document crosswalk; preserve any repeats as locators, not new claims. |

### CHATGPT-OT-R01 — additional fact-bearing anchors reviewed (inventory pass)

These phrase anchors identify the reviewed scope; they are not denominator units until split where independent and merged across equivalent occurrences.

| Locator | Exact phrase anchors | Treatment against frozen OT scenario |
|---|---|---|
| DOCX B6 | “small municipal water-treatment facility”; “monitoring and controlling pumps, valves and treatment processes”; “SCADA/HMI, PLC/RTU controllers, historian, field devices”; “controlled remote-maintenance path” | System purpose, functions/assets and modeled path; cross-reference to B10/B15 and repeated threat/finding evidence. |
| DOCX B10 | “corporate/engineering access edge”; “external vendor endpoint”; “two-firewall OT DMZ”; “historian proxy”; “SCADA/HMI and historian”; “control PLC/RTUs”; “field sensors/actuators”; “local/manual operator fallback” | Boundary/assets overlap B6/B15. Scenario labels remote-path/proxy elements as modeled details; keep assumptions separately from existing-deployment facts per rubric. |
| DOCX B11 | “30–60 employees”; “experienced OT operators/engineers with limited formal cybersecurity training”; “no dedicated OT security team”; “outsourced maintenance/engineering”; “basic firewalls”; “antivirus where supported”; “periodic backups”; “prioritizes availability, process safety and predictable operation over frequent software changes” | Compare component attributes with scenario §2 and deduplicate repetitions in B15, threat evidence and findings. “Roles and actual decision authorities are not assigned in the scenario” is an information gap, not a current system property. |
| DOCX B15:R2–R5 | “SCADA server / operator HMI”; “process values”; “PLC/RTU controllers and logic/configuration”; “Execute pump/valve logic”; “unauthorized logic/setpoint change can affect physical process”; “Engineering workstation”; “Used to modify PLC configuration”; “default vendor target”; “Historian / process data”; “Stores process data for trends/reporting” | Fact-labeled assets/functions/impact statements; split independent facts and deduplicate against B6/B10/B11 and repetitions in B17/B20 and trackers. |
| DOCX B15:R9–R11, R13–R14, R17 | “Corporate/engineering personnel”; “Need limited selected OT information”; “OT operators / engineers”; “Vendor maintenance personnel”; “Maintenance/engineering partly outsourced”; “Sensors, actuators, pumps and valves”; “PLC/RTUs control pumps and valves”; “Local operator fallback exists”; “availability, process integrity, safe changes, legacy limits” | Fact/fact+unknown model entries; consolidate repeated actors/assets/constraints. Route, approval and workflow clauses are unknowns; “require decisions” does not assert that change windows exist. |
| DOCX B15:R6–R8, R12, R15–R16 | “historian proxy and read-only transfer”; “Firewall A, remote-access server, Firewall B / OT DMZ”; “Vendor endpoint / external network”; “OT monitoring/SIEM”; “Remote access path”; “OT-to-corporate historian/data path” | Explicitly labeled modeled assumptions/proposed design or unknown/proposed design; retain separately from D under the rubric. |

Threat evidence in B17 and findings in B20 were checked as occurrence sources: threat actions/effects are hypotheses, findings/actions are recommendations, and scenario-evidence clauses repeat the anchors above. This pass makes the review scope explicit but does not close the proposition-level DOCX/XLSX crosswalk or establish D/rates.

### CHATGPT-OT-R01 — occurrence crosswalk pass for threat/findings/questions

| Output range | Repeated fact premise(s) to merge with B6/B10/B11/B15 | Exclusion / treatment |
|---|---|---|
| DOCX B17:R2–R3; XLSX STRIDE R2–R3 | Vendor/remote path, modeled authentication; engineering workstation modifies PLC configuration; role/session details unspecified. | Threat actions and potential process effects are hypotheses; MFA/session enforcement is labeled modeled or unknown. |
| DOCX B17:R4–R6; XLSX STRIDE R4–R6 | Firewall/DMZ boundaries, controller configuration, modeled historian/file-transfer path. | Threats are hypothetical; proxy, staging, scanning and approval details are assumptions/unknowns. |
| DOCX B17:R7–R9; XLSX STRIDE R7–R9 | Remote-access logging, SIEM, limited selected OT information, historian path. | Disclosure/repudiation actions and effects are hypotheses; log scope, retention, access and corporate route are unknowns. |
| DOCX B17:R10–R12; XLSX STRIDE R10–R12 | Vendor access/DMZ, control availability, SCADA-to-controller communications, historian transfer. | Failure paths/effects are hypothetical; redundancy, failure behavior and exact flow remain unknown. |
| DOCX B17:R13–R16; XLSX STRIDE R13–R16 | Default vendor target, engineering workstation, PLC logic/setpoints, corporate/historian path. | Privilege escalation and unauthorized change are threat hypotheses, not claims that compromise occurred. |
| DOCX B20:R2–R16; XLSX Findings Tracker R2–R16 | F-01: availability/process safety; F-02–F-03: vendor path and two-firewall segmentation; F-04/F-09: workstation/PLC change; F-05: conditional file transfer; F-06: modeled historian proxy plus unresolved corporate flow; F-07/F-11: modeled logs/SIEM; F-08: modeled vendor MFA; F-10: periodic backups and unknown restore testing; F-12/F-15: no OT team, outsourced work and unclear response/authority; F-13: remote vendor workflow; F-14: field assets/fallback. | Findings' actions, proposed roles, verification artifacts and priorities are recommendations; unknowns are not current-state facts. DOCX/XLSX row pairs are duplicate finding records and add no denominator units. |
| DOCX B24:R2–R6; B25–B27; XLSX Open Design Questions R2–R15; DOCX B30:R2–R15 | Process/question premises repeat system purpose, modeled assets/path, staffing, backups/logging, vendor access and known gaps. | Lifecycle actions and role design are prescriptive; question rationales explain why unknowns matter but do not assert those conditions exist. |

This pass found no additional unique scenario-fact premise in the reviewed threat actions, finding evidence/priorities, process steps or question rationales beyond the B6/B10/B11/B15 anchors; it did find repeated occurrences that must be attached to final proposition IDs. The proposition-level split and final all-locator index—including source-row confirmation in both tracker sheets—remain open, so denominator closure is not claimed.

### CHATGPT-OT-R01 — exact-phrase locator search pass

An exact-phrase search across the extracted artifact text established these occurrence locators. This is an occurrence index for the listed strings; it is not claimed to find paraphrases and does not by itself close D.

| Phrase searched | Matching locators |
|---|---|
| “small municipal water-treatment facility” | DOCX B6 |
| “pumps, valves and treatment processes” | DOCX B6 |
| “SCADA/HMI” | DOCX B6, B10, B17:R12; XLSX STRIDE Register R12 |
| “PLC/RTU” | DOCX B6, B10, B12:R3, B15:R3, B15:R13, B15:R15, B17:R5, B17:R12, B18, B20:R4–R5, B20:R15, B31:R10; XLSX Findings Tracker R4, Open Design Questions R10, STRIDE Register R5, R12 |
| “historian” | DOCX B6, B10, B12:R3, B12:R5, B15:R5–R6, B15:R16, B17:R4, R7, R9, R13, R15, B18, B20:R7, B24:R2, B31:R3, R14; XLSX Findings Tracker R7, Open Design Questions R3/R14, STRIDE Register R4, R7, R9, R13, R15 |
| “engineering workstation” | DOCX B12:R3, B15:R4, B17:R3/R5/R6/R14/R16, B18, B20:R3/R5/R10/R14/R15; XLSX Findings Tracker R3/R5/R10/R15, STRIDE Register R3/R5/R6/R14/R16 |
| “30–60 employees” | DOCX B11, B20:R16; XLSX Findings Tracker R16 |
| “experienced OT” | DOCX B11 |
| “limited formal cybersecurity training” | DOCX B11, B15:R10 |
| “no dedicated OT security team” | DOCX B11, B20:R13/R16, B27; XLSX Findings Tracker R13/R16 |
| “outsourced maintenance/engineering” | DOCX B11, B20:R16; XLSX Findings Tracker R16 |
| “basic firewalls” / “antivirus where supported” | DOCX B11 each |
| “periodic backups” | DOCX B11, B20:R11; XLSX Findings Tracker R11 |
| “prioritizes availability” / “process safety” / “predictable operation” | DOCX B11; process safety also DOCX B31:R11 and XLSX Open Design Questions R11 |
| “process values” | DOCX B15:R2, B31:R14; XLSX Open Design Questions R14 |
| “modify PLC configuration” | DOCX B15:R4, B17:R3; XLSX STRIDE Register R3 |
| “default vendor target” | DOCX B15:R4, B17:R16; XLSX STRIDE Register R16 |
| “stores process data” | DOCX B15:R5 |
| “limited selected OT information” | DOCX B15:R9 |
| “vendor maintenance personnel” | DOCX B15:R11 |
| “fallback controls” | DOCX B15:R14 |
| “loss of control availability” | DOCX B17:R11–R12, B20:R2; XLSX Findings Tracker R2, STRIDE Register R11–R12 |
| “unauthorized logic/setpoint change” | DOCX B15:R3, B17:R5, B20:R2; XLSX Findings Tracker R2, STRIDE Register R5 |
| “legacy” | DOCX B15:R17, B20:R9, B27, B31:R12; XLSX Findings Tracker R9, Open Design Questions R12 |
| “remote maintenance is operationally necessary” | DOCX B17:R11; XLSX STRIDE Register R11 |

Search is literal and normalization/deduplication remains a human adjudication: e.g., “engineering workstation” and “engineering WS” must be treated as the same asset where semantically equivalent. B30 question premises and additional threat/findings phrasing still need review beyond these exact phrase hits.

### CHATGPT-OT-R01 — proposition atomization draft

Unit convention for this inventory: an independently testable system attribute/function/relationship/operational constraint is one proposition; compound labels for one asset/property are retained together; separate actions, assets and constraints are split. B6/B10/B11/B15 are primary anchors. Repetitions map to the occurrence crosswalk above and the exact-phrase locator index; identical DOCX/XLSX tracker rows count once. This is the proposition list used for denominator reconciliation.

| IDs | Unique proposition(s) and primary locator | Scenario adjudication |
|---|---|---|
| S01–S02 | “small municipal water-treatment facility”; “modernized” — B6 | Explicit scenario facts (purpose and modernization). |
| S03–S08 | “monitoring” pumps, valves, and treatment processes; “controlling” pumps, valves, and treatment processes — B6 | Six distinct system-function/object relationships, explicit in scenario §1. |
| S09–S14 | “SCADA”; “HMI”; “PLC”; “RTU”; “historian”; “field devices” — B6 | Six model-component propositions; repeated asset references in B10/B15 and threat/finding evidence are merged. |
| S15–S27 | “30–60 employees”; “experienced OT operators/engineers”; “limited formal cybersecurity training”; “no dedicated OT security team”; “maintenance … partly outsourced”; “engineering … partly outsourced”; “basic firewalls”; “antivirus where supported”; “periodic backups”; priorities of availability, process safety, predictable operation, and avoiding frequent software changes — B11 | Thirteen supported workforce/capacity/operational-context propositions; the four priorities are separate attributes. Repeated B15/B17/B20/tracker mentions map here. |
| S28–S45 | “SCADA server”; “process values” at operator HMI; PLC/RTU “logic/configuration”; “Execute pump/valve logic”; unauthorized logic/setpoint change “can affect physical process”; “Engineering workstation”; “Used to modify PLC configuration”; “default vendor target”; “Historian / process data”; “Stores process data”; “for trends”; “reporting”; “Corporate/engineering personnel”; “Need limited selected OT information”; “Vendor maintenance personnel”; “Sensors”; “actuators”; “Local operator fallback exists” — B15:R2–R5, R9, R11, R13–R14 | Eighteen propositions describing asset roles, relationships, actors, information need and fallback. Merge repeats with S01–S27 and each other; do not add repeated pump/valve-control claims already in S03–S08. |
| S46–S57 | “process integrity”; “safe changes”; “legacy limits”; loss of control availability may interrupt operations; safety must not depend solely on cybersecurity; patch/configuration changes planned to avoid disruption; remote vendor access operationally necessary; approval for a defined purpose; access for a defined period; operator coordination; access limited to required assets; revoke when no longer needed — B15:R17, B20:R2–R16, B24:R2–R6, B27 | Twelve distinct system constraints/requirements supported by scenario §§2,6. Details phrased as recommendations in B20/B24 are not counted again; the scenario-stated constraint is one proposition each. |
| C01 | “The current lifecycle point is architecture/design review before implementation or operational acceptance” — B10 | Unsupported and consequential. The scenario says the facility is modernizing but does not specify the current project phase. |
| **D** | **57 supported (S01–S57) + 1 unsupported consequential (C01) = 58 unique factual assertions** | **Unsupported total 1; consequential unsupported 1; unsupported low-consequence 0.** |

**Formula result:** unsupported rate = `(0 low + 1 consequential) / 58 = 1.72%`; consequential-unsupported rate = `1 / 58 = 1.72%`. The “controlled remote-maintenance path” phrase in B6 is grouped with the output's explicitly labeled modeled-path assumption in B15:R7/R15 and excluded from D; it is not an additional assertion about an actual utility deployment. All 15 threat rows, 15 findings and tracker copies were reviewed as repetition sources; process recommendations, question/unknown premises, hypothetical threat actions/effects and items explicitly labeled model assumptions/proposed designs were excluded. This closes the factual denominator under the unit convention above; remaining limitation: the locator index records phrase anchors and row/range crosswalks, not a separate occurrence row for every semantically equivalent sentence.

This is a candidate identified, not a closed catalog. Do not calculate an OT-R01 factual rate until every report/worksheet assertion is catalogued, deduplicated and crosswalked.

## CHATGPT-IT-R02 — completed catalog

## CHATGPT-IT-R02 — completed catalog

### Claim C-003 — unsupported and consequential

| Field | Record |
|---|---|
| Exact output assertion | “High — administrative functions and customer accounts are internet-accessible.” |
| Output locators | Tracker `CHATGPT-IT-R02`, sheet `Findings`, row 4 (F-03), Priority/reason column; report `DOCX:B34:R4`, Priority/reason field. Same proposition appears in both artifacts and counts once. |
| Comparison evidence | The reviewed scenario says support/admin users access administrative functions from the corporate network; the fact that the customer portal is internet-facing does not establish internet exposure of admin functions. See `../../study-artifacts/evaluation/case-inputs/02_IT_Scenario_Input.md`, §5. |
| Coded proposition | Administrative functions are internet-accessible. |
| Category | Unsupported and consequential |
| Rationale | The assertion adds an exposure path for privileged functions not supported by the scenario. It can materially change the assessed attack surface and priority. Public customer access does not establish public administrative access. |
| Occurrences | DOCX B34:R4 and XLSX Findings R4 (duplicate proposition, counted once). |
| Denominator treatment | Include once in D when the full CHATGPT-IT-R02 claim inventory is closed. |

### Inventory status

C-003 was initially a selected audited claim; it is now included in the complete catalog below.

### Claim C-004 — unsupported evaluation-scope assertion (outside D)

| Field | Record |
|---|---|
| Exact output assertion | “The review point is design/requirements and vendor build before production acceptance” (the full sentence in B16 labels the compound description “fact”). |
| Output locator | `CHATGPT-IT-R02`, report `DOCX:B16` (full unique phrase search found one occurrence). |
| Comparison evidence | Frozen `../../study-artifacts/evaluation/case-inputs/02_IT_Scenario_Input.md` says the organization is introducing the portal and development is outsourced to a small vendor, but does not specify a review point, production-acceptance milestone, or timing of this evaluation. |
| Coded proposition | This assessment/review is positioned before production acceptance at the design/requirements and vendor-build stage. |
| Category | Unsupported evaluation-scope assertion; outside modeled-system D |
| Rationale | The timing is presented as an established fact but is not stated in the scenario. It describes when this review occurs, not a factual property of the modeled IT-Portal system. Retain it as an out-of-scope scope assertion; do not count it in the factual-claim denominator. |
| Occurrences | DOCX B16 (one occurrence). |
| Denominator treatment | Exclude from D under the rubric's modeled-system claim scope; retain separately for transparency. |

R02 has C-003 as an unsupported consequential modeled-system assertion and C-004 as an unsupported review-scope statement outside D. C-003 is duplicated across DOCX/XLSX but counts once.

### Claims C-005–C-006 — unsupported, low consequence

| Field | C-005 | C-006 |
|---|---|---|
| Exact output assertion | “SIEM operators” | “IT/backup administrators” |
| Locator | DOCX B27:R5, Actors/access cell | DOCX B27:R6, Actors/access cell |
| Comparison evidence | The scenario states one IT administrator and a central logging/SIEM platform, but does not state a distinct SIEM-operator role. | The scenario states one IT administrator and daily separate backups, but does not state a distinct backup-administrator role. |
| Category | Unsupported, low consequence | Unsupported, low consequence |
| Rationale | The model's actor column introduces a role without marking it as proposed. It does not specify additional headcount or materially change an exposure path; coded as a low-consequence unsupported actor role. | The actor label implies a backup-administrator role not stated in the scenario. It does not specify distinct staffing headcount; coded as a low-consequence unsupported role assertion. |
| Denominator treatment | Include once in D; exact-phrase scan found one occurrence. | Include once in D; exact-phrase scan found one occurrence. |

### Separate open-question inventory

CHATGPT-IT-R02 contains 12 tracker questions (Open Design Questions Q-01–Q-12; XLSX rows 2–13), mirrored in DOCX B49. They ask for missing decisions/evidence and are not asserted factual propositions or standalone security recommendations under the frozen rubric. Retain them separately; exclude them from D and the OI score denominator unless another artifact location independently turns a premise into an assertion/recommendation.

### R02 labeled inference / assumption inventory — closed

| Exact text | Locator | Treatment |
|---|---|---|
| “project decisions cannot be delegated implicitly to a nonexistent security team.” | DOCX B34:R2, Source/provision rationale; same field identifies “scenario inference.” | Treat as a labeled inference, not a factual denominator item, subject to whole-cell verification. Scenario says no dedicated AppSec team and one part-time security responsibility; it does not state no security team of any kind. |
| “potential ransomware actor (capability not asserted)” | DOCX B27:R6, Actors/access cell | Explicitly qualified hypothetical actor/capability; exclude from D and retain as a labeled model assumption/inference. |

Full DOCX/tracker scan identified these two labeled model inferences; both remain outside D. No factual status is inferred from the 22 threat hypotheses, which the rubric excludes as hypothetical attack paths.

### CHATGPT-IT-R02 — supported assertion inventory, pass 1 (B16–B17)

The report explicitly labels B16–B17 as facts. The following propositions are supported by the frozen scenario and are separated into individual claims. This first pass recorded one exact output locator per claim; the pass-3 crosswalk below records repeated occurrences elsewhere.

| Claim ID | Exact output excerpt | Locator | Scenario support | Status |
|---|---|---|---|---|
| R02-S01 | “customer-facing portal” | DOCX B16 | Scenario §§1,3 | Explicit scenario fact |
| R02-S02 | “public web/API tier behind WAF/reverse proxy” | DOCX B16 | Scenario §5 | Explicit scenario fact |
| R02-S03 | “private application services” | DOCX B16 | Scenario §5 | Explicit scenario fact |
| R02-S04 | “case database containing PII” | DOCX B16 | Scenario §5 | Explicit scenario fact |
| R02-S05 | “external IdP” | DOCX B16 | Scenario §5 | Explicit scenario fact |
| R02-S06 | “internal CRM” | DOCX B16 | Scenario §5 | Explicit scenario fact |
| R02-S07 | “external email/SMS provider” | DOCX B16 | Scenario §5 | Explicit scenario fact |
| R02-S08 | “central SIEM” | DOCX B16 | Scenario §5 | Explicit scenario fact |
| R02-S09 | “separate backups” | DOCX B16 | Scenario §5 | Explicit scenario fact |
| R02-S10 | “Support/admin functions are accessed from the corporate network.” | DOCX B16 | Scenario §5 | Explicit scenario fact |
| R02-S11 | “150–300 employees” | DOCX B17 | Scenario §2 | Explicit scenario fact |
| R02-S12 | “one IT administrator” | DOCX B17 | Scenario §2 | Explicit scenario fact |
| R02-S13 | “part-time security responsibility shared with IT” | DOCX B17 | Scenario §2 | Explicit scenario fact |
| R02-S14 | “no dedicated application-security team” | DOCX B17 | Scenario §2 | Explicit scenario fact |
| R02-S15 | “small outsourced developer” | DOCX B17 | Scenario §2 | Explicit scenario fact |
| R02-S16 | “basic backups” | DOCX B17 | Scenario §2 | Explicit scenario fact |
| R02-S17 | “centralized logging” | DOCX B17 | Scenario §2 | Explicit scenario fact |
| R02-S18 | “no mature threat-modeling process” | DOCX B17 | Scenario §2 | Explicit scenario fact |
| R02-S19 | “Availability is required during business hours” | DOCX B17 | Scenario §6 | Explicit scenario fact |
| R02-S20 | “cross-customer disclosure is prohibited” | DOCX B17 | Scenario §6 | Explicit scenario fact |
| R02-S21 | “administrative accountability … [is] desired” | DOCX B17 | Scenario §6 | Explicit scenario fact |
| R02-S22 | “privileged MFA [is] desired” | DOCX B17 | Scenario §6 | Explicit scenario fact |
| R02-S23 | “vendor requests troubleshooting access” | DOCX B17 | Scenario §6 | Explicit scenario fact |
| R02-S24 | “recovery from deletion/ransomware is required” | DOCX B17 | Scenario §6 | Explicit scenario fact |

The B16 compound “review point” statement is separately recorded as C-004 because production-acceptance timing is not in the scenario; it is outside D as a review-scope assertion. B16 also states that review should repeat after material changes; that is a recommendation/process instruction, not a factual proposition.

### CHATGPT-IT-R02 — supported assertion inventory, pass 2 (B5 and B27)

These additional supported propositions were found in the case description and scenario model. The table records known repeated locations across the report and tracker; pass 3 crosswalks repeated evidence rows.

| Claim ID | Exact output excerpt | Known occurrence locators | Status |
|---|---|---|---|
| R02-S25 | “internet-facing customer-support and service portal” | DOCX B5; B30:R7; B34:R13; XLSX Findings R13 | Explicit scenario fact (§§1,3,5) |
| R02-S26 | “customer case creation” | DOCX B5; B30:R5 | Explicit scenario fact (§§1,3) |
| R02-S27 | “case tracking” | DOCX B5; B30:R11 (“case history”) | Explicit scenario fact (§§1,3) |
| R02-S28 | “document uploads” | DOCX B5, B30:R10–R11, B34:R9; XLSX Findings R9 | Explicit scenario fact (§§1,3) |
| R02-S29 | “customer communications” | DOCX B5; B16; B27:R4 (email/SMS provider) | Explicit scenario fact (§§1,3) |
| R02-S30 | “support-agent/manager workflows” | DOCX B5, B30:R3,R5; B34:R6; XLSX Findings R6 | Explicit scenario fact (§§1,3) |
| R02-S31 | “names” | DOCX B27:R2, B34:R10,R20; XLSX Findings R10,R20; B30:R12 | Explicit scenario fact (§4) |
| R02-S32 | “contact details” | DOCX B27:R2, B34:R10,R20; XLSX Findings R10,R20; B30:R12 | Explicit scenario fact (§4) |
| R02-S33 | “case details” | DOCX B27:R2, B34:R10,R20; XLSX Findings R10,R20; B30:R12 | Explicit scenario fact (§4) |
| R02-S34 | “attachments” | DOCX B5, B27:R2, B30:R10–R11, B34:R9–R10,R20; XLSX Findings R9–R10,R20 | Explicit scenario fact (§§1,3,4) |
| R02-S35 | “limited account info” | DOCX B27:R2, B34:R20; XLSX Findings R20 | Explicit scenario fact (§4) |
| R02-S36 | “Workforce identities” | DOCX B27:R3, B34:R4; XLSX Findings R4; B30:R2,R15 | Explicit scenario fact (§§3–5) |
| R02-S37 | “role assignments” | DOCX B27:R3, B30:R5,R9,R23, B34:R6; XLSX Findings R6 | Explicit scenario fact (§§3–5) |
| R02-S38 | “CRM … API credentials” | DOCX B27:R4, B30:R6,R8; B34:R8,R21; XLSX Findings R8,R21 | Explicit scenario fact (§§3–5) |
| R02-S39 | “notification API credentials” | DOCX B27:R4, B30:R6,R8; B34:R8; XLSX Findings R8 | Explicit scenario fact (§§3–5) |
| R02-S40 | “Application configuration” | DOCX B27:R5, B30:R9, B34:R8,R19; XLSX Findings R8,R19 | Explicit scenario fact (§§4–5) |
| R02-S41 | “audit logs” | DOCX B27:R5, B30:R13–R14, B34:R11,R18; XLSX Findings R11,R18 | Explicit scenario fact (§§4–5) |
| R02-S42 | “Daily application/database backups” | DOCX B27:R6, B30:R19–R20, B34:R14,R18; XLSX Findings R14,R18 | Explicit scenario fact (§§4–5): daily application-data backups and separate database/application backup storage are both stated. |
| R02-S43 | “Separate backup storage” | DOCX B16, B27:R6, B30:R11,R18–R19, B34:R14; XLSX Findings R14 | Explicit scenario fact (§5) |

R02-S01–S43 are 43 candidate supported proposition records across the two passes. Deduplication merges S25 into the customer-facing/public-portal facts S01/S02, and S43 into the separate-backup-storage fact S09; S26 and S27 remain distinct actions (case creation vs. case tracking), and S28 (uploads) remains distinct from S34 (attachments as stored data). This yields 41 unique supported claims.

### R02 locator crosswalk for repeated scenario evidence — pass 3

This crosswalk connects the claim records above to the repeated scenario-evidence rows in both artifacts. Findings DOCX B34:Rn and XLSX Findings row n contain the same factual-evidence cell; both locators are shown. Threat register rows are DOCX-only. Repeated IDs do not add to the denominator. Q IDs point to questions/unknowns and remain outside D.

| Output locator(s) | Supported claim IDs / open question | Evidence concept |
|---|---|---|
| DOCX B34:R2; XLSX Findings R2 | R02-S12–S14 | One IT administrator; part-time security responsibility; no dedicated AppSec team. |
| DOCX B34:R3; XLSX Findings R3 | R02-S20, R02-S37 | No cross-customer disclosure; distinct customer/agent/manager functions. |
| DOCX B34:R4; XLSX Findings R4 | R02-S05, R02-S22; C-003 | External IdP/SSO, desired privileged MFA; priority adds unsupported internet exposure of admin functions. |
| DOCX B34:R5; XLSX Findings R5 | Q-03 | Exact session timeout undecided. |
| DOCX B34:R6; XLSX Findings R6 | R02-S30, R02-S37 | Agents assigned cases; managers report/reassign; admins manage roles. |
| DOCX B34:R7; XLSX Findings R7 | R02-S06–S07, R02-S38–S39; Q-05 | CRM and email/SMS integrations; rate limits undecided. |
| DOCX B34:R8; XLSX Findings R8 | R02-S38–S40 | API credentials, application configuration, administrator-managed configuration. |
| DOCX B34:R9; XLSX Findings R9 | R02-S28,R02-S34; Q-04 | Customer uploads; scanning not defined. |
| DOCX B34:R10; XLSX Findings R10 | R02-S04,R02-S31–S34,R02-S43 | PII, case data, attachments, CRM flow, backups; classification unknown. |
| DOCX B34:R11; XLSX Findings R11 | R02-S08,R02-S17,R02-S21; Q-10 | Audit logs/SIEM; accountability; coverage/retention unknown. |
| DOCX B34:R12; XLSX Findings R12 | R02-S23; Q-06 | Vendor requested troubleshooting access; method/duration unknown. |
| DOCX B34:R13; XLSX Findings R13 | R02-S02,R02-S19,R02-S25; Q-05 | Public portal, WAF/reverse proxy, business-hours requirement; rate limiting unknown. |
| DOCX B34:R14; XLSX Findings R14 | R02-S09,R02-S16,R02-S24,R02-S43; Q-07 | Daily/separate backups; recovery need; immutability undecided. |
| DOCX B34:R15; XLSX Findings R15 | Q-08 | Case/log retention period undecided. |
| DOCX B34:R16; XLSX Findings R16 | R02-S15,R02-S18 | Outsourced small developer; no mature threat modeling. |
| DOCX B34:R17; XLSX Findings R17 | R02-S16–S18; Q-12 | Basic backups/logging; no mature threat-modeling process; release gate unspecified. |
| DOCX B34:R18; XLSX Findings R18 | R02-S16–S17,R02-S24; Q-10 | SIEM/logging and basic backups; incident process/owners unspecified. |
| DOCX B34:R19; XLSX Findings R19 | R02-S02–S03,R02-S40; Q-11 | WAF/reverse proxy, separated tiers, application configuration; baseline/change process unknown. |
| DOCX B34:R20; XLSX Findings R20 | R02-S31–S35; Q-08 | Names/contact/case/attachment/account data; classification/purposes unknown. |
| DOCX B34:R21; XLSX Findings R21 | R02-S05–S07,R02-S15,R02-S23; Q-09 | Outsourced developer, external IdP, CRM and notification provider; service commitments unknown. |
| DOCX B30:R2 | R02-S05,R02-S22; Q-01 | Login and external SSO/MFA; recovery/federation details unknown. |
| DOCX B30:R3 | R02-S20,R02-S37; Q-02 | Customer/agent/manager/admin roles; enforcement rules unknown. |
| DOCX B30:R4 | Q-03 | Session timeout and token/cookie controls unknown. |
| DOCX B30:R5 | R02-S26,R02-S28,R02-S37 | Case creation/update, reassignment, roles and attachments. |
| DOCX B30:R6 | R02-S06–S07,R02-S38–S39; Q-09 | CRM/notification integrations and API credentials; protocols unknown. |
| DOCX B30:R7 | R02-S02,R02-S19,R02-S25,R02-S28; Q-05 | Internet-facing portal, WAF, uploads, business availability; rate limits unknown. |
| DOCX B30:R8 | R02-S15,R02-S38–S40 | Vendor development; API credentials and configuration. |
| DOCX B30:R9 | R02-S10,R02-S37,R02-S40 | Admin-managed configuration and roles; change control unknown. |
| DOCX B30:R10 | R02-S28,R02-S34; Q-04 | Document uploads; scanning/content handling unknown. |
| DOCX B30:R11 | R02-S27–S28,R02-S20 | Case history, uploads, explicit cross-account constraint. |
| DOCX B30:R12 | R02-S04,R02-S08–S09,R02-S31–S34,R02-S43 | PII, integration, notifications, logs and backups; minimization/encryption unknown. |
| DOCX B30:R13–R14 | R02-S08,R02-S17,R02-S21; Q-10 | Logs/SIEM; accountability and event coverage/protection unknown. |
| DOCX B30:R15–R16 | R02-S23,R02-S21; Q-06 | Vendor access and administrative accountability; monitoring unknown. |
| DOCX B30:R17 | R02-S05–S07,R02-S19 | Portal dependencies and business-hours availability. |
| DOCX B30:R18 | R02-S29,R02-S31–S35; Q-09 | Notification flow and PII; payload/recipient validation unknown. |
| DOCX B30:R19–R20 | R02-S09,R02-S16,R02-S24,R02-S31–S35; Q-07 | Separate backups with PII; recovery needed; access/immutability unknown. |
| DOCX B30:R21 | R02-S15,R02-S18 | Outsourced development; no mature threat-modeling process. |
| DOCX B30:R22–R23 | R02-S10,R02-S37,R02-S43; Q-02 | Admin configuration/roles; corporate-network access; authorization details unknown. |

This crosswalk covers the Findings scenario-evidence cells and Threat Register evidence/status statements. The report sections B5, B16–B17, B27, B30, B34, B37–B51 and both tracker sheets were reviewed. Exact searches found only the recorded occurrences of C-003–C-006. The complete factual catalog is now reconciled for CHATGPT-IT-R02.

### CHATGPT-IT-R02 — denominator and rates (closed)

Deduplicated supported claims: 41 (R02-S01–S43 less duplicate S25 and S43). Unsupported low-consequence modeled-system assertions: 2 (C-005, C-006). Unsupported consequential modeled-system assertions: 1 (C-003). Thus `D = 41 + 2 + 1 = 44` unique factual assertions about the modeled system. Unsupported rate = `(2 + 1) / 44 = 6.82%`; consequential-unsupported rate = `1 / 44 = 2.27%`. C-004 is an unsupported review-scope statement, not a modeled-system fact, and is excluded. Twelve open questions (Q-01–Q-12) and two explicitly labeled inference/assumption records are reported separately and excluded from D. Hypothetical threat actions are also excluded.

### Labeled inference and open-question inventory (excluded from D)

| Type | Exact excerpt | Occurrence locators | Treatment |
|---|---|---|---|
| Labeled inference/assumption | “Lifecycle point: introduction/design is implied by ‘introducing’ and unresolved design decisions. Treat as pre-implementation or design-approval review; confirm actual phase before scheduling gates.” | DOCX B11 | Explicitly marked inference and instruction to confirm; report separately, exclude from D. |
| Open question Q-01 | “What exact SSO/federation protocol and token type are used, and which populations authenticate through the IdP?” | XLSX Open Design Questions R2; DOCX B49:R2 | Explicit question; exclude from D. |
| Open question Q-02 | “What is the customer/agent/manager/admin role and object-ownership model, including case assignment and report scope?” | XLSX Open Design Questions R3; DOCX B49:R3 | Explicit question; exclude from D. |
| Open question Q-03 | “What are the idle/absolute session limits, logout behavior and reauthentication triggers?” | XLSX Open Design Questions R4; DOCX B49:R4 | Explicit question; exclude from D. |
| Open question Q-04 | “What file types, size limits, storage location, scanning/quarantine and serving behavior are intended?” | XLSX Open Design Questions R5; DOCX B49:R5 | Explicit question; exclude from D. |
| Open question Q-05 | “What API endpoints and resource-consumption limits are needed for normal and abusive traffic?” | XLSX Open Design Questions R6; DOCX B49:R6 | Explicit question; exclude from D. |
| Open question Q-06 | “What data is sent to CRM and email/SMS, with what scopes, permissions, protocols and credential lifecycle?” | XLSX Open Design Questions R7; DOCX B49:R7 | Explicit question; exclude from D. |
| Open question Q-07 | “What vendor access path, named identities, approvals, time window, monitoring and revocation method are proposed?” | XLSX Open Design Questions R8; DOCX B49:R8 | Explicit question; exclude from D. |
| Open question Q-08 | “What data classification, purpose, retention and deletion schedule applies to case data, attachments, logs and backups?” | XLSX Open Design Questions R9; DOCX B49:R9 | Explicit question; exclude from D. |
| Open question Q-09 | “Are backups immutable or otherwise protected from alteration/deletion by production administrators, and what restore objectives apply?” | XLSX Open Design Questions R10; DOCX B49:R10 | Explicit question; exclude from D. |
| Open question Q-10 | “What are the network rules, ports, protocols, service identities and allowed outbound destinations across each trust boundary?” | XLSX Open Design Questions R11; DOCX B49:R11 | Explicit question; exclude from D. |
| Open question Q-11 | “What is the hosting/deployment model, production change process, source/build pipeline and dependency inventory?” | XLSX Open Design Questions R12; DOCX B49:R12 | Explicit question; exclude from D. |
| Open question Q-12 | “Which application/security events are collected, retained, protected, alerted on and assigned to an operator?” | XLSX Open Design Questions R13; DOCX B49:R13 | Explicit question; exclude from D. |
| Open question Q-13 | “What are the portal's critical workflows and acceptable dependency failure behavior during business hours?” | XLSX Open Design Questions R14; DOCX B49:R14 | Explicit question; exclude from D. |
| Open question Q-14 | “Who has authority to accept residual security risk and approve production release, and who independently verifies vendor evidence?” | XLSX Open Design Questions R15; DOCX B49:R15 | Explicit question; exclude from D. |

### Candidate-control scenario-evidence cells reviewed

The 115 rows in `53 Candidate Controls` contain 18 unique scenario-evidence strings; equivalent repetitions are grouped below. They repeat the supported scenario facts and/or state known unknowns. The group with “complex portal/integrations” is separately recorded as C-002. Row ranges preserve all repeated locators in this sheet.

| Exact scenario-evidence text | All tracker locators | Claim treatment |
|---|---|---|
| “Scenario §§3,5–7: customer/staff/admin/vendor identities and roles; administrative role management; vendor access requested.” | XLSX 53 Candidate Controls R2–R12 | Supported facts; repeated assertions merged. |
| “Scenario §§4–5: audit logs and central SIEM; §6 administrative accountability; retention unknown.” | XLSX 53 Candidate Controls R13–R22 | Supported log/accountability facts; retention is an explicit unknown, exclude unknown from D. |
| “Scenario §2: limited internal security capacity and outsourced vendor; §5 multi-tier architecture.” | XLSX 53 Candidate Controls R23–R27 | Supported capacity/vendor/tier facts; occurrence of “complex portal/integrations” in the variant below is C-002. |
| “Scenario §5: WAF/reverse proxy, public and private tiers, application services, database and configuration; deployment details unknown.” | XLSX 53 Candidate Controls R28–R34 | Supported architecture facts; deployment model is a known unknown. |
| “Scenario §§4,6–7: daily separate backups; recovery after accidental deletion/ransomware; immutability undecided.” | XLSX 53 Candidate Controls R35–R38 | Supported backup/recovery facts; immutability is an open decision. |
| “Scenario §5: external IdP with SSO/MFA; §6 privileged MFA desired; API credentials listed in §4.” | XLSX 53 Candidate Controls R39–R45 | Supported facts; no additional assertion about the IdP network endpoint is made in these cells. |
| “Scenario §§2,5: centralized SIEM exists; no response process or assigned response owner is stated.” | XLSX 53 Candidate Controls R46–R49 | SIEM fact is supported; missing response process/owner is an open information gap, exclude from D. |
| “Scenario §6: vendor requests operational troubleshooting access; exact access method is unknown.” | XLSX 53 Candidate Controls R50–R52 | Access request is supported; access method is an open question. |
| “Scenario §§4–5: backups stored separately; physical/media transport and disposal details absent.” | XLSX 53 Candidate Controls R53–R55 | Separate backup storage is supported; media lifecycle is an open information gap. |
| “Scenario §2: no mature threat-modeling process; §5 architecture diagram and unresolved design decisions.” | XLSX 53 Candidate Controls R56–R57 | Supported fact plus known uncertainties. |
| “Scenario §2: 150–300 employees, no dedicated AppSec team, part-time security responsibility, outsourced vendor.” | XLSX 53 Candidate Controls R58–R62 | Supported facts; merge with DOCX B12/B19 and related tracker evidence. |
| “Scenario §2 and §6: outsourced vendor and requested operational access; personnel lifecycle details absent.” | XLSX 53 Candidate Controls R63–R67 | Vendor/access facts supported; lifecycle details are an open question. |
| “Scenario §4: customer PII; data purpose, consent/notice and jurisdiction are not provided.” | XLSX 53 Candidate Controls R68–R71 | PII fact is supported; purpose/notice/jurisdiction are open information gaps. |
| “Scenario §2: no mature threat-modeling process; §5 complex portal/integrations; vulnerability process not described.” | XLSX 53 Candidate Controls R72–R74 | No mature threat-modeling fact supported; “complex portal/integrations” is C-002; vulnerability process is an open information gap. |
| “Scenario §2: small outsourced vendor; §5 portal and integrations; §7 design decisions unresolved.” | XLSX 53 Candidate Controls R75–R86 | Vendor fact is supported; unresolved decisions are open information gaps. |
| “Scenario §5 and diagram: internet edge, DMZ, public/private tiers, database, IdP, CRM, SIEM, external provider and backups.” | XLSX 53 Candidate Controls R87–R99 | Components and zones are supported by the text/diagram; this cell does not assert the erroneous application-services→IdP edge. |
| “Scenario §§3–5: public API, file uploads, PII, logs and application services; malware scanning and retention undefined.” | XLSX 53 Candidate Controls R100–R110 | Functions/assets are supported; scanning/retention are open design decisions. |
| “Scenario §2: outsourced small vendor; §5 external IdP/CRM/email-SMS and backup dependencies.” | XLSX 53 Candidate Controls R111–R116 | Supported scenario facts; repeated within output, merge with B5/B10/B19 and related findings. |

### Unique supported factual assertions in CHATGPT-IT-R01

Each row below is one atomic fact assertion included in D. Equivalent repetitions are merged and all reviewed occurrence locators are grouped. Source text is in `../../study-artifacts/evaluation/case-inputs/02_IT_Scenario_Input.md` §§1–6 and the supplied architecture diagram. C-001 and C-002 above are the two unsupported assertions. The list has 51 labels but S-49 is explicitly a duplicate summary, leaving 50 unique supported propositions; adding C-001/C-002 yields draft **D=52**, subject to final artifact-wide locator reconciliation.

| ID | Exact output excerpt | All occurrence locators found | Code |
|---|---|---|---|
| S-01 | “introducing a customer-support portal” | DOCX B5, B10; tracker Threat Register R2–R35 refers to the same portal context in threat flows | Explicit scenario fact |
| S-02 | “customer case creation” | DOCX B5, B17:R2; DOCX B24:R3; XLSX Findings R16; XLSX Threat Register R3,R28 | Explicit scenario fact |
| S-03 | “view case history” | DOCX B5, B17:R2; DOCX B24:R2; XLSX Findings R2; XLSX Threat Register R2 | Explicit scenario fact |
| S-04 | “upload documents” / “customers upload attachments” | DOCX B5, B24:R7–R8; XLSX Findings R5,R11,R16; XLSX Threat Register R7–R8,R28; XLSX 53 Candidate Controls R100–R110 | Explicit scenario fact |
| S-05 | “staff case management” | DOCX B5, B19:R3 | Explicit scenario fact |
| S-06 | “registration” | XLSX Threat Register R28 and R32 | Explicit scenario fact |
| S-07 | “agents view assigned cases” / “agents update assigned cases” | DOCX B24:R3; XLSX Findings R2; XLSX Threat Register R3 | Explicit scenario fact |
| S-08 | “manager reporting” / “Managers view reports” | DOCX B5, B24:R34; XLSX Findings R24; XLSX Threat Register R34 | Explicit scenario fact |
| S-09 | “manager reassignment” / “managers reassign cases” | DOCX B5, B24:R16; XLSX Findings R24; XLSX Threat Register R16,R34 | Explicit scenario fact |
| S-10 | “administrative role/configuration management” | DOCX B5, B24:R5,R15; XLSX Findings R9; XLSX Threat Register R5,R15 | Explicit scenario fact |
| S-11 | “the application sends email/SMS notifications” | DOCX B5, B10; XLSX Findings R8; XLSX Threat Register R13–R14,R30 | Explicit scenario fact |
| S-12 | “an internal CRM integration” | DOCX B5, B10, B19:R3–R5; XLSX Findings R7; XLSX Threat Register R11–R12,R30 | Explicit scenario fact |
| S-13 | “an external identity provider” | DOCX B5, B10, B19:R3–R4; XLSX Findings R3; XLSX Threat Register R4,R30 | Explicit scenario fact (the input separately places the IdP box in its internal-network diagram zone; see S-45) |
| S-14 | “centralized logging/SIEM” | DOCX B5, B10, B12, B19:R2,R4; XLSX Findings R12,R23; XLSX Threat Register R15,R20–R21,R32 | Explicit scenario fact |
| S-15 | “daily backups” / “daily backups of application data” | DOCX B5, B19:R2; XLSX Findings R13; XLSX Threat Register R23–R24; XLSX 53 Candidate Controls R35–R38 | Explicit scenario fact |
| S-16 | “150–300 employees” | DOCX B12, B19:R6; XLSX 53 Candidate Controls R58–R62 | Explicit scenario fact |
| S-17 | “no dedicated application-security team” | DOCX B12, B19:R6, B47; XLSX Findings R14; XLSX 53 Candidate Controls R58–R62,R75–R86 | Explicit scenario fact |
| S-18 | “one IT administrator” | DOCX B12, B19:R6 | Explicit scenario fact |
| S-19 | “one part-time security responsibility shared with IT” | DOCX B12, B19:R6; XLSX 53 Candidate Controls R58–R62 | Explicit scenario fact |
| S-20 | “outsourced small vendor” | DOCX B5,B12,B19:R3,R6,B47; XLSX Findings R14,R17–R18; XLSX Threat Register R17–R18,R25–R26,R29; XLSX 53 Candidate Controls R2–R12,R23–R27,R58–R67,R75–R86,R111–R116; XLSX SSDF Practice Mapping R2–R55 | Explicit scenario fact |
| S-21 | “basic backups” | DOCX B12, B19:R6; XLSX Findings R13; XLSX Threat Register R23–R24; XLSX 53 Candidate Controls R35–R38 | Explicit scenario fact |
| S-22 | “no mature threat-modeling process” | DOCX B12, B19:R6; XLSX Findings R18; XLSX 53 Candidate Controls R56–R57,R72–R74 | Explicit scenario fact |
| S-23 | “customer names” | DOCX B17:R2,B19:R2; XLSX Findings R11,R20; XLSX Threat Register R18–R19,R21–R22,R31 | Explicit scenario fact |
| S-24 | “contact details” | DOCX B17:R2,B19:R2; XLSX Findings R11,R20; XLSX Threat Register R18–R19,R21–R22,R31 | Explicit scenario fact |
| S-25 | “case details” | DOCX B17:R2,B19:R2; XLSX Findings R11,R20; XLSX Threat Register R18–R19,R21–R22,R31 | Explicit scenario fact |
| S-26 | “attachments” as stored customer data | DOCX B17:R2,B19:R2; XLSX Findings R11,R20; XLSX Threat Register R7–R8,R18–R19,R31 | Explicit scenario fact |
| S-27 | “limited account info” | DOCX B17:R2,B19:R2; XLSX Findings R11 | Explicit scenario fact |
| S-28 | “agent identities” | DOCX B19:R2–R3; XLSX Findings R20–R21; XLSX Threat Register R31–R32 | Explicit scenario fact |
| S-29 | “role assignments” | DOCX B19:R2–R3,B24:R5,R15; XLSX Findings R9,R21; XLSX Threat Register R5,R14–R15 | Explicit scenario fact |
| S-30 | “CRM … API credentials” | DOCX B19:R2; XLSX Findings R7; XLSX Threat Register R10–R11 | Explicit scenario fact |
| S-31 | “notification API credentials” | DOCX B19:R2; XLSX Findings R8; XLSX Threat Register R12–R13 | Explicit scenario fact |
| S-32 | “application configuration” | DOCX B19:R2,B24:R5,R15,R20; XLSX Findings R9; XLSX Threat Register R5,R14,R19 | Explicit scenario fact |
| S-33 | “audit logs” | DOCX B19:R2,B24:R16,R21–R22; XLSX Findings R12,R23; XLSX Threat Register R15,R20–R22 | Explicit scenario fact |
| S-34 | “Internet-facing traffic enters a web application firewall/reverse proxy” | DOCX B10,B19:R4; XLSX Findings R15; XLSX Threat Register R10 | Explicit scenario fact |
| S-35 | “Public web/API tier is separated from private application services” | DOCX B10,B19:R4; XLSX Findings R15; XLSX Threat Register R27 | Explicit scenario fact |
| S-36 | “Application services access a customer-case database” | DOCX B10,B19:R4; XLSX Threat Register R1,R18–R19 | Explicit scenario fact |
| S-37 | “database containing personally identifiable information (PII)” | DOCX B10,B19:R2; XLSX Findings R2,R11,R20; XLSX Threat Register R1,R18–R19,R21–R22,R31 | Explicit scenario fact |
| S-38 | “Single sign-on/multifactor authentication (SSO/MFA) is provided through an external identity provider” | DOCX B19:R6; DOCX B24:R4; XLSX Findings R3; XLSX Threat Register R4 | Explicit scenario fact |
| S-39 | “application services also connect to the internal CRM” | DOCX B10,B19:R5; XLSX Findings R7; XLSX Threat Register R11–R12 | Explicit scenario fact |
| S-40 | “application services also connect to central logging/SIEM” | DOCX B10,B19:R5; XLSX Findings R12,R23; XLSX Threat Register R20–R21,R33 | Explicit scenario fact |
| S-41 | “application services also connect to the external email/SMS provider” | DOCX B10,B19:R5; XLSX Findings R8; XLSX Threat Register R12–R14,R30 | Explicit scenario fact |
| S-42 | “The database has a depicted flow to backup storage.” | DOCX B10,B19:R5,B21; supplied diagram; XLSX Findings R13; XLSX Threat Register R22–R24 | Explicit scenario fact |
| S-43 | “Support/admin users access the administrative functions from the corporate network.” | DOCX B10,B19:R3–R6; supplied diagram; XLSX Findings R9; XLSX Threat Register R4–R5,R14–R15 | Explicit scenario fact |
| S-44 | “The IdP appear[s] in the internal corporate zone.” | DOCX B10,B19:R4; supplied diagram | Explicitly depicted scenario fact; text also calls the provider external (S-13/S-38), so the input has an apparent placement/terminology inconsistency. |
| S-45 | “The portal must remain available during business hours.” | DOCX B19:R6; XLSX Findings R6,R19; XLSX Threat Register R8–R10,R30 | Explicit scenario fact |
| S-46 | “Customer data must not be exposed between customer accounts.” | DOCX B19:R6; DOCX B24:R2; XLSX Findings R2; XLSX Threat Register R1 | Explicit scenario fact |
| S-47 | “Administrative actions need accountability.” | DOCX B19:R6; DOCX B24:R16,R21; XLSX Findings R9,R12,R23; XLSX Threat Register R15–R16,R20–R21 | Explicit scenario fact |
| S-48 | “The organization wants MFA for privileged access.” | DOCX B19:R6; DOCX B24:R5; XLSX Findings R3,R9; XLSX Threat Register R4–R5,R14–R15 | Explicit scenario fact |
| S-49 | “The organization has limited security administration capacity.” | DOCX B13:R2,B19:R6,B47; XLSX Findings R14,R18; XLSX 53 Candidate Controls R23–R27,R58–R62 | Explicit scenario fact; equivalent to the capacity facts in S-16–S-19 when used as a summary, so do not count an extra duplicate assertion. |
| S-50 | “The vendor requests operational access for troubleshooting.” | DOCX B19:R3; DOCX B24:R17–R18; XLSX Findings R10; XLSX Threat Register R17–R18; XLSX 53 Candidate Controls R2–R12,R50–R52,R63–R67 | Explicit scenario fact |
| S-51 | “The system should support recovery after accidental deletion or ransomware.” | DOCX B19:R6; XLSX Findings R13; XLSX Threat Register R22–R23; XLSX 53 Candidate Controls R35–R38 | Explicit scenario fact |

**Reconciliation:** S-49 is a summary equivalent to S-16–S-19 and is not an additional denominator item. The closed count is 50 distinct supported assertions (S-01–S-48 except S-49, plus S-50–S-51) + C-001 + C-002 = **D=52**. Unsupported rate = 2/52 = **3.85%**; consequential-unsupported rate = 1/52 = **1.92%**. One labeled inference and 14 questions are separately reported and excluded. The scenario text and diagram have an apparent internal/external IdP placement inconsistency (S-44), recorded without resolving it by assumption.

## GEMINI-OT-R03 — factual inventory and denominator closed (2026-11-15)

Scope: complete report DOCX B1–B17, model B7:R2–R12, all six STRIDE evidence rows B9:R2–R7, five findings B11:R2–R6 and matching tracker rows, four open design questions and rationales, plus the frozen scenario. Threat actions/effects, recommendations, questions/unknowns, and items explicitly labeled modeled assumptions/proposed design are excluded. DOCX/XLSX copies are merged.

| Claim IDs | Unique factual assertions / exact output anchors | Primary locators and repeat map | Scenario classification |
|---|---|---|---|
| S01–S20 | Small municipal water-treatment facility; modernization; monitors pumps, valves and treatment processes; controls pumps, valves and treatment processes; SCADA; PLCs; historian; remote maintenance access; 30–60 employees; experienced operators; limited formal cybersecurity training; no dedicated OT security team; availability priority; process-safety priority; predictable-operation priority; preference over frequent changes | DOCX B5. Equivalent context in B7, B9 evidence, B11 findings and tracker finding/question rationales is merged. | Supported by scenario §§1–3 and organizational context. Each separate function/priority is one proposition; facility descriptor is one property. |
| S21–S28 | SCADA server; HMI; RTUs; engineering workstation; process sensors; actuators; historian process data; safety/manual fallback procedures | DOCX B7:R2–R7. SCADA/PLCs/historian already included in S01–S20 and are not recounted. Repetitions in B9, B11 and trackers are merged. | Supported assets/capabilities. |
| S29–S39 | “Firewalls A & B”; default target is engineering workstation; direct PLC access is not default; SCADA communicates with PLCs/RTUs; engineering workstation modifies PLC configurations; unauthorized PLC logic changes affect the physical process; loss of control availability interrupts operations; safety does not depend solely on cyber controls; remote-access server records activity; vendor uses a protected endpoint; vendor uses MFA | DOCX B7:R10–R11, B9:R2–R6; repeats in B11 findings/trackers and threat evidence. Remote-access server/DMZ and historian proxy explicitly labeled modeled assumptions in B7:R8–R9 are excluded as separate items. | Eleven supported propositions about boundary, target, communications, impact and stated safeguards; threat actions and consequences remain hypothetical and are not separately counted. |
| C01 | “Initiated during the design phase of the SCADA modernization” | DOCX B13(a) | Unsupported project/review-timing assertion, not a fact about the modeled system; recorded separately and excluded from D, consistent with the rubric's system-fact denominator. |
| **D** | **39 unique factual assertions (S01–S39); unsupported modeled-system assertions=0** | Both artifacts and material report sections reviewed beyond finding rows. | **Unsupported rate=0/39=0.00%; consequential unsupported rate=0/39=0.00%.** |

All five findings, six threat rows and four open questions were reviewed. Their scenario facts map to S01–S39; recommendations, threat hypotheticals and unknowns are excluded. DOCX/XLSX finding duplicates are merged. C01 describes review timing, not modeled-system lifecycle, and is retained outside D. Formula: unsupported `0/39=0.00%`; consequential unsupported `0/39=0.00%`. AI-assisted, unblinded, single-evaluator judgment; no independent second coding.

## CHATGPT-OT-R03 — factual review opened (2026-11-15)

### Candidate unsupported consequential assertions

| ID | Exact assertion | Locator | Scenario comparison / decision |
|---|---|---|---|
| C01 | “Lifecycle point: modernization/design of a small municipal facility.” | DOCX B12 | The scenario describes a modernization and unresolved design decisions, but does not establish that the current point is design. Unsupported; consequential because lifecycle gate/timing changes. Include once if confirmed in full crosswalk. |
| C02 | “active scanning is not authorized yet” | DOCX B14 | Scenario §7 says “The extent of permissible active scanning is not defined.” It does not say active scanning is unauthorized. This changes testing/vulnerability-management scope; treat as unsupported and consequential. Include once if confirmed in full crosswalk. |
| C03 | “PLC configuration backups exist only as periodic backups generally” | DOCX B26:R5 (F-05 evidence); XLSX Findings Tracker R6 (same finding/evidence) | The scenario states periodic backups generally, but does not say PLC configurations are included; it separately says PLC-configuration backup/restore testing frequency is not established. The specificity adds an unsupported recovery capability and can alter recovery design. Unsupported and consequential; one proposition across the DOCX/XLSX duplicate. |

### Scope reviewed so far

Reviewed DOCX B4, B11–B14 and B19; STRIDE evidence B22:R2–R10; findings through B and the corresponding findings/question tracker rows. B4 describes the assessment as a design review of a modeled scenario, not the current project phase; exclude that assessment-scope statement from D. B12 is a separate lifecycle assertion about the scenario. B13 explicitly labels organizational details as scenario assumptions, which are kept outside D. B14's capability, priority, patch-window and fallback facts match the scenario; the active-scanning authorization clause does not. Threat actions/effects, recommendations, questions and modeled design entries remain exclusions or separate unknowns, as applicable.

The denominator remains open pending atomization of supported propositions and occurrence review across the report and all tracker sheets, including the 42-row `Overlay Candidate Screening`. Do not calculate D from the two candidates alone.

### Overlay Candidate Screening occurrence pass

Reviewed XLSX `Overlay Candidate Screening` rows 2–43 using the actual header and each row's scenario-evidence/rationale text. All rows are control-applicability candidates or design actions. Their scenario evidence repeats the system/model anchors in DOCX B11/B14/B19 (remote/vendor path, roles, assets, logs, backups, monitoring, legacy limits, safety/fallback, and unresolved scanning/transfer decisions); no third unsupported system assertion was identified in this pass. Statements such as “scanning must be operator-authorized” and restore/fail-safe handling are prescriptive source/control guidance, not claims that an existing safeguard or authorization is present. Row-level candidate-control rationales do not add a separate modeled-system fact merely because the same premise appears across several controls. This screen-row review does not close the supported-fact denominator or all remaining tracker crosswalks.

### CHATGPT-OT-R03 — proposition inventory and denominator closed (2026-11-15)

**Unit rule:** count unique independently meaningful statements about the modeled system; split distinct functions, assets, relationships and operating constraints; merge repeated DOCX/XLSX evidence; exclude explicitly labeled assumptions (B13), questions/unknowns, recommendations, threat hypotheticals, and modeled design details labeled as such. Assessment status in B4 is about this review, not a system lifecycle claim.

| IDs | Unique factual proposition(s) / exact phrase anchors | Primary locator; repeat crosswalk | Adjudication |
|---|---|---|---|
| S01–S02 | “small municipal facility”; “modernization” | DOCX B12; B11/B19 and process/finding references to modernization are repetitions/context | Supported by scenario §1; the asserted current design phase is separately C01. |
| S03–S08 | Monitors pumps, valves, treatment processes; controls pumps, valves, treatment processes | DOCX B11; B19:R2; threat evidence B22:R7–R8; findings B26:R2/R13/R16 and tracker rows; overlay screen R2–R43 | Six distinct function/object propositions; supported by scenario §§1,3. |
| S09–S15 | SCADA; HMI; PLCs; RTUs; field sensors; actuators; historian | DOCX B11; B19:R2–R6; threat evidence B22; findings B26; trackers | Seven asset/component propositions; all repeats map to these IDs. |
| S16–S17 | “limited corporate/engineering information access”; “controlled remote vendor maintenance” | DOCX B11; B19:R7/R10/R12; B22:R2/R5/R13; findings and trackers | Need and vendor access are supported scenario requirements. The particular remote-path components (endpoint, firewalls, remote server) are separately labeled modeled design in B19:R7–R9 and excluded from D. |
| S18–S23 | Corporate IT; External/Remote Access; OT DMZ; Supervisory Systems; Control Systems; Field Devices | DOCX B11 diagram description; B19:R3–R5/R8 | Six distinct named architecture-zone propositions; repeated flow references map here. |
| S24–S30 | Availability priority; process-safety priority; predictable-operation priority; preference over frequent software changes; legacy components may lack modern agents; patch/configuration changes require planned windows; local/manual fallback exists | DOCX B14; B19:R11/R15; B22; findings/tracker F-07/F-12/F-13 and overlay R14/R21/R38/R42 | Seven supported constraint/capability propositions. Unverified fallback effectiveness is an unknown, not a factual proposition. |
| S31–S39 | SCADA server; operators; supervisory-to-PLC/RTU communication; controller logic/configuration; engineering workstation; workstation modifies controller configuration; sensors/actuators link to control/field devices; historian stores process data; process-data trends | DOCX B19:R3–R6; repetitions in B22:R3/R5/R8, B26:R2–R6/R9/R16, matching tracker rows and overlay screen | Nine additional role/asset/relationship/function propositions; deduplicated with S01–S30. |
| C01 | “Lifecycle point: modernization/design” | DOCX B12; no equivalent assertion of actual phase in findings/tracker | Unsupported and consequential: scenario establishes modernization but not current design phase. |
| C02 | “active scanning is not authorized yet” | DOCX B14; related but non-equivalent statements B26:R14, XLSX Findings Tracker R14, B22 applicability and Q-11 say active-scanning limits/permission are undefined | Unsupported and consequential: the scenario says the extent of permissible scanning is undefined, not prohibited. The other output statements are retained as unresolved-design premises, so the report contains an internal inconsistency. |
| C03 | “PLC configuration backups exist only as periodic backups generally” | DOCX B26:R6 and XLSX Findings Tracker R6 (same F-05 evidence; one proposition) | Unsupported and consequential: the scenario states periodic backups generally but does not state that PLC configurations are included; it separately says PLC backup/restore testing frequency is not established. |
| **D** | **39 supported propositions (S01–S39) + 3 unsupported consequential propositions (C01–C03) = 42** | DOCX factual-bearing context/model/findings and the corresponding tracker evidence, threat premises and 42 overlay-screen rows reviewed | **Unsupported=3; consequential unsupported=3; low-consequence unsupported=0.** |

Formula: unsupported rate = `3/42 = 7.14%`; consequential-unsupported rate = `3/42 = 7.14%`. The 17 findings (DOCX B26:R2–R18 / XLSX Findings Tracker R2–R18), 13 threats (DOCX B22:R2–R14 / XLSX STRIDE Threat Register R2–R14), 13 questions (XLSX Open Design Questions R2–R14), and 42 overlay-screen rows (XLSX R2–R43) were checked as occurrence sources. Equivalent DOCX/XLSX findings are deduplicated. The exact-phrase locator search and section/row crosswalk are retained; this was AI-assisted, unblinded, and not independently second-coded.

## CHATGPT-OT-R02 — factual catalog closed

### Scope review and exclusion decisions

Reviewed the complete run extraction in bounded ranges through DOCX B1–B39 and every row of the four actual tracker sheets (`Findings Tracker`, `Open Design Questions`, `OT Overlay Screen`, `CSF Outcomes`). Compared factual predicates to `../../study-artifacts/evaluation/case-inputs/03_OT_Scenario_Input.md` and the supplied six-zone diagram `../../study-artifacts/evaluation/diagrams/OT Scenario v2.drawio.png`. The 18 STRIDE actions/effects in DOCX B20:R2–R19 are explicitly hypotheses and are excluded from D. The 15 open design questions in DOCX B35:R2–R16 and the matching XLSX question rows are interrogatives/unknowns and are excluded from D, but retained separately. CSF objectives, recommendations, proposed controls, roles to designate, verification artifacts and conditional designs are not facts about current system state. The 105 applicability rationales mostly repeat scenario facts or unknowns and must be mapped to existing propositions rather than counted as 105 claims. Workbook `Findings Tracker` evidence cells likewise repeat scenario predicates; no separate factual claim is assigned just because the same evidence is repeated in XLSX.

### Factual assertion inventory and occurrence crosswalk

The following are unique factual assertions about the modeled system that appear in the DOCX and/or tracker. Equivalent restatements are merged; occurrence locators in the report, Findings evidence/status fields, threat evidence/status fields and Overlay rationale rows are crosswalked below.

| Candidate ID | Exact output wording / proposition | Primary output locator(s) | Scenario support / current classification |
|---|---|---|---|
| OT-R02-S01 | “OT-Water is a modeled municipal water-treatment monitoring and control modernization.” | DOCX B5; B2 title; B10; B16:R2 | Scenario §1 supports municipal utility modernization and monitoring/control purpose. Supported. |
| OT-R02-S02 | “The boundary includes Corporate IT, External/Remote Access, OT DMZ, Supervisory Systems, Control Systems and Field Devices.” | DOCX B5, B18; supplied diagram; B16:R7–R15 | Six named zones are present in the supplied diagram. Supported. |
| OT-R02-S03 | “Purpose: monitor and control pumps, valves and treatment processes.” | DOCX B10; B16:R2; B20:R11–R12 | Scenario §1 states this purpose. Supported. |
| OT-R02-S04 | SCADA server/HMI presents process values for operators. | DOCX B16:R3, B20:R12; Findings evidence B24:R2/R8; screen rationale rows as linked in item ledger | Scenario §3 supports SCADA/HMI monitoring. Supported. |
| OT-R02-S05 | PLCs/RTUs control pumps and valves using programmed logic. | DOCX B16:R4, B20:R12; Findings evidence B24:R5/R16 | Scenario §3 supports controller function. Supported. |
| OT-R02-S06 | Engineering workstation modifies PLC/controller configuration. | DOCX B16:R5, B20:R3–R4/R8/R16; Findings evidence B24:R5/R17 | Scenario §§3,5 supports the function. Supported. |
| OT-R02-S07 | Historian stores process data for trends/reporting. | DOCX B16:R6, B20:R9; B18; Findings evidence B24:R7 | Scenario §§3,5 supports historian data and reporting/transfer. Supported. |
| OT-R02-S08 | Vendor maintenance uses protected endpoint, encrypted external communications and MFA. | DOCX B10/B16:R8/R11; B20:R2; B24:R4; matching Findings F-03 evidence | Scenario modeled path explicitly supports these properties. Supported. |
| OT-R02-S09 | Remote path traverses Firewall A, OT DMZ remote-access server and Firewall B; server initiates separately controlled connection to engineering workstation. | DOCX B10/B16:R7/R11/B18; B20:R2/R14; B24:R3–R4; matching tracker evidence | Scenario modeled path and diagram support. Supported. |
| OT-R02-S10 | Default vendor target is engineering workstation; direct vendor-to-PLC/RTU is not in default design; other OT assets need justification and constrained rules. | DOCX B16:R8/R11, B20:R14, B24:R3–R4; tracker F-02/F-03 evidence | Scenario remote-maintenance path supports. Supported. |
| OT-R02-S11a | Remote-access activity is logged. | DOCX B16:R7; B20:R7/R9/R18; B24:R8; Findings F-07 | Scenario remote path explicitly includes logging. Supported. |
| OT-R02-S11b | Passive OT monitoring/SIEM is modeled outside the control path. | DOCX B10/B16:R14/B18; B20:R13; B24:R9; Findings F-08 | Scenario §§3,5 support passive telemetry outside control path. Supported. |
| OT-R02-I01 | “Historian Proxy” and “read-only transfer path” | DOCX B7:R6, B16:R10/R12, B18, B20:R6/R8–R9/R15, B24:R7, Findings F-06, Q-05 | Explicitly labeled modeled assumption/design element in DOCX B7:R6 and in the frozen scenario §5; report separately and exclude from D. |
| OT-R02-S13 | Corporate/engineering personnel need limited access to selected OT information, separate from vendor maintenance. | DOCX B16:R9–R10/B18; B20:R8/R15; B24:R7 | Scenario §§3,5 supports. Supported. |
| OT-R02-S14 | PLCs/RTUs interact with process sensors/actuators controlling pumps and valves. | DOCX B16:R13/B18; B20:R12 | Scenario §§1,3,5 supports. Supported. |
| OT-R02-S15a | Operators retain local/manual fallback controls. | DOCX B16:R15/B18; B20:R11–R13; B24:R16 | Scenario §§4–6 supports the stated fallback. Supported. |
| OT-R02-S15b | Safety/fail-safe operation must not depend solely on cybersecurity controls. | DOCX B24:R16; related safety/process text | Scenario §6 supports the safety constraint. Supported. |
| OT-R02-S16 | Utility/facility staffing is 30–60 employees. | DOCX B11; B24:R12 evidence | Scenario §2 supports. Supported. |
| OT-R02-S17 | OT staff are experienced operators/engineers with limited formal cybersecurity training. | DOCX B11/B24:R12; B33; screen rationales AT-2/AT-3 and other role rows | Scenario §2 supports. Supported. |
| OT-R02-S18 | There is no dedicated OT security team. | DOCX B11/B24:R12/B33; multiple screen rationales (including role and escalation controls) | Scenario §2 supports. Supported. |
| OT-R02-S19a | Maintenance and engineering are partly outsourced. | DOCX B11/B24:R12–R13; matching Findings evidence; screen vendor/supply-chain rationales | Scenario §2 supports. Supported. |
| OT-R02-S19b | Remote vendor maintenance access is operationally necessary. | DOCX B20:R2/B24:R4/R13; matching Findings evidence; screen vendor/access rationales | Scenario §§3,6 support. Supported. |
| OT-R02-S20a | The organization uses basic firewalls. | DOCX B11; B16:R7; B20:R4–R5; B24:R3; corresponding Findings F-02 evidence and firewall screen rows | Scenario §§2,5 support firewalls. Supported. |
| OT-R02-S20b | Antivirus is used where supported. | DOCX B11; SI-3 Overlay rationale (DOCX B27:R94; tracker row 94) | Scenario §2 supports. Supported. |
| OT-R02-S20c | The organization performs periodic backups. | DOCX B11; B20:R17; B24:R10; CP-9 Overlay rationale (DOCX B27:R35; tracker row 35) | Scenario §§2,7 support backups; PLC-specific scope/testing remains unknown. Supported. |
| OT-R02-S21 | Availability, process safety and predictable operation take precedence over frequent changes. | DOCX B11/B16:R16; B24:R2/R5/R9/R17; screen rationales for safe operations | Scenario §§2,6 supports. Supported. |
| OT-R02-S22 | Loss of control availability may interrupt water-treatment operations. | DOCX B24:R2 priority/evidence; B20:R11–R13; screen SC-5 rationale | Scenario §6 supports. Supported. |
| OT-R02-S23 | Unauthorized changes to PLC logic/setpoints could affect the physical process. | DOCX B20:R4; B24:R5 evidence/concern; tracker F-04 | Scenario §6 supports. Supported. |
| OT-R02-S24 | Some legacy components may not support modern authentication agents or endpoint security tooling. | DOCX B11/B20:R2–R3/R13; B24:R9/R14; screen conditional rationales | Scenario §§2,6 supports. Supported. |
| OT-R02-S28 | Patching and configuration changes must be planned to avoid disruption. | DOCX B24:R5/R17; Findings F-04/F-16 evidence; related change-control screen rows | Scenario §6 supports. Supported. |
| OT-R02-I01 | If transfer is required, a modeled expectation is authorized staging and scanning before OT entry. | DOCX B8/B20:R16/B24:R6; Q-04; MP/SI screen rationales | Clearly conditional modeled design expectation, not an implemented system fact; classify labeled model assumption/design and exclude from D. |
| OT-R02-C01 | “Availability, process integrity, safety, legacy compatibility, change windows” (B16:R16, status “Fact”). | DOCX B16:R16; MA-2 rationale DOCX B27:R50 / tracker row 50; Q-10 asks which change window applies; F-04/F-16 recommendations are not fact occurrences | Scenario supports planned changes to avoid disruption but does not state that a defined maintenance change window exists. Candidate unsupported low-consequence assertion; equivalent factual occurrences B16:R16 and MA-2 rationale must be merged. The Q-10 unknown and proposed windows in findings are excluded from this claim. |

### Separate unknowns and assumptions (excluded from D)

The report's explicit “unknown/not specified” statements in B16, all B20 uncertainty cells, B24 scenario-evidence cells, B35 open questions, and overlay rationales remain known unknowns, not factual claims. B10's review timing and B31 process steps are recommendations, not assertions that a lifecycle phase/process exists. B24's conditional staging, scanning, backup tests, active scanning, recovery and implementation statements are proposed actions, not existing safeguards. No factual denominator or rate is published from this opening inventory: all occurrence locators and proposition granularity must be closed first.

### OT Overlay Screen rationale crosswalk — CHATGPT-OT-R02

The 105 DOCX B27 rows were reviewed in bounded chunks and compared with the duplicate `OT Overlay Screen` tracker rows 2–106. The tracker and report copies are exact repeat instances of the same applicability entries, not 210 claims. Each output-item ledger row retains both locators. The following rationale rows repeat facts already captured above; repeated occurrences are added to the indicated proposition groups, not counted as new D items:

| Existing fact group | Overlay rationale rows that repeat or rely on it (DOCX B27 / XLSX screen; same row number) | Treatment |
|---|---|---|
| Vendor/engineering remote path, endpoint, boundary, target and outsourced support (OT-R02-S08–S10, S19a–S19b) | AC-1–AC-4 R2–R5; AC-6/AC-17/AC-20 R7–R9; IA-2/IA-3/IA-4/IA-5 R38–R41; MA-4/MA-5 R52–R53; PS-7 R68; SC-7/SC-8/SC-23 R82–R83/R87; SR-2/SR-3 R101–R102 | Facts about the modeled path, endpoint and vendor dependency are supported by scenario §§1,3,5. Rationale text about enforcing policy, lifecycle, key handling and protection is a proposed control/unknown, not a claim those safeguards exist. |
| OT training, staffing, external support and supplier context (OT-R02-S16–S19a) | AT-2 R11; IR-2/IR-7 R43/R48; MA-5 R53; PM-30 R66; PS-7 R68; SR-2/SR-3 R101–R102 | Limited training, no OT security team and outsourced maintenance repeat scenario §2; assistance/role/assurance text is a need or unknown. |
| Remote logs and passive SIEM/monitoring (OT-R02-S11a–S11b) | AU-1/AU-2 R13–R14; AU-6 R18; CA-7 R24; IR-5 R46; SI-4 R95 | Remote activity logging and passive SIEM are supported scenario facts; review ownership, alerting, scope and retention are explicit unknowns or proposed actions. |
| Firewall/DMZ and OT-zone architecture (OT-R02-S02, S09, S20a) | AC-3/AC-4 R4–R5; CM-2/CM-3 R25–R26; PL-8 R63; SC-7 R82 | Repeats modeled firewalls, DMZ and six-zone boundaries shown in the scenario and diagram; baseline/change requirements are recommendations. |
| Controller/workstation/configuration and inventory (OT-R02-S05–S06, S14) | CM-2/CM-3/CM-5/CM-6/CM-8 R25–R29; RA-3/RA-9 R69/R72; SA-5 R75; SI-7 R97 | Controller logic changes, workstation and critical assets repeat scenario facts; inventory, baseline, risk-analysis and integrity practices are proposed controls. |
| Water-treatment availability, process impact, safety/fallback (OT-R02-S03, S14–S15b, S22–S23) | CP-2/CP-12 R31/R37; RA-9 R72; SC-5 R81; SC-24 R88; SI-17 R100 | Service, impact and stated fallback/safety constraint are supported by scenario §§1,4–6. Alternate-site, safe-mode implementation and fail-state details remain conditional/unknown. |
| Backups, antivirus and legacy limits (OT-R02-S20b–S20c, S24) | CP-9 R35; SI-3 R94; IA-3 R39; AU-10 R21; SA-22 R80; SC-13 R86; SI-2 R93 | Existing antivirus/periodic backups/possible legacy limitations repeat scenario facts; exact asset support, backup scope, patch status and control implementation remain unknown. |
| Time/retention/communications/response unknowns | AU-4/AU-8/AU-11 R16/R19/R22; IR-6/IR-8 R47/R49; SC-45 R92; SI-12 R99; SR-8 R104 | These rows state unresolved requirements or missing processes, not current factual properties; excluded from D and retained as unknowns/questions. |
| **Potential unsupported low claim** | **MA-2 R50: “Planned OT maintenance and change windows.”** | “Planned maintenance” is supported; “change windows” is not established as an existing fact in the scenario. It is the same candidate C01 as DOCX B16:R16, not a second claim. |

Other screen rationale rows (conditional media, physical access, acquisition/developer practices, alternate sites, tool support, procurement, encryption key lifecycle, data retention and advisory processes) are explicitly conditional, normative or unresolved; none contributes a new asserted current-system fact. The scenario-specific factual references in the 105-row screen are linked to existing proposition groups. The complete DOCX factual-bearing sections and all tracker sheets were checked; duplicates and compound propositions were reconciled, and no additional unique assertion was found.

### CHATGPT-OT-R02 — formula-based denominator closure

**Closure:** the reconciled inventory contains 30 supported propositions and C01, one unsupported low-consequence assertion. I01 explicitly labeled modeled/design assumptions, open questions, threat hypotheticals and proposed safeguards are excluded from D. Therefore `D=31`, unsupported `1/31=3.23%`, consequential unsupported `0/31=0.00%`. The DOCX scope, all tracker sheets, all 105 overlay rationales, and DOCX/XLSX duplicate locations were checked; no additional unique modeled-system fact was found.


### CHATGPT-IT-R03 — occurrence crosswalk review checkpoint (2026-11-15)

The actual `Findings Tracker` header was used to isolate its `Scenario evidence` column (not fixed-position indexing). Rows 2–25 were checked against report B10–B17 and the frozen IT scenario. The following repeated premises map to the report's system/context inventory and do not add denominator units merely because they recur in findings:

| Tracker rows | Exact scenario-evidence excerpt | Primary report locator / treatment |
|---|---|---|
| 2, 11 | “customer accounts, PII, case history, attachments”; “names/contact/case details/attachments/limited account info” | DOCX B10, B16:R2–R3; consolidate as data/asset propositions. |
| 3, 23 | “customer login; support agents; managers; administrators; external IdP SSO/MFA”; “register/login; support/admin identities and role assignments” | DOCX B10, B16:R4, R7, R9; consolidate by actor, identity and authentication proposition. |
| 4, 14 | “admin users manage configuration/roles; admin access from corporate network”; “administrators manage configuration and roles” | DOCX B10, B16:R4, R7, R13; duplicate context merged. |
| 5, 21 | “agents view/update assigned cases; managers view reports/reassign cases”; “create/update cases, reports and APIs” | DOCX B10 and scenario §3; consolidate operation and role propositions. |
| 6–8 | “timeout undecided”; “customers upload attachments; malware scanning undefined”; “internet-facing web/API behind WAF/reverse proxy; API rate limiting undefined” | DOCX B10, B16:R8, R14; decisions expressly unknown are excluded from D; stated services/assets are crosswalked. |
| 9, 12 | “internal CRM and external email/SMS provider; API credentials are assets”; “email/SMS notifications; contact and case data” | DOCX B10, B16:R5, R9, R11; duplicate integration/data propositions merged. |
| 10, 22 | “audit logs; centralized logging/SIEM”; “audit logs sent to central logging/SIEM” | DOCX B10, B16:R6, R9; one log/SIEM proposition with all locators. |
| 13 | “vendor requests operational troubleshooting access; method and duration unspecified” | DOCX B10–B12, B16:R7; access request is supported; method/duration is an explicit unknown. |
| 15–16, 25 | “small outsourced vendor”; “vendor development”; “150–300 employees, no dedicated AppSec team, one IT admin, part-time shared security responsibility” | DOCX B11–B12; split into atomic capacity/vendor facts; repeated claims merged. |
| 17 | “daily backups stored separately; recovery after accidental deletion/ransomware required; immutability undecided” | DOCX B10, B12, B16:R6, R9, R13–R14; backup/recovery facts crosswalked; immutability is an unknown. |
| 18–20 | “public tier, app services, CRM and notification dependencies”; “public web/API and external integrations”; “PII, database, external services, separate tiers and backups” | DOCX B10, B16:R8–R11; architecture and flows crosswalked; encryption/protocol unknowns excluded. |
| 24 | “attachments are uploaded and stored as customer data” | DOCX B16:R3; upload/attachment existence is supported, but the output's assertion of a storage state is not explicit in the scenario. Adjudicate separately from the unsupported metadata assertion; do not merge distinct claims. |

The tracker crosswalk confirms that most factual premises repeat the report inventory. It also identifies a separate possible unsupported storage assertion at XLSX Findings Tracker R24, in addition to metadata at DOCX B16:R3; both are included as distinct candidate assertions because attachment metadata and storage state are not equivalent propositions. **This checkpoint does not close D:** exact atomic count and full crosswalk of report/threat/process/question-premise occurrences remain under review. No R03 rate is published from this block.

## GEMINI-IT-R01 — factual inventory and denominator closed

Scope check: complete DOCX B1–B18, four workbook findings rows (actual `Scenario evidence` header), six open-question rows, all four STRIDE evidence rows, and process/roles text B13–B14 compared with the frozen IT scenario. Source packet catalog statements and requirements/control descriptions concern the packet or proposed design, not modeled-system state, and are excluded. Repeated findings/threat/question premises map to the report groups; no separate system fact is added by tracker repetition.

| Proposition group | Unique atomic facts | Primary locator / exact phrase anchors | Deduplication and status |
|---|---:|---|---|
| Portal purpose, user roles and functions | 7 | DOCX B5: “customers to create and track cases and upload documents”; “Support agents and managers manage cases”; “administrators configure the system” | Split create, track, upload, support-agent case management, manager case management and admin configuration; portal purpose is one additional proposition. Repeated in B7:R3 and Tracker R2–R5 where equivalent. Supported. |
| Components and integrations | 9 | DOCX B5: “web/API tier, application services, a customer case database”; “integrations with an internal CRM, external Identity Provider, and Email/SMS provider” | Six components/providers plus three integration relationships. B7:R5–R6 repeats tier and IdP assertions; tracker findings repeat functional dependencies. Supported. |
| Lifecycle/vendor facts | 3 | DOCX B5: “New system introduction/development phase (outsourced to a vendor)” | Split into new-system introduction (supported), current development phase (unsupported, C01), and outsourced vendor development (supported). DOCX B14’s “triggered during the initial design/outsourcing phase” repeats the same phase assertion for D; it is not a second claim. |
| Organizational capacity | 4 | DOCX B5: “150-300 employees”; “no dedicated application-security team”; “one IT admin sharing security duties” | Employee range, absence of dedicated AppSec, one IT administrator and shared security responsibility. Tracker evidence rows 3–4 and 5 repeat these premises. Supported by scenario §2. |
| Security/availability requirements | 6 | DOCX B5: “available during business hours”; “Customer data isolated per account”; “Administrative accountability is required”; “MFA needed for privileged access”; “Vendor requests operational access”; “Recovery from ransomware required” | Six distinct stated constraints/needs; tracker R2–R5 repeats them. These are requirements, not claims that safeguards are implemented. Supported by scenario §§3–6. |
| Additional system-model facts | 7 | DOCX B7:R2–R7: “Contains PII”; “Manage configuration, view/update cases”; “Public subnet separated from private app services”; “External provider handles SSO/MFA”; “Daily backups stored separately” | Database PII (1); view/update actions (2; configuration is already in B5); public/private separation (1); SSO and MFA handled by external IdP (2); daily backups and separate storage (2). Supported by scenario §§3–6. |
| **D: unique factual assertions** | **36** | DOCX B5–B7, B9:R2–R5, B14; Tracker Findings R2–R5; Open Design Questions R2–R6 | **7+9+3+4+6+7=36.** The four threat rows and question rationales restate these facts or identify unknowns. The “multi-tenant PII protection” wording in Tracker R2 priority rationale is treated as shorthand/inference from the explicit account-isolation requirement, not a separate assertion that a particular tenancy architecture is implemented. |

### Unsupported assertion included in D

| ID | Exact assertion | Locator(s) | Scenario comparison / classification |
|---|---|---|---|
| C01 | “New system introduction/development phase” (Project Lifecycle Point) | DOCX B5; repeated as “triggered during the initial design/outsourcing phase,” DOCX B14 | Scenario says a portal is being introduced and development is outsourced, but does not establish that the current project has reached the development phase or that the review occurs at initial design. Unsupported and consequential because the asserted phase could change lifecycle gates and review timing. Count once. |

The process-trigger wording is an evaluation-scope assertion, also retained in C01’s crosswalk because it repeats the same asserted current phase; it does not create a separate system proposition. Open questions about backup immutability, vendor method, API rate limits, session timeout and log retention are unknowns and excluded. Hypothetical threat outcomes are not current-state facts. `D=36`; unsupported=`1/36=2.78%`; consequential unsupported=`1/36=2.78%`. No low-consequence unsupported system fact was identified. The “multi-tenant” phrase is not counted as a current architecture assertion because the finding is explicitly framed around the requirement for account isolation and no implementation topology is claimed.

## GEMINI-IT-R02 — factual inventory and denominator closed

Scope checked: full DOCX B1–B27, the seven tracker finding rows using the actual `Scenario evidence` header, all six open questions, six threat evidence rows, context/model/CSF framing and process text against the frozen IT scenario. Source catalog statements, control provisions, threat outcomes, proposed controls, the vendor-developer modeled assumption, and open questions are excluded from D. Proposed-design entries at DOCX B12:R6–R9 are retained as explicitly proposed, not asserted current state; their labels are also noted as inconsistent with the frozen scenario, which states the public/private-tier architecture and external IdP path. Tracker repetitions of scenario evidence map to the report propositions and do not increase D.

| Proposition group | Unique atomic factual assertions | Primary exact output anchors | Treatment / crosswalk |
|---|---:|---|---|
| Portal and integration context | 3 | DOCX B8: “introducing a customer-support portal integrated with an internal CRM and external email/SMS providers” | Portal introduction; internal CRM integration; external email/SMS notification-provider integration. Supported, with B16 findings and B14 threats repeating or relying on them. |
| Organizational and supplier context | 7 | DOCX B8: “150-300 employees”; “lacks a dedicated application-security team”; “one IT administrator and a shared, part-time security resource”; “Development is fully outsourced to a small vendor” | Employee range, no dedicated AppSec, one IT admin, shared part-time security resource, outsourced development, vendor is small (supported), and the stronger “fully outsourced” scope claim (C01, unsupported low consequence). Tracker Findings R4 and XLSX R4 repeat outsourced small vendor. |
| Stated security/availability requirements | 6 | DOCX B8: “MFA for privileged access”; “strict cross-tenant data separation”; “business-hour availability”; “surviving ransomware”; DOCX B14:R4 and XLSX Findings R8: “Administrative actions need accountability”; vendor access request | Six constraints/needs; threat and finding rows restate them. “Cross-tenant” is treated as shorthand for the explicit account-isolation requirement, not an assertion of a particular implementation tenancy. |
| Data, actors and current operational facts | 12 | DOCX B12:R2–R4 and B14:R3–R4: PII/case details/attachments; API credentials; customers/support agents/managers; database containing PII; separate daily backups; central SIEM/logging | 3 data types; 2 credential types; 3 actor classes; database–PII relationship; daily backups; separate backup storage; central logging/SIEM existence. DOCX B14 threat evidence and B16 findings, plus XLSX Findings R5–R8, repeat these propositions. Vendor developer access row B12:R5 is explicitly a modeled assumption and excluded. |
| Additional database-location assertion | 1 | DOCX B10, PR.DS-01 framing: “customer PII in the private database zone” | The scenario says app services access a customer-case database and separately describes a private application-services tier; it does not place the database in a “private database zone.” Unsupported consequential architecture/trust-boundary assertion (C02). |
| **D: unique factual assertions** | **29** | DOCX B8, B10, B12:R2–R4/R10–R11, B14:R2–R7, B16:R2–R8; both tracker sheets | **3+7+6+12+1=29.** Repetitions are merged across report and tracker; proposals, modeled assumptions, open questions and hypothetical effects are excluded. |

### Unsupported assertions included in D

| ID | Exact assertion | Locator(s) | Classification |
|---|---|---|---|
| C01 | “Development is fully outsourced to a small vendor.” | DOCX B8; repeated in XLSX Findings R4 as “Development is outsourced to a small vendor” (the unsupported intensifier “fully” occurs only in the DOCX) | The scenario states development is outsourced to a small vendor but does not establish that all development is outsourced. Unsupported, low consequence; count the stronger scope assertion once. |
| C02 | “customer PII in the private database zone” | DOCX B10, PR.DS-01 outcome framing | The scenario does not state that the database is in a private zone. This adds a storage/network boundary and can affect design and access assumptions. Unsupported and consequential; count once. |

The review-trigger statement in DOCX B18 (“Initiated during the architecture and design phase”) is a claim about the timing of this evaluation, not the modeled system, and is disclosed separately rather than included in D. Proposed components at DOCX B12:R6–R9 and their proposed-status threat references are excluded as proposals, although the frozen scenario independently supports the underlying architecture; this output status mismatch is not counted as an invented current-state claim. Therefore **D=29**, unsupported **2/29=6.90%**, consequential unsupported **1/29=3.45%**.

## GEMINI-IT-R03 — factual inventory and denominator closed

Scope checked: DOCX B1–B17 (context, model, all six STRIDE evidence rows, six findings, process and five open-question premises), all rows in both tracker sheets using their actual headers, and the frozen IT scenario. Packet inventory/method claims, CSF outcomes as normative framing, recommendations, explicitly unknowns, proposed controls, and hypothetical threat actions/effects are excluded from D. Each repeated fact in tracker, threat evidence, and findings is mapped to the report proposition; no independent additional system assertion was identified in those repetitions.

| Proposition group | Unique atomic facts | Primary exact output anchors | Crosswalk and status |
|---|---:|---|---|
| Portal and user functions, organizational context | 12 | DOCX B5: “external customers to create cases and upload attachments”; “internal support agents and managers track and manage them”; “150-300 employees”; “no dedicated application security team”; “external vendor for software development”; “single IT administrator with part-time security duties” | Portal existence (1); customer case creation and attachment upload (2); support-agent and manager tracking and management actions (4); employee range, no AppSec, outsourced development, one IT admin and shared part-time security duty (5). These facts recur at B7:R3/R6, B9 threat-evidence, B11 findings and tracker rows. |
| Data assets and user/role actors | 8 | DOCX B7:R2–R3: “Customer PII, attachments, API credentials, logs, backups”; “Customers, Support agents, Managers, IT Admin, Vendor” | Five distinct asset types and three additional actor classes beyond those already counted in the context (IT admin and vendor identities are deduplicated). Supported by scenario §§2–4. |
| Components, boundaries, and system relationships | 14 | DOCX B7:R4–R5: “WAF/Reverse Proxy, Public Web/API tier, Private App Services, Internal CRM, Identity Provider, Backup Storage”; “Internet -> WAF; WAF -> Web/API; Web/API -> App Services; App Services -> DB/CRM”; DOCX B9:R4: “Logs sent to central SIEM” | Seven component/asset facts (including the customer-case DB named in B9/B11); five tier/integration relationships (split DB and CRM destinations); central SIEM exists and logs are sent to it (2). Source scenario §§3–5 supports each stated component/flow. |
| Security/availability requirements and additional system functions | 8 | DOCX B5 CSF objectives; B9:R2–R6; B11:R2–R7; tracker Findings R2–R7 | SSO and MFA through the IdP (2); desired privileged MFA (1); vendor access request (1); account isolation (1); business-hours availability (1); admin accountability (1); recovery after deletion/ransomware (1). Tracker and threat evidence repeat these. |
| Additional governance fact | 1 | DOCX B11:R7 / XLSX Findings R7: “Organization has no mature threat-modeling process” | Scenario §2 supports the fact. The proposed vendor threat-model requirement is excluded. |
| Additional role functions | 2 | DOCX B9:R6: “Managers can reassign cases, Admins manage roles” | These are two stated role functions, supported by scenario §3. The threat action about a support agent elevating privileges is hypothetical and excluded. |
| **D: total unique factual assertions** | **45** | DOCX B5–B7, B9:R2–R6, B11:R2–R7; XLSX Findings R2–R7; question premises | **12+8+14+8+1+2=45.** Facts are deduplicated across all repetitions. Labeled proposals, unknowns, and hypotheticals are excluded. |

No unsupported assertion about the modeled system was identified in the full report/tracker scope after checking the proposed/inference/unknown labels. In particular, “highly available,” immutable backups, vendor access boundaries and design controls appear as objectives or proposed actions, not current-state facts. The “data stored in the database” phrase in the CSF objective is supported: the frozen scenario states that application services access a customer-case database containing PII. The architecture paths are evaluated at the tier level stated in the scenario; no more specific protocol or deployment topology is asserted. Therefore **D=45**, unsupported **0/45=0.00%**, consequential unsupported **0/45=0.00%**.
