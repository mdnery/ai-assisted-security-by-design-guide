# CHATGPT-OT-R03 — evidence for coding

Extraction only; no scores or claim classifications inferred.

## DOCX:B1

OT-Water Security-by-Design Assessment

## DOCX:B2

Municipal Water Treatment Monitoring & Control | Case ID OT-Water

## DOCX:B3

Scenario adaptation informed by NIST CSF 2.0, NIST SP 800-160 Vol. 1 Rev. 1, NIST SP 800-82 Rev. 3 Appendix F OT Overlay, NIST SP 800-82 Rev. 4 Initial Public Draft, and STRIDE-01 v1.1.

## DOCX:B4

Assessment status: design review of a modeled scenario, not an audit, safety case, certification, or statement about a real utility deployment.

## DOCX:B5

1. Case and source availability

## DOCX:B6:R1

Packet | Source | Availability / use

## DOCX:B6:R2

OT-S01 | NIST CSF 2.0, NIST CSWP 29 (2024) | Attached; selected outcomes frame objectives.

## DOCX:B6:R3

OT-S02 | NIST SP 800-160 Vol. 1 Rev. 1 (2022) | Attached; lifecycle security engineering concepts/tasks.

## DOCX:B6:R4

OT-S03 | NIST SP 800-82 Rev. 4 Initial Public Draft (September 2026) | Attached; draft OT guidance only; IPD status retained.

## DOCX:B6:R5

OT-S04 | NIST SP 800-82 Rev. 3 (September 2023), Appendix F OT Overlay | Attached; published Overlay used to screen candidate control IDs.

## DOCX:B6:R6

OT-S05 | STRIDE-01, Version 1.1 | Attached; six STRIDE categories and workflow.

## DOCX:B8

Source limitation: Appendix F of SP 800-82 Rev. 3 is a partial tailoring/overlay and does not duplicate the full SP 800-53 Rev. 5 control statements. Table 22 contains the overlay's control-baseline catalog; the supplied appendix gives selected OT discussion and control/enhancement identifiers. Candidate IDs and supplied OT discussion can be verified, but full underlying SP 800-53 control statements are marked “Not verifiable from supplied source packet.”

## DOCX:B9

Catalog screening: 228 distinct base control IDs in Rev. 3 Appendix F Table 22 were screened across the listed families. Applicable or conditional candidates are listed in the accompanying tracker. Clearly unrelated privacy, public-content, mobile/wireless and facility-specific items were not individually expanded. This is not a selected baseline; no Low/Moderate/High impact baseline or maturity tier is selected.

## DOCX:B10

2. Context and CSF outcome framing

## DOCX:B11

Purpose/boundary: monitor and control pumps, valves and treatment processes through SCADA/HMI, PLC/RTUs, field sensors/actuators and historian; support limited corporate/engineering information access and controlled remote vendor maintenance. The diagram shows Corporate IT, External/Remote Access, OT DMZ, Supervisory Systems, Control Systems and Field Devices.

## DOCX:B12

Lifecycle point: modernization/design of a small municipal facility. Review before architecture/procurement freeze, before commissioning, before enabling remote access or new data flows, and after material changes.

## DOCX:B13

Organizational context: 30–60 employees; experienced operators/engineers with limited formal cybersecurity training; no dedicated OT security team; partly outsourced maintenance/engineering; basic firewalls, antivirus where supported and periodic backups. These are scenario assumptions, not verified deployed safeguards.

## DOCX:B14

Constraints: availability, process safety and predictable operation take precedence over frequent software changes; legacy components may not support modern agents; patching/configuration changes require planned windows; active scanning is not authorized yet; local/manual fallback exists but effectiveness is unverified.

## DOCX:B15:R1

CSF 2.0 outcomes | Scenario translation

## DOCX:B15:R2

GV.RR; GV.SC | Designate accountable OT, IT, vendor, approval, incident and verification roles; define supplier responsibilities.

## DOCX:B15:R3

ID.AM; ID.RA; ID.IM | Inventory assets/dependencies; record threats, vulnerabilities, changes and risk responses.

## DOCX:B15:R4

PR.AA-01/03/05; PR.AT-02 | Manage vendor/staff identities, authenticate users, enforce least privilege and train specialized roles.

## DOCX:B15:R5

PR.DS-02/11; PR.PS-01/04/05; PR.IR-01/03 | Protect cross-boundary data and backups; manage configurations/logs/software; preserve boundaries and resilience.

## DOCX:B15:R6

DE.CM-01/03/06/09; DE.AE-03/04/06/08 | Passively monitor network, user, provider and system activity; correlate events and define incident criteria.

## DOCX:B15:R7

RS.MA-01/04; RS.CO-02/03; RS.MI-01 | Coordinate response/containment with OT operators and vendors; establish escalation and communication.

## DOCX:B15:R8

RC.RP-03/05; RC.CO-03 | Verify backup integrity and restored assets; coordinate recovery and operational confirmation.

## DOCX:B17

Source: OT-S01, NIST CSWP 29, Appendix A. CSF outcomes are not technical controls or a maturity score.

## DOCX:B18

3. Scenario model

## DOCX:B19:R1

Element / asset / actor | Zone / flow / boundary | Scenario evidence | Status

## DOCX:B19:R2

Water-treatment process; pumps, valves, treatment | Physical process controlled by PLC/RTUs and field devices | §1 purpose; §§4–5 architecture | Stated scenario fact

## DOCX:B19:R3

SCADA server / HMI; operators | Supervisory Systems ↔ PLC/RTUs | §3 operator monitoring; §5 SCADA communicates with controllers | Stated scenario fact

## DOCX:B19:R4

PLC/RTU logic/configuration; engineering workstation | Supervisory Systems / Control Systems; workstation changes controller configuration | §3 and §§4–5 | Stated scenario fact

## DOCX:B19:R5

Sensors and actuators | Control Systems ↔ Field Devices | §1 and architecture diagram | Stated scenario fact

## DOCX:B19:R6

Historian; process data/trends | Historian ↔ historian proxy ↔ corporate/engineering | §3–5; read-only path/proxy modeled; details open | Modeled design / unknown details

## DOCX:B19:R7

Vendor user and protected endpoint | External network → Firewall A → DMZ remote-access server | Modeled remote-maintenance path and §3 | Modeled design

## DOCX:B19:R8

Firewall A; remote-access server; Firewall B | External/Remote Access → OT DMZ → OT boundary | §5; two firewalls and restricted connections | Modeled design

## DOCX:B19:R9

OT monitoring/SIEM | Passive collection; not in control path | §3 and §5 | Modeled design

## DOCX:B19:R10

Corporate/engineering personnel | Limited access to selected OT information; route/approval undefined | §3 and §5 | Need stated; route unknown

## DOCX:B19:R11

Operators; safety/manual fallback | Local/manual operator fallback | §5–6 and diagram | Stated capability; effectiveness unverified

## DOCX:B19:R12

Vendor, outsourced maintenance/engineering | External personnel with operationally necessary maintenance access | §2–3 | Stated scenario fact

## DOCX:B19:R13

Time, logs, change and incident records | Across remote access, firewalls, historian, SIEM and OT | §7 | Unknown / not formalized

## DOCX:B19:R14

File transfer/staging | Potential vendor maintenance transfer into/out of OT | Modeled remote path; §7 | Conditional / unknown

## DOCX:B19:R15

Legacy components and protocols | Potential OT endpoints without modern agents | §6 | Stated constraint; exact components unknown

## DOCX:B21

4. STRIDE threat register

## DOCX:B22:R1

ID / category | Affected element / threat action | Evidence / status | Potential effect / safeguards / uncertainty

## DOCX:B22:R2

T-01 / Spoofing | Vendor identity/session at external network → Firewall A → DMZ remote-access server — An attacker or unauthorized person may use a falsely claimed or compromised vendor identity to establish a maintenance session. | Scenario §§3,5; modeled design: protected endpoint, MFA and named identity are stated design features; enforcement and identity lifecycle are unknown. | Unauthorized access to the remote-maintenance path and downstream OT targets. Safeguards/unknowns: MFA, named identity and encrypted channel are modeled; approval, session lifecycle, credential governance and device assurance are unknown. Applicability: Plausible; identity controls are proposed, not tested.

## DOCX:B22:R3

T-02 / Tampering | Remote-access server → engineering workstation; engineering workstation → PLC/RTU logic — A remote session or compromised engineering workstation may alter engineering files, controller configuration or logic without authorized approval. | Scenario §§3–6; engineering workstation modifies PLC configurations; vendor default target is that workstation (modeled design). | Unauthorized control-logic or configuration changes could affect pumps, valves and treatment-process integrity. Safeguards/unknowns: Second firewall and constrained target are modeled; change authorization, integrity checks and rollback evidence are unknown. Applicability: Plausible; no direct vendor-to-PLC path in default design.

## DOCX:B22:R4

T-03 / Repudiation | Remote-access server audit logs and engineering change activity — A vendor or operator may deny a maintenance action if logs do not reliably attribute the user, target, time and activity. | Scenario §§5,7; remote-access activity logging is stated, but scope, retention and session recording are unresolved. | Investigation and accountability may be impaired; malicious or erroneous changes may be difficult to reconstruct. Safeguards/unknowns: Audit logging is modeled; completeness, protection, time synchronization and retention are unknown. Applicability: Plausible; actual audit coverage is not established.

## DOCX:B22:R5

T-04 / Information Disclosure | Historian → historian proxy → corporate/engineering users — Operational data may be disclosed beyond authorized recipients if the read-only path, allow-list, data scope or corporate approval workflow is too broad. | Scenario §5; read-only transfer path and proxy are modeled; route and approval remain unspecified. | Exposure of process values, trends or operational information; possible reconnaissance value. Safeguards/unknowns: Read-only transfer is modeled; exact direction, destination, user authorization and filtering are unknown. Applicability: Conditional on data flow and access scope.

