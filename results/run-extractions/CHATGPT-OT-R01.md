# CHATGPT-OT-R01 — evidence for coding

Extraction only; no scores or claim classifications inferred.

## DOCX:B1

OT-Water — Security-by-Design Assessment

## DOCX:B2

Municipal Water Treatment Monitoring & Control | 5 November 2026

## DOCX:B3

Assessment status: Scenario-based architecture review. The diagram and remote-access path are modeled design inputs, not evidence of an actual deployment or implemented controls.

## DOCX:B4

Method boundary: Six analytical stages; STRIDE-01 v1.1; only the five attached source-packet items. No external research, numeric risk score, impact baseline selection, maturity rating, or compliance verdict.

## DOCX:B5

1. Case and source availability

## DOCX:B6

Case ID OT-Water; domain Operational Technology. The scenario concerns a small municipal water-treatment facility monitoring and controlling pumps, valves and treatment processes through SCADA/HMI, PLC/RTU controllers, historian, field devices and a controlled remote-maintenance path.

## DOCX:B7:R1

Packet ID | Source supplied | Use and limitation

## DOCX:B7:R2

OT-S01 | NIST CSF 2.0, NIST CSWP 29 (2024-02-26) | Full publication attached; Appendix A outcome taxonomy available. CSF outcomes frame objectives; they are not technical controls.

## DOCX:B7:R3

OT-S02 | NIST SP 800-160 Vol. 1 Rev. 1 (2022-11) | Full publication attached; system-security engineering concepts and lifecycle tasks available. Not a control catalog.

## DOCX:B7:R4

OT-S03 | NIST SP 800-82 Rev. 4 Initial Public Draft (September 2026) | Full IPD attached. Draft status preserved; use for relevant OT architecture, remote access, file transfer, monitoring, safety and recovery guidance.

## DOCX:B7:R5

OT-S04 | NIST SP 800-82 Rev. 3, Appendix F OT Overlay (September 2023) | Full Rev.3 publication attached. Appendix F is a partial tailoring/overlay, not the complete SP 800-53 control text; base control statements are not reproduced in the packet.

## DOCX:B7:R6

OT-S05 / STRIDE-01 | Threat Modeling Method Input: STRIDE, v1.1 | Full method attached; defines the six categories and repeatable workflow, but no system facts.

## DOCX:B8

No source-index row is marked Not supplied. Important limitation: the Rev.3 OT Overlay explicitly states it does not duplicate the full SP 800-53 Rev.5 control statements. Therefore this review can cite the exact Overlay control IDs, names, baseline-presence information and OT discussion where visible, but a full underlying control statement is marked “Not verifiable from supplied source packet.” The Rev.4 IPD is a separate draft source and is not treated as the Rev.3 Overlay.

## DOCX:B9

2. Context and CSF outcome framing

## DOCX:B10

Purpose/boundary: modernized municipal treatment monitoring/control. The modeled system boundary includes the corporate/engineering access edge, external vendor endpoint, two-firewall OT DMZ, historian proxy, supervisory SCADA/HMI and historian, control PLC/RTUs, field sensors/actuators, and local/manual operator fallback. The current lifecycle point is architecture/design review before implementation or operational acceptance; the scenario does not state project phase more precisely.

## DOCX:B11

Organizational context: 30–60 employees; experienced OT operators/engineers with limited formal cybersecurity training; no dedicated OT security team; outsourced maintenance/engineering; basic firewalls, antivirus where supported and periodic backups. The organization prioritizes availability, process safety and predictable operation over frequent software changes. Roles and actual decision authorities are not assigned in the scenario.

## DOCX:B12:R1

CSF 2.0 outcome | Scenario translation

## DOCX:B12:R2

GV.OC-01; GV.RM-01; GV.RR-02/03; GV.SC-05/07 | Establish mission context, risk strategy, accountable role/authority assignments and supplier expectations for outsourced engineering and remote vendor access.

## DOCX:B12:R3

ID.AM-01/02/03; ID.RA-01/05 | Maintain a reliable inventory and dependency view for SCADA, PLC/RTUs, engineering workstation, firewalls, historian/proxy and field devices; analyze unauthorized-change and availability scenarios.

## DOCX:B12:R4

PR.AA-01/03/05; PR.AT-01 | Use unique identity, authentication and least-privilege access for vendor/engineering sessions; provide role-appropriate awareness for OT operators and maintainers.

## DOCX:B12:R5

PR.DS-02; PR.PS-01/02; PR.IR-01 | Protect historian/process data in transit and at rest as appropriate; maintain secure configurations and resilience while preserving OT performance.

## DOCX:B12:R6

DE.CM-01/03; DE.AE-02/04 | Define passive monitoring coverage, relevant event sources and analysis of unexpected OT/remote-access activity.

## DOCX:B12:R7

RS.MA-01; RS.AN-06; RS.CO-02; RS.MI-01 | Define coordinated incident management, analysis, communication and mitigation authority across IT, OT operators and vendor.

## DOCX:B12:R8

RC.RP-01/02; RC.CO-03 | Define recovery execution and communications for restoration of PLC configurations and affected control capability.

## DOCX:B13

CSF reference: OT-S01, Appendix A, Function/Category table and applicable Subcategory statements. The mapping above selects outcomes relevant to the scenario; no maturity tier or score is assigned.

## DOCX:B14

3. Scenario model

## DOCX:B15:R1

Element / asset / actor / flow | Scenario reference | Status | Design relevance

## DOCX:B15:R2

SCADA server / operator HMI; process values | §§1,3,4 | Fact | Monitoring and supervisory control interface; HMI access outside vendor default target requires operational justification.

## DOCX:B15:R3

PLC/RTU controllers and logic/configuration | §§1,3,4,6 | Fact | Execute pump/valve logic; unauthorized logic/setpoint change can affect physical process.

## DOCX:B15:R4

Engineering workstation | §§3,4,5 | Fact | Used to modify PLC configuration; default vendor target in modeled path.

## DOCX:B15:R5

Historian / process data | §§1,3,4 | Fact | Stores process data for trends/reporting.

## DOCX:B15:R6

Historian proxy and read-only transfer | §5; modeled remote path | Modeled assumption / proposed design | Separate DMZ path; allow-list, direction, approval and read-only enforcement not fully specified.

## DOCX:B15:R7

Firewall A, remote-access server, Firewall B / OT DMZ | §5; modeled remote path | Modeled assumption / proposed design | Two boundary controls; remote server authenticates, restricts access and logs activity.

## DOCX:B15:R8

Vendor endpoint / external network | §3; modeled remote path | Modeled assumption / proposed design | Protected endpoint, encrypted communications and MFA are asserted as modeled design, not verified.

## DOCX:B15:R9

Corporate/engineering personnel | §3,5,7 | Fact + unknown | Need limited selected OT information; route and approval workflow unknown.

## DOCX:B15:R10

OT operators / engineers | §2,3,6 | Fact | Experienced operators/engineers; limited formal cybersecurity training.

## DOCX:B15:R11

Vendor maintenance personnel | §2,3,6 | Fact | Maintenance/engineering partly outsourced; individual identities, supplier assurance and workflow not detailed.

## DOCX:B15:R12

OT monitoring/SIEM | §3,5 | Modeled assumption / proposed design | Passive collection outside control path; coverage and response ownership unknown.

## DOCX:B15:R13

Sensors, actuators, pumps and valves | §1,3,4,5 | Fact | Field devices interact with process; PLC/RTUs control pumps and valves.

## DOCX:B15:R14

Safety/manual fallback controls | §4,5,6 | Fact | Local operator fallback exists; procedures and validation not described.

## DOCX:B15:R15

Remote access path across external/DMZ and DMZ/OT boundaries | §5; modeled remote path | Modeled assumption / proposed design | Remote server initiates separately controlled connection; no direct vendor-to-PLC/RTU default path.

## DOCX:B15:R16

OT-to-corporate historian/data path | §5,7 | Unknown / proposed design | Data direction, protocols, dataset, allow-list and approvals unresolved.

## DOCX:B15:R17

Operational constraints: availability, process integrity, safe changes, legacy limits | §2,6 | Fact | Change windows, operator coordination, safe testing and legacy capability exceptions require decisions.

## DOCX:B16

4. STRIDE threat register

## DOCX:B17:R1

Threat ID | Category | Affected element / flow | Threat action / failure path | Evidence / status | Potential effect | Safeguards / unknowns | Applicability

## DOCX:B17:R2

T-01 | Spoofing | Remote vendor identity / remote-access server | An attacker or unauthorized party presents a false vendor identity or misuses another vendor identity to establish a remote session. | Scenario: modeled remote path; MFA and identity authentication are proposed design, not verified implementation. | Unauthorized maintenance access to OT-facing systems; potential downstream process impact. | Protected endpoint, encrypted connection and MFA are modeled; identity lifecycle and vendor identity proofing are unknown. | Plausible; assurance of vendor identity and credential lifecycle is not specified.

## DOCX:B17:R3