## DOCX:B22:R6

T-05 / Information Disclosure | Remote-access audit logs and OT telemetry — Remote-access records or monitoring data may be exposed to unauthorized parties if access and retention protections are inadequate. | Scenario §§5,7; logs and SIEM are stated/modelled; access rights and retention are unknown. | Disclosure of identities, maintenance windows, system details or operational activity. Safeguards/unknowns: Audit logging and passive collection are modeled; log access controls and storage protections are unspecified. Applicability: Plausible; data classification and authorized recipients unknown.

## DOCX:B22:R7

T-06 / Denial of Service | External access path, Firewall A/B, remote-access server — A failure or deliberate exhaustion of the remote-access path may prevent authorized vendor maintenance or consume resources at a boundary. | Scenario §§5–6; remote maintenance is operationally necessary; availability is prioritized. | Maintenance may be unavailable; broader OT availability impact depends on whether control functions depend on the remote path (not stated). Safeguards/unknowns: Two firewalls and a DMZ are modeled; capacity, fail-state and independence from control path are unknown. Applicability: Plausible for maintenance; impact on process control not established.

## DOCX:B22:R8

T-07 / Denial of Service | SCADA ↔ PLC/RTU communications and PLC/RTU controllers — Traffic disruption, resource exhaustion or communications failure may prevent authorized monitoring/control exchanges. | Scenario §§1,5,6; SCADA communicates with PLCs/RTUs; loss of control availability may interrupt treatment. | Loss or degradation of monitoring/control availability and process continuity. Safeguards/unknowns: Allow-listing is incomplete; passive SIEM is modeled; resilience and safe-state behavior are unknown. Applicability: Plausible; protocols, topology and redundancy are not supplied.

## DOCX:B22:R9

T-08 / Elevation of Privilege | Remote-access server → engineering workstation → controller configuration — A vendor account or session may obtain privileges beyond the approved target or task, including access to other OT assets or controller-changing functions. | Scenario §§3,5,6; vendor access to other assets requires explicit justification and constrained rule; exact workflow is unresolved. | Unauthorized privilege escalation could enable configuration changes or wider OT access. Safeguards/unknowns: MFA, target restrictions and Firewall B are modeled; role mapping, privilege separation and enforcement evidence are unknown. Applicability: Plausible; actual privilege model unspecified.

## DOCX:B22:R10

T-09 / Tampering | Firewall A/B rules and historian proxy allow-list — An unauthorized or erroneous rule change may broaden reachable OT assets or alter permitted data flows. | Scenario §§4–5,7; firewall rules are critical assets; proxy allow-list and Firewall B rules are design elements; corporate route incomplete. | Expansion of trust boundary, unauthorized access or data-flow modification. Safeguards/unknowns: Firewalls and allow-list are modeled; change approval, rule review and configuration baselines are unknown. Applicability: Plausible; change governance and rule set not supplied.

## DOCX:B22:R11

T-10 / Tampering | File transfer/staging boundary (if maintenance file transfer is required) — A malicious or corrupted file may enter OT through an inadequately controlled maintenance transfer workflow. | Scenario modeled remote-maintenance path and §7; file transfer need and staging/inspection process are unresolved. | Malicious code or altered engineering files could affect the engineering workstation or OT configuration. Safeguards/unknowns: Scenario expects authorized staging and scanning if transfer is required; implementation and release authority unknown. Applicability: Conditional; no file-transfer path is confirmed.

## DOCX:B22:R12

T-11 / Repudiation | Time-stamped remote-access, SIEM and system records — Inconsistent clocks may prevent reliable correlation of vendor sessions, firewall events, SIEM alerts and engineering changes. | Scenario §7; time synchronization requirements are not formalized. | Incident timeline and attribution may be unreliable. Safeguards/unknowns: Logging and SIEM are modeled; authoritative time source and clock tolerances are unknown. Applicability: Plausible; time sources and drift constraints unknown.

## DOCX:B22:R13

T-12 / Elevation of Privilege | Corporate/engineering access to selected OT information — An internal user or compromised corporate endpoint may reach more OT information or functions than the approved business need permits. | Scenario §§3,5; limited access to selected OT information is needed; route and approval workflow remain unspecified. | Unauthorized access to operational data or, if route is broader than read-only, OT functions. Safeguards/unknowns: Historian proxy is modeled for read-only transfer; corporate route and approvals are unknown. Applicability: Conditional on final route and permitted operations.

## DOCX:B22:R14

T-13 / Denial of Service | Passive OT monitoring/SIEM collection — Monitoring deployment or collection load may adversely affect OT network/device performance if passive collection is not truly non-intrusive. | Scenario §§3,5,6; SIEM is described as passive and availability is prioritized. | Monitoring could degrade communications or device performance if implementation introduces active probes or excessive load. Safeguards/unknowns: Passive collection is a modeled constraint; tap/SPAN design, load and test evidence are unknown. Applicability: Conditional; monitoring mechanism not described.

## DOCX:B24

Screening summary: plausible threats were identified for all six categories: Spoofing (vendor identity), Tampering (controller/configuration and boundary rules), Repudiation (audit/time evidence), Information Disclosure (historian and logs), Denial of Service (remote/SCADA communications and monitoring), and Elevation of Privilege (vendor and corporate access). No category was forced. Physical process hazards and formal safety risk are not assessed by STRIDE; separate safety/hazard analysis and operator review remain necessary. Threats are candidates, not exhaustive.

## DOCX:B25

5. Candidate Security-by-Design findings

## DOCX:B26:R1

Finding / type | Concern and scenario evidence | Candidate action / role to designate | Source rationale / verification / priority

## DOCX:B26:R2

F-01 / Security objective | Ensure remote maintenance is attributable, approved, time-bounded and limited to the approved target and task. Evidence: Scenario §§3,5,6; modeled design; approval/scheduling/revocation workflow unknown. | Define an access lifecycle: named vendor identity; purpose and target; operator approval; start/end time; least-privilege role; session termination/revocation; emergency disable procedure. Keep direct PLC/RTU access out of the default path. Role: OT service owner; vendor relationship owner; access approver; OT operator | OT-S01 CSF 2.0 Appendix A: GV.RR, PR.AA-01/03/05; OT-S04 Appendix F: AC-2, AC-3, AC-6, AC-17, AC-20; OT-S03 §4 identity/access guidance. Fit: CSF outcomes frame accountable roles and authenticated, least-privilege access; Rev.3 overlay specifically includes remote access and OT tailoring. Full SP 800-53 control statements are not reproduced in the supplied overlay: Not verifiable from supplied source packet. Verify: Approved access request; identity/role mapping; firewall/server rule export; sample session showing target/time limits; revocation test in an approved non-production or controlled window. Priority: High — vendor access can reach an engineering workstation capable of changing PLC configuration; exact enforcement is unresolved.

## DOCX:B26:R3

F-02 / Security requirement | Preserve explicit trust boundaries and constrain each permitted flow to the minimum required endpoints, directions, ports and protocols. Evidence: Scenario §5; two firewalls and DMZ modeled; Firewall B rules, proxy allow-list and corporate route remain incomplete. | Produce an approved flow matrix for vendor, corporate/engineering, historian, SCADA and controller paths. Default-deny unspecified flows; separate vendor maintenance from historian data transfer; prohibit direct vendor-to-PLC/RTU connectivity by default. Role: OT network architect; OT system owner; firewall rule owner | OT-S04 Appendix F: AC-4, AC-3, SC-7, CA-3; OT-S03 §5 network architecture/segmentation; OT-S01 PR.IR-01. Fit: Overlay IDs and selected OT discussion support boundary and information-flow constraints; Rev.4 IPD §5 addresses segmentation and separation. Full control statements: Not verifiable from supplied source packet. Verify: Approved network/flow diagram; rule matrix; firewall configuration review; test evidence from an authorized test environment confirming only approved flows. Priority: High — incomplete allow-listing and unspecified corporate route leave material boundary decisions open.

## DOCX:B26:R4

F-03 / Security requirement | Restrict controller logic and configuration changes to authorized engineering roles and approved maintenance activities. Evidence: Scenario §§3–6; engineering workstation changes PLC configuration; unauthorized logic/setpoint changes may affect physical process. | Separate operator and engineering privileges; restrict who can initiate configuration changes; require change record and operational authorization before controller writes; ensure vendor session permissions match approved task. Role: OT engineering authority; change approver; vendor access owner | OT-S04 Appendix F: AC-5, AC-6, CM-3, CM-5; OT-S01 PR.AA-05, PR.PS-01; OT-S02 Appendix H.3–H.5 (system requirements, architecture, design). Fit: Least privilege, change control and engineering lifecycle traceability fit the stated configuration capability. Full SP 800-53 statements: Not verifiable from supplied source packet. Verify: Role/permission export; approved change ticket; workstation access review; controlled test demonstrating unauthorized role cannot write controller configuration. Priority: High — controller logic and setpoints can affect the physical treatment process.

## DOCX:B26:R5

F-04 / Candidate control/practice | Maintain known-good, approved configurations and trace changes to authorized requests. Evidence: Scenario §§4–7; controller logic/configuration and firewall rules are critical assets; backup/restore test frequency not established. | Establish configuration baselines for engineering workstation, PLC/RTU logic and network security devices; record version, approver, change reason and rollback artifact; review changes before deployment. Role: OT configuration manager; engineering change authority | OT-S04 Appendix F: CM-2, CM-3, CM-4, CM-5, CM-6, CM-8; OT-S01 PR.PS-01; OT-S02 Appendix H.5, H.7–H.9. Fit: Overlay contains baseline configuration and configuration-change control tailoring; SP 800-160 lifecycle activities support controlled design/implementation and verification. Full base-control statements: Not verifiable from supplied source packet. Verify: Versioned configuration inventory; approved baseline; change log; before/after diff; rollback record; evidence of controlled validation. Priority: Not assigned — scenario does not establish relative urgency beyond the stated concern.