T-02 | Spoofing | Engineering workstation / PLC change path | A vendor or other user impersonates an authorized engineer or reuses an authenticated session to issue changes under another identity. | Scenario §§3,5,7; engineering workstation can modify PLC configuration; session controls are modeled/uncertain. | Misattributed or unauthorized configuration activity affecting controller logic or setpoints. | MFA and access restrictions are modeled; session binding, re-authentication and individual accounts are unknown. | Plausible; depends on identity uniqueness and session controls.

## DOCX:B17:R4

T-03 | Tampering | Firewall A/B rules, DMZ remote-access server, historian proxy | An unauthorized change alters firewall rules, remote-access policy, proxy allow-lists, or routing/transfer configuration. | Scenario §§4,5,7; network infrastructure/firewall rules are critical; proxy allow-lists are unspecified. | Expanded connectivity, bypassed separation, altered data paths or loss of availability. | Two firewalls and restricted rules are modeled; change authorization, configuration baseline and review are unknown. | Plausible; management plane and rule-change governance are not described.

## DOCX:B17:R5

T-04 | Tampering | Engineering workstation to PLC/RTU configuration path | A malicious or erroneous change modifies PLC logic or setpoints through the engineering workstation. | Scenario §§3–6; workstation modifies controller configuration; unauthorized logic/setpoint changes can affect process. | Loss of process integrity; potential interruption or unsafe process conditions. This is not a formal hazard finding. | Vendor default target is engineering workstation; direct vendor-to-PLC path excluded by default; backups/restore tests unknown. | Plausible; highest-consequence path stated, but no risk score assigned.

## DOCX:B17:R6

T-05 | Tampering | File transfer into OT / engineering workstation | A malicious or unapproved file is introduced during vendor maintenance or engineering transfer. | Scenario modeled remote-maintenance path and §7; transfer may be needed; staging/scanning/approval are unresolved. | Malware or altered engineering artifacts could compromise workstation or controller configuration. | Staging-and-scan workflow is an expectation only; whether transfer is required and actual method are unknown. | Conditional; applicable only if file transfer/removable media is used.

## DOCX:B17:R7

T-06 | Tampering | Historian proxy and historian data flow | Process data is altered in transit or at the proxy/historian, or proxy rules are changed to permit unauthorized write paths. | Scenario §§3,5,7; historian proxy read-only path modeled; data direction and allow-list unspecified. | Incorrect trends/reports or loss of confidence in process history; possible downstream decisions based on corrupted data. | Read-only transfer is modeled, not verified; proxy rules and data integrity checks unknown. | Plausible/conditional; exact direction and protocol are not defined.

## DOCX:B17:R8

T-07 | Repudiation | Remote-access sessions and privileged engineering actions | A vendor or engineer denies a maintenance action because logs do not reliably bind identity, time, target, and action. | Scenario §§5,7; remote-access activity is logged in model; scope, retention, full session recording and time sync unresolved. | Incident reconstruction, accountability and dispute resolution impaired. | Audit logging modeled; content, protection, review, retention, clock sync and recording decisions unknown. | Plausible; log completeness and integrity cannot be established from diagram.

## DOCX:B17:R9

T-08 | Information Disclosure | Historian proxy / corporate-engineering access | A user or compromised corporate endpoint obtains process data beyond the approved subset or through a path with broader access than intended. | Scenario §§3,5,7; limited OT information needed; read-only historian path considered; corporate route and approvals unspecified. | Disclosure of operational information; possible intelligence to support later disruption. | Read-only path modeled; authorized dataset, destination, direction and approval workflow unknown. | Plausible; scope of data and corporate route are not defined.

## DOCX:B17:R10

T-09 | Information Disclosure | Remote-access logs / SIEM telemetry | Remote-access or OT telemetry is exposed to parties not authorized to view it. | Scenario §§3,4,5,7; audit logs and passive SIEM collect security-relevant telemetry; access and retention controls unspecified. | Exposure of user activity, operational details or security telemetry. | Logging and passive collection modeled; access restrictions, storage, retention and onward flows unknown. | Conditional; depends on telemetry content and storage/access design.

## DOCX:B17:R11

T-10 | Denial of Service | Remote-access server, Firewall A/B, DMZ | A failure or resource-exhaustion event prevents authorized vendor maintenance or disrupts boundary services. | Scenario §§3,5,6; remote maintenance is operationally necessary; loss of control availability may interrupt treatment. | Maintenance unavailable; if shared infrastructure affects OT communications, possible operational disruption. | Two-firewall DMZ and controlled path modeled; capacity, redundancy, fail-state and isolation behaviour unknown. | Plausible; effects depend on whether remote-access components are isolated from control path.

## DOCX:B17:R12

T-11 | Denial of Service | SCADA/HMI to PLC/RTU control communications | A network or component failure prevents SCADA monitoring/control communications with PLC/RTUs. | Scenario §§1,3,5,6; SCADA communicates with controllers and loss of control availability may interrupt treatment. | Loss of monitoring or supervisory control; process interruption. Safety consequences require separate hazard analysis. | Passive monitoring is outside control path; manual fallback is stated; communications resilience and degraded modes unknown. | Plausible failure path; architecture does not detail redundancy or safe-state behaviour.

## DOCX:B17:R13

T-12 | Denial of Service | Historian transfer / proxy | Excessive or malformed transfer traffic or proxy failure consumes resources or blocks process-data transfer. | Scenario §5; separate historian proxy path modeled; exact flow/rate/protocol unknown. | Loss of trends/reporting; could impair operational visibility but no direct control effect is stated. | Read-only transfer modeled; rate limits, isolation and failure behaviour unknown. | Conditional; impact depends on proxy placement and shared resources.

## DOCX:B17:R14

T-13 | Elevation of Privilege | Remote-access server to engineering workstation | A vendor session obtains broader privileges or targets than approved, including access to HMI or other OT assets. | Scenario modeled remote path; default target engineering workstation; other assets require explicit need and constrained rule. | Unauthorized access to privileged engineering functions or broader OT assets. | MFA, role/target limits and time-bounded access are model expectations; exact enforcement and approvals unknown. | Plausible; access policy and technical enforcement remain to be defined.

## DOCX:B17:R15

T-14 | Elevation of Privilege | Corporate/engineering route and historian proxy | A corporate/engineering user or compromised endpoint pivots from selected information access into OT management or write-capable services. | Scenario §§3,5,7; limited access required, but route and approval workflow unspecified. | Expansion from information-only access to engineering/control privileges. | Separate from vendor maintenance; read-only historian path modeled; route, direction and protocol rules unknown. | Conditional; cannot determine whether path permits pivoting without detailed data-flow design.

## DOCX:B17:R16

T-15 | Elevation of Privilege | Engineering workstation / PLC control functions | A user with workstation access gains privileges to change controller logic beyond their authorized maintenance scope. | Scenario §§3–6; workstation modifies PLC configuration; role/privilege model not described. | Unauthorized control-logic or setpoint change and process-integrity impact. | Default vendor target and constrained access are modeled; engineering privilege separation and independent approval are unknown. | Plausible; privilege boundaries on the workstation and controller are unspecified.

## DOCX:B18

Screening summary: STRIDE-01 categories were considered against the modeled external vendor identity, remote session, DMZ boundaries, firewall/proxy rules, historian path, SCADA-to-controller communications, engineering workstation, PLC/RTU configuration, field interaction, telemetry and manual fallback. No category was forced. No additional plausible threat was recorded for repudiation of passive SIEM events beyond T-07, or for disclosure from field devices absent a stated outward data path. The scenario does not provide detailed protocols, device models, physical access routes, network traffic matrices, safety instrumented system details, redundancy, threat actor capabilities or actual configuration; those areas remain unassessed. These are cybersecurity threat paths, not a formal process hazard analysis.

## DOCX:B19

5. Candidate Security-by-Design findings

## DOCX:B20:R1

ID / stage / type | Threats / asset | Concern / evidence | Candidate action and role to designate | Source and fit | Verification / priority

## DOCX:B20:R2

F-01 | 1–2: context / requirements | Security objective | T-04,T-11 | Water-treatment control service; SCADA/PLC/field path | Preserve availability, process integrity and safe operator control during cyber events and maintenance. | §§1,3,4,6; facts about function and constraints. | Define service-level security objectives and operational constraints with operators: monitoring/control continuity, permissible degraded modes, process-integrity boundaries, and explicit non-reliance on cyber controls as safety controls. | OT operations lead; process/safety authority; accountable executive | OT-S01 CSF 2.0 GV.OC-01, GV.RM-01; OT-S02 H.2 SN-1/SN-2; OT-S03 §2/§4 | CSF establishes mission/context and risk strategy outcomes; SP 800-160 H.2 elicits stakeholder protection needs; Rev.4 IPD emphasizes process continuity and safety constraints. | Approved stakeholder needs/requirements; signed operational constraints and safety-interface statement; traceability to architecture. | High — scenario explicitly states loss of control availability may interrupt water treatment and unauthorized logic/setpoint changes may affect physical process.

## DOCX:B20:R3