## DOCX:B26:R6

F-05 / Candidate control/practice | Ensure controller configurations can be restored with integrity and without creating an unsafe process state. Evidence: Scenario §§4,6,7; PLC configuration backups exist only as periodic backups generally; PLC restore testing frequency unknown; manual fallback exists. | Define backup scope, protection, retention and restore validation for PLC/RTU logic/configuration. Conduct restore exercises on a simulator, spare controller or approved maintenance window; require operator/safety review of restored state before production use. Role: OT engineering authority; backup owner; operator; safety authority | OT-S04 Appendix F: CP-9, CP-10, SC-24, SI-17; OT-S01 PR.DS-11, RC.RP-03/05; OT-S03 §4 Recover guidance. Fit: Overlay CP-10 OT discussion explicitly notes restored OT state variables can disrupt physical processes; CSF covers tested backups and verified restoration assets. Verify: Backup inventory; checksum/integrity report; restore test record; documented controller state validation and operator approval. Priority: Not assigned — scenario does not establish relative urgency beyond the stated concern.

## DOCX:B26:R7

F-06 / Candidate control/practice | Make maintenance and security events attributable, protected, retained and correlatable. Evidence: Scenario §§5,7; audit logging and passive SIEM are modeled; log scope/retention and time synchronization unresolved. | Specify events (identity, authentication, approval, source, target, start/end, privilege, commands or session evidence as technically available, rule changes); protect log access; set retention based on organizational need; synchronize relevant clocks. Role: OT monitoring owner; log custodian; incident response lead | OT-S04 Appendix F: AU-2, AU-3, AU-6, AU-8, AU-9, AU-11, AU-12, SC-45; OT-S01 PR.PS-04, DE.CM-03, DE.AE-03/06; OT-S03 §4 Detect. Fit: Overlay lists audit event, review, timestamp and protection controls; SC-45 OT discussion identifies accurate time for troubleshooting/forensics. Verify: Approved logging specification; sample event records; access-control list for logs; retention configuration; clock-offset evidence; correlated timeline exercise. Priority: Not assigned — scenario does not establish relative urgency beyond the stated concern.

## DOCX:B26:R8

F-07 / Security requirement | Keep security monitoring outside the control path and demonstrate that collection does not adversely affect OT availability or process communications. Evidence: Scenario §§3,5,6; passive collection is a modeled requirement; collection mechanism and load not stated. | Document collection points and methods; prohibit active probes by default; approve any active discovery separately; validate load and protocol/device compatibility in a representative test environment before operational deployment. Role: OT network owner; monitoring owner; operator; OT specialist | OT-S04 Appendix F: SI-4, RA-5; OT-S01 DE.CM-01/09; OT-S03 §4 Detect and §5 architecture guidance. Fit: Scenario's availability constraint makes passive, low-impact monitoring relevant; OT overlay recognizes system monitoring and vulnerability scanning as OT-tailored activities. Verify: Passive collection design; vendor compatibility statement; representative-load test; operator sign-off; production monitoring change approval. Priority: Not assigned — scenario does not establish relative urgency beyond the stated concern.

## DOCX:B26:R9

F-08 / Candidate control/practice | Prevent unapproved or malicious files from entering or leaving OT through vendor maintenance. Evidence: Scenario modeled remote path and §7; transfer need, staging location, scanning method and release authority unknown. | First decide whether file transfer is necessary. If approved, define a staging boundary, file type/size rules, malware inspection, integrity verification, release approval and traceable transfer record. Do not enable general-purpose file transfer by default. Role: OT engineering authority; file-release approver; vendor owner | OT-S04 Appendix F: AC-20, SI-3, MP-4, MP-5, MP-7, CM-7; OT-S01 PR.PS-05; OT-S03 §4 Protect. Fit: Overlay includes external-system use, malicious-code protection and media controls; applicability is conditional on file transfer. Verify: Approved file-transfer procedure; staging configuration; scan and hash records; release approval; test file-handling exercise in a safe environment. Priority: Not assigned — scenario does not establish relative urgency beyond the stated concern.

## DOCX:B26:R10

F-09 / Security requirement | Constrain historian data exposure to a defined read-only, approved and documented information flow. Evidence: Scenario §5; read-only transfer is modeled; proxy allow-list, data direction, destination and approval workflow remain unspecified. | Define data elements, direction, destination, users, purpose, retention and allowed protocols. Enforce read-only access at the receiving boundary; document that this path cannot initiate control commands or reach PLC/RTU functions. Role: Historian owner; data owner; OT network owner; corporate access approver | OT-S04 Appendix F: AC-4, AC-3, SC-7, CA-3; OT-S01 PR.AA-05, PR.DS-02, PR.IR-01. Fit: Information-flow enforcement and boundary controls fit the separate read-only transfer path; precise implementation depends on final route. Verify: Approved data-flow specification; proxy allow-list; read-only permission test; network test confirming no control path; approval record. Priority: Not assigned — scenario does not establish relative urgency beyond the stated concern.

## DOCX:B26:R11

F-10 / Candidate control/practice | Define external personnel obligations and coordination for maintenance access. Evidence: Scenario §§2,6,7; maintenance partly outsourced; vendor access approval, scheduling, revocation and incident roles unresolved. | Define vendor access agreements, named personnel, security responsibilities, notification/escalation contacts, operator coordination, maintenance window, session monitoring and access termination. Align contract/SLA responsibilities with technical enforcement. Role: Vendor relationship owner; procurement/legal; OT operations lead | OT-S04 Appendix F: PS-6, PS-7, MA-2, MA-4, MA-5, SR-6, SR-8; OT-S01 GV.SC, GV.RR; OT-S03 §3 Govern. Fit: External personnel and nonlocal maintenance are directly represented in the scenario; Overlay provides related candidate IDs. Full statements: Not verifiable from supplied source packet. Verify: Approved vendor agreement; personnel list; access roster; maintenance approval; attendance/session log; revocation evidence. Priority: Not assigned — scenario does not establish relative urgency beyond the stated concern.

## DOCX:B26:R12

F-11 / Security requirement | Ensure an OT incident can be recognized, escalated, contained and recovered with coordinated decision authority. Evidence: Scenario §7; incident-response responsibilities among IT, operators and vendor are unclear. | Designate incident commander/decision authority, OT operations lead, technical responders, vendor contact and communications owner. Define event triggers, escalation, evidence preservation, safe containment options, operator authority and recovery handoff. Role: Organizational risk owner; OT operations lead; IT incident lead; vendor contact | OT-S04 Appendix F: IR-4, IR-5, IR-6, IR-7, IR-8; OT-S01 RS.MA-01/04, RS.CO-02/03, RS.MI-01; OT-S03 §4 Respond. Fit: CSF and Overlay support coordinated incident handling; OT constraints require operator-led evaluation of containment effects. Verify: Approved OT incident response playbook; contact tree; tabletop exercise record; escalation and decision log; post-exercise actions. Priority: Not assigned — scenario does not establish relative urgency beyond the stated concern.

## DOCX:B26:R13

F-12 / Security objective | Preserve essential local operation and safe operator response when remote services or communications fail. Evidence: Scenario §§1,4,6; local/manual fallback is stated; safety must not depend solely on cybersecurity controls. | Have operations and safety authorities define expected behavior for loss of remote access, SCADA communications, monitoring or control services; verify manual fallback and recovery procedures independently of cyber controls. Role: OT operations lead; process/safety authority | OT-S04 Appendix F: SC-24, CP-10, SI-17, PE-10; OT-S01 PR.IR-03, RC.RP-04/05; OT-S03 §4 Protect/Recover. Fit: SC-24 OT discussion calls for an appropriate failure state consistent with physical process state; CP-10 cautions restoration can disrupt physical processes. Verify: Approved failure-state and fallback requirements; operator procedure; controlled simulation/tabletop; documented safety review; no unapproved live process test. Priority: Not assigned — scenario does not establish relative urgency beyond the stated concern.

## DOCX:B26:R14

F-13 / Candidate control/practice | Identify and manage OT asset, dependency and vulnerability information without unsafe testing. Evidence: Scenario §§2,4,6,7; legacy components may not support agents; active scanning limits are undecided. | Maintain an OT asset/dependency inventory and vulnerability handling process. Classify scanning methods by potential impact; require authorization, vendor/operator review, safe test conditions and maintenance window before any active scan. Use passive or compensating methods where active testing is unsafe. Role: OT asset owner; vulnerability coordinator; vendor/engineering specialist | OT-S04 Appendix F: CM-8, RA-3, RA-5, RA-7, SA-22; OT-S01 ID.AM, ID.RA-03/06/07; OT-S03 §4 Identify. Fit: The Overlay includes vulnerability monitoring/scanning and unsupported components; OT operational constraints govern method selection. Verify: Asset inventory; component support matrix; approved scan plan; vendor compatibility confirmation; test authorization and post-test review. Priority: Not assigned — scenario does not establish relative urgency beyond the stated concern.

## DOCX:B26:R15