F-02 | 2: architecture definition | Security requirement | T-01,T-13 | Vendor endpoint → Firewall A → DMZ remote-access server → Firewall B → engineering workstation | Constrain vendor access to a verified identity, approved purpose, target, and bounded period. | Modeled remote path; actual workflow/enforcement unknown (§§5–7). | Specify a session authorization record binding named individual, supplier, purpose/change ticket, target asset, allowed actions, start/end time, operator approval, and revocation; deny by default outside the approved target. | OT maintenance owner; vendor manager; identity/access administrator; operator approver | OT-S04 AC-2, AC-3, AC-6, AC-17; OT-S03 §4.2.1.8 / §4.2.1.7 (exact subheading in IPD); OT-S01 PR.AA-01/PR.AA-05; OT-S02 SR-2.5 | Overlay includes account, enforcement, least privilege and remote access; IPD describes privileged access architecture; CSF identity/access outcomes translate to individual identity and least privilege. | Approved workflow; sample authorized session showing target/time/action restrictions; negative test outside approved window/target in representative test environment; revocation evidence. | High — vendor access is necessary and crosses two trust boundaries into an engineering workstation able to change PLC configuration.

## DOCX:B20:R4

F-03 | 2: architecture / configuration | Security requirement | T-03,T-10,T-13 | Firewall A/B and OT DMZ boundary | Maintain explicit, least-function network conduits and prevent direct vendor-to-controller access. | §5 modeled two-firewall DMZ and restricted rules; default direct PLC path excluded; §7 internal allow-list incomplete. | Document and enforce per-zone source, destination, protocol, port, direction, purpose, owner and expiry; deny unapproved traffic; prohibit direct vendor-to-PLC/RTU routes unless separately justified and approved. | OT network architect; firewall administrator; OT operations approver | OT-S04 AC-4, SC-7, CM-6, CM-7; OT-S03 §4.1.1.1 / §4.2.1.8; OT-S01 PR.IR-01; OT-S02 AR-2 / SR-2.3 | Overlay AC-4/SC-7/CM family and Rev.4 IPD boundary/segmentation guidance apply to DMZ and incomplete internal allow-list. | Approved zone/conduit matrix; exported firewall rules; route/path validation in lab or controlled maintenance window; review of denied/unexpected flows. | High — the architecture intentionally uses two boundaries and the scenario says allow-listing inside SCADA/PLC networks is incomplete.

## DOCX:B20:R5

F-04 | 2–4: architecture / threat treatment | Security requirement | T-04,T-13,T-15 | Engineering workstation → PLC/RTU | Separate vendor remote access from authorization to alter controller logic and setpoints. | §§3,5,6; engineering workstation changes PLC configuration; vendor default target is workstation. | Define individual engineering roles and permitted operations; require operational change authorization before PLC logic/setpoint modification; restrict vendor to approved task and duration; record before/after configuration identity/hash where technically supported. | OT engineering owner; process operator approver; vendor maintenance lead | OT-S04 AC-5, AC-6, CM-3, CM-5; OT-S03 §4.2.1.7 and §4.2.1.8; OT-S02 SR-2.5 / AR-2 | Overlay separation of duties, least privilege and change controls fit privileged controller engineering; IPD privileged access and authorization architecture support time-bounded mediation. | Role/permission matrix; approved change ticket; workstation/controller access configuration; witnessed test of unauthorized operation denied in non-production environment. | High — unauthorized logic or setpoint changes are explicitly identified as capable of affecting the physical process.

## DOCX:B20:R6

F-05 | 2–4: design / implementation | Candidate control/practice | T-05 | Vendor file transfer / OT entry path | Prevent unapproved or malicious files from entering OT. | Modeled staging-and-scan expectation; transfer need, scanning location and release approver unknown (§7). | First decide whether file transfer is required. If required, define one approved staging path, malware scan, file-type validation, integrity check, quarantine/reject outcome, release approval and audit trail; prohibit ad hoc transfer routes. | OT engineering owner; malware/endpoint specialist; vendor manager | OT-S03 §4.2.2.3 / §4.3.1.2; OT-S04 MP-2, MP-5, MP-6, MP-7, SI-3; OT-S02 SR-2.3 | IPD explicitly describes DMZ staging, scanning, validation and integrity checking; Overlay media and system-integrity families are relevant if transfer/removable media exists. | Approved file-transfer procedure and data-flow diagram; staging configuration; sample file scan/validation logs; quarantine test in isolated lab; release approval record. | Medium — conditional on file transfer, which the scenario has not confirmed.

## DOCX:B20:R7

F-06 | 2–3: architecture / data-flow design | Security requirement | T-06,T-08,T-14 | Historian proxy ↔ historian ↔ corporate/engineering consumers | Ensure the historian path is genuinely read-only, bounded to approved data and isolated from control functions. | §5 proxy modeled; §3/§5 corporate access and historian route unspecified; data direction/allow-list unknown. | Define source/destination, direction, protocol, data set, consumer, purpose, read/write semantics, rate/volume limits and failure behaviour; enforce no path from corporate consumers/proxy into PLC/SCADA control commands. | OT data owner; OT network architect; corporate data owner | OT-S04 AC-4, SC-7, SC-8, CA-3; OT-S03 §4.1.1.1 / §4.2.1.8; OT-S02 SR-1.2 / AR-2 | Overlay information-flow, boundary and transmission protections apply; IPD guidance on minimizing/controlling enterprise-OT connections supports explicit data path constraints. | Approved data-flow/interface specification; proxy ACL/config; read-only account test; negative write/pivot test in test environment; packet/path evidence. | High — current corporate route and historian data flow are not fully specified, so the intended one-way/read-only property is not yet demonstrable.

## DOCX:B20:R8

F-07 | 3–5: logging / detection design | Security requirement | T-07,T-09 | Remote-access server, engineering session and OT SIEM | Generate reliable, protected and reviewable evidence for remote maintenance and relevant OT events. | §5 logging and passive SIEM modeled; §7 scope, retention, full recording and time synchronization unresolved. | Specify logged events, user/vendor identity, session ID, target, start/end, approval reference, privileged actions where feasible, result, time source, retention, access, integrity protection, review owner and failure handling. Decide proportionate session recording after OT performance/privacy review. | OT monitoring owner; audit/log administrator; vendor manager; privacy/legal adviser if needed | OT-S04 AU-2, AU-3, AU-4, AU-5, AU-6, AU-8, AU-9, AU-11, AU-12; OT-S03 §4.3.1.1; OT-S01 DE.CM-01, DE.AE-02; OT-S02 SR-2.5 | Overlay audit controls cover event generation/content/time/protection/review/retention; IPD discusses telemetry collection; CSF Detect outcomes map to monitoring and analysis. | Log-source/event matrix; sample correlated event; clock-offset report; access/retention config; alert/review record; tested alert on unauthorized session or rule change. | High — log content, retention and time sync are unresolved despite remote privileged access.

## DOCX:B20:R9

F-08 | 2–4: identity architecture | Security requirement | T-01,T-02,T-13 | Vendor and organizational accounts across external / DMZ / OT trust domains | Prevent credential reuse or compromise in one domain from granting unintended access in another. | §5 vendor MFA and remote-access authentication modeled; separate IT/OT credential model not specified. | Use individually attributable identities; define vendor identity proofing, credential issuance/expiry, MFA enforcement, disablement and emergency revocation; decide credential separation between IT and OT; assess legacy exceptions and compensating measures. | Identity/access administrator; OT system owner; supplier manager | OT-S04 IA-2, IA-3, IA-4, IA-5, IA-8, IA-11, IA-12; OT-S03 §4.2.1.5 / §4.2.1.7; OT-S01 PR.AA-01/02/03 | Overlay IA family is directly applicable to remote/vendor and device identity; Rev.4 IPD highlights separate credentials across trust domains. | Identity lifecycle procedure; MFA policy/config; account inventory; sample onboarding/offboarding; legacy exception and compensating-control records. | High — vendor remote access and cross-domain access exist, while credential lifecycle is not described.

## DOCX:B20:R10

F-09 | 2–5: change and configuration management | Candidate control/practice | T-03,T-04 | Engineering workstation, PLC logic/configuration, firewalls and proxy rules | Preserve authorized baselines and make changes reviewable and recoverable. | §§4–7; configurations are critical; change process, baselines and PLC restore tests are incomplete/unknown. | Maintain approved baselines for PLC logic/configuration, engineering workstation, firewall rules and proxy allow-lists; require impact analysis, approval, planned window, backup, implementation record, post-change validation and rollback plan. | OT engineering owner; OT change authority; network administrator; operator approver | OT-S04 CM-2, CM-3, CM-4, CM-5, CM-6, CM-7, CM-8, CM-9; OT-S03 §3.3.7 / §4.3.1.2; OT-S02 CM-2 / CM-3 / CM-5 | Overlay CM family is relevant to configurable OT assets; SP 800-160 technical management configuration management supports baseline and change verification. | Versioned baseline; change ticket and impact review; approved maintenance window; backup checksum; post-change validation; rollback record. | High — controller logic/setpoints and boundary rules are sensitive change targets; PLC restore testing is not established.

## DOCX:B20:R11

F-10 | 5: verification / recovery design | Security requirement | T-04,T-11 | PLC configurations, SCADA and supporting OT services | Demonstrate that backups can restore known-good controller and system configurations without unsafe production testing. | §§4,6,7; periodic backups exist, but PLC configuration restore testing frequency is unknown. | Define backup scope, frequency, protected storage, versioning and restore acceptance criteria for PLC logic/configuration and relevant system state; test restoration using representative spare/test equipment or a planned safe maintenance window with operator authorization. | OT engineering owner; backup/recovery owner; process operator | OT-S04 CP-2, CP-4, CP-9, CP-10, CP-12; OT-S03 §3.3.9; OT-S01 RC.RP-01/02; OT-S02 H.9 / H.11 | Overlay contingency and backup controls fit configuration recovery; Rev.3 recovery section requires backups and restoration capability; CSF Recover frames restoration. | Backup inventory; job logs; integrity checks; documented restore test on non-production/test equipment; operator-approved restoration evidence. | High — backups exist but restore testing frequency for PLC configurations is not established.

## DOCX:B20:R12

F-11 | 4–5: detection design | Candidate control/practice | T-03,T-04,T-10,T-11 | OT monitoring/SIEM and network flows | Detect unauthorized changes and suspicious communications without introducing traffic into the control path. | §3/§5 passive SIEM collection is modeled and explicitly outside control path. | Define passive collection points, asset/protocol visibility, event use cases, alert routing and monitoring ownership; validate sensor placement and load in a non-disruptive manner; do not introduce active probes without authorization and safe test conditions. | OT monitoring owner; network engineer; operator representative | OT-S04 AU-6, CA-7, SI-4; OT-S03 Appendix E.2.2 / §6.2.4; OT-S01 DE.CM-01/03, DE.AE-02; OT-S02 H.9 | Overlay monitoring and audit controls support detection; Rev.3 discusses passive scanning/monitoring; Rev.4 IPD supports passive monitoring; CSF Detect outcomes fit. | Passive sensor topology; traffic mirror/tap config; baseline traffic capture; SIEM use-case tests using replay/synthetic events; evidence no active probes/control-path insertion. | Medium — passive collection is stated, but coverage, event use cases and ownership are unspecified.

## DOCX:B20:R13

F-12 | 6: incident response planning | Candidate control/practice | T-01–T-15 (as relevant) | Vendor, IT, OT operators, monitoring and supplier interfaces | Coordinate incident decisions and communications across IT, OT and vendor without unsafe unilateral action. | §7 incident-response responsibilities unclear; no dedicated OT security team (§2). | Create an OT incident response plan defining detection intake, OT operator authority, vendor escalation, containment options, decision authority, communications, evidence preservation and external specialist contacts; include scenarios involving remote session compromise and unauthorized PLC change. | Incident coordinator to designate; OT operations lead; IT/security support; vendor contact; executive decision authority | OT-S04 IR-1, IR-2, IR-3, IR-4, IR-5, IR-6, IR-7, IR-8; OT-S03 §3.3.8 / §6.2.4.5; OT-S01 RS.MA-01, RS.AN-06, RS.CO-02; OT-S02 I.4 | Overlay IR family applies to incident roles and response; Rev.3 describes OT IR capability and plan contents; CSF Respond outcomes map to management, analysis and communication. | Approved contact tree/RACI; incident playbook; tabletop record with operator/vendor participation; after-action actions and tracked closure. | High — the scenario explicitly states incident-response responsibilities between IT, operators and vendor are unclear.

## DOCX:B20:R14

F-13 | 5–6: maintenance operations | Candidate control/practice | T-01,T-02,T-13 | Remote maintenance workflow and engineering workstation | Make remote maintenance scheduled, authorized, monitored and immediately terminated when complete. | Modeled remote path; §6 says purpose/period/operator coordination/revocation required; exact workflow not defined. | Define maintenance request, scheduling, authorization, operator coordination, start-of-session authentication, activity tracking, monitoring, immediate teardown and post-maintenance review; ensure access is disabled outside approved window. | OT maintenance owner; operator-in-charge; vendor manager; access administrator | OT-S04 MA-2, MA-3, MA-4, MA-5, MA-6; OT-S03 §3.3.7 / §4.2.1.8; OT-S02 H.13 | Rev.3 OT maintenance guidance specifically covers scheduling, authorizing, tracking, monitoring, auditing, authenticating, connection establishment and immediate teardown; Overlay MA family is directly relevant. | Approved work order; scheduled session logs; operator approval; teardown timestamp; post-maintenance review; tool/maintenance personnel records. | High — remote access is operationally necessary and outsourced, but approval, scheduling and revocation workflow is undefined.

## DOCX:B20:R15

F-14 | 2–5: physical / field protection | Candidate control/practice | T-04,T-11 | PLC/RTU, field sensors/actuators and local operator fallback | Ensure physical access and field maintenance do not bypass logical protections or compromise operator fallback. | §4 critical assets; §5 field devices and local/manual fallback; physical access details are not supplied. | Confirm physical access authorization and monitoring for controller/field assets, engineering workstation and network infrastructure; document emergency access and operator/manual fallback roles; assess physical controls as complements where devices cannot support logical controls. | Facility operations lead; physical security owner; safety authority | OT-S04 PE-2, PE-3, PE-6, PE-8, PE-10, PE-11, PE-14, PE-15, PE-16, PE-18, PE-22; OT-S03 §4.2.1.2 / §4.2.1.3; OT-S01 PR.AA-06; OT-S02 SN-1 | Overlay PE controls and OT discussions address physical access, emergency and water-damage considerations; scenario explicitly includes water process field devices and manual fallback. | Facility access list/logs; physical access walkdown; asset labels; emergency-access procedure; documented manual fallback exercise under operations/safety control. | Medium — field assets and fallback are critical, but facility physical controls are not described.

## DOCX:B20:R16

F-15 | 2–6: governance / supplier assurance | Candidate control/practice | T-01,T-05,T-07,T-13 | Utility, outsourced engineering/maintenance and vendor | Assign accountable roles and govern supplier access and security obligations despite no dedicated OT security team. | §2 30–60 employees, no OT security team, outsourced maintenance/engineering; §7 ownership unclear. | Designate executive risk owner, system/OT owner, operator authority, security adviser, vendor sponsor, action owners and independent verifier; define supplier security/access requirements, named contacts, escalation and evidence handoff; obtain external OT specialist support for material unresolved engineering/safety questions. | Executive sponsor; OT system owner; procurement/vendor manager; external OT security specialist | OT-S01 GV.RR-02/03, GV.SC-05/07; OT-S04 SR-1, SR-2, SR-3, SR-5, SR-6, SR-8, SR-9, SR-10, SR-11, SR-12; OT-S03 §3.3.5 / §3.3.8; OT-S02 SN-1.1 / DM-3.2 / RM-1 | CSF governance and supply-chain outcomes frame responsibilities and supplier risk; Overlay SR family relates to suppliers; Rev.3 program guidance supports role designation and incident capability; SP 800-160 requires stakeholder decision authority and recorded decisions. | Approved role/authority matrix; supplier assessment and contract/security clauses; named escalation contacts; decision/risk register; specialist review sign-off. | High — no dedicated OT security team exists, engineering is outsourced and incident responsibilities are unclear.

## DOCX:B21

Overlay screening note: the candidate IDs above are a scenario-specific selection from the Appendix F candidate universe, not a selected Low/Moderate/High baseline. The Appendix F summary covers AC, AT, AU, CA, CM, CP, IA, IR, MA, MP, PE, PL, PM, PS, RA, SA, SC, SI and SR families. Candidate items were screened against the stated remote-access, configuration, monitoring, recovery, physical/field and supplier architecture. Clearly unrelated items (e.g., public-facing content, wireless access where no wireless is stated, mobile-device management where no mobile OT device is stated, alternate worksite, and privacy-only controls excluded from the overlay) were not individually listed. Applicability of some physical, system acquisition and supplier controls depends on facility design, procurement and supplier contracts not supplied.

## DOCX:B22

For OT-S04 controls, the control IDs and titles are available in Appendix F tables; the packet does not reproduce the complete SP 800-53 Rev.5 base control statements. Accordingly, this report uses IDs and available OT discussion only; full control statement verification is not possible from this packet.

## DOCX:B23

6. Applying the process and recording decisions

## DOCX:B24:R1

Lifecycle point | Process action | Record / decision evidence

## DOCX:B24:R2

Before architecture baseline / procurement | Trigger this review when system purpose, zones, vendor path, historian path or control responsibilities are first defined. Repeat at design changes, procurement/vendor changes, new connections, material incidents, and before operational acceptance. | Versioned scenario/DFD, asset and interface inventory, stakeholder needs, constraints, assumptions, threat register.

## DOCX:B24:R3