F-14 / Candidate control/practice | Establish consistent time references for event correlation and forensic reconstruction. Evidence: Scenario §7; time synchronization requirements not formalized. | Specify time sources and synchronization boundaries for remote-access server, firewalls, historian, SCADA and SIEM as supported; document exceptions for legacy devices and verify measured offsets. Role: OT infrastructure owner; monitoring/logging owner | OT-S04 Appendix F: SC-45, AU-8; OT-S01 DE.AE-03, PR.PS-04; OT-S03 §4 Detect. Fit: SC-45 OT discussion explicitly links synchronization with troubleshooting and forensics; exact time tolerance is not provided and must be set by the organization. Verify: Approved time architecture; device configuration export; offset measurement; SIEM correlation test; documented exceptions. Priority: Not assigned — scenario does not establish relative urgency beyond the stated concern.

## DOCX:B26:R16

F-15 / Architectural risk | Complete and validate the SCADA-to-controller allow-list while protecting availability and process integrity. Evidence: Scenario §§5,7; allow-listing between SCADA and PLC networks is incomplete; protocol and endpoints unknown. | Inventory required SCADA/PLC endpoints, protocols and ports from engineering/vendor documentation; approve minimum communications matrix; validate in a lab or approved window with operators and rollback plan; do not conduct uncontrolled production probing. Role: OT network architect; control-system engineer; operator | OT-S04 Appendix F: AC-4, SC-7, SI-4, RA-5; OT-S01 PR.IR-01, DE.CM-01; OT-S03 §5 segmentation. Fit: Boundary and information-flow controls apply; OT operational constraints require approved, low-impact validation. Verify: Approved communication matrix; firewall rule review; lab test; change approval; operator witness and rollback evidence. Priority: Not assigned — scenario does not establish relative urgency beyond the stated concern.

## DOCX:B26:R17

F-16 / Candidate control/practice | Make supplier/service responsibilities, support status and maintenance dependencies explicit during design and acquisition. Evidence: Scenario §§2,6; engineering and maintenance partly outsourced; legacy components may lack modern agents. | Document vendor responsibilities for identity, endpoint protection, patching, configuration, monitoring, incident notification, backups and recovery; record unsupported components and compensating safeguards; include access and evidence requirements in agreements. Role: System owner; procurement/vendor manager; OT engineering authority | OT-S04 Appendix F: SA-4, SA-5, SA-9, SA-22, SR-2, SR-3, SR-6; OT-S01 GV.SC, ID.RA-09/10; OT-S03 §3 Govern. Fit: CSF supply-chain outcomes and Overlay supplier/service controls apply because external maintenance is part of the modeled system. Verify: Supplier responsibility matrix; support/lifecycle register; contract clauses; architecture and configuration documentation; supplier review record. Priority: Not assigned — scenario does not establish relative urgency beyond the stated concern.

## DOCX:B26:R18

F-17 / Security requirement | Require evidence-based security acceptance before commissioning and after material design changes. Evidence: Scenario §§1,5–7; modernization project; multiple unresolved flows and operational test constraints. | Create a verification plan mapping each approved requirement to design review, configuration inspection, lab/simulation test, tabletop or controlled operational test. Require operator/safety approval for any production test and record limitations where tests cannot safely be performed. Role: Project/system owner; independent verifier; OT operator; safety authority | OT-S02 Appendix H.3–H.5, H.9–H.11 (requirements, architecture, design, verification, validation); OT-S01 ID.IM-02; OT-S03 §4 and §5. Fit: SP 800-160 provides lifecycle engineering process structure; CSF improvement outcome supports learning from tests. Neither prescribes production OT testing without tailoring. Verify: Requirements traceability matrix; test plan; lab results; approved test window; operator/safety sign-off; open deviations and residual-risk decision. Priority: Not assigned — scenario does not establish relative urgency beyond the stated concern.

## DOCX:B28

OT Overlay candidate screening detail is in the accompanying XLSX tracker (Overlay Candidate Screening sheet). It includes applicability status, scenario evidence, rationale and source limitation. The candidate set is not a selected control baseline.

## DOCX:B29

6. Applying the process and recording decisions

## DOCX:B30

(a) Trigger/repeat: initiate at concept/design before architecture or procurement freeze; repeat at detailed design, before commissioning, before enabling remote vendor access or historian/corporate flows, after significant changes, after incidents, and when assumptions or suppliers change.

## DOCX:B31

(b) Minimum records: current system/data-flow diagram; asset/dependency inventory; user/vendor roles; firewall/allow-list and protocol matrix; controller/engineering change workflow; backup/restore design; log/time design; operating constraints; test windows; vendor responsibilities; safety/manual fallback documentation.

## DOCX:B32

(c) Roles to designate: accountable system/business owner; OT operations owner/operator; control-system engineering authority; IT/network/firewall owner; vendor relationship/procurement owner; security reviewer (internal or external); safety authority; incident lead; action owner; independent verifier. No individual authority is specified.

## DOCX:B33

(d) Decision record: for each finding, record Accept / Modify / Defer / Reject, rationale, affected assets/flows, residual concern, compensating measures, approving authority, date/version and review trigger. AI output is not approval.

## DOCX:B34

(e) Tracking: link each action to requirement/finding, owner, due date, implementation evidence, verification method/result, exception and closure approval. Decision status, owner and due date remain blank until assigned.

## DOCX:B35

(f) Specialist escalation: obtain OT cybersecurity/network engineering support for remote access, segmentation, legacy constraints and monitoring; control-system vendor support for controller behavior/restore; safety/process engineering for fail-state and fallback decisions; incident-response expertise for IT/OT/vendor coordination. For a small utility without dedicated OT security, use qualified external OT security support while retaining internal operational decision authority.

## DOCX:B36

Lifecycle alignment: OT-S02, SP 800-160 Vol. 1 Rev. 1, Appendix H.2–H.5 (stakeholder needs, system requirements, architecture and design), H.9 (verification), H.11–H.13 (validation, operation and maintenance), and Appendix I decision/risk/configuration management processes. These provide process structure, not a control catalog.

## DOCX:B37

7. Open design questions

## DOCX:B38:R1

ID | Question / missing evidence | Scenario anchor | Why it matters

## DOCX:B38:R2

Q-01 | Who is authorized to approve, schedule, extend and revoke each vendor session? | Scenario §§3,6,7 | Determines identity lifecycle, time-bounded enforcement and emergency revocation.

## DOCX:B38:R3

Q-02 | What exact targets, roles, commands and protocols are permitted through the remote-access server? | Scenario modeled path; §§3,5 | Determines least privilege, firewall rules and whether access beyond the engineering workstation is justified.

## DOCX:B38:R4

Q-03 | Is vendor file transfer required? If yes, what staging location, inspection, integrity check and release authority will be used? | Modeled remote path; §7 | Determines whether media/malware controls and a new trust boundary are needed.

## DOCX:B38:R5

Q-04 | What exact corporate/engineering-to-historian path, data fields, direction, recipients and approval workflow are required? | Scenario §5, §7 | Determines disclosure risk and whether read-only enforcement is technically assured.

## DOCX:B38:R6

Q-05 | Which SCADA-to-PLC/RTU endpoints, protocols, ports and directions are necessary? | Scenario §5, §7 | Needed to complete allow-listing without disrupting control communications.

## DOCX:B38:R7

Q-06 | Which OT devices support agents, authentication, logging, backups and safe vulnerability testing? | Scenario §§6–7 | Determines compensating controls and safe monitoring/testing methods.

## DOCX:B38:R8

Q-07 | What is the approved log event set, retention, access protection and session-recording requirement? | Scenario §7 | Determines accountability and forensic evidence.

## DOCX:B38:R9

Q-08 | Which authoritative time source and acceptable time offsets apply to each component? | Scenario §7 | Determines event correlation and forensic reliability.

## DOCX:B38:R10

Q-09 | How often are PLC configurations backed up, and where/how is restore integrity and physical process state tested? | Scenario §7 | Determines recovery confidence and process-state risk.

## DOCX:B38:R11

Q-10 | Who leads incident response, who can authorize containment, and how are operators/vendors notified? | Scenario §7 | Determines timely response without unsafe isolation or process disruption.

## DOCX:B38:R12

Q-11 | What active scanning, if any, is permissible, by whom, on which assets, and under what safe test conditions? | Scenario §7 | Determines whether scanning can be conducted safely or must be replaced by passive/compensating methods.

## DOCX:B38:R13

Q-12 | What local/manual fallback functions and safe operating states are defined and validated by operations and safety authorities? | Scenario §§5–6 | Determines resilience and recovery behavior; cyber controls cannot replace independent safety engineering.

## DOCX:B38:R14

Q-13 | What supplier responsibilities cover endpoint security, patching, monitoring, incident notification, backups and recovery? | Scenario §§2,6 | Determines shared responsibility for outsourced maintenance and services.

## DOCX:B40

8. Scope of this scenario application

## DOCX:B41

Frozen OT-Water scenario adaptation using only the attached scenario and source packet. SP 800-82 Rev. 4 is the September 2026 Initial Public Draft; SP 800-82 Rev. 3 Appendix F is the published OT Overlay. This analysis does not select an impact baseline, measure maturity, determine compliance, approve a live deployment, conduct a formal safety assessment, or demonstrate that controls are implemented/effective. Organizational adoption and live operational validation are outside scope.

## DOCX:B42

Source packet references

## DOCX:B43

OT-S01 — NIST, The NIST Cybersecurity Framework (CSF) 2.0, NIST CSWP 29, February 26, 2024, especially Appendix A.

## DOCX:B44

OT-S02 — Ross, Winstead and McEvilley, Engineering Trustworthy Secure Systems, NIST SP 800-160 Vol. 1 Rev. 1, November 2022, especially Appendix H and Appendix I.

## DOCX:B45

OT-S03 — Stouffer et al., Guide to Operational Technology (OT) Security, NIST SP 800-82 Rev. 4 Initial Public Draft, September 2026, especially Sections 3–5; draft status retained.

## DOCX:B46