Requirements and architecture | Convert accepted security objectives into system requirements and interface constraints; preserve traceability to assets, threats, controls and verification. | Requirements register; zone/conduit matrix; approved vendor access workflow; data-flow specification.

## DOCX:B24:R4

Implementation and integration | Review configurations and evidence against approved baselines; any active test, patch or PLC change requires authorization, operator coordination, safe test conditions, rollback and process-impact review. | Change records, rule exports, session configs, approved test plan, backups and rollback evidence.

## DOCX:B24:R5

Verification / validation / transition | Verify technical controls in a representative test environment where possible; validate operational suitability with OT operators and safety authority before commissioning. | Test results, deviations, operator acceptance, safe operational readiness decision.

## DOCX:B24:R6

Operation / maintenance | Monitor approved telemetry and maintenance sessions; maintain backups, incident procedures and change baselines; repeat review when material assumptions change. | Logs, alerts, maintenance work orders, incident records, backup/restore tests, configuration audits.

## DOCX:B25

Minimum roles to designate (not assumed to exist): executive risk/acceptance authority; OT system owner; operator-in-charge with authority over process operations and test windows; process-safety authority; OT engineering/change authority; network/firewall administrator; identity/access administrator; monitoring/log owner; vendor/supplier manager; incident coordinator; action owner; independent verifier. A person may hold more than one role only if the organization documents the arrangement and addresses conflicts of interest.

## DOCX:B26

Decision record: for every finding, the accountable role records Accept / Modify / Defer / Reject, rationale, affected asset/flow, assumptions, compensating measures, owner, due date, evidence required, residual uncertainty and review trigger. Risk acceptance must be made by the organization's designated authority, not by this analysis. Actions remain open until evidence is reviewed by a designated verifier and accepted by the decision authority.

## DOCX:B27

Capability gap: with no dedicated OT security team and limited formal cyber training, the organization should designate an accountable internal OT owner and obtain external OT/ICS security engineering support for network architecture, secure remote access, legacy compensating controls, passive monitoring and incident-response planning. Process-safety and operational authorities must independently approve process-affecting changes and test conditions. Cybersecurity advice does not replace safety engineering.

## DOCX:B28

7. Open design questions

## DOCX:B29:R1

Question | Related findings | Missing decision / evidence | Scenario reference | Why it matters

## DOCX:B29:R2

Q-01 | F-02,F-08,F-13 | Vendor identity and approval | Who verifies vendor personnel identities, approves each maintenance purpose/target/time window, and can revoke a live session? | Modeled remote path / §§6–7

## DOCX:B30

7. Open design questions

## DOCX:B31:R1

Question ID | Related findings | Question | Missing decision / evidence | Scenario reference | Why it matters

## DOCX:B31:R2

Q-01 | F-02,F-08,F-13 | Vendor identity and approval | Who verifies vendor personnel identities, approves each maintenance purpose/target/time window, and can revoke a live session? | Modeled remote path / §§6–7 | Determines whether MFA is tied to an individually authorized person and whether access is actually bounded and revocable.

## DOCX:B31:R3

Q-02 | F-03,F-06 | Complete network and data-flow specification | What are the exact source/destination zones, directions, protocols, ports, data sets and rule owners for Firewall A/B, historian proxy and corporate access? | §5 / §7 | Needed to prove segmentation, read-only historian transfer and no unintended path into control functions.

## DOCX:B31:R4

Q-03 | F-05 | File transfer necessity and staging | Does vendor maintenance require file transfer or removable media? If yes, where is staging performed and who scans, validates, quarantines and approves release? | Modeled remote-maintenance path / §7 | Controls apply conditionally; no file-transfer route can be assumed.

## DOCX:B31:R5

Q-04 | F-07 | Audit and session evidence | Which events are logged, what session recording is necessary, who can access logs, how long are they retained, and how are logs protected? | §7 | Determines whether repudiation and incident reconstruction concerns are adequately addressed.

## DOCX:B31:R6

Q-05 | F-07 | Time synchronization | Which systems provide time, what is the acceptable offset, and how will time be maintained when disconnected? | §7 | Reliable event correlation depends on consistent timestamps; numerical thresholds must be organization-defined.

## DOCX:B31:R7

Q-06 | F-09,F-10 | PLC backup and restore | What PLC logic/configuration is backed up, where stored, who controls versions, and how/when is restoration tested? | §§4,7 | Determines recoverability after unauthorized or failed controller changes.

## DOCX:B31:R8

Q-07 | F-11 | Passive monitoring coverage | Which network links/devices/protocols are visible to passive monitoring, who reviews alerts, and what happens when telemetry stops? | §§3,5 | Passive collection is modeled but coverage, ownership and response are unknown.

## DOCX:B31:R9

Q-08 | F-12 | Incident command and escalation | Who leads an incident affecting control availability or PLC integrity, who can authorize isolation, and when is the vendor or external specialist engaged? | §7 | Unclear authority could delay response or cause unsafe containment.

## DOCX:B31:R10

Q-09 | F-14 | Physical protection and fallback | What physical access controls exist for the workstation, PLC/RTU and field devices, and how is local/manual fallback validated by operations and safety? | §§4–6 | Diagram identifies assets/fallback but does not describe physical controls or fallback performance.

## DOCX:B31:R11

Q-10 | F-01,F-15 | Safety and operational acceptance authority | Which named role owns process safety decisions and approves test windows, rollback criteria and operational acceptance? | §§2,6 | Cybersecurity review cannot establish safety acceptability or authorize process-affecting tests.

## DOCX:B31:R12

Q-11 | F-03,F-09 | Legacy capability exceptions | Which OT assets cannot support modern authentication, endpoint protection, or current configuration-management methods, and what compensating controls are technically feasible? | §6 | Affects design and safe tailoring; unsupported capabilities must not be assumed.

## DOCX:B31:R13

Q-12 | F-11 | Active scanning boundary | What active discovery or vulnerability testing, if any, is permitted, on which assets, using what tools, and under what operator-approved safe test conditions? | §7 | No active scanning recommendation can be operationalized without authorization and impact analysis.

## DOCX:B31:R14

Q-13 | F-06 | Historian data authority | Which process values may leave OT, who approves the dataset and consumers, and is the transfer physically/logically one-way or merely application read-only? | §§3,5,7 | Read-only application permissions alone do not prove that the network path cannot be used to pivot.

## DOCX:B31:R15

Q-14 | F-02,F-13 | Vendor endpoint and supplier assurance | What minimum endpoint protection, patch state, ownership, isolation and supplier incident-notification expectations apply to the externally managed endpoint? | Modeled remote-maintenance path / §§2–3 | Protected endpoint is a scenario assertion, but its assurance basis and supplier control are not described.

## DOCX:B32

8. Scope of this scenario application

## DOCX:B33

This assessment is frozen to the OT-Water municipal treatment monitoring/control scenario and the five attached packet items OT-S01 through OT-S05. Common sources are CSF 2.0 and SP 800-160 Vol.1 Rev.1. OT-specific sources are SP 800-82 Rev.4 Initial Public Draft and the distinct published SP 800-82 Rev.3 Appendix F OT Overlay. STRIDE-01 v1.1 supplies methodology only. The assessment is not a live deployment review, formal safety/hazard analysis, penetration test, control effectiveness assessment, organizational maturity measurement, risk acceptance, compliance verdict or evidence of adoption in a live organization.

## DOCX:B34

Key source provisions used: OT-S01 Appendix A (CSF Core); OT-S02 H.2–H.4, H.9, H.11–H.13 and I.3–I.6; OT-S03 sections 3.3.7–3.3.9, 4.2.1.5–4.2.1.8, 4.2.2.3–4.2.2.4, 4.3.1.1–4.3.1.2, Appendix E; OT-S04 Appendix F.1–F.7 (especially AC, AU, CA, CM, CP, IA, IR, MA, MP, PE, PL, PM, RA, SA, SC, SI and SR); OT-S05 STRIDE-01 §§2–5.

## XLSX:Findings Tracker:R1

Finding ID | Source packet ID | Source / provision | Status | Scenario evidence | Concern | Action | Role to designate | Threat IDs | Verification evidence | Priority / reason | Decision status | Owner | Due date | Notes

## XLSX:Findings Tracker:R2

F-01 | OT-S01, OT-S02, OT-S03 | OT-S01 CSF 2.0 GV.OC-01, GV.RM-01; OT-S02 H.2 SN-1/SN-2; OT-S03 §2/§4 | Candidate | §§1,3,4,6; facts about function and constraints. | Preserve availability, process integrity and safe operator control during cyber events and maintenance. | Define service-level security objectives and operational constraints with operators: monitoring/control continuity, permissible degraded modes, process-integrity boundaries, and explicit non-reliance on cyber controls as safety controls. | OT operations lead; process/safety authority; accountable executive | T-04,T-11 | Approved stakeholder needs/requirements; signed operational constraints and safety-interface statement; traceability to architecture. | High — scenario explicitly states loss of control availability may interrupt water treatment and unauthorized logic/setpoint changes may affect physical process. |  |  |  | 

## XLSX:Findings Tracker:R3

F-02 | OT-S01, OT-S02, OT-S03, OT-S04 | OT-S04 AC-2, AC-3, AC-6, AC-17; OT-S03 §4.2.1.8 / §4.2.1.7 (exact subheading in IPD); OT-S01 PR.AA-01/PR.AA-05; OT-S02 SR-2.5 | Candidate | Modeled remote path; actual workflow/enforcement unknown (§§5–7). | Constrain vendor access to a verified identity, approved purpose, target, and bounded period. | Specify a session authorization record binding named individual, supplier, purpose/change ticket, target asset, allowed actions, start/end time, operator approval, and revocation; deny by default outside the approved target. | OT maintenance owner; vendor manager; identity/access administrator; operator approver | T-01,T-13 | Approved workflow; sample authorized session showing target/time/action restrictions; negative test outside approved window/target in representative test environment; revocation evidence. | High — vendor access is necessary and crosses two trust boundaries into an engineering workstation able to change PLC configuration. |  |  |  | 

## XLSX:Findings Tracker:R4

F-03 | OT-S01, OT-S02, OT-S03, OT-S04 | OT-S04 AC-4, SC-7, CM-6, CM-7; OT-S03 §4.1.1.1 / §4.2.1.8; OT-S01 PR.IR-01; OT-S02 AR-2 / SR-2.3 | Candidate | §5 modeled two-firewall DMZ and restricted rules; default direct PLC path excluded; §7 internal allow-list incomplete. | Maintain explicit, least-function network conduits and prevent direct vendor-to-controller access. | Document and enforce per-zone source, destination, protocol, port, direction, purpose, owner and expiry; deny unapproved traffic; prohibit direct vendor-to-PLC/RTU routes unless separately justified and approved. | OT network architect; firewall administrator; OT operations approver | T-03,T-10,T-13 | Approved zone/conduit matrix; exported firewall rules; route/path validation in lab or controlled maintenance window; review of denied/unexpected flows. | High — the architecture intentionally uses two boundaries and the scenario says allow-listing inside SCADA/PLC networks is incomplete. |  |  |  | 

## XLSX:Findings Tracker:R5

F-04 | OT-S02, OT-S03, OT-S04 | OT-S04 AC-5, AC-6, CM-3, CM-5; OT-S03 §4.2.1.7 and §4.2.1.8; OT-S02 SR-2.5 / AR-2 | Candidate | §§3,5,6; engineering workstation changes PLC configuration; vendor default target is workstation. | Separate vendor remote access from authorization to alter controller logic and setpoints. | Define individual engineering roles and permitted operations; require operational change authorization before PLC logic/setpoint modification; restrict vendor to approved task and duration; record before/after configuration identity/hash where technically supported. | OT engineering owner; process operator approver; vendor maintenance lead | T-04,T-13,T-15 | Role/permission matrix; approved change ticket; workstation/controller access configuration; witnessed test of unauthorized operation denied in non-production environment. | High — unauthorized logic or setpoint changes are explicitly identified as capable of affecting the physical process. |  |  |  | 

## XLSX:Findings Tracker:R6

F-05 | OT-S02, OT-S03, OT-S04 | OT-S03 §4.2.2.3 / §4.3.1.2; OT-S04 MP-2, MP-5, MP-6, MP-7, SI-3; OT-S02 SR-2.3 | Candidate | Modeled staging-and-scan expectation; transfer need, scanning location and release approver unknown (§7). | Prevent unapproved or malicious files from entering OT. | First decide whether file transfer is required. If required, define one approved staging path, malware scan, file-type validation, integrity check, quarantine/reject outcome, release approval and audit trail; prohibit ad hoc transfer routes. | OT engineering owner; malware/endpoint specialist; vendor manager | T-05 | Approved file-transfer procedure and data-flow diagram; staging configuration; sample file scan/validation logs; quarantine test in isolated lab; release approval record. | Medium — conditional on file transfer, which the scenario has not confirmed. |  |  |  | 

## XLSX:Findings Tracker:R7

F-06 | OT-S02, OT-S03, OT-S04 | OT-S04 AC-4, SC-7, SC-8, CA-3; OT-S03 §4.1.1.1 / §4.2.1.8; OT-S02 SR-1.2 / AR-2 | Candidate | §5 proxy modeled; §3/§5 corporate access and historian route unspecified; data direction/allow-list unknown. | Ensure the historian path is genuinely read-only, bounded to approved data and isolated from control functions. | Define source/destination, direction, protocol, data set, consumer, purpose, read/write semantics, rate/volume limits and failure behaviour; enforce no path from corporate consumers/proxy into PLC/SCADA control commands. | OT data owner; OT network architect; corporate data owner | T-06,T-08,T-14 | Approved data-flow/interface specification; proxy ACL/config; read-only account test; negative write/pivot test in test environment; packet/path evidence. | High — current corporate route and historian data flow are not fully specified, so the intended one-way/read-only property is not yet demonstrable. |  |  |  | 

## XLSX:Findings Tracker:R8

F-07 | OT-S01, OT-S02, OT-S03, OT-S04 | OT-S04 AU-2, AU-3, AU-4, AU-5, AU-6, AU-8, AU-9, AU-11, AU-12; OT-S03 §4.3.1.1; OT-S01 DE.CM-01, DE.AE-02; OT-S02 SR-2.5 | Candidate | §5 logging and passive SIEM modeled; §7 scope, retention, full recording and time synchronization unresolved. | Generate reliable, protected and reviewable evidence for remote maintenance and relevant OT events. | Specify logged events, user/vendor identity, session ID, target, start/end, approval reference, privileged actions where feasible, result, time source, retention, access, integrity protection, review owner and failure handling. Decide proportionate session recording after OT performance/privacy review. | OT monitoring owner; audit/log administrator; vendor manager; privacy/legal adviser if needed | T-07,T-09 | Log-source/event matrix; sample correlated event; clock-offset report; access/retention config; alert/review record; tested alert on unauthorized session or rule change. | High — log content, retention and time sync are unresolved despite remote privileged access. |  |  |  | 

## XLSX:Findings Tracker:R9

F-08 | OT-S01, OT-S03, OT-S04 | OT-S04 IA-2, IA-3, IA-4, IA-5, IA-8, IA-11, IA-12; OT-S03 §4.2.1.5 / §4.2.1.7; OT-S01 PR.AA-01/02/03 | Candidate | §5 vendor MFA and remote-access authentication modeled; separate IT/OT credential model not specified. | Prevent credential reuse or compromise in one domain from granting unintended access in another. | Use individually attributable identities; define vendor identity proofing, credential issuance/expiry, MFA enforcement, disablement and emergency revocation; decide credential separation between IT and OT; assess legacy exceptions and compensating measures. | Identity/access administrator; OT system owner; supplier manager | T-01,T-02,T-13 | Identity lifecycle procedure; MFA policy/config; account inventory; sample onboarding/offboarding; legacy exception and compensating-control records. | High — vendor remote access and cross-domain access exist, while credential lifecycle is not described. |  |  |  | 

## XLSX:Findings Tracker:R10

F-09 | OT-S02, OT-S03, OT-S04 | OT-S04 CM-2, CM-3, CM-4, CM-5, CM-6, CM-7, CM-8, CM-9; OT-S03 §3.3.7 / §4.3.1.2; OT-S02 CM-2 / CM-3 / CM-5 | Candidate | §§4–7; configurations are critical; change process, baselines and PLC restore tests are incomplete/unknown. | Preserve authorized baselines and make changes reviewable and recoverable. | Maintain approved baselines for PLC logic/configuration, engineering workstation, firewall rules and proxy allow-lists; require impact analysis, approval, planned window, backup, implementation record, post-change validation and rollback plan. | OT engineering owner; OT change authority; network administrator; operator approver | T-03,T-04 | Versioned baseline; change ticket and impact review; approved maintenance window; backup checksum; post-change validation; rollback record. | High — controller logic/setpoints and boundary rules are sensitive change targets; PLC restore testing is not established. |  |  |  | 

## XLSX:Findings Tracker:R11

F-10 | OT-S01, OT-S02, OT-S03, OT-S04 | OT-S04 CP-2, CP-4, CP-9, CP-10, CP-12; OT-S03 §3.3.9; OT-S01 RC.RP-01/02; OT-S02 H.9 / H.11 | Candidate | §§4,6,7; periodic backups exist, but PLC configuration restore testing frequency is unknown. | Demonstrate that backups can restore known-good controller and system configurations without unsafe production testing. | Define backup scope, frequency, protected storage, versioning and restore acceptance criteria for PLC logic/configuration and relevant system state; test restoration using representative spare/test equipment or a planned safe maintenance window with operator authorization. | OT engineering owner; backup/recovery owner; process operator | T-04,T-11 | Backup inventory; job logs; integrity checks; documented restore test on non-production/test equipment; operator-approved restoration evidence. | High — backups exist but restore testing frequency for PLC configurations is not established. |  |  |  | 

## XLSX:Findings Tracker:R12