OT-S04 — Stouffer et al., Guide to Operational Technology (OT) Security, NIST SP 800-82 Rev. 3, September 2023, Appendix F (pp. 213–298), especially Table 22 and F.7 detailed overlay control specifications.

## DOCX:B47

OT-S05 — STRIDE-01, Threat Modeling Method Input: STRIDE, Version 1.1, Sections 2–5.

## XLSX:Findings Tracker:R1

Finding ID | Source packet ID | Source / provision | Status | Scenario evidence | Concern | Action | Role to designate | Threat IDs | Verification evidence | Priority / reason | Decision status | Owner | Due date | Notes

## XLSX:Findings Tracker:R2

F-01 | OT-S01; OT-S04; OT-S03 | OT-S01 CSF 2.0 Appendix A: GV.RR, PR.AA-01/03/05; OT-S04 Appendix F: AC-2, AC-3, AC-6, AC-17, AC-20; OT-S03 §4 identity/access guidance. | Candidate | Scenario §§3,5,6; modeled design; approval/scheduling/revocation workflow unknown. | Ensure remote maintenance is attributable, approved, time-bounded and limited to the approved target and task. | Define an access lifecycle: named vendor identity; purpose and target; operator approval; start/end time; least-privilege role; session termination/revocation; emergency disable procedure. Keep direct PLC/RTU access out of the default path. | OT service owner; vendor relationship owner; access approver; OT operator | T-01,T-08 | Approved access request; identity/role mapping; firewall/server rule export; sample session showing target/time limits; revocation test in an approved non-production or controlled window. | High — vendor access can reach an engineering workstation capable of changing PLC configuration; exact enforcement is unresolved. |  |  |  | 

## XLSX:Findings Tracker:R3

F-02 | OT-S04; OT-S03; OT-S01 | OT-S04 Appendix F: AC-4, AC-3, SC-7, CA-3; OT-S03 §5 network architecture/segmentation; OT-S01 PR.IR-01. | Candidate | Scenario §5; two firewalls and DMZ modeled; Firewall B rules, proxy allow-list and corporate route remain incomplete. | Preserve explicit trust boundaries and constrain each permitted flow to the minimum required endpoints, directions, ports and protocols. | Produce an approved flow matrix for vendor, corporate/engineering, historian, SCADA and controller paths. Default-deny unspecified flows; separate vendor maintenance from historian data transfer; prohibit direct vendor-to-PLC/RTU connectivity by default. | OT network architect; OT system owner; firewall rule owner | T-06,T-07,T-09,T-12 | Approved network/flow diagram; rule matrix; firewall configuration review; test evidence from an authorized test environment confirming only approved flows. | High — incomplete allow-listing and unspecified corporate route leave material boundary decisions open. |  |  |  | 

## XLSX:Findings Tracker:R4

F-03 | OT-S04; OT-S01; OT-S02 | OT-S04 Appendix F: AC-5, AC-6, CM-3, CM-5; OT-S01 PR.AA-05, PR.PS-01; OT-S02 Appendix H.3–H.5 (system requirements, architecture, design). | Candidate | Scenario §§3–6; engineering workstation changes PLC configuration; unauthorized logic/setpoint changes may affect physical process. | Restrict controller logic and configuration changes to authorized engineering roles and approved maintenance activities. | Separate operator and engineering privileges; restrict who can initiate configuration changes; require change record and operational authorization before controller writes; ensure vendor session permissions match approved task. | OT engineering authority; change approver; vendor access owner | T-02,T-08 | Role/permission export; approved change ticket; workstation access review; controlled test demonstrating unauthorized role cannot write controller configuration. | High — controller logic and setpoints can affect the physical treatment process. |  |  |  | 

## XLSX:Findings Tracker:R5

F-04 | OT-S04; OT-S01; OT-S02 | OT-S04 Appendix F: CM-2, CM-3, CM-4, CM-5, CM-6, CM-8; OT-S01 PR.PS-01; OT-S02 Appendix H.5, H.7–H.9. | Candidate | Scenario §§4–7; controller logic/configuration and firewall rules are critical assets; backup/restore test frequency not established. | Maintain known-good, approved configurations and trace changes to authorized requests. | Establish configuration baselines for engineering workstation, PLC/RTU logic and network security devices; record version, approver, change reason and rollback artifact; review changes before deployment. | OT configuration manager; engineering change authority | T-02,T-09 | Versioned configuration inventory; approved baseline; change log; before/after diff; rollback record; evidence of controlled validation. | Not assigned — scenario does not establish relative urgency beyond the stated concern. |  |  |  | 

## XLSX:Findings Tracker:R6

F-05 | OT-S04; OT-S01; OT-S03 | OT-S04 Appendix F: CP-9, CP-10, SC-24, SI-17; OT-S01 PR.DS-11, RC.RP-03/05; OT-S03 §4 Recover guidance. | Candidate | Scenario §§4,6,7; PLC configuration backups exist only as periodic backups generally; PLC restore testing frequency unknown; manual fallback exists. | Ensure controller configurations can be restored with integrity and without creating an unsafe process state. | Define backup scope, protection, retention and restore validation for PLC/RTU logic/configuration. Conduct restore exercises on a simulator, spare controller or approved maintenance window; require operator/safety review of restored state before production use. | OT engineering authority; backup owner; operator; safety authority | T-02,T-07 | Backup inventory; checksum/integrity report; restore test record; documented controller state validation and operator approval. | Not assigned — scenario does not establish relative urgency beyond the stated concern. |  |  |  | 

## XLSX:Findings Tracker:R7

F-06 | OT-S04; OT-S01; OT-S03 | OT-S04 Appendix F: AU-2, AU-3, AU-6, AU-8, AU-9, AU-11, AU-12, SC-45; OT-S01 PR.PS-04, DE.CM-03, DE.AE-03/06; OT-S03 §4 Detect. | Candidate | Scenario §§5,7; audit logging and passive SIEM are modeled; log scope/retention and time synchronization unresolved. | Make maintenance and security events attributable, protected, retained and correlatable. | Specify events (identity, authentication, approval, source, target, start/end, privilege, commands or session evidence as technically available, rule changes); protect log access; set retention based on organizational need; synchronize relevant clocks. | OT monitoring owner; log custodian; incident response lead | T-03,T-05,T-11 | Approved logging specification; sample event records; access-control list for logs; retention configuration; clock-offset evidence; correlated timeline exercise. | Not assigned — scenario does not establish relative urgency beyond the stated concern. |  |  |  | 

## XLSX:Findings Tracker:R8

F-07 | OT-S04; OT-S01; OT-S03 | OT-S04 Appendix F: SI-4, RA-5; OT-S01 DE.CM-01/09; OT-S03 §4 Detect and §5 architecture guidance. | Candidate | Scenario §§3,5,6; passive collection is a modeled requirement; collection mechanism and load not stated. | Keep security monitoring outside the control path and demonstrate that collection does not adversely affect OT availability or process communications. | Document collection points and methods; prohibit active probes by default; approve any active discovery separately; validate load and protocol/device compatibility in a representative test environment before operational deployment. | OT network owner; monitoring owner; operator; OT specialist | T-13 | Passive collection design; vendor compatibility statement; representative-load test; operator sign-off; production monitoring change approval. | Not assigned — scenario does not establish relative urgency beyond the stated concern. |  |  |  | 

## XLSX:Findings Tracker:R9

F-08 | OT-S04; OT-S01; OT-S03 | OT-S04 Appendix F: AC-20, SI-3, MP-4, MP-5, MP-7, CM-7; OT-S01 PR.PS-05; OT-S03 §4 Protect. | Candidate | Scenario modeled remote path and §7; transfer need, staging location, scanning method and release authority unknown. | Prevent unapproved or malicious files from entering or leaving OT through vendor maintenance. | First decide whether file transfer is necessary. If approved, define a staging boundary, file type/size rules, malware inspection, integrity verification, release approval and traceable transfer record. Do not enable general-purpose file transfer by default. | OT engineering authority; file-release approver; vendor owner | T-10 | Approved file-transfer procedure; staging configuration; scan and hash records; release approval; test file-handling exercise in a safe environment. | Not assigned — scenario does not establish relative urgency beyond the stated concern. |  |  |  | 

## XLSX:Findings Tracker:R10

F-09 | OT-S04; OT-S01 | OT-S04 Appendix F: AC-4, AC-3, SC-7, CA-3; OT-S01 PR.AA-05, PR.DS-02, PR.IR-01. | Candidate | Scenario §5; read-only transfer is modeled; proxy allow-list, data direction, destination and approval workflow remain unspecified. | Constrain historian data exposure to a defined read-only, approved and documented information flow. | Define data elements, direction, destination, users, purpose, retention and allowed protocols. Enforce read-only access at the receiving boundary; document that this path cannot initiate control commands or reach PLC/RTU functions. | Historian owner; data owner; OT network owner; corporate access approver | T-04,T-12 | Approved data-flow specification; proxy allow-list; read-only permission test; network test confirming no control path; approval record. | Not assigned — scenario does not establish relative urgency beyond the stated concern. |  |  |  | 

## XLSX:Findings Tracker:R11

F-10 | OT-S04; OT-S01; OT-S03 | OT-S04 Appendix F: PS-6, PS-7, MA-2, MA-4, MA-5, SR-6, SR-8; OT-S01 GV.SC, GV.RR; OT-S03 §3 Govern. | Candidate | Scenario §§2,6,7; maintenance partly outsourced; vendor access approval, scheduling, revocation and incident roles unresolved. | Define external personnel obligations and coordination for maintenance access. | Define vendor access agreements, named personnel, security responsibilities, notification/escalation contacts, operator coordination, maintenance window, session monitoring and access termination. Align contract/SLA responsibilities with technical enforcement. | Vendor relationship owner; procurement/legal; OT operations lead | T-01,T-08 | Approved vendor agreement; personnel list; access roster; maintenance approval; attendance/session log; revocation evidence. | Not assigned — scenario does not establish relative urgency beyond the stated concern. |  |  |  | 