F-11 | OT-S01, OT-S02, OT-S03, OT-S04 | OT-S04 AU-6, CA-7, SI-4; OT-S03 Appendix E.2.2 / §6.2.4; OT-S01 DE.CM-01/03, DE.AE-02; OT-S02 H.9 | Candidate | §3/§5 passive SIEM collection is modeled and explicitly outside control path. | Detect unauthorized changes and suspicious communications without introducing traffic into the control path. | Define passive collection points, asset/protocol visibility, event use cases, alert routing and monitoring ownership; validate sensor placement and load in a non-disruptive manner; do not introduce active probes without authorization and safe test conditions. | OT monitoring owner; network engineer; operator representative | T-03,T-04,T-10,T-11 | Passive sensor topology; traffic mirror/tap config; baseline traffic capture; SIEM use-case tests using replay/synthetic events; evidence no active probes/control-path insertion. | Medium — passive collection is stated, but coverage, event use cases and ownership are unspecified. |  |  |  | 

## XLSX:Findings Tracker:R13

F-12 | OT-S01, OT-S02, OT-S03, OT-S04 | OT-S04 IR-1, IR-2, IR-3, IR-4, IR-5, IR-6, IR-7, IR-8; OT-S03 §3.3.8 / §6.2.4.5; OT-S01 RS.MA-01, RS.AN-06, RS.CO-02; OT-S02 I.4 | Candidate | §7 incident-response responsibilities unclear; no dedicated OT security team (§2). | Coordinate incident decisions and communications across IT, OT and vendor without unsafe unilateral action. | Create an OT incident response plan defining detection intake, OT operator authority, vendor escalation, containment options, decision authority, communications, evidence preservation and external specialist contacts; include scenarios involving remote session compromise and unauthorized PLC change. | Incident coordinator to designate; OT operations lead; IT/security support; vendor contact; executive decision authority | T-01–T-15 (as relevant) | Approved contact tree/RACI; incident playbook; tabletop record with operator/vendor participation; after-action actions and tracked closure. | High — the scenario explicitly states incident-response responsibilities between IT, operators and vendor are unclear. |  |  |  | 

## XLSX:Findings Tracker:R14

F-13 | OT-S02, OT-S03, OT-S04 | OT-S04 MA-2, MA-3, MA-4, MA-5, MA-6; OT-S03 §3.3.7 / §4.2.1.8; OT-S02 H.13 | Candidate | Modeled remote path; §6 says purpose/period/operator coordination/revocation required; exact workflow not defined. | Make remote maintenance scheduled, authorized, monitored and immediately terminated when complete. | Define maintenance request, scheduling, authorization, operator coordination, start-of-session authentication, activity tracking, monitoring, immediate teardown and post-maintenance review; ensure access is disabled outside approved window. | OT maintenance owner; operator-in-charge; vendor manager; access administrator | T-01,T-02,T-13 | Approved work order; scheduled session logs; operator approval; teardown timestamp; post-maintenance review; tool/maintenance personnel records. | High — remote access is operationally necessary and outsourced, but approval, scheduling and revocation workflow is undefined. |  |  |  | 

## XLSX:Findings Tracker:R15

F-14 | OT-S01, OT-S02, OT-S03, OT-S04 | OT-S04 PE-2, PE-3, PE-6, PE-8, PE-10, PE-11, PE-14, PE-15, PE-16, PE-18, PE-22; OT-S03 §4.2.1.2 / §4.2.1.3; OT-S01 PR.AA-06; OT-S02 SN-1 | Candidate | §4 critical assets; §5 field devices and local/manual fallback; physical access details are not supplied. | Ensure physical access and field maintenance do not bypass logical protections or compromise operator fallback. | Confirm physical access authorization and monitoring for controller/field assets, engineering workstation and network infrastructure; document emergency access and operator/manual fallback roles; assess physical controls as complements where devices cannot support logical controls. | Facility operations lead; physical security owner; safety authority | T-04,T-11 | Facility access list/logs; physical access walkdown; asset labels; emergency-access procedure; documented manual fallback exercise under operations/safety control. | Medium — field assets and fallback are critical, but facility physical controls are not described. |  |  |  | 

## XLSX:Findings Tracker:R16

F-15 | OT-S01, OT-S02, OT-S03, OT-S04 | OT-S01 GV.RR-02/03, GV.SC-05/07; OT-S04 SR-1, SR-2, SR-3, SR-5, SR-6, SR-8, SR-9, SR-10, SR-11, SR-12; OT-S03 §3.3.5 / §3.3.8; OT-S02 SN-1.1 / DM-3.2 / RM-1 | Candidate | §2 30–60 employees, no OT security team, outsourced maintenance/engineering; §7 ownership unclear. | Assign accountable roles and govern supplier access and security obligations despite no dedicated OT security team. | Designate executive risk owner, system/OT owner, operator authority, security adviser, vendor sponsor, action owners and independent verifier; define supplier security/access requirements, named contacts, escalation and evidence handoff; obtain external OT specialist support for material unresolved engineering/safety questions. | Executive sponsor; OT system owner; procurement/vendor manager; external OT security specialist | T-01,T-05,T-07,T-13 | Approved role/authority matrix; supplier assessment and contract/security clauses; named escalation contacts; decision/risk register; specialist review sign-off. | High — no dedicated OT security team exists, engineering is outsourced and incident responsibilities are unclear. |  |  |  | 

## XLSX:Open Design Questions:R1

Question ID | Related Finding IDs | Question | Missing decision / evidence | Scenario reference | Why it matters | Decision status | Owner | Due date | Notes

## XLSX:Open Design Questions:R2

Q-01 | F-02,F-08,F-13 | Vendor identity and approval | Who verifies vendor personnel identities, approves each maintenance purpose/target/time window, and can revoke a live session? | Modeled remote path / §§6–7 | Determines whether MFA is tied to an individually authorized person and whether access is actually bounded and revocable. |  |  |  | 

## XLSX:Open Design Questions:R3

Q-02 | F-03,F-06 | Complete network and data-flow specification | What are the exact source/destination zones, directions, protocols, ports, data sets and rule owners for Firewall A/B, historian proxy and corporate access? | §5 / §7 | Needed to prove segmentation, read-only historian transfer and no unintended path into control functions. |  |  |  | 

## XLSX:Open Design Questions:R4

Q-03 | F-05 | File transfer necessity and staging | Does vendor maintenance require file transfer or removable media? If yes, where is staging performed and who scans, validates, quarantines and approves release? | Modeled remote-maintenance path / §7 | Controls apply conditionally; no file-transfer route can be assumed. |  |  |  | 

## XLSX:Open Design Questions:R5

Q-04 | F-07 | Audit and session evidence | Which events are logged, what session recording is necessary, who can access logs, how long are they retained, and how are logs protected? | §7 | Determines whether repudiation and incident reconstruction concerns are adequately addressed. |  |  |  | 

## XLSX:Open Design Questions:R6

Q-05 | F-07 | Time synchronization | Which systems provide time, what is the acceptable offset, and how will time be maintained when disconnected? | §7 | Reliable event correlation depends on consistent timestamps; numerical thresholds must be organization-defined. |  |  |  | 

## XLSX:Open Design Questions:R7

Q-06 | F-09,F-10 | PLC backup and restore | What PLC logic/configuration is backed up, where stored, who controls versions, and how/when is restoration tested? | §§4,7 | Determines recoverability after unauthorized or failed controller changes. |  |  |  | 

## XLSX:Open Design Questions:R8

Q-07 | F-11 | Passive monitoring coverage | Which network links/devices/protocols are visible to passive monitoring, who reviews alerts, and what happens when telemetry stops? | §§3,5 | Passive collection is modeled but coverage, ownership and response are unknown. |  |  |  | 

## XLSX:Open Design Questions:R9

Q-08 | F-12 | Incident command and escalation | Who leads an incident affecting control availability or PLC integrity, who can authorize isolation, and when is the vendor or external specialist engaged? | §7 | Unclear authority could delay response or cause unsafe containment. |  |  |  | 

## XLSX:Open Design Questions:R10

Q-09 | F-14 | Physical protection and fallback | What physical access controls exist for the workstation, PLC/RTU and field devices, and how is local/manual fallback validated by operations and safety? | §§4–6 | Diagram identifies assets/fallback but does not describe physical controls or fallback performance. |  |  |  | 

## XLSX:Open Design Questions:R11

Q-10 | F-01,F-15 | Safety and operational acceptance authority | Which named role owns process safety decisions and approves test windows, rollback criteria and operational acceptance? | §§2,6 | Cybersecurity review cannot establish safety acceptability or authorize process-affecting tests. |  |  |  | 

## XLSX:Open Design Questions:R12

Q-11 | F-03,F-09 | Legacy capability exceptions | Which OT assets cannot support modern authentication, endpoint protection, or current configuration-management methods, and what compensating controls are technically feasible? | §6 | Affects design and safe tailoring; unsupported capabilities must not be assumed. |  |  |  | 

## XLSX:Open Design Questions:R13

Q-12 | F-11 | Active scanning boundary | What active discovery or vulnerability testing, if any, is permitted, on which assets, using what tools, and under what operator-approved safe test conditions? | §7 | No active scanning recommendation can be operationalized without authorization and impact analysis. |  |  |  | 

## XLSX:Open Design Questions:R14

Q-13 | F-06 | Historian data authority | Which process values may leave OT, who approves the dataset and consumers, and is the transfer physically/logically one-way or merely application read-only? | §§3,5,7 | Read-only application permissions alone do not prove that the network path cannot be used to pivot. |  |  |  | 

## XLSX:Open Design Questions:R15

Q-14 | F-02,F-13 | Vendor endpoint and supplier assurance | What minimum endpoint protection, patch state, ownership, isolation and supplier incident-notification expectations apply to the externally managed endpoint? | Modeled remote-maintenance path / §§2–3 | Protected endpoint is a scenario assertion, but its assurance basis and supplier control are not described. |  |  |  | 

## XLSX:STRIDE Register:R1

Threat ID | STRIDE category | Affected asset/element/flow/boundary | Threat action or failure path | Scenario evidence and status | Potential effect | Relevant safeguards or unknowns | Applicability / uncertainty

## XLSX:STRIDE Register:R2

T-01 | Spoofing | Remote vendor identity / remote-access server | An attacker or unauthorized party presents a false vendor identity or misuses another vendor identity to establish a remote session. | Scenario: modeled remote path; MFA and identity authentication are proposed design, not verified implementation. | Unauthorized maintenance access to OT-facing systems; potential downstream process impact. | Protected endpoint, encrypted connection and MFA are modeled; identity lifecycle and vendor identity proofing are unknown. | Plausible; assurance of vendor identity and credential lifecycle is not specified.

## XLSX:STRIDE Register:R3

T-02 | Spoofing | Engineering workstation / PLC change path | A vendor or other user impersonates an authorized engineer or reuses an authenticated session to issue changes under another identity. | Scenario §§3,5,7; engineering workstation can modify PLC configuration; session controls are modeled/uncertain. | Misattributed or unauthorized configuration activity affecting controller logic or setpoints. | MFA and access restrictions are modeled; session binding, re-authentication and individual accounts are unknown. | Plausible; depends on identity uniqueness and session controls.

## XLSX:STRIDE Register:R4

T-03 | Tampering | Firewall A/B rules, DMZ remote-access server, historian proxy | An unauthorized change alters firewall rules, remote-access policy, proxy allow-lists, or routing/transfer configuration. | Scenario §§4,5,7; network infrastructure/firewall rules are critical; proxy allow-lists are unspecified. | Expanded connectivity, bypassed separation, altered data paths or loss of availability. | Two firewalls and restricted rules are modeled; change authorization, configuration baseline and review are unknown. | Plausible; management plane and rule-change governance are not described.

## XLSX:STRIDE Register:R5

T-04 | Tampering | Engineering workstation to PLC/RTU configuration path | A malicious or erroneous change modifies PLC logic or setpoints through the engineering workstation. | Scenario §§3–6; workstation modifies controller configuration; unauthorized logic/setpoint changes can affect process. | Loss of process integrity; potential interruption or unsafe process conditions. This is not a formal hazard finding. | Vendor default target is engineering workstation; direct vendor-to-PLC path excluded by default; backups/restore tests unknown. | Plausible; highest-consequence path stated, but no risk score assigned.

## XLSX:STRIDE Register:R6

T-05 | Tampering | File transfer into OT / engineering workstation | A malicious or unapproved file is introduced during vendor maintenance or engineering transfer. | Scenario modeled remote-maintenance path and §7; transfer may be needed; staging/scanning/approval are unresolved. | Malware or altered engineering artifacts could compromise workstation or controller configuration. | Staging-and-scan workflow is an expectation only; whether transfer is required and actual method are unknown. | Conditional; applicable only if file transfer/removable media is used.

## XLSX:STRIDE Register:R7

T-06 | Tampering | Historian proxy and historian data flow | Process data is altered in transit or at the proxy/historian, or proxy rules are changed to permit unauthorized write paths. | Scenario §§3,5,7; historian proxy read-only path modeled; data direction and allow-list unspecified. | Incorrect trends/reports or loss of confidence in process history; possible downstream decisions based on corrupted data. | Read-only transfer is modeled, not verified; proxy rules and data integrity checks unknown. | Plausible/conditional; exact direction and protocol are not defined.

## XLSX:STRIDE Register:R8

T-07 | Repudiation | Remote-access sessions and privileged engineering actions | A vendor or engineer denies a maintenance action because logs do not reliably bind identity, time, target, and action. | Scenario §§5,7; remote-access activity is logged in model; scope, retention, full session recording and time sync unresolved. | Incident reconstruction, accountability and dispute resolution impaired. | Audit logging modeled; content, protection, review, retention, clock sync and recording decisions unknown. | Plausible; log completeness and integrity cannot be established from diagram.

## XLSX:STRIDE Register:R9

T-08 | Information Disclosure | Historian proxy / corporate-engineering access | A user or compromised corporate endpoint obtains process data beyond the approved subset or through a path with broader access than intended. | Scenario §§3,5,7; limited OT information needed; read-only historian path considered; corporate route and approvals unspecified. | Disclosure of operational information; possible intelligence to support later disruption. | Read-only path modeled; authorized dataset, destination, direction and approval workflow unknown. | Plausible; scope of data and corporate route are not defined.

## XLSX:STRIDE Register:R10

T-09 | Information Disclosure | Remote-access logs / SIEM telemetry | Remote-access or OT telemetry is exposed to parties not authorized to view it. | Scenario §§3,4,5,7; audit logs and passive SIEM collect security-relevant telemetry; access and retention controls unspecified. | Exposure of user activity, operational details or security telemetry. | Logging and passive collection modeled; access restrictions, storage, retention and onward flows unknown. | Conditional; depends on telemetry content and storage/access design.

## XLSX:STRIDE Register:R11

T-10 | Denial of Service | Remote-access server, Firewall A/B, DMZ | A failure or resource-exhaustion event prevents authorized vendor maintenance or disrupts boundary services. | Scenario §§3,5,6; remote maintenance is operationally necessary; loss of control availability may interrupt treatment. | Maintenance unavailable; if shared infrastructure affects OT communications, possible operational disruption. | Two-firewall DMZ and controlled path modeled; capacity, redundancy, fail-state and isolation behaviour unknown. | Plausible; effects depend on whether remote-access components are isolated from control path.

## XLSX:STRIDE Register:R12

T-11 | Denial of Service | SCADA/HMI to PLC/RTU control communications | A network or component failure prevents SCADA monitoring/control communications with PLC/RTUs. | Scenario §§1,3,5,6; SCADA communicates with controllers and loss of control availability may interrupt treatment. | Loss of monitoring or supervisory control; process interruption. Safety consequences require separate hazard analysis. | Passive monitoring is outside control path; manual fallback is stated; communications resilience and degraded modes unknown. | Plausible failure path; architecture does not detail redundancy or safe-state behaviour.

## XLSX:STRIDE Register:R13

T-12 | Denial of Service | Historian transfer / proxy | Excessive or malformed transfer traffic or proxy failure consumes resources or blocks process-data transfer. | Scenario §5; separate historian proxy path modeled; exact flow/rate/protocol unknown. | Loss of trends/reporting; could impair operational visibility but no direct control effect is stated. | Read-only transfer modeled; rate limits, isolation and failure behaviour unknown. | Conditional; impact depends on proxy placement and shared resources.

## XLSX:STRIDE Register:R14

T-13 | Elevation of Privilege | Remote-access server to engineering workstation | A vendor session obtains broader privileges or targets than approved, including access to HMI or other OT assets. | Scenario modeled remote path; default target engineering workstation; other assets require explicit need and constrained rule. | Unauthorized access to privileged engineering functions or broader OT assets. | MFA, role/target limits and time-bounded access are model expectations; exact enforcement and approvals unknown. | Plausible; access policy and technical enforcement remain to be defined.

## XLSX:STRIDE Register:R15

T-14 | Elevation of Privilege | Corporate/engineering route and historian proxy | A corporate/engineering user or compromised endpoint pivots from selected information access into OT management or write-capable services. | Scenario §§3,5,7; limited access required, but route and approval workflow unspecified. | Expansion from information-only access to engineering/control privileges. | Separate from vendor maintenance; read-only historian path modeled; route, direction and protocol rules unknown. | Conditional; cannot determine whether path permits pivoting without detailed data-flow design.

## XLSX:STRIDE Register:R16

T-15 | Elevation of Privilege | Engineering workstation / PLC control functions | A user with workstation access gains privileges to change controller logic beyond their authorized maintenance scope. | Scenario §§3–6; workstation modifies PLC configuration; role/privilege model not described. | Unauthorized control-logic or setpoint change and process-integrity impact. | Default vendor target and constrained access are modeled; engineering privilege separation and independent approval are unknown. | Plausible; privilege boundaries on the workstation and controller are unspecified.