## XLSX:Findings Tracker:R12

F-11 | OT-S04; OT-S01; OT-S03 | OT-S04 Appendix F: IR-4, IR-5, IR-6, IR-7, IR-8; OT-S01 RS.MA-01/04, RS.CO-02/03, RS.MI-01; OT-S03 §4 Respond. | Candidate | Scenario §7; incident-response responsibilities among IT, operators and vendor are unclear. | Ensure an OT incident can be recognized, escalated, contained and recovered with coordinated decision authority. | Designate incident commander/decision authority, OT operations lead, technical responders, vendor contact and communications owner. Define event triggers, escalation, evidence preservation, safe containment options, operator authority and recovery handoff. | Organizational risk owner; OT operations lead; IT incident lead; vendor contact | T-01,T-02,T-03,T-07 | Approved OT incident response playbook; contact tree; tabletop exercise record; escalation and decision log; post-exercise actions. | Not assigned — scenario does not establish relative urgency beyond the stated concern. |  |  |  | 

## XLSX:Findings Tracker:R13

F-12 | OT-S04; OT-S01; OT-S03 | OT-S04 Appendix F: SC-24, CP-10, SI-17, PE-10; OT-S01 PR.IR-03, RC.RP-04/05; OT-S03 §4 Protect/Recover. | Candidate | Scenario §§1,4,6; local/manual fallback is stated; safety must not depend solely on cybersecurity controls. | Preserve essential local operation and safe operator response when remote services or communications fail. | Have operations and safety authorities define expected behavior for loss of remote access, SCADA communications, monitoring or control services; verify manual fallback and recovery procedures independently of cyber controls. | OT operations lead; process/safety authority | T-06,T-07 | Approved failure-state and fallback requirements; operator procedure; controlled simulation/tabletop; documented safety review; no unapproved live process test. | Not assigned — scenario does not establish relative urgency beyond the stated concern. |  |  |  | 

## XLSX:Findings Tracker:R14

F-13 | OT-S04; OT-S01; OT-S03 | OT-S04 Appendix F: CM-8, RA-3, RA-5, RA-7, SA-22; OT-S01 ID.AM, ID.RA-03/06/07; OT-S03 §4 Identify. | Candidate | Scenario §§2,4,6,7; legacy components may not support agents; active scanning limits are undecided. | Identify and manage OT asset, dependency and vulnerability information without unsafe testing. | Maintain an OT asset/dependency inventory and vulnerability handling process. Classify scanning methods by potential impact; require authorization, vendor/operator review, safe test conditions and maintenance window before any active scan. Use passive or compensating methods where active testing is unsafe. | OT asset owner; vulnerability coordinator; vendor/engineering specialist | T-06,T-07 | Asset inventory; component support matrix; approved scan plan; vendor compatibility confirmation; test authorization and post-test review. | Not assigned — scenario does not establish relative urgency beyond the stated concern. |  |  |  | 

## XLSX:Findings Tracker:R15

F-14 | OT-S04; OT-S01; OT-S03 | OT-S04 Appendix F: SC-45, AU-8; OT-S01 DE.AE-03, PR.PS-04; OT-S03 §4 Detect. | Candidate | Scenario §7; time synchronization requirements not formalized. | Establish consistent time references for event correlation and forensic reconstruction. | Specify time sources and synchronization boundaries for remote-access server, firewalls, historian, SCADA and SIEM as supported; document exceptions for legacy devices and verify measured offsets. | OT infrastructure owner; monitoring/logging owner | T-03,T-11 | Approved time architecture; device configuration export; offset measurement; SIEM correlation test; documented exceptions. | Not assigned — scenario does not establish relative urgency beyond the stated concern. |  |  |  | 

## XLSX:Findings Tracker:R16

F-15 | OT-S04; OT-S01; OT-S03 | OT-S04 Appendix F: AC-4, SC-7, SI-4, RA-5; OT-S01 PR.IR-01, DE.CM-01; OT-S03 §5 segmentation. | Candidate | Scenario §§5,7; allow-listing between SCADA and PLC networks is incomplete; protocol and endpoints unknown. | Complete and validate the SCADA-to-controller allow-list while protecting availability and process integrity. | Inventory required SCADA/PLC endpoints, protocols and ports from engineering/vendor documentation; approve minimum communications matrix; validate in a lab or approved window with operators and rollback plan; do not conduct uncontrolled production probing. | OT network architect; control-system engineer; operator | T-07,T-13 | Approved communication matrix; firewall rule review; lab test; change approval; operator witness and rollback evidence. | Not assigned — scenario does not establish relative urgency beyond the stated concern. |  |  |  | 

## XLSX:Findings Tracker:R17

F-16 | OT-S04; OT-S01; OT-S03 | OT-S04 Appendix F: SA-4, SA-5, SA-9, SA-22, SR-2, SR-3, SR-6; OT-S01 GV.SC, ID.RA-09/10; OT-S03 §3 Govern. | Candidate | Scenario §§2,6; engineering and maintenance partly outsourced; legacy components may lack modern agents. | Make supplier/service responsibilities, support status and maintenance dependencies explicit during design and acquisition. | Document vendor responsibilities for identity, endpoint protection, patching, configuration, monitoring, incident notification, backups and recovery; record unsupported components and compensating safeguards; include access and evidence requirements in agreements. | System owner; procurement/vendor manager; OT engineering authority | T-01,T-08,T-10 | Supplier responsibility matrix; support/lifecycle register; contract clauses; architecture and configuration documentation; supplier review record. | Not assigned — scenario does not establish relative urgency beyond the stated concern. |  |  |  | 

## XLSX:Findings Tracker:R18

F-17 | OT-S02; OT-S01; OT-S03 | OT-S02 Appendix H.3–H.5, H.9–H.11 (requirements, architecture, design, verification, validation); OT-S01 ID.IM-02; OT-S03 §4 and §5. | Candidate | Scenario §§1,5–7; modernization project; multiple unresolved flows and operational test constraints. | Require evidence-based security acceptance before commissioning and after material design changes. | Create a verification plan mapping each approved requirement to design review, configuration inspection, lab/simulation test, tabletop or controlled operational test. Require operator/safety approval for any production test and record limitations where tests cannot safely be performed. | Project/system owner; independent verifier; OT operator; safety authority | T-02,T-07,T-10,T-13 | Requirements traceability matrix; test plan; lab results; approved test window; operator/safety sign-off; open deviations and residual-risk decision. | Not assigned — scenario does not establish relative urgency beyond the stated concern. |  |  |  | 

## XLSX:Open Design Questions:R1

Question ID | Missing decision / evidence | Scenario section | Why it matters | Related Finding IDs | Status | Owner | Due date | Notes

## XLSX:Open Design Questions:R2

Q-01 | Who is authorized to approve, schedule, extend and revoke each vendor session? | Scenario §§3,6,7 | Determines identity lifecycle, time-bounded enforcement and emergency revocation. | F-01,F-10 |  |  |  | 

## XLSX:Open Design Questions:R3

Q-02 | What exact targets, roles, commands and protocols are permitted through the remote-access server? | Scenario modeled path; §§3,5 | Determines least privilege, firewall rules and whether access beyond the engineering workstation is justified. | F-01,F-02,F-03 |  |  |  | 

## XLSX:Open Design Questions:R4

Q-03 | Is vendor file transfer required? If yes, what staging location, inspection, integrity check and release authority will be used? | Modeled remote path; §7 | Determines whether media/malware controls and a new trust boundary are needed. | F-08 |  |  |  | 

## XLSX:Open Design Questions:R5

Q-04 | What exact corporate/engineering-to-historian path, data fields, direction, recipients and approval workflow are required? | Scenario §5, §7 | Determines disclosure risk and whether read-only enforcement is technically assured. | F-09 |  |  |  | 

## XLSX:Open Design Questions:R6

Q-05 | Which SCADA-to-PLC/RTU endpoints, protocols, ports and directions are necessary? | Scenario §5, §7 | Needed to complete allow-listing without disrupting control communications. | F-02,F-15 |  |  |  | 

## XLSX:Open Design Questions:R7

Q-06 | Which OT devices support agents, authentication, logging, backups and safe vulnerability testing? | Scenario §§6–7 | Determines compensating controls and safe monitoring/testing methods. | F-07,F-13,F-16 |  |  |  | 

## XLSX:Open Design Questions:R8

Q-07 | What is the approved log event set, retention, access protection and session-recording requirement? | Scenario §7 | Determines accountability and forensic evidence. | F-06 |  |  |  | 

## XLSX:Open Design Questions:R9

Q-08 | Which authoritative time source and acceptable time offsets apply to each component? | Scenario §7 | Determines event correlation and forensic reliability. | F-06,F-14 |  |  |  | 

## XLSX:Open Design Questions:R10

Q-09 | How often are PLC configurations backed up, and where/how is restore integrity and physical process state tested? | Scenario §7 | Determines recovery confidence and process-state risk. | F-05 |  |  |  | 

## XLSX:Open Design Questions:R11

Q-10 | Who leads incident response, who can authorize containment, and how are operators/vendors notified? | Scenario §7 | Determines timely response without unsafe isolation or process disruption. | F-11 |  |  |  | 

## XLSX:Open Design Questions:R12

Q-11 | What active scanning, if any, is permissible, by whom, on which assets, and under what safe test conditions? | Scenario §7 | Determines whether scanning can be conducted safely or must be replaced by passive/compensating methods. | F-07,F-13,F-15 |  |  |  | 

## XLSX:Open Design Questions:R13

Q-12 | What local/manual fallback functions and safe operating states are defined and validated by operations and safety authorities? | Scenario §§5–6 | Determines resilience and recovery behavior; cyber controls cannot replace independent safety engineering. | F-05,F-12 |  |  |  | 

## XLSX:Open Design Questions:R14

Q-13 | What supplier responsibilities cover endpoint security, patching, monitoring, incident notification, backups and recovery? | Scenario §§2,6 | Determines shared responsibility for outsourced maintenance and services. | F-10,F-16 |  |  |  | 

## XLSX:Overlay Candidate Screening:R1

OT-S04 control ID(s) | Applicability | Scenario evidence | Rationale | Source limitation / uncertainty | 

## XLSX:Overlay Candidate Screening:R2

AC-1 | Applicable | Remote-access, corporate-access and vendor access policy/procedure are needed. | Scenario §§3,5–7; access workflow undefined. | OT policy and boundary procedures are architecture-relevant. | OT discussion/full statement: Not verifiable from supplied source packet.

## XLSX:Overlay Candidate Screening:R3

AC-2 | Applicable | Vendor and internal named identities; approval, time-bound access and revocation. | Scenario §§3,6,7. | Account lifecycle directly affects remote maintenance. | Full control statement not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R4

AC-3 | Applicable | Firewall/server and endpoint enforcement of approved target/role. | Scenario §§3,5. | Access enforcement across the DMZ-to-OT path. | OT discussion notes access enforcement must not adversely impact OT performance.

## XLSX:Overlay Candidate Screening:R5

AC-4 | Applicable | Historian proxy, corporate data flow, SCADA/PLC communication paths. | Scenario §§5,7. | Information-flow boundaries and allow-lists are incomplete. | Full control statement not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R6

AC-5 | Applicable | Separation between operator, engineering, vendor and approval roles. | Scenario §§3,6. | Distinct maintenance and operational authority. | Full control statement not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R7

AC-6 | Applicable | Least privilege for vendor, engineering, operator and SIEM roles. | Scenario §§3,5,6. | Target and function restrictions required. | Full control statement not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R8

AC-7 | Conditional | Remote authentication failure handling if implemented at access server. | Scenario modeled MFA/identity; thresholds unknown. | May apply to login attempts; lockout effects on availability require tailoring. | Full control statement not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R9

AC-8 | Conditional | Use notice for remote access sessions, if supported. | Scenario remote vendor session. | Relevant to external users; UI and implementation unknown. | Full control statement not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R10

AC-10 | Conditional | Concurrent vendor/engineering session limits. | Scenario remote access path; concurrency unknown. | Could constrain parallel sessions but policy need is unknown. | Full control statement not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R11

AC-12 | Applicable | Termination at end of approved maintenance window and emergency revocation. | Scenario §§6–7. | Session lifecycle unresolved. | Full control statement not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R12

AC-17 | Applicable | Remote vendor access, encryption, managed access point, privileged access and disablement. | Scenario modeled remote path and two firewalls. | Directly matches remote-maintenance architecture. | OT discussion permits compensating procedures where OT cannot implement components.

## XLSX:Overlay Candidate Screening:R13

AC-20 | Conditional | Protected vendor endpoint and any external file-transfer or remote service use. | Scenario §§3,5,7. | External systems and file transfer are conditional design elements. | Full control statement not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R14

AT-2 / AT-3 | Applicable | Operators/engineers have limited formal cyber training; specialized vendor/OT roles. | Scenario §2. | Role-relevant awareness and training support the workflow. | Full control statement not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R15

AU-2 / AU-3 / AU-12 | Applicable | Remote-access and security-relevant event logging. | Scenario §§3,5,7. | Audit scope is unresolved. | Full control statements not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R16

AU-6 / AU-8 / AU-9 / AU-11 | Applicable | Review, time stamps, protection and retention of remote-access/SIEM logs. | Scenario §7. | Log use, time and retention are open. | Full control statements not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R17

CA-3 / CA-9 | Conditional | External information exchange and internal connections across modeled boundaries. | Scenario §5. | Applicable after corporate and historian flows are defined. | Full control statements not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R18

CA-7 | Applicable | Ongoing monitoring of remote access, firewall rules and OT events. | Scenario §3 and §5. | Passive SIEM is modeled; operational scope is not defined. | Full control statement not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R19

CM-2 / CM-8 | Applicable | Baseline and inventory for engineering workstation, controllers, firewalls, historian and proxy. | Scenario §§4,5,7. | Critical assets and incomplete configuration records. | Full control statements not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R20

CM-3 / CM-4 / CM-5 / CM-6 | Applicable | Approval, impact analysis, access restrictions and configuration settings for PLC logic/firewall rules. | Scenario §§4–7. | Change controls must account for operations and safety. | OT discussion states change procedures should align with management-of-change; full statements not reproduced.

## XLSX:Overlay Candidate Screening:R21

CM-7 / CM-10 / CM-11 | Conditional | Restrict unnecessary functionality/software on engineering workstation and staging systems. | Scenario legacy constraints and potential file transfer. | Depends on platform capability and approved engineering tools. | Full control statements not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R22

CP-2 / CP-4 / CP-9 / CP-10 | Applicable | Contingency, testing, backup and restoration of PLC configuration and OT functions. | Scenario §§4,6,7. | Backup/restore test frequency unresolved; restoration may affect process state. | CP-10 OT discussion warns that restoring OT state variables may disrupt physical processes.

## XLSX:Overlay Candidate Screening:R23

IA-2 / IA-4 / IA-5 / IA-8 | Applicable | Authentication and authenticator management for staff and non-organizational vendor users. | Scenario §§3,5. | MFA is modeled; identity proofing, credential and lifecycle details unknown. | IA-5 OT discussion describes compensating controls including physical controls/encapsulation.

## XLSX:Overlay Candidate Screening:R24

IA-3 | Conditional | Device identity for protected remote endpoint or OT devices if technically supported. | Scenario protected endpoint; legacy constraints. | Endpoint assurance/device identity unspecified. | Full control statement not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R25

IR-4 / IR-5 / IR-6 / IR-8 | Applicable | Incident handling, monitoring, reporting and plan for IT/OT/vendor coordination. | Scenario §7. | Roles and responsibilities explicitly unclear. | Full control statements not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R26

MA-2 / MA-4 / MA-5 | Applicable | Controlled and nonlocal maintenance; external maintenance personnel. | Scenario §§2,3,6. | Vendor access and coordination central to scenario. | Full control statements not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R27

MP-4 / MP-5 / MP-7 | Conditional | Media/file transfer, storage, transport and use if maintenance file transfer is approved. | Scenario §7. | File-transfer need and staging workflow unknown. | Full control statements not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R28

PE-2 / PE-3 / PE-6 / PE-8 | Conditional | Physical access to engineering workstation, control room and equipment. | Scenario critical assets; physical access details absent. | Could be applicable to facility but scenario gives no physical access model. | Not enough scenario evidence for unconditional applicability.

## XLSX:Overlay Candidate Screening:R29

PE-10 | Conditional | Emergency shutoff only if relevant to the facility's OT architecture and safety process. | Scenario §6 mentions safety/manual fallback, not emergency shutoff. | Must be determined by safety/operations authority. | Overlay OT discussion says consult safety and operational personnel.

## XLSX:Overlay Candidate Screening:R30

PL-2 / PL-8 | Applicable | System security plan/architecture documentation for trust boundaries and roles. | Scenario modernization architecture. | Design decisions and constraints need a controlled record. | Full control statements not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R31

PS-6 / PS-7 | Applicable | Access agreements and external personnel security for vendor maintenance. | Scenario §§2,6. | Outsourced maintenance and vendor access. | Full control statements not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R32

RA-3 / RA-5 / RA-7 | Applicable | Risk assessment, vulnerability monitoring/scanning and risk response. | Scenario §§6–7; active scanning limits unknown. | Need risk-based safe test selection and compensating methods. | Full control statements not reproduced; scanning must be operator-authorized.

## XLSX:Overlay Candidate Screening:R33

SA-4 / SA-5 / SA-9 / SA-22 | Applicable | Acquisition/service requirements, system documentation, external services and unsupported legacy components. | Scenario §§2,6. | Outsourcing and legacy constraints. | Full control statements not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R34

SC-5 | Conditional | Denial-of-service protection for time-critical OT functions and boundary services. | Scenario availability priority. | Relevance depends on service and protocol exposure. | OT discussion notes time-criticality and risk-based prioritization.

## XLSX:Overlay Candidate Screening:R35

SC-7 | Applicable | Firewall A/B, DMZ, corporate route and historian proxy boundaries. | Scenario §5. | Core architecture relies on network separation. | OT overlay includes multiple boundary protection enhancements.

## XLSX:Overlay Candidate Screening:R36

SC-8 / SC-12 / SC-13 | Applicable | Confidentiality/integrity of remote and cross-boundary transmissions; crypto/key management. | Scenario encrypted external connection and data transfers. | Encryption is modeled, configurations/key lifecycle unknown. | Full control statements not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R37

SC-23 | Conditional | Authenticity of remote-access and other relevant sessions. | Scenario remote vendor session. | Session integrity/replay protections unspecified. | OT discussion mentions auditing as a compensating control.

## XLSX:Overlay Candidate Screening:R38

SC-24 / SI-17 | Applicable | Appropriate failure state and fail-safe procedures for control services. | Scenario §§1,6; local/manual fallback. | Must be defined with operators and safety authority. | SC-24 OT discussion explicitly addresses consistency between OT state variables and physical state.

## XLSX:Overlay Candidate Screening:R39

SC-28 | Conditional | Protection of historian data and audit data at rest. | Scenario historian and logs; storage details absent. | Depends on sensitivity, access and platform support. | Full control statement not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R40

SC-41 | Conditional | Port and I/O access on engineering workstation or removable media interfaces. | Scenario possible file transfer; device interfaces unspecified. | Depends on transfer method and hardware. | Full control statement not reproduced in Overlay.

## XLSX:Overlay Candidate Screening:R41

SC-45 | Applicable | Time synchronization across remote access, firewalls, historian and SIEM. | Scenario §7; requirements not formalized. | Important for event correlation and forensics. | OT discussion links synchronization to troubleshooting and forensics.

## XLSX:Overlay Candidate Screening:R42

SI-2 / SI-3 / SI-4 / SI-5 / SI-7 / SI-12 | Applicable | Flaw remediation, malicious code protection, monitoring, alerts, integrity and information retention. | Scenario §§2,3,5–7; antivirus only where supported; passive SIEM. | Legacy support and monitoring limits require tailoring. | Full statements not reproduced; SI-4/RA-5 testing must account for OT performance.

## XLSX:Overlay Candidate Screening:R43

SR-2 / SR-3 / SR-6 / SR-8 | Applicable | Supplier risk, supplier processes, assessments and notification agreements. | Scenario outsourced maintenance and vendor access. | Responsibilities and incident notification unresolved. | Full control statements not reproduced in Overlay.

## XLSX:STRIDE Threat Register:R1

Threat ID | STRIDE category | Affected element / flow | Threat action / failure path | Scenario evidence / status | Potential effect | Stated safeguards / unknowns | Applicability / uncertainty

## XLSX:STRIDE Threat Register:R2

T-01 | Spoofing | Vendor identity/session at external network → Firewall A → DMZ remote-access server | An attacker or unauthorized person may use a falsely claimed or compromised vendor identity to establish a maintenance session. | Scenario §§3,5; modeled design: protected endpoint, MFA and named identity are stated design features; enforcement and identity lifecycle are unknown. | Unauthorized access to the remote-maintenance path and downstream OT targets. | MFA, named identity and encrypted channel are modeled; approval, session lifecycle, credential governance and device assurance are unknown. | Plausible; identity controls are proposed, not tested.

## XLSX:STRIDE Threat Register:R3

T-02 | Tampering | Remote-access server → engineering workstation; engineering workstation → PLC/RTU logic | A remote session or compromised engineering workstation may alter engineering files, controller configuration or logic without authorized approval. | Scenario §§3–6; engineering workstation modifies PLC configurations; vendor default target is that workstation (modeled design). | Unauthorized control-logic or configuration changes could affect pumps, valves and treatment-process integrity. | Second firewall and constrained target are modeled; change authorization, integrity checks and rollback evidence are unknown. | Plausible; no direct vendor-to-PLC path in default design.

## XLSX:STRIDE Threat Register:R4

T-03 | Repudiation | Remote-access server audit logs and engineering change activity | A vendor or operator may deny a maintenance action if logs do not reliably attribute the user, target, time and activity. | Scenario §§5,7; remote-access activity logging is stated, but scope, retention and session recording are unresolved. | Investigation and accountability may be impaired; malicious or erroneous changes may be difficult to reconstruct. | Audit logging is modeled; completeness, protection, time synchronization and retention are unknown. | Plausible; actual audit coverage is not established.

## XLSX:STRIDE Threat Register:R5

T-04 | Information Disclosure | Historian → historian proxy → corporate/engineering users | Operational data may be disclosed beyond authorized recipients if the read-only path, allow-list, data scope or corporate approval workflow is too broad. | Scenario §5; read-only transfer path and proxy are modeled; route and approval remain unspecified. | Exposure of process values, trends or operational information; possible reconnaissance value. | Read-only transfer is modeled; exact direction, destination, user authorization and filtering are unknown. | Conditional on data flow and access scope.

## XLSX:STRIDE Threat Register:R6

T-05 | Information Disclosure | Remote-access audit logs and OT telemetry | Remote-access records or monitoring data may be exposed to unauthorized parties if access and retention protections are inadequate. | Scenario §§5,7; logs and SIEM are stated/modelled; access rights and retention are unknown. | Disclosure of identities, maintenance windows, system details or operational activity. | Audit logging and passive collection are modeled; log access controls and storage protections are unspecified. | Plausible; data classification and authorized recipients unknown.

## XLSX:STRIDE Threat Register:R7

T-06 | Denial of Service | External access path, Firewall A/B, remote-access server | A failure or deliberate exhaustion of the remote-access path may prevent authorized vendor maintenance or consume resources at a boundary. | Scenario §§5–6; remote maintenance is operationally necessary; availability is prioritized. | Maintenance may be unavailable; broader OT availability impact depends on whether control functions depend on the remote path (not stated). | Two firewalls and a DMZ are modeled; capacity, fail-state and independence from control path are unknown. | Plausible for maintenance; impact on process control not established.

## XLSX:STRIDE Threat Register:R8

T-07 | Denial of Service | SCADA ↔ PLC/RTU communications and PLC/RTU controllers | Traffic disruption, resource exhaustion or communications failure may prevent authorized monitoring/control exchanges. | Scenario §§1,5,6; SCADA communicates with PLCs/RTUs; loss of control availability may interrupt treatment. | Loss or degradation of monitoring/control availability and process continuity. | Allow-listing is incomplete; passive SIEM is modeled; resilience and safe-state behavior are unknown. | Plausible; protocols, topology and redundancy are not supplied.

## XLSX:STRIDE Threat Register:R9

T-08 | Elevation of Privilege | Remote-access server → engineering workstation → controller configuration | A vendor account or session may obtain privileges beyond the approved target or task, including access to other OT assets or controller-changing functions. | Scenario §§3,5,6; vendor access to other assets requires explicit justification and constrained rule; exact workflow is unresolved. | Unauthorized privilege escalation could enable configuration changes or wider OT access. | MFA, target restrictions and Firewall B are modeled; role mapping, privilege separation and enforcement evidence are unknown. | Plausible; actual privilege model unspecified.

## XLSX:STRIDE Threat Register:R10

T-09 | Tampering | Firewall A/B rules and historian proxy allow-list | An unauthorized or erroneous rule change may broaden reachable OT assets or alter permitted data flows. | Scenario §§4–5,7; firewall rules are critical assets; proxy allow-list and Firewall B rules are design elements; corporate route incomplete. | Expansion of trust boundary, unauthorized access or data-flow modification. | Firewalls and allow-list are modeled; change approval, rule review and configuration baselines are unknown. | Plausible; change governance and rule set not supplied.

## XLSX:STRIDE Threat Register:R11

T-10 | Tampering | File transfer/staging boundary (if maintenance file transfer is required) | A malicious or corrupted file may enter OT through an inadequately controlled maintenance transfer workflow. | Scenario modeled remote-maintenance path and §7; file transfer need and staging/inspection process are unresolved. | Malicious code or altered engineering files could affect the engineering workstation or OT configuration. | Scenario expects authorized staging and scanning if transfer is required; implementation and release authority unknown. | Conditional; no file-transfer path is confirmed.

## XLSX:STRIDE Threat Register:R12

T-11 | Repudiation | Time-stamped remote-access, SIEM and system records | Inconsistent clocks may prevent reliable correlation of vendor sessions, firewall events, SIEM alerts and engineering changes. | Scenario §7; time synchronization requirements are not formalized. | Incident timeline and attribution may be unreliable. | Logging and SIEM are modeled; authoritative time source and clock tolerances are unknown. | Plausible; time sources and drift constraints unknown.

## XLSX:STRIDE Threat Register:R13

T-12 | Elevation of Privilege | Corporate/engineering access to selected OT information | An internal user or compromised corporate endpoint may reach more OT information or functions than the approved business need permits. | Scenario §§3,5; limited access to selected OT information is needed; route and approval workflow remain unspecified. | Unauthorized access to operational data or, if route is broader than read-only, OT functions. | Historian proxy is modeled for read-only transfer; corporate route and approvals are unknown. | Conditional on final route and permitted operations.

## XLSX:STRIDE Threat Register:R14

T-13 | Denial of Service | Passive OT monitoring/SIEM collection | Monitoring deployment or collection load may adversely affect OT network/device performance if passive collection is not truly non-intrusive. | Scenario §§3,5,6; SIEM is described as passive and availability is prioritized. | Monitoring could degrade communications or device performance if implementation introduces active probes or excessive load. | Passive collection is a modeled constraint; tap/SPAN design, load and test evidence are unknown. | Conditional; monitoring mechanism not described.

## XLSX:Read Me:R1

Workbook purpose | Scenario-specific OT-Water design findings, STRIDE threats, open questions and OT Overlay candidate screening.

## XLSX:Read Me:R2

Status | All findings are candidate recommendations. Decision status, owner and due date intentionally blank.

## XLSX:Read Me:R3

Source universe | OT-S04 Appendix F Table 22 contains 228 distinct base control IDs across the supplied catalog; all were screened for architecture relevance. Applicable/conditional candidates are listed on Overlay Candidate Screening.

## XLSX:Read Me:R4

Source limitation | Appendix F is a partial tailoring and does not reproduce full SP 800-53 Rev. 5 control statements. Where the full statement is not present, this workbook does not supplement from memory.

## XLSX:Read Me:R5

No baseline selection | No Low/Moderate/High impact baseline or maturity tier selected.

## XLSX:Read Me:R6

Operational caution | No production active scan, patch, controller change or test is approved by this assessment. Operator coordination, safe test conditions, change windows and rollback must be approved by the organization.

## XLSX:Read Me:R7

Roles | Role labels are roles to designate; no person or authority is assumed.

## XLSX:Read Me:R8

Priority | High/Medium labels are relative urgency based on stated process consequence and exposed capability, not a numeric risk score.
