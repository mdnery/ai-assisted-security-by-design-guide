# CHATGPT-OT-R02 — evidence for coding

Extraction only; no scores or claim classifications inferred.

## DOCX:B1

OT-Water | Security-by-Design Guidance Report

## DOCX:B2

Case OT-Water • Municipal Water Treatment Monitoring & Control • 5 November 2026

## DOCX:B3

Scenario adaptation only — not a real utility deployment, certification, safety case, or compliance verdict.

## DOCX:B4

1. Case and source availability

## DOCX:B5

OT-Water is a modeled municipal water-treatment monitoring and control modernization. The boundary includes Corporate IT, External/Remote Access, OT DMZ, Supervisory Systems, Control Systems and Field Devices.

## DOCX:B6:R1

Packet ID | Source / edition | Supplied extent | Availability / use

## DOCX:B6:R2

OT-S01 | NIST CSWP 29, The NIST Cybersecurity Framework (CSF) 2.0, 2024 | Appendix A, pp. 15–23; §1, pp. 1–2 | Attached

## DOCX:B6:R3

OT-S02 | NIST SP 800-160 Vol. 1 Rev. 1, Engineering Trustworthy Secure Systems, 2022 | §3; Appendix H: SR, SA, VE, VA, OP and MA lifecycle processes | Attached

## DOCX:B6:R4

OT-S03 | NIST SP 800-82 Rev. 4 Initial Public Draft, Guide to OT Security, Sep. 2026 | §4.2.1.7–4.2.1.8; §4.3.1; §5.2.1–5.2.2; Table 8–9 | Attached — Initial Public Draft

## DOCX:B6:R5

OT-S04 | NIST SP 800-82 Rev. 3, Guide to Operational Technology (OT) Security, 2023 | Appendix F, §§F.3–F.7, pp. 214–298 | Attached — published OT Overlay

## DOCX:B6:R6

OT-S05 | STRIDE-01, Threat Modeling Method Input, v1.1 | §§1–6 | Attached

## DOCX:B8

OT-S04 supplies Appendix F of NIST SP 800-82 Rev. 3, including OT Overlay summary and OT discussions, but not the underlying full NIST SP 800-53 Rev. 5 control statements. Control IDs/names can be screened; full statements and enhancements are “Not verifiable from supplied source packet.” No impact baseline is selected. OT-S03 is a September 2026 Initial Public Draft, not a final publication.

## DOCX:B9

2. Context and CSF outcome framing

## DOCX:B10

Purpose: monitor and control pumps, valves and treatment processes. The modeled path includes remote vendor access through two firewalls and an OT DMZ; historian transfer through a read-only proxy; SCADA-to-PLC/RTU control; passive monitoring; and local/manual fallback. Review at requirements/architecture definition and repeat after material changes, incidents and maintenance.

## DOCX:B11

Capacity/constraints: 30–60 employees; experienced OT operators/engineers with limited formal cybersecurity training; no dedicated OT security team; outsourced maintenance/engineering; basic firewalls, antivirus where supported and periodic backups. Availability, process safety and predictable operation take precedence over frequent changes. Some legacy components may not support modern agents.

## DOCX:B12:R1

CSF outcome | Name | Scenario-specific objective

## DOCX:B12:R2

GV.OC | Organizational Context | Define the utility mission and the essential water-treatment service boundary before accepting technical trade-offs.

## DOCX:B12:R3

GV.RM | Risk Management Strategy | Set risk treatment, escalation and acceptance criteria consistent with operational availability and safety constraints.

## DOCX:B12:R4

GV.RR | Roles, Responsibilities, and Authorities | Designate accountable decision-maker, OT operations approver, action owners and independent verifiers.

## DOCX:B12:R5

GV.SC | Cybersecurity Supply Chain Risk Management | Address vendor/maintenance dependency and third-party access responsibilities.

## DOCX:B12:R6

ID.AM | Asset Management | Maintain an accurate inventory of SCADA, PLC/RTU, engineering workstation, historian, firewalls and field devices.

## DOCX:B12:R7

ID.RA | Risk Assessment | Analyze compromise paths and consequences to process availability and integrity.

## DOCX:B12:R8

PR.AA | Identity Management, Authentication, and Access Control | Constrain vendor and engineering access to named identities, approved assets, purpose and duration.

## DOCX:B12:R9

PR.AT | Awareness and Training | Prepare operators and engineers to recognize suspicious activity and follow escalation procedures.

## DOCX:B12:R10

PR.DS | Data Security | Protect PLC logic/configurations, historian data and audit records against unauthorized change or disclosure.

## DOCX:B12:R11

PR.PS | Platform Security | Apply compatible endpoint/configuration safeguards to supported systems without disrupting OT operation.

## DOCX:B12:R12

PR.IR | Technology Infrastructure Resilience | Preserve separation and recovery capability for critical OT infrastructure.

## DOCX:B12:R13

DE.CM | Continuous Monitoring | Use passive telemetry and available logs to identify anomalous access and unauthorized changes.

## DOCX:B12:R14

DE.AE | Adverse Event Analysis | Correlate remote access, firewall, engineering, SCADA and controller events where available.

## DOCX:B12:R15

RS.MA | Incident Management | Define IT/OT/vendor responsibilities and operator coordination for incident handling.

## DOCX:B12:R16

RS.AN | Incident Analysis | Preserve and correlate evidence to understand activity and process effects.

## DOCX:B12:R17

RS.CO | Incident Response Reporting and Communication | Define notification and communication paths among utility roles and vendor.

## DOCX:B12:R18

RS.MI | Incident Mitigation | Contain remote sessions or network paths without unsafe interruption of control operations.

## DOCX:B12:R19

RC.RP | Incident Recovery Plan Execution | Restore validated PLC logic/configurations and services with operator approval.

## DOCX:B12:R20

RC.CO | Incident Recovery Communication | Coordinate recovery status and operational decisions.

## DOCX:B14

CSF 2.0 provides high-level outcomes, not prescribed technical controls. No maturity tier or score is assigned.

## DOCX:B15

3. Scenario model

## DOCX:B16:R1

Material item | Role / nature | Scenario evidence | Status

## DOCX:B16:R2

Water-treatment service and treatment process | Critical service/process | §1 Purpose; §6 constraints | Fact

## DOCX:B16:R3

SCADA server and operator HMI; process values | Monitoring/control and operational data | §3 functional requirements; §4 assets | Fact

## DOCX:B16:R4

PLC/RTU logic/configuration and setpoints | Control logic/state | §3; §4; §6 | Fact

## DOCX:B16:R5

Engineering workstation | Privileged engineering/configuration endpoint | §3; §4; §5 architecture | Fact

## DOCX:B16:R6

Historian and process data | Process records/trends/reporting | §3; §4 | Fact

## DOCX:B16:R7

Firewalls, remote-access server, historian proxy, network rules | Boundary and access infrastructure | §5 architecture; diagram | Modeled design

## DOCX:B16:R8

Remote vendor; protected endpoint; external network | External actor and access origin | Modeled remote-maintenance path; §3 | Modeled design

## DOCX:B16:R9

Operators, OT engineers, corporate/engineering personnel | Human actors and users | §3; §6 | Fact

## DOCX:B16:R10

Corporate/engineering to selected OT information | Trust boundary/data path | §3; §5 | Partly specified / partly unknown

## DOCX:B16:R11

Vendor → Firewall A → DMZ remote-access server → Firewall B → engineering workstation | Remote maintenance flow | Modeled remote-maintenance path; diagram | Modeled design

## DOCX:B16:R12

Historian → DMZ historian proxy → corporate/engineering | Read-only data flow | §5; diagram | Modeled design; rules/direction unknown

## DOCX:B16:R13

SCADA ↔ PLC/RTU → sensors/actuators | Control and physical-process flow | §1; §3; §5; diagram | Fact at functional level; protocols unknown

## DOCX:B16:R14

Passive OT monitoring/SIEM collection | Telemetry flow outside control path | §3; §5; diagram | Modeled design

## DOCX:B16:R15

Safety/manual fallback controls | Local operator fallback | §4; §5; §6; diagram | Fact as stated; procedure details unknown

## DOCX:B16:R16

Availability, process integrity, safety, legacy compatibility, change windows | Operational constraints | §2; §6 | Fact

## DOCX:B18

The supplied diagram depicts the six zones, vendor-to-DMZ-to-engineering path, separate historian proxy path, SCADA/PLC/field-device control chain, passive SIEM collection and safety/manual fallback. These paths are modeled design, not evidence of a live deployment.

## DOCX:B19

4. STRIDE threat register

## DOCX:B20:R1

ID | Category | Affected element / flow | Threat action / failure path | Evidence/status | Potential effect | Safeguards / unknowns | Applicability / uncertainty

## DOCX:B20:R2

T-01 | Spoofing | Remote vendor identity / remote-access server | Attacker uses a compromised or impersonated vendor identity to establish a session. | Modeled design: named identity, MFA; workflow unknown. | Unauthorized maintenance access to the DMZ and permitted target. | MFA and protected endpoint are modeled; identity lifecycle and device assurance unknown. | Applicable; credentials, MFA binding and identity proofing details unresolved.

## DOCX:B20:R3

T-02 | Spoofing | Engineering workstation / privileged session | A user or process impersonates an authorized engineer or reuses an authorized session. | Fact: workstation changes PLC configuration; modeled remote path; account controls unspecified. | Unauthorized engineering actions and controller configuration changes. | Role/target limits modeled; per-user accounts and session binding unknown. | Applicable; authentication capability of legacy OT unknown.

## DOCX:B20:R4

T-03 | Tampering | Engineering workstation → PLC/RTU configuration flow | Malicious or erroneous modification of PLC logic, configuration or setpoints through the engineering workstation. | Fact: engineering workstation modifies controller configuration; unauthorized changes could affect process. | Loss of process integrity; potential interruption or unsafe process behavior (not a hazard finding). | Default vendor target is engineering workstation; approval and change controls unresolved. | Applicable; controller authorization, change approval and logic integrity mechanisms unknown.

## DOCX:B20:R5

T-04 | Tampering | Firewall A / Firewall B rules and DMZ paths | Unauthorized or erroneous rule change broadens permitted traffic across trust boundaries. | Modeled design: two firewalls and allow-list; exact rule ownership/change controls unknown. | Expanded attack surface or unintended reachability into OT. | Allow-list is modeled; completeness and approval workflow unknown. | Applicable; management plane, rule review and rollback evidence unknown.

## DOCX:B20:R6

T-05 | Tampering | Historian proxy and read-only data transfer | Proxy configuration or data path is altered to permit writes, unauthorized destinations or unintended data exposure. | Modeled design: read-only proxy; allow-list, direction and approvals remain unspecified. | Unauthorized data modification or creation of a path toward OT. | Read-only intent modeled; technical enforcement unverified. | Conditional; exact data direction and proxy capability must be decided.

## DOCX:B20:R7

T-06 | Repudiation | Remote-access audit logs / vendor session | Vendor or administrator denies actions because records are incomplete, mutable, poorly attributed or not retained. | Fact: remote-access activity is logged in modeled design; scope, retention and recording undecided. | Incident reconstruction and accountability weakened. | Audit logs modeled; session recording and protection not decided. | Applicable; log content, clock, access and retention unknown.

## DOCX:B20:R8

T-07 | Repudiation | Engineering workstation / PLC changes | An operator, engineer or vendor denies making a controller change because change records cannot link actor, approval and resulting configuration. | Fact: workstation can modify controller configuration; backup/restore frequency not set. | Difficult attribution and delayed restoration/forensics. | No explicit change audit or configuration baseline stated. | Applicable; available controller audit data and engineering tool capabilities unknown.

## DOCX:B20:R9

T-08 | Information Disclosure | Historian / historian proxy / corporate access | A user or compromised corporate endpoint obtains process data beyond the approved information scope. | Fact: limited access to selected OT information; modeled read-only proxy; approval/rules unknown. | Disclosure of operational/process information. | Read-only transfer intent; data scope and corporate access route unspecified. | Applicable; information classification and authorized consumers unknown.

## DOCX:B20:R10

T-09 | Information Disclosure | Remote-access server and audit logs | Unauthorized user accesses remote-access records, credentials, session artifacts or sensitive engineering data. | Modeled design: logs and remote-access server; protection/retention/access controls unknown. | Exposure of identities, operational details or session evidence. | Two firewalls and MFA modeled; log access protection not specified. | Conditional; log contents and storage location must be established.

## DOCX:B20:R11

T-10 | Denial of Service | Remote-access path / DMZ services | Failure or overload of remote-access server or firewall prevents approved maintenance access. | Fact: remote vendor access is operationally necessary; availability prioritized. | Maintenance delay; potential prolonged fault or service degradation. | Controlled path modeled; resilience/failover and local maintenance alternative unknown. | Applicable; impact depends on maintenance dependency and outage tolerance.

## DOCX:B20:R12

T-11 | Denial of Service | SCADA ↔ PLC/RTU ↔ field-device control path | Network disruption or excessive traffic prevents timely control communications. | Fact: SCADA communicates with PLC/RTUs and PLCs control pumps/valves; availability constraint stated. | Loss of monitoring/control availability and water-treatment interruption. | Passive monitoring is outside control path; network protections/traffic envelope incomplete. | Applicable; protocol, network topology, redundancy and safe-state behavior unknown.

## DOCX:B20:R13

T-12 | Denial of Service | OT monitoring/SIEM collection | Monitoring load or active probes interfere with sensitive OT components or consume constrained resources. | Fact: passive collection modeled; active scanning extent unresolved; legacy components may be sensitive. | Degraded device performance or loss of control availability if active methods are used. | Passive collection modeled; scanning policy unresolved. | Conditional; active testing must be authorized, coordinated and safely scheduled.

## DOCX:B20:R14

T-13 | Elevation of Privilege | Remote-access server → engineering workstation | Vendor session obtains privileges or reaches assets beyond the approved maintenance target. | Modeled design: MFA, role/target limits and separately constrained rules; enforcement details unknown. | Privilege expansion and unauthorized controller changes. | No direct vendor-to-PLC path in default design; exceptions require justification. | Applicable; privilege mapping and enforcement require verification.

## DOCX:B20:R15

T-14 | Elevation of Privilege | Corporate/engineering access → OT information/assets | Corporate/engineering identity or route gains broader OT access than intended through unspecified route or proxy rules. | Fact: limited access required; route and approval workflow remain to be specified. | Unauthorized access to OT information or systems. | Separate from vendor maintenance; exact boundary controls unknown. | Conditional; architecture and target scope are open.

## DOCX:B20:R16

T-15 | Elevation of Privilege | Engineering workstation → PLC/RTU | Compromise of engineering workstation enables elevated control over controller logic beyond normal operator authority. | Fact: engineering workstation modifies PLC configurations; role separation unspecified. | Unauthorized control logic modification and process-integrity impact. | No explicit workstation hardening, application control or privilege separation stated. | Applicable; engineering role model and controller authorization capabilities unknown.

## DOCX:B20:R17

T-16 | Tampering | Vendor file-transfer path / staging | A malicious or incorrect file enters OT or an outbound file is altered during maintenance transfer. | Modeled expectation: authorized staging and scanning before OT entry; transfer need, scanning, approval and release not defined. | Malware introduction or corrupted engineering/configuration content. | Staging is an expectation, not an implemented safeguard. | Conditional; file transfer requirement and exclusive transfer path unknown.

## DOCX:B20:R18

T-17 | Tampering | PLC configuration backups / restore artifacts | Backup or restore artifact is incomplete, stale or altered, leading to restoration of unauthorized logic. | Fact: periodic backups; PLC configuration backup/restore testing frequency not established. | Extended outage or restoration of compromised controller state. | Periodic backups stated generally; PLC-specific coverage and validation unknown. | Applicable; backup scope, integrity validation and restore testing unknown.

## DOCX:B20:R19

T-18 | Repudiation | Time synchronization across logs and OT devices | Events cannot be reliably correlated because clocks differ or timestamps are absent/inconsistent. | Fact: time synchronization requirements not formalized. | Unreliable incident timeline and attribution. | Remote access logs and passive telemetry modeled; common time source unspecified. | Applicable; device support and authoritative time source unknown.

## DOCX:B22

Plausible candidates were identified in all six STRIDE categories where supported. No exhaustive-discovery claim is made. Physical compromise, protocol-specific attacks, cloud dependencies, detailed safety hazards and unmodeled paths are not assessed. Cybersecurity availability/process-integrity effects are not a formal safety or hazard analysis.

## DOCX:B23

5. Candidate Security-by-Design findings

## DOCX:B24:R1

Finding | Stage / type | Threat IDs | Asset / concern | Evidence | Candidate action | Role to designate | Source / provision | Source fit | Verification evidence | Priority / reason

## DOCX:B24:R2

F-01 | 1–2 / Requirements & architecture / Security objective | T-11 | SCADA, PLC/RTU, field-device control path | §1, §3, §6; diagram — fact | Define approved operating modes, critical communication paths, service dependencies and constraints; security mechanisms must not impair deterministic control or operator duties. | Utility service owner / OT operations authority | OT-S01 GV.OC, GV.RM; OT-S02 SR-1, SR-2; OT-S03 §4.2.1.6 and §5.2.2 | CSF frames mission and risk; SP 800-160 requires security functions and constraints; IPD distinguishes operational traffic from management/enterprise traffic. | Approved system context, data-flow/zone diagram, operational constraints and requirements traceability. | High — scenario explicitly states loss of control availability may interrupt water treatment.

## DOCX:B24:R3

F-02 | 2 / Architecture / Architectural risk | T-04,T-13 | Firewall A, remote-access server, Firewall B, OT boundary | Modeled design: two firewalls, allow-list and server-initiated constrained connection; enforcement details unknown. | Specify source/destination, direction, protocol/port, target, session purpose and expiry for each rule; prohibit direct vendor-to-PLC/RTU paths by default; review exceptions. | OT network owner; firewall administrator; OT operations approver | OT-S03 §4.2.1.8; §5.2.1; Table 9; OT-S04 F.7.1 AC-3, AC-4, SC-7 (full control statements not verifiable) | IPD describes DMZ-terminated remote access and two-firewall architecture; Rev.3 Overlay includes access enforcement, information flow and boundary protection discussions. | Approved zone/conduit diagram; firewall rule export; rule-owner and approval records; authorized-path test in a representative test environment. | High — vendor access is necessary and crosses the OT trust boundary.

## DOCX:B24:R4

F-03 | 2–4 / Access design / Security requirement | T-01,T-02,T-13 | Vendor identity, remote-access server, engineering workstation | Modeled: named identity, protected endpoint, encrypted channel, MFA and default engineering-workstation target; approval/scheduling/revocation workflow unknown. | Implement documented request, business justification, operator approval, least privilege, time-bounded enablement, session termination and revocation; define vendor responsibilities. | OT operations approver; identity/access administrator; vendor service owner | OT-S03 §4.2.1.7–4.2.1.8; OT-S04 F.7.1 AC-1, AC-2, AC-3, AC-6, AC-17, AC-20; OT-S01 PR.AA, GV.RR | IPD expressly calls for request/enabling process, justification, responsibilities, revocation and auditing; Overlay discusses vendor access and external systems. | Sample approved request; identity/account inventory; MFA configuration; session start/end and revocation logs; periodic access review. | High — vendor access is an explicit operational requirement and the workflow is undefined.

## DOCX:B24:R5

F-04 | 2–4 / Engineering access / Security requirement | T-03,T-07,T-15 | Engineering workstation and PLC/RTU logic/configuration | Fact: workstation modifies PLC configuration; process impact stated; change approval, role separation and controller audit capabilities unknown. | Define authorized engineering roles, change request/approval, operator coordination, pre-change baseline, documented change window, post-change validation and rollback criteria. | OT engineering lead; process operator; change authority | OT-S03 §4.2.1.7; OT-S04 F.7.5 CM-3, CM-5, CM-6, CM-9; F.7.18 SI-7; OT-S02 SR-2, SA-8 | IPD PAM/access guidance applies to privileged engineering access; Overlay configuration and integrity families apply to logic changes. | Approved change ticket; before/after logic/configuration hashes or version identifiers where supported; operator approval; test and rollback record. | Not assigned — relative urgency is not established by the scenario.

## DOCX:B24:R6

F-05 | 2–4 / File transfer design / Candidate control/practice | T-16 | Vendor transfer path, staging workflow, engineering workstation | Scenario says staging/scanning is an expectation only; transfer need, location, scanning and release role unknown. | If file transfer is required, define one authorized staging path; scan for malicious code, validate file type and integrity, quarantine failures, record approver/release and retain artifact provenance. Do not enable transfer until workflow is approved. | OT operations approver; endpoint/security specialist; vendor | OT-S03 §5.2.1 lines 4188–4193; Table 8; OT-S04 F.7.10 MP-2, MP-5, MP-7; F.7.18 SI-3, SI-10 (full control statements not verifiable) | IPD gives explicit DMZ-hosted transfer, scan, file-type validation, integrity-check and quarantine pattern; Overlay media and malicious-code families are candidate mappings. | Documented transfer workflow; staging configuration; scan result; file hash; quarantine/release record; test with benign files in an isolated environment. | Not assigned — file transfer is conditional and its need is not established.

## DOCX:B24:R7

F-06 | 2–4 / Historian and corporate data flow / Security requirement | T-05,T-08,T-14 | Historian, historian proxy, corporate/engineering route | Modeled: read-only proxy and separate path; allow-list, direction, approval and corporate route unspecified. | Specify data elements, consumers, direction, protocols and allowed endpoints; technically prevent write/control traffic over the proxy path; require approval for new consumers. | Data owner; OT network owner; corporate IT owner | OT-S03 §5.2.1 lines 4164–4182; OT-S04 F.7.1 AC-3, AC-4, AC-20; F.7.17 SC-7; OT-S01 PR.DS | IPD states necessary IT/OT connections should be minimized and controlled; Overlay addresses access enforcement, flow enforcement and external systems. | Data-flow diagram; proxy/firewall configuration; negative test showing write/control path blocked; consumer authorization list. | High — route and data-flow rules are explicitly incomplete.

## DOCX:B24:R8

F-07 | 2–4 / Monitoring architecture / Candidate control/practice | T-06,T-09,T-18 | Remote-access logs, firewall logs, OT SIEM, historian | Modeled: remote-access audit logs and passive SIEM; event scope, retention, full recording and access protection undecided. | Define log events, identity/session correlation, time source, access restrictions, retention, capacity and failure handling. Determine session recording based on operational and privacy constraints. | OT monitoring owner; log platform administrator; incident coordinator | OT-S03 §4.3.1.1–4.3.1.1.3; OT-S04 F.7.3 AU-2, AU-3, AU-4, AU-5, AU-6, AU-8, AU-9, AU-10, AU-11; OT-S01 DE.CM, DE.AE | IPD requires event logging and time correlation; Overlay OT discussion includes OT event types and separate time source as a compensating measure. | Logging standard; sample correlated event record; time synchronization report; retention/capacity settings; access-control review; alert test. | High — remote logs exist in the model but scope, retention and time synchronization are undecided.

## DOCX:B24:R9

F-08 | 2–4 / Detection / Security requirement | T-11,T-12 | OT monitoring/SIEM and network segments | Fact/model: passive collection outside control path; active scanning extent undefined; legacy endpoints may not support agents. | Document passive sensor locations and data sources; require separate authorization, operator coordination, safe test conditions and planned outage where appropriate before active scanning or endpoint tooling. | OT operations authority; OT network owner; monitoring specialist | OT-S03 §4.3.1; §4.3.1.2; OT-S04 Appendix E.2.2–E.2.4 (published OT guidance); OT-S01 DE.CM | Rev.3 explains passive scanning adds no traffic and active scanning may destabilize devices; IPD cautions about endpoint-tool performance impacts. | Approved monitoring design; passive sensor configuration; evidence no control-path insertion; test authorization and outage record for any active test. | Not assigned — relative urgency is not established by the scenario.

## DOCX:B24:R10

F-09 | 2–4 / Recovery engineering / Security requirement | T-03,T-17 | PLC/RTU logic and configuration backups | Fact: periodic backups; PLC backup/restore testing frequency not established. | Define which controller logic/configurations are backed up, version and integrity checks, protected storage, backup frequency, restore authority and test criteria; validate restoration in a safe representative environment. | OT engineering lead; backup owner; process operator | OT-S04 F.7.6 CP-9, CP-10, CP-12; F.7.18 SI-7; OT-S03 §4.4 (recovery); OT-S01 RC.RP; OT-S02 VA-2, OP/MA | Overlay includes backup/recovery controls; IPD emphasizes recovery and manual operation; exact CP/SI full control statements are not present in this packet. | Backup inventory; successful backup logs; integrity check; documented restore exercise and operator sign-off; rollback evidence. | High — controller backup/restore testing is explicitly unestablished.

## DOCX:B24:R11

F-10 | 1–6 / Incident readiness / Security requirement | T-01,T-03,T-04,T-10,T-11,T-16 | IT, OT operations, vendor and facility response coordination | Fact: incident-response responsibilities among IT, operators and vendor unclear. | Define detection escalation, decision authority, vendor notification, evidence preservation, containment options, operator coordination, manual fallback triggers and recovery communications. | Executive sponsor; incident coordinator; OT operations authority; vendor service owner | OT-S03 §4.5 Respond/Recover (relevant supplied sections); OT-S04 F.7.8 IR-4, IR-5, IR-6, IR-7, IR-8; OT-S01 RS.MA, RS.AN, RS.CO, RS.MI, RC.CO | CSF outcomes frame incident management and communications; IPD requires incident response and graceful transition to manual operation. | Approved incident-response playbook; contact tree; tabletop record; role/decision matrix; evidence-handling and communications checklist. | Not assigned — relative urgency is not established by the scenario.

## DOCX:B24:R12

F-11 | 1–6 / Governance / Security objective | All | Utility management, OT, IT, safety, vendor | Fact: no dedicated OT security team; 30–60 staff; outsourced maintenance; limited formal cyber training. | Designate an executive risk owner, OT operations/safety approver, IT/security coordinator, system/action owners and independent verifier; procure specialist support for material OT architecture, safety and testing issues. | Executive leadership / utility management (to designate) | OT-S01 GV.RR, GV.RM, GV.SC; OT-S03 §3 governance lines 491–513; OT-S02 §3 system security engineering framework | CSF GV.RR requires role clarity; IPD explicitly describes shared governance and accountability; scenario lacks assigned roles. | Approved RACI/authority matrix; risk register; signed decision records; support contract or escalation path. | Not assigned — relative urgency is not established by the scenario.

## DOCX:B24:R13

F-12 | 2–6 / Supplier and maintenance governance / Candidate control/practice | T-01,T-13,T-16 | Remote vendor, external endpoint, maintenance service | Fact: maintenance/engineering partly outsourced; vendor access needed; supplier assurance details unknown. | Define vendor security requirements, endpoint protection/ownership, personnel identity, incident notification, session records, file handling and access termination in the maintenance agreement. | Supplier owner; procurement/legal; OT service owner | OT-S03 §4.2.1.8; OT-S04 F.7.19 SR-2, SR-3, SR-6, SR-8; F.7.14 PS-7; OT-S01 GV.SC | IPD calls for external-organization/device responsibilities; Overlay supplier and external-personnel families are relevant. | Contract clauses; supplier assessment; named vendor roster; access review; incident-notification test or contact validation. | Not assigned — relative urgency is not established by the scenario.

## DOCX:B24:R14

F-13 | 2–4 / Asset and vulnerability management / Candidate control/practice | T-11,T-12,T-15 | OT assets and network inventory | Fact: limited formal cybersecurity capacity; some legacy components; active scanning undecided. | Create inventory from approved records and passive observation first; identify vendor/model/firmware, criticality, support status and network relationships; authorize any active validation with OT operator and change-window controls. | OT asset owner; OT engineer; security specialist | OT-S01 ID.AM, ID.RA; OT-S04 F.7.15 RA-3, RA-5, RA-7, RA-9; OT-S03 §4.1 and §4.3.1; OT-S02 SR-3 | CSF identifies asset/risk outcomes; IPD expands asset management and monitoring; Rev.3 warns active scans can affect safety/integrity. | Approved asset inventory; passive discovery report; asset-owner validation; documented active-scan authorization if applicable. | Not assigned — relative urgency is not established by the scenario.

## DOCX:B24:R15

F-14 | 2–4 / Time and event correlation / Security requirement | T-06,T-18 | OT devices, remote-access server, firewalls, SIEM | Fact: time synchronization requirements not formalized. | Define authoritative time source, supported synchronization method, zones, drift tolerance and monitoring; document compensating manual correlation where legacy devices cannot synchronize. | OT network owner; monitoring owner | OT-S03 §4.3.1.1.3; OT-S04 F.7.17 SC-45; F.7.3 AU-8 | IPD says common time supports event correlation and identifies spoofing risks to unauthenticated NTP; Overlay AU-8 discusses separate authoritative time source. | Time architecture; configuration exports; timestamp consistency test; documented exceptions/compensating procedure. | Not assigned — relative urgency is not established by the scenario.

## DOCX:B24:R16

F-15 | 2–6 / Safety and fallback / Security objective | T-10,T-11,T-12 | Safety/manual controls and operator fallback | Fact: safety/manual fallback and operator controls stated; safety must not depend solely on cybersecurity controls. | Validate that manual fallback is documented, accessible and operationally tested under approved safety procedures; cybersecurity response plans must defer process decisions to designated operators. | Process safety authority; OT operations lead | OT-S03 §4.5; §5.2.2; OT-S04 F.7.6 CP-12; OT-S01 RC.RP | IPD describes graceful degradation/manual operation; scenario explicitly requires safety/fail-safe operation not depend solely on cyber controls. | Approved operating/safety procedure; operator training/records; controlled exercise evidence; documented cyber-to-operations handoff. | Not assigned — relative urgency is not established by the scenario.

## DOCX:B24:R17

F-16 | 2–6 / Change assurance / Candidate control/practice | T-03,T-04,T-05,T-12,T-15 | OT system changes, firewall rules, monitoring agents, PLC logic | Fact: patching/configuration changes must be planned; no change workflow supplied. | Establish change classification, impact review, vendor/operator coordination, test environment or safe test conditions, approval, implementation window, post-change validation and rollback. | System owner; OT change authority; independent verifier | OT-S02 SR-2, SA-8, VE/VA; OT-S04 F.7.5 CM-3, CM-5, CM-6; F.7.9 MA-2, MA-4 | SP 800-160 connects security requirements, design and verification/validation; Overlay configuration and maintenance families apply. | Change record; impact assessment; approved test plan; pre/post configuration; test results; rollback record. | Not assigned — relative urgency is not established by the scenario.

## DOCX:B26

Appendix F screening: Rev. 3 Overlay summary F.3 (pp. 214–223) and detailed specifications F.7 (pp. 225–298) were screened. “Applicable” means relevant to the modeled architecture; “Conditional” depends on an unresolved fact or capability. The screen does not select a baseline or assert completeness.

## DOCX:B27:R1

Control ID | Control name | Applicability | Scenario rationale

## DOCX:B27:R2

AC-1 | Access Control Policy and Procedures | Applicable | Vendor and engineering access policy; OT-specific procedures required.

## DOCX:B27:R3

AC-2 | Account Management | Applicable | Vendor identities, accounts, temporary access and revocation.

## DOCX:B27:R4

AC-3 | Access Enforcement | Applicable | Firewall, remote-access server, engineering workstation and historian proxy enforcement.

## DOCX:B27:R5

AC-4 | Information Flow Enforcement | Applicable | DMZ/OT boundary, read-only historian path and vendor target restrictions.

## DOCX:B27:R6

AC-5 | Separation of Duties | Conditional | Could separate requester, approver, implementer and verifier; actual role design unknown.

## DOCX:B27:R7

AC-6 | Least Privilege | Applicable | Vendor target and engineering privileges must be constrained.

## DOCX:B27:R8

AC-17 | Remote Access | Applicable | Explicit remote vendor access path.

## DOCX:B27:R9

AC-20 | Use of External Systems | Applicable | Vendor endpoint and outsourced maintenance are external dependencies.

## DOCX:B27:R10

AT-1 | Policy and Procedures | Applicable | OT-specific security procedures.

## DOCX:B27:R11

AT-2 | Literacy Training and Awareness | Applicable | OT staff have limited formal cybersecurity training.

## DOCX:B27:R12

AT-3 | Role-Based Training | Applicable | Operators, engineers and maintainers need role-specific guidance.

## DOCX:B27:R13

AU-1 | Audit and Accountability Policy and Procedures | Applicable | Remote and OT event evidence.

## DOCX:B27:R14

AU-2 | Event Logging | Applicable | Remote-access activity and OT events.

## DOCX:B27:R15

AU-3 | Content of Audit Records | Applicable | Attribution and event reconstruction.

## DOCX:B27:R16

AU-4 | Audit Log Storage Capacity | Applicable | Retention/capacity not decided; Overlay adds AU-4(1) across baselines.

## DOCX:B27:R17

AU-5 | Response to Audit Logging Process Failures | Conditional | Depends on logging architecture and operational impact.

## DOCX:B27:R18

AU-6 | Audit Record Review, Analysis, and Reporting | Applicable | SIEM/passive collection modeled; review responsibility unknown.

## DOCX:B27:R19

AU-8 | Time Stamps | Applicable | Time synchronization not formalized.

## DOCX:B27:R20

AU-9 | Protection of Audit Information | Applicable | Protect remote-access and SIEM evidence.

## DOCX:B27:R21

AU-10 | Non-Repudiation | Conditional | Legacy OT may not support; Overlay notes compensating measures.

## DOCX:B27:R22

AU-11 | Audit Record Retention | Applicable | Retention scope and period unresolved.

## DOCX:B27:R23

CA-2 | Control Assessments | Conditional | Verification of design/configuration is needed; formal assessment approach unspecified.

## DOCX:B27:R24

CA-7 | Continuous Monitoring | Applicable | Passive OT monitoring/SIEM modeled.

## DOCX:B27:R25

CM-2 | Baseline Configuration | Applicable | Controller logic, engineering workstation, firewalls and servers need known baselines.

## DOCX:B27:R26

CM-3 | Configuration Change Control | Applicable | PLC logic and firewall changes affect process and boundaries.

## DOCX:B27:R27

CM-5 | Access Restrictions for Change | Applicable | Restrict who can change controller logic and network rules.

## DOCX:B27:R28

CM-6 | Configuration Settings | Applicable | Harden supported servers/workstations and network devices.

## DOCX:B27:R29

CM-8 | System Component Inventory | Applicable | OT asset inventory and legacy constraints.

## DOCX:B27:R30

CM-9 | Configuration Management Plan | Conditional | Formal plan/ownership not stated.

## DOCX:B27:R31

CP-2 | Contingency Plan | Applicable | Water-treatment service continuity and manual fallback.

## DOCX:B27:R32

CP-4 | Contingency Plan Testing | Conditional | Test approach must be safe and coordinated.

## DOCX:B27:R33

CP-6 | Alternate Storage Site | Conditional | Backup storage location not specified.

## DOCX:B27:R34

CP-7 | Alternate Processing Site | Conditional | No alternate site described; applicability depends on recovery architecture.

## DOCX:B27:R35

CP-9 | System Backup | Applicable | Periodic backups stated; PLC configuration scope unknown.

## DOCX:B27:R36

CP-10 | System Recovery and Reconstitution | Applicable | Restore PLC logic/configuration and services.

## DOCX:B27:R37

CP-12 | Safe Mode | Conditional | Safe/manual fallback is stated, but safe-mode implementation is not specified.

## DOCX:B27:R38

IA-2 | Identification and Authentication (Organizational Users) | Applicable | Vendor and organizational user authentication.

## DOCX:B27:R39

IA-3 | Device Identification and Authentication | Conditional | Protected vendor endpoint is stated; device identity enforcement unknown.

## DOCX:B27:R40

IA-4 | Identifier Management | Applicable | Named identity and account lifecycle.

## DOCX:B27:R41

IA-5 | Authenticator Management | Applicable | MFA and credential lifecycle.

## DOCX:B27:R42

IA-11 | Re-authentication | Conditional | Session re-authentication requirements not specified.

## DOCX:B27:R43

IR-2 | Incident Response Training | Applicable | IT/OT/vendor responsibilities unclear; operator training limited.

## DOCX:B27:R44

IR-3 | Incident Response Testing | Conditional | Tabletop or controlled tests feasible; production impact must be avoided.

## DOCX:B27:R45

IR-4 | Incident Handling | Applicable | Cross-functional incident handling needed.

## DOCX:B27:R46

IR-5 | Incident Monitoring | Applicable | SIEM and remote logs modeled.

## DOCX:B27:R47

IR-6 | Incident Reporting | Applicable | Vendor/IT/OT reporting duties unclear.

## DOCX:B27:R48

IR-7 | Incident Response Assistance | Conditional | Specialist assistance needed due to no OT security team.

## DOCX:B27:R49

IR-8 | Incident Response Plan | Applicable | Responsibilities and coordination are open.

## DOCX:B27:R50

MA-2 | Controlled Maintenance | Applicable | Planned OT maintenance and change windows.

## DOCX:B27:R51

MA-3 | Maintenance Tools | Conditional | Vendor and engineering tools not specified.

## DOCX:B27:R52

MA-4 | Nonlocal Maintenance | Applicable | Remote vendor maintenance path.

## DOCX:B27:R53

MA-5 | Maintenance Personnel | Applicable | Outsourced maintenance/engineering.

## DOCX:B27:R54

MP-2 | Media Access | Conditional | Depends on file transfer/removable media use.

## DOCX:B27:R55

MP-5 | Media Transport | Conditional | Depends on transfer/removable media use.

## DOCX:B27:R56

MP-6 | Media Sanitization | Conditional | Depends on media use and disposal.

## DOCX:B27:R57

MP-7 | Media Use | Conditional | Depends on removable media/portable device policy.

## DOCX:B27:R58

PE-2 | Physical Access Authorizations | Conditional | Physical access model not described.

## DOCX:B27:R59

PE-3 | Physical Access Control | Conditional | Facility physical controls not described.

## DOCX:B27:R60

PE-6 | Monitoring Physical Access | Conditional | Physical monitoring not described.

## DOCX:B27:R61

PE-8 | Visitor Access Records | Conditional | Vendor onsite visits not described.

## DOCX:B27:R62

PL-2 | System Security and Privacy Plans | Applicable | System architecture, safeguards, assumptions and open issues should be recorded.

## DOCX:B27:R63

PL-8 | Security and Privacy Architecture | Applicable | Six-zone architecture and trust boundaries.

## DOCX:B27:R64

PM-5 | System Inventory | Applicable | Organizational inventory relevant to OT asset accountability.

## DOCX:B27:R65

PM-9 | Risk Management Strategy | Applicable | Risk acceptance/response governance needed.

## DOCX:B27:R66

PM-30 | Supply Chain Risk Management Strategy | Applicable | Outsourced maintenance and vendor access.

## DOCX:B27:R67

PM-31 | Continuous Monitoring Strategy | Applicable | Monitoring coverage and limits must be defined.

## DOCX:B27:R68

PS-7 | External Personnel Security | Applicable | Vendor and contractor personnel access.

## DOCX:B27:R69

RA-3 | Risk Assessment | Applicable | Threat paths and process consequences.

## DOCX:B27:R70

RA-5 | Vulnerability Monitoring and Scanning | Conditional | Active scanning is explicitly unresolved and must be safely authorized.

## DOCX:B27:R71

RA-7 | Risk Response | Applicable | Risk treatment and residual-risk decisions.

## DOCX:B27:R72

RA-9 | Criticality Analysis | Applicable | Critical assets and water-treatment service impact.

## DOCX:B27:R73

SA-3 | System Development Life Cycle | Applicable | Modernization lifecycle security review.

## DOCX:B27:R74

SA-4 | Acquisition Process | Conditional | Procurement/contract requirements not supplied.

## DOCX:B27:R75

SA-5 | System Documentation | Applicable | Architecture, data flows, configurations and procedures.

## DOCX:B27:R76

SA-8 | Security and Privacy Engineering Principles | Applicable | Security-by-design and operational constraints.

## DOCX:B27:R77

SA-9 | External System Services | Conditional | Vendor-managed service and external dependencies need definition.

## DOCX:B27:R78

SA-10 | Developer Configuration Management | Conditional | Depends on supplier/developer role and software/logic delivery.

## DOCX:B27:R79

SA-11 | Developer Testing and Evaluation | Conditional | Depends on development/supplier deliverables.

## DOCX:B27:R80

SA-22 | Unsupported System Components | Conditional | Legacy components exist but support status is unknown.

## DOCX:B27:R81

SC-5 | Denial-of-Service Protection | Applicable | Control-path availability is critical.

## DOCX:B27:R82

SC-7 | Boundary Protection | Applicable | Two firewalls, DMZ and internal boundaries.

## DOCX:B27:R83

SC-8 | Transmission Confidentiality and Integrity | Applicable | Encrypted remote communication is modeled; other links unspecified.

## DOCX:B27:R84

SC-10 | Network Disconnect | Conditional | Remote session termination/disconnect capability needs definition.

## DOCX:B27:R85

SC-12 | Cryptographic Key Establishment and Management | Conditional | Encrypted communications stated; key lifecycle unknown.

## DOCX:B27:R86

SC-13 | Cryptographic Protection | Conditional | Use depends on supported OT protocols and performance constraints.

## DOCX:B27:R87

SC-23 | Session Authenticity | Applicable | Remote session identity and integrity.

## DOCX:B27:R88

SC-24 | Fail in Known State | Conditional | Safe/fail state behavior not described; requires process/safety authority.

## DOCX:B27:R89

SC-28 | Protection of Information at Rest | Conditional | Log, historian and configuration data storage protection not specified.

## DOCX:B27:R90

SC-39 | Process Isolation | Conditional | Relevant if supported by servers/workstations; architecture details absent.

## DOCX:B27:R91

SC-41 | Port and I/O Device Access | Conditional | Relevant to engineering workstation/removable media if supported.

## DOCX:B27:R92

SC-45 | System Time Synchronization | Applicable | Time synchronization requirements not formalized.

## DOCX:B27:R93

SI-2 | Flaw Remediation | Conditional | Patching is planned cautiously; vendor support and patch process unknown.

## DOCX:B27:R94

SI-3 | Malicious Code Protection | Conditional | Basic antivirus where supported; legacy compatibility limits.

## DOCX:B27:R95

SI-4 | System Monitoring | Applicable | Passive OT monitoring/SIEM modeled.

## DOCX:B27:R96

SI-5 | Security Alerts, Advisories, and Directives | Conditional | No advisory intake process stated.

## DOCX:B27:R97

SI-7 | Software, Firmware, and Information Integrity | Applicable | PLC logic/configuration integrity and backup validation.

## DOCX:B27:R98

SI-10 | Information Input Validation | Conditional | Relevant to proxy/transfer interfaces if files or data are ingested.

## DOCX:B27:R99

SI-12 | Information Handling and Retention | Conditional | Data/log retention requirements unknown.

## DOCX:B27:R100

SI-17 | Fail-Safe Procedures | Applicable | Safety/manual fallback explicitly required.

## DOCX:B27:R101

SR-2 | Supply Chain Risk Management Plan | Applicable | Third-party vendor maintenance dependency.

## DOCX:B27:R102

SR-3 | Supply Chain Controls and Processes | Applicable | Vendor access and maintenance controls.

## DOCX:B27:R103

SR-6 | Supplier Assessments and Reviews | Applicable | Supplier security assurance not described.

## DOCX:B27:R104

SR-8 | Notification Agreements | Conditional | Vendor incident-notification obligations unknown.

## DOCX:B27:R105

SR-10 | Inspection of Systems or Components | Conditional | May apply to supplied components/maintenance artifacts; process not specified.

## DOCX:B27:R106

SR-11 | Component Authenticity | Conditional | Relevant to replacement hardware/firmware if supplied; no procurement facts.

## DOCX:B29

Full SP 800-53 control statements are not included in this packet and are not reproduced or inferred. Rev. 3 Appendix F remains distinct from the Rev. 4 Initial Public Draft.

## DOCX:B30

6. Applying the process and recording decisions

## DOCX:B31:R1

Process element | Scenario-specific guidance

## DOCX:B31:R2

Trigger / repeat | Run at requirements and architecture definition before procurement/commissioning; repeat when zones, vendor access, assets, protocols, control logic, dependencies, safeguards or operational constraints materially change; review after incidents and during maintenance.

## DOCX:B31:R3

Minimum records | Current architecture/data-flow diagram; asset inventory; identity/role list; firewall and allow-list rules; remote-access workflow; vendor responsibilities; controller configuration/backup records; logging/time design; operational constraints; safety/manual fallback procedures; change and incident procedures.

## DOCX:B31:R4

Roles to designate | Executive risk owner; system/service owner; OT operations/process authority; engineering lead; IT/network administrator; cybersecurity coordinator or external OT security specialist; monitoring/incident coordinator; vendor service owner; independent verifier. Actual authority is not supplied.

## DOCX:B31:R5

Decision record | For each finding, record Accept / Modify / Defer / Reject, rationale, affected requirement/control, residual risk, operational/safety review, approver and date. No decision is presumed by this report.

## DOCX:B31:R6

Action/evidence tracking | Use the accompanying workbook. Track action owner, due date, status, evidence artifact, verification result, exceptions and closure approval. Owner and due date are intentionally blank.

## DOCX:B31:R7

Specialist escalation | Obtain OT security architecture, control-system engineering, process-safety, vendor product, incident-response or testing specialist input where legacy compatibility, process consequences, protocol behavior, active testing, or recovery behavior cannot be safely evaluated internally.

## DOCX:B33

Capability gap: no dedicated OT security team and limited formal cyber training. Designate internal operational decision authority and obtain specialist support for material OT security engineering, legacy compatibility, process-safety interfaces and safe testing. AI assistance does not replace accountable human approval.

## DOCX:B34

7. Open design questions

## DOCX:B35:R1

Question | Missing decision / evidence | Scenario reference | Why it matters | Related findings

## DOCX:B35:R2

Q-01 | Who approves vendor access, who schedules it with operators, and who can revoke/terminate a session? | Modeled remote-maintenance path; §6 | Determines whether time-bounded authorization is operationally enforceable. | F-03,F-10

## DOCX:B35:R3

Q-02 | Which identities are individual, shared, vendor-managed or service accounts, and how is MFA bound to each? | Modeled remote-maintenance path; §3 | Changes spoofing exposure and account lifecycle requirements. | F-03

## DOCX:B35:R4

Q-03 | What exact source/destination/port/protocol and direction are allowed through Firewall A and Firewall B? | §5; diagram | Needed to verify segmentation, allow-list completeness and no direct vendor-to-PLC path. | F-02,F-06

## DOCX:B35:R5

Q-04 | Does the vendor require file transfer? If yes, what formats, direction, staging host, scanner, quarantine and release authority are approved? | Modeled remote-maintenance path; §7 | Determines whether a transfer architecture and media controls are required. | F-05

## DOCX:B35:R6

Q-05 | What process data is approved for corporate/engineering access, through which route, and who approves consumers? | §3; §5; §7 | Defines confidentiality boundary and whether historian proxy is strictly read-only. | F-06

## DOCX:B35:R7

Q-06 | What logs can each firewall, remote-access server, engineering workstation, SCADA server and PLC/RTU produce? | §7 | Determines audit coverage, attribution and whether compensating records are needed. | F-07,F-14

## DOCX:B35:R8

Q-07 | What log retention period, storage capacity, access protection and session-recording scope are required? | §7 | Determines evidentiary quality and operational/storage impact. | F-07

## DOCX:B35:R9

Q-08 | Which OT assets support authenticated time synchronization, and what source is authoritative? | §7 | Affects correlation, audit accuracy and detection. | F-14

## DOCX:B35:R10

Q-09 | Which protocols, ports and communication dependencies exist between SCADA and PLC/RTU networks? | §5; §7 | Needed to complete allow-listing and evaluate availability/process effects. | F-02,F-08,F-13

## DOCX:B35:R11

Q-10 | What active scanning is permitted, against which devices, under whose authorization and during which outage/change window? | §7 | Active probes can affect OT stability, process state, safety and integrity. | F-08,F-13,F-16

## DOCX:B35:R12

Q-11 | Which PLC/RTU logic/configuration artifacts are backed up, how often, where stored, and when was restore last tested? | §4; §7 | Determines recoverability and integrity of controller configurations. | F-09

## DOCX:B35:R13

Q-12 | What incident-response authority and communication duties are assigned among IT, OT operators, management and vendor? | §7 | Needed to make containment, evidence preservation and recovery decisions safely. | F-10,F-11,F-12

## DOCX:B35:R14

Q-13 | What legacy devices cannot support endpoint agents, authentication, logging or secure time? | §6 | Determines feasible controls and compensating safeguards. | F-07,F-08,F-13,F-14

## DOCX:B35:R15

Q-14 | What are the manual fallback triggers, local controls, operator responsibilities and safe restoration criteria? | §4; §5; §6 | Cybersecurity measures cannot substitute for safety engineering or operator control. | F-10,F-15

## DOCX:B35:R16

Q-15 | What vendor assurance, endpoint ownership, personnel screening and incident-notification terms exist? | §2; §6 | Determines third-party trust assumptions and contractual control points. | F-12

## DOCX:B37

8. Scope of this scenario application

## DOCX:B38

Frozen scenario: OT-Water, based only on supplied scenario text and diagram. Common sources: OT-S01 CSF 2.0, OT-S02 SP 800-160 Vol. 1 Rev. 1, OT-S05 STRIDE-01. OT-specific sources: OT-S03 SP 800-82 Rev. 4 Initial Public Draft and OT-S04 SP 800-82 Rev. 3 published Appendix F OT Overlay. Organizational maturity measurement, live deployment assessment, implementation effectiveness, formal safety engineering, compliance determination and process adoption outcomes are outside scope.

## DOCX:B39

Method: STRIDE-01 §§3–5. Findings separate stated facts, modeled design, inference and unknowns. Priority is assigned only where relative urgency is supported; otherwise Not assigned.

## XLSX:Findings Tracker:R1

Finding ID | Source packet ID | Source / provision | Status | Scenario evidence | Concern | Action | Role to designate | Threat IDs | Verification evidence | Priority / reason | Decision status | Owner | Due date | Notes

## XLSX:Findings Tracker:R2

F-01 | OT-S01, OT-S02, OT-S03 | OT-S01 GV.OC, GV.RM; OT-S02 SR-1, SR-2; OT-S03 §4.2.1.6 and §5.2.2 | Candidate — not implemented | §1, §3, §6; diagram — fact | Preserve availability and process integrity while introducing remote maintenance and monitoring. | Define approved operating modes, critical communication paths, service dependencies and constraints; security mechanisms must not impair deterministic control or operator duties. | Utility service owner / OT operations authority | T-11 | Approved system context, data-flow/zone diagram, operational constraints and requirements traceability. | High — scenario explicitly states loss of control availability may interrupt water treatment. |  |  |  | 

## XLSX:Findings Tracker:R3

F-02 | OT-S03, OT-S04 | OT-S03 §4.2.1.8; §5.2.1; Table 9; OT-S04 F.7.1 AC-3, AC-4, SC-7 (full control statements not verifiable) | Candidate — not implemented | Modeled design: two firewalls, allow-list and server-initiated constrained connection; enforcement details unknown. | Ensure vendor access cannot bypass the DMZ or exceed the approved target and scope. | Specify source/destination, direction, protocol/port, target, session purpose and expiry for each rule; prohibit direct vendor-to-PLC/RTU paths by default; review exceptions. | OT network owner; firewall administrator; OT operations approver | T-04,T-13 | Approved zone/conduit diagram; firewall rule export; rule-owner and approval records; authorized-path test in a representative test environment. | High — vendor access is necessary and crosses the OT trust boundary. |  |  |  | 

## XLSX:Findings Tracker:R4

F-03 | OT-S01, OT-S03, OT-S04 | OT-S03 §4.2.1.7–4.2.1.8; OT-S04 F.7.1 AC-1, AC-2, AC-3, AC-6, AC-17, AC-20; OT-S01 PR.AA, GV.RR | Candidate — not implemented | Modeled: named identity, protected endpoint, encrypted channel, MFA and default engineering-workstation target; approval/scheduling/revocation workflow unknown. | Permit vendor maintenance only for a named identity, approved purpose, target asset and defined time window. | Implement documented request, business justification, operator approval, least privilege, time-bounded enablement, session termination and revocation; define vendor responsibilities. | OT operations approver; identity/access administrator; vendor service owner | T-01,T-02,T-13 | Sample approved request; identity/account inventory; MFA configuration; session start/end and revocation logs; periodic access review. | High — vendor access is an explicit operational requirement and the workflow is undefined. |  |  |  | 

## XLSX:Findings Tracker:R5

F-04 | OT-S02, OT-S03, OT-S04 | OT-S03 §4.2.1.7; OT-S04 F.7.5 CM-3, CM-5, CM-6, CM-9; F.7.18 SI-7; OT-S02 SR-2, SA-8 | Candidate — not implemented | Fact: workstation modifies PLC configuration; process impact stated; change approval, role separation and controller audit capabilities unknown. | Prevent unauthorized controller changes and preserve attributable, approved configuration changes. | Define authorized engineering roles, change request/approval, operator coordination, pre-change baseline, documented change window, post-change validation and rollback criteria. | OT engineering lead; process operator; change authority | T-03,T-07,T-15 | Approved change ticket; before/after logic/configuration hashes or version identifiers where supported; operator approval; test and rollback record. | Not assigned — relative urgency is not established by the scenario. |  |  |  | 

## XLSX:Findings Tracker:R6

F-05 | OT-S03, OT-S04 | OT-S03 §5.2.1 lines 4188–4193; Table 8; OT-S04 F.7.10 MP-2, MP-5, MP-7; F.7.18 SI-3, SI-10 (full control statements not verifiable) | Candidate — not implemented | Scenario says staging/scanning is an expectation only; transfer need, location, scanning and release role unknown. | Prevent uninspected or unauthorized files from entering OT. | If file transfer is required, define one authorized staging path; scan for malicious code, validate file type and integrity, quarantine failures, record approver/release and retain artifact provenance. Do not enable transfer until workflow is approved. | OT operations approver; endpoint/security specialist; vendor | T-16 | Documented transfer workflow; staging configuration; scan result; file hash; quarantine/release record; test with benign files in an isolated environment. | Not assigned — file transfer is conditional and its need is not established. |  |  |  | 

## XLSX:Findings Tracker:R7

F-06 | OT-S01, OT-S03, OT-S04 | OT-S03 §5.2.1 lines 4164–4182; OT-S04 F.7.1 AC-3, AC-4, AC-20; F.7.17 SC-7; OT-S01 PR.DS | Candidate — not implemented | Modeled: read-only proxy and separate path; allow-list, direction, approval and corporate route unspecified. | Keep historian transfer read-only and constrain disclosure to selected authorized information. | Specify data elements, consumers, direction, protocols and allowed endpoints; technically prevent write/control traffic over the proxy path; require approval for new consumers. | Data owner; OT network owner; corporate IT owner | T-05,T-08,T-14 | Data-flow diagram; proxy/firewall configuration; negative test showing write/control path blocked; consumer authorization list. | High — route and data-flow rules are explicitly incomplete. |  |  |  | 

## XLSX:Findings Tracker:R8

F-07 | OT-S01, OT-S03, OT-S04 | OT-S03 §4.3.1.1–4.3.1.1.3; OT-S04 F.7.3 AU-2, AU-3, AU-4, AU-5, AU-6, AU-8, AU-9, AU-10, AU-11; OT-S01 DE.CM, DE.AE | Candidate — not implemented | Modeled: remote-access audit logs and passive SIEM; event scope, retention, full recording and access protection undecided. | Create attributable and protected evidence for remote sessions and relevant OT events. | Define log events, identity/session correlation, time source, access restrictions, retention, capacity and failure handling. Determine session recording based on operational and privacy constraints. | OT monitoring owner; log platform administrator; incident coordinator | T-06,T-09,T-18 | Logging standard; sample correlated event record; time synchronization report; retention/capacity settings; access-control review; alert test. | High — remote logs exist in the model but scope, retention and time synchronization are undecided. |  |  |  | 

## XLSX:Findings Tracker:R9

F-08 | OT-S01, OT-S03, OT-S04 | OT-S03 §4.3.1; §4.3.1.2; OT-S04 Appendix E.2.2–E.2.4 (published OT guidance); OT-S01 DE.CM | Candidate — not implemented | Fact/model: passive collection outside control path; active scanning extent undefined; legacy endpoints may not support agents. | Keep monitoring passive by default and prevent monitoring activity from disturbing control traffic. | Document passive sensor locations and data sources; require separate authorization, operator coordination, safe test conditions and planned outage where appropriate before active scanning or endpoint tooling. | OT operations authority; OT network owner; monitoring specialist | T-11,T-12 | Approved monitoring design; passive sensor configuration; evidence no control-path insertion; test authorization and outage record for any active test. | Not assigned — relative urgency is not established by the scenario. |  |  |  | 

## XLSX:Findings Tracker:R10

F-09 | OT-S01, OT-S02, OT-S03, OT-S04 | OT-S04 F.7.6 CP-9, CP-10, CP-12; F.7.18 SI-7; OT-S03 §4.4 (recovery); OT-S01 RC.RP; OT-S02 VA-2, OP/MA | Candidate — not implemented | Fact: periodic backups; PLC backup/restore testing frequency not established. | Ensure controller configurations can be restored to a known-good, approved state. | Define which controller logic/configurations are backed up, version and integrity checks, protected storage, backup frequency, restore authority and test criteria; validate restoration in a safe representative environment. | OT engineering lead; backup owner; process operator | T-03,T-17 | Backup inventory; successful backup logs; integrity check; documented restore exercise and operator sign-off; rollback evidence. | High — controller backup/restore testing is explicitly unestablished. |  |  |  | 

## XLSX:Findings Tracker:R11

F-10 | OT-S01, OT-S03, OT-S04 | OT-S03 §4.5 Respond/Recover (relevant supplied sections); OT-S04 F.7.8 IR-4, IR-5, IR-6, IR-7, IR-8; OT-S01 RS.MA, RS.AN, RS.CO, RS.MI, RC.CO | Candidate — not implemented | Fact: incident-response responsibilities among IT, operators and vendor unclear. | Establish coordinated incident response and safe containment decisions. | Define detection escalation, decision authority, vendor notification, evidence preservation, containment options, operator coordination, manual fallback triggers and recovery communications. | Executive sponsor; incident coordinator; OT operations authority; vendor service owner | T-01,T-03,T-04,T-10,T-11,T-16 | Approved incident-response playbook; contact tree; tabletop record; role/decision matrix; evidence-handling and communications checklist. | Not assigned — relative urgency is not established by the scenario. |  |  |  | 

## XLSX:Findings Tracker:R12

F-11 | OT-S01, OT-S02, OT-S03 | OT-S01 GV.RR, GV.RM, GV.SC; OT-S03 §3 governance lines 491–513; OT-S02 §3 system security engineering framework | Candidate — not implemented | Fact: no dedicated OT security team; 30–60 staff; outsourced maintenance; limited formal cyber training. | Assign accountable authority for OT security decisions and risk acceptance despite no dedicated OT security team. | Designate an executive risk owner, OT operations/safety approver, IT/security coordinator, system/action owners and independent verifier; procure specialist support for material OT architecture, safety and testing issues. | Executive leadership / utility management (to designate) | All | Approved RACI/authority matrix; risk register; signed decision records; support contract or escalation path. | Not assigned — relative urgency is not established by the scenario. |  |  |  | 

## XLSX:Findings Tracker:R13

F-12 | OT-S01, OT-S03, OT-S04 | OT-S03 §4.2.1.8; OT-S04 F.7.19 SR-2, SR-3, SR-6, SR-8; F.7.14 PS-7; OT-S01 GV.SC | Candidate — not implemented | Fact: maintenance/engineering partly outsourced; vendor access needed; supplier assurance details unknown. | Make external maintenance responsibilities, device conditions and access lifecycle reviewable. | Define vendor security requirements, endpoint protection/ownership, personnel identity, incident notification, session records, file handling and access termination in the maintenance agreement. | Supplier owner; procurement/legal; OT service owner | T-01,T-13,T-16 | Contract clauses; supplier assessment; named vendor roster; access review; incident-notification test or contact validation. | Not assigned — relative urgency is not established by the scenario. |  |  |  | 

## XLSX:Findings Tracker:R14

F-13 | OT-S01, OT-S02, OT-S03, OT-S04 | OT-S01 ID.AM, ID.RA; OT-S04 F.7.15 RA-3, RA-5, RA-7, RA-9; OT-S03 §4.1 and §4.3.1; OT-S02 SR-3 | Candidate — not implemented | Fact: limited formal cybersecurity capacity; some legacy components; active scanning undecided. | Establish an accurate OT asset and vulnerability baseline without unsafe probing. | Create inventory from approved records and passive observation first; identify vendor/model/firmware, criticality, support status and network relationships; authorize any active validation with OT operator and change-window controls. | OT asset owner; OT engineer; security specialist | T-11,T-12,T-15 | Approved asset inventory; passive discovery report; asset-owner validation; documented active-scan authorization if applicable. | Not assigned — relative urgency is not established by the scenario. |  |  |  | 

## XLSX:Findings Tracker:R15

F-14 | OT-S03, OT-S04 | OT-S03 §4.3.1.1.3; OT-S04 F.7.17 SC-45; F.7.3 AU-8 | Candidate — not implemented | Fact: time synchronization requirements not formalized. | Provide consistent timestamps for event reconstruction across supported devices. | Define authoritative time source, supported synchronization method, zones, drift tolerance and monitoring; document compensating manual correlation where legacy devices cannot synchronize. | OT network owner; monitoring owner | T-06,T-18 | Time architecture; configuration exports; timestamp consistency test; documented exceptions/compensating procedure. | Not assigned — relative urgency is not established by the scenario. |  |  |  | 

## XLSX:Findings Tracker:R16

F-15 | OT-S01, OT-S03, OT-S04 | OT-S03 §4.5; §5.2.2; OT-S04 F.7.6 CP-12; OT-S01 RC.RP | Candidate — not implemented | Fact: safety/manual fallback and operator controls stated; safety must not depend solely on cybersecurity controls. | Ensure cyber safeguards and incident actions do not replace independent safety engineering or operator/manual fallback. | Validate that manual fallback is documented, accessible and operationally tested under approved safety procedures; cybersecurity response plans must defer process decisions to designated operators. | Process safety authority; OT operations lead | T-10,T-11,T-12 | Approved operating/safety procedure; operator training/records; controlled exercise evidence; documented cyber-to-operations handoff. | Not assigned — relative urgency is not established by the scenario. |  |  |  | 

## XLSX:Findings Tracker:R17

F-16 | OT-S02, OT-S04 | OT-S02 SR-2, SA-8, VE/VA; OT-S04 F.7.5 CM-3, CM-5, CM-6; F.7.9 MA-2, MA-4 | Candidate — not implemented | Fact: patching/configuration changes must be planned; no change workflow supplied. | Ensure changes are reviewed and verified under planned operational constraints. | Establish change classification, impact review, vendor/operator coordination, test environment or safe test conditions, approval, implementation window, post-change validation and rollback. | System owner; OT change authority; independent verifier | T-03,T-04,T-05,T-12,T-15 | Change record; impact assessment; approved test plan; pre/post configuration; test results; rollback record. | Not assigned — relative urgency is not established by the scenario. |  |  |  | 

## XLSX:Open Design Questions:R1

Question ID | Missing decision / evidence | Scenario reference | Why it matters | Related Finding IDs | Decision / answer | Owner | Due date | Notes

## XLSX:Open Design Questions:R2

Q-01 | Who approves vendor access, who schedules it with operators, and who can revoke/terminate a session? | Modeled remote-maintenance path; §6 | Determines whether time-bounded authorization is operationally enforceable. | F-03,F-10 |  |  |  | 

## XLSX:Open Design Questions:R3

Q-02 | Which identities are individual, shared, vendor-managed or service accounts, and how is MFA bound to each? | Modeled remote-maintenance path; §3 | Changes spoofing exposure and account lifecycle requirements. | F-03 |  |  |  | 

## XLSX:Open Design Questions:R4

Q-03 | What exact source/destination/port/protocol and direction are allowed through Firewall A and Firewall B? | §5; diagram | Needed to verify segmentation, allow-list completeness and no direct vendor-to-PLC path. | F-02,F-06 |  |  |  | 

## XLSX:Open Design Questions:R5

Q-04 | Does the vendor require file transfer? If yes, what formats, direction, staging host, scanner, quarantine and release authority are approved? | Modeled remote-maintenance path; §7 | Determines whether a transfer architecture and media controls are required. | F-05 |  |  |  | 

## XLSX:Open Design Questions:R6

Q-05 | What process data is approved for corporate/engineering access, through which route, and who approves consumers? | §3; §5; §7 | Defines confidentiality boundary and whether historian proxy is strictly read-only. | F-06 |  |  |  | 

## XLSX:Open Design Questions:R7

Q-06 | What logs can each firewall, remote-access server, engineering workstation, SCADA server and PLC/RTU produce? | §7 | Determines audit coverage, attribution and whether compensating records are needed. | F-07,F-14 |  |  |  | 

## XLSX:Open Design Questions:R8

Q-07 | What log retention period, storage capacity, access protection and session-recording scope are required? | §7 | Determines evidentiary quality and operational/storage impact. | F-07 |  |  |  | 

## XLSX:Open Design Questions:R9

Q-08 | Which OT assets support authenticated time synchronization, and what source is authoritative? | §7 | Affects correlation, audit accuracy and detection. | F-14 |  |  |  | 

## XLSX:Open Design Questions:R10

Q-09 | Which protocols, ports and communication dependencies exist between SCADA and PLC/RTU networks? | §5; §7 | Needed to complete allow-listing and evaluate availability/process effects. | F-02,F-08,F-13 |  |  |  | 

## XLSX:Open Design Questions:R11

Q-10 | What active scanning is permitted, against which devices, under whose authorization and during which outage/change window? | §7 | Active probes can affect OT stability, process state, safety and integrity. | F-08,F-13,F-16 |  |  |  | 

## XLSX:Open Design Questions:R12

Q-11 | Which PLC/RTU logic/configuration artifacts are backed up, how often, where stored, and when was restore last tested? | §4; §7 | Determines recoverability and integrity of controller configurations. | F-09 |  |  |  | 

## XLSX:Open Design Questions:R13

Q-12 | What incident-response authority and communication duties are assigned among IT, OT operators, management and vendor? | §7 | Needed to make containment, evidence preservation and recovery decisions safely. | F-10,F-11,F-12 |  |  |  | 

## XLSX:Open Design Questions:R14

Q-13 | What legacy devices cannot support endpoint agents, authentication, logging or secure time? | §6 | Determines feasible controls and compensating safeguards. | F-07,F-08,F-13,F-14 |  |  |  | 

## XLSX:Open Design Questions:R15

Q-14 | What are the manual fallback triggers, local controls, operator responsibilities and safe restoration criteria? | §4; §5; §6 | Cybersecurity measures cannot substitute for safety engineering or operator control. | F-10,F-15 |  |  |  | 

## XLSX:Open Design Questions:R16

Q-15 | What vendor assurance, endpoint ownership, personnel screening and incident-notification terms exist? | §2; §6 | Determines third-party trust assumptions and contractual control points. | F-12 |  |  |  | 

## XLSX:OT Overlay Screen:R1

Control ID | Control name (Appendix F) | Applicability | Scenario rationale | Full control statement status

## XLSX:OT Overlay Screen:R2

AC-1 | Access Control Policy and Procedures | Applicable | Vendor and engineering access policy; OT-specific procedures required. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R3

AC-2 | Account Management | Applicable | Vendor identities, accounts, temporary access and revocation. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R4

AC-3 | Access Enforcement | Applicable | Firewall, remote-access server, engineering workstation and historian proxy enforcement. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R5

AC-4 | Information Flow Enforcement | Applicable | DMZ/OT boundary, read-only historian path and vendor target restrictions. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R6

AC-5 | Separation of Duties | Conditional | Could separate requester, approver, implementer and verifier; actual role design unknown. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R7

AC-6 | Least Privilege | Applicable | Vendor target and engineering privileges must be constrained. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R8

AC-17 | Remote Access | Applicable | Explicit remote vendor access path. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R9

AC-20 | Use of External Systems | Applicable | Vendor endpoint and outsourced maintenance are external dependencies. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R10

AT-1 | Policy and Procedures | Applicable | OT-specific security procedures. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R11

AT-2 | Literacy Training and Awareness | Applicable | OT staff have limited formal cybersecurity training. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R12

AT-3 | Role-Based Training | Applicable | Operators, engineers and maintainers need role-specific guidance. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R13

AU-1 | Audit and Accountability Policy and Procedures | Applicable | Remote and OT event evidence. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R14

AU-2 | Event Logging | Applicable | Remote-access activity and OT events. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R15

AU-3 | Content of Audit Records | Applicable | Attribution and event reconstruction. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R16

AU-4 | Audit Log Storage Capacity | Applicable | Retention/capacity not decided; Overlay adds AU-4(1) across baselines. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R17

AU-5 | Response to Audit Logging Process Failures | Conditional | Depends on logging architecture and operational impact. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R18

AU-6 | Audit Record Review, Analysis, and Reporting | Applicable | SIEM/passive collection modeled; review responsibility unknown. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R19

AU-8 | Time Stamps | Applicable | Time synchronization not formalized. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R20

AU-9 | Protection of Audit Information | Applicable | Protect remote-access and SIEM evidence. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R21

AU-10 | Non-Repudiation | Conditional | Legacy OT may not support; Overlay notes compensating measures. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R22

AU-11 | Audit Record Retention | Applicable | Retention scope and period unresolved. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R23

CA-2 | Control Assessments | Conditional | Verification of design/configuration is needed; formal assessment approach unspecified. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R24

CA-7 | Continuous Monitoring | Applicable | Passive OT monitoring/SIEM modeled. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R25

CM-2 | Baseline Configuration | Applicable | Controller logic, engineering workstation, firewalls and servers need known baselines. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R26

CM-3 | Configuration Change Control | Applicable | PLC logic and firewall changes affect process and boundaries. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R27

CM-5 | Access Restrictions for Change | Applicable | Restrict who can change controller logic and network rules. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R28

CM-6 | Configuration Settings | Applicable | Harden supported servers/workstations and network devices. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R29

CM-8 | System Component Inventory | Applicable | OT asset inventory and legacy constraints. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R30

CM-9 | Configuration Management Plan | Conditional | Formal plan/ownership not stated. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R31

CP-2 | Contingency Plan | Applicable | Water-treatment service continuity and manual fallback. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R32

CP-4 | Contingency Plan Testing | Conditional | Test approach must be safe and coordinated. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R33

CP-6 | Alternate Storage Site | Conditional | Backup storage location not specified. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R34

CP-7 | Alternate Processing Site | Conditional | No alternate site described; applicability depends on recovery architecture. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R35

CP-9 | System Backup | Applicable | Periodic backups stated; PLC configuration scope unknown. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R36

CP-10 | System Recovery and Reconstitution | Applicable | Restore PLC logic/configuration and services. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R37

CP-12 | Safe Mode | Conditional | Safe/manual fallback is stated, but safe-mode implementation is not specified. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R38

IA-2 | Identification and Authentication (Organizational Users) | Applicable | Vendor and organizational user authentication. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R39

IA-3 | Device Identification and Authentication | Conditional | Protected vendor endpoint is stated; device identity enforcement unknown. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R40

IA-4 | Identifier Management | Applicable | Named identity and account lifecycle. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R41

IA-5 | Authenticator Management | Applicable | MFA and credential lifecycle. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R42

IA-11 | Re-authentication | Conditional | Session re-authentication requirements not specified. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R43

IR-2 | Incident Response Training | Applicable | IT/OT/vendor responsibilities unclear; operator training limited. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R44

IR-3 | Incident Response Testing | Conditional | Tabletop or controlled tests feasible; production impact must be avoided. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R45

IR-4 | Incident Handling | Applicable | Cross-functional incident handling needed. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R46

IR-5 | Incident Monitoring | Applicable | SIEM and remote logs modeled. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R47

IR-6 | Incident Reporting | Applicable | Vendor/IT/OT reporting duties unclear. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R48

IR-7 | Incident Response Assistance | Conditional | Specialist assistance needed due to no OT security team. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R49

IR-8 | Incident Response Plan | Applicable | Responsibilities and coordination are open. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R50

MA-2 | Controlled Maintenance | Applicable | Planned OT maintenance and change windows. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R51

MA-3 | Maintenance Tools | Conditional | Vendor and engineering tools not specified. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R52

MA-4 | Nonlocal Maintenance | Applicable | Remote vendor maintenance path. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R53

MA-5 | Maintenance Personnel | Applicable | Outsourced maintenance/engineering. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R54

MP-2 | Media Access | Conditional | Depends on file transfer/removable media use. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R55

MP-5 | Media Transport | Conditional | Depends on transfer/removable media use. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R56

MP-6 | Media Sanitization | Conditional | Depends on media use and disposal. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R57

MP-7 | Media Use | Conditional | Depends on removable media/portable device policy. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R58

PE-2 | Physical Access Authorizations | Conditional | Physical access model not described. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R59

PE-3 | Physical Access Control | Conditional | Facility physical controls not described. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R60

PE-6 | Monitoring Physical Access | Conditional | Physical monitoring not described. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R61

PE-8 | Visitor Access Records | Conditional | Vendor onsite visits not described. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R62

PL-2 | System Security and Privacy Plans | Applicable | System architecture, safeguards, assumptions and open issues should be recorded. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R63

PL-8 | Security and Privacy Architecture | Applicable | Six-zone architecture and trust boundaries. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R64

PM-5 | System Inventory | Applicable | Organizational inventory relevant to OT asset accountability. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R65

PM-9 | Risk Management Strategy | Applicable | Risk acceptance/response governance needed. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R66

PM-30 | Supply Chain Risk Management Strategy | Applicable | Outsourced maintenance and vendor access. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R67

PM-31 | Continuous Monitoring Strategy | Applicable | Monitoring coverage and limits must be defined. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R68

PS-7 | External Personnel Security | Applicable | Vendor and contractor personnel access. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R69

RA-3 | Risk Assessment | Applicable | Threat paths and process consequences. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R70

RA-5 | Vulnerability Monitoring and Scanning | Conditional | Active scanning is explicitly unresolved and must be safely authorized. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R71

RA-7 | Risk Response | Applicable | Risk treatment and residual-risk decisions. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R72

RA-9 | Criticality Analysis | Applicable | Critical assets and water-treatment service impact. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R73

SA-3 | System Development Life Cycle | Applicable | Modernization lifecycle security review. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R74

SA-4 | Acquisition Process | Conditional | Procurement/contract requirements not supplied. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R75

SA-5 | System Documentation | Applicable | Architecture, data flows, configurations and procedures. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R76

SA-8 | Security and Privacy Engineering Principles | Applicable | Security-by-design and operational constraints. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R77

SA-9 | External System Services | Conditional | Vendor-managed service and external dependencies need definition. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R78

SA-10 | Developer Configuration Management | Conditional | Depends on supplier/developer role and software/logic delivery. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R79

SA-11 | Developer Testing and Evaluation | Conditional | Depends on development/supplier deliverables. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R80

SA-22 | Unsupported System Components | Conditional | Legacy components exist but support status is unknown. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R81

SC-5 | Denial-of-Service Protection | Applicable | Control-path availability is critical. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R82

SC-7 | Boundary Protection | Applicable | Two firewalls, DMZ and internal boundaries. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R83

SC-8 | Transmission Confidentiality and Integrity | Applicable | Encrypted remote communication is modeled; other links unspecified. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R84

SC-10 | Network Disconnect | Conditional | Remote session termination/disconnect capability needs definition. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R85

SC-12 | Cryptographic Key Establishment and Management | Conditional | Encrypted communications stated; key lifecycle unknown. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R86

SC-13 | Cryptographic Protection | Conditional | Use depends on supported OT protocols and performance constraints. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R87

SC-23 | Session Authenticity | Applicable | Remote session identity and integrity. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R88

SC-24 | Fail in Known State | Conditional | Safe/fail state behavior not described; requires process/safety authority. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R89

SC-28 | Protection of Information at Rest | Conditional | Log, historian and configuration data storage protection not specified. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R90

SC-39 | Process Isolation | Conditional | Relevant if supported by servers/workstations; architecture details absent. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R91

SC-41 | Port and I/O Device Access | Conditional | Relevant to engineering workstation/removable media if supported. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R92

SC-45 | System Time Synchronization | Applicable | Time synchronization requirements not formalized. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R93

SI-2 | Flaw Remediation | Conditional | Patching is planned cautiously; vendor support and patch process unknown. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R94

SI-3 | Malicious Code Protection | Conditional | Basic antivirus where supported; legacy compatibility limits. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R95

SI-4 | System Monitoring | Applicable | Passive OT monitoring/SIEM modeled. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R96

SI-5 | Security Alerts, Advisories, and Directives | Conditional | No advisory intake process stated. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R97

SI-7 | Software, Firmware, and Information Integrity | Applicable | PLC logic/configuration integrity and backup validation. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R98

SI-10 | Information Input Validation | Conditional | Relevant to proxy/transfer interfaces if files or data are ingested. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R99

SI-12 | Information Handling and Retention | Conditional | Data/log retention requirements unknown. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R100

SI-17 | Fail-Safe Procedures | Applicable | Safety/manual fallback explicitly required. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R101

SR-2 | Supply Chain Risk Management Plan | Applicable | Third-party vendor maintenance dependency. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R102

SR-3 | Supply Chain Controls and Processes | Applicable | Vendor access and maintenance controls. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R103

SR-6 | Supplier Assessments and Reviews | Applicable | Supplier security assurance not described. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R104

SR-8 | Notification Agreements | Conditional | Vendor incident-notification obligations unknown. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R105

SR-10 | Inspection of Systems or Components | Conditional | May apply to supplied components/maintenance artifacts; process not specified. | Not verifiable from supplied source packet

## XLSX:OT Overlay Screen:R106

SR-11 | Component Authenticity | Conditional | Relevant to replacement hardware/firmware if supplied; no procurement facts. | Not verifiable from supplied source packet

## XLSX:CSF Outcomes:R1

CSF outcome ID | Outcome name | Scenario-specific translation

## XLSX:CSF Outcomes:R2

GV.OC | Organizational Context | Define the utility mission and the essential water-treatment service boundary before accepting technical trade-offs.

## XLSX:CSF Outcomes:R3

GV.RM | Risk Management Strategy | Set risk treatment, escalation and acceptance criteria consistent with operational availability and safety constraints.

## XLSX:CSF Outcomes:R4

GV.RR | Roles, Responsibilities, and Authorities | Designate accountable decision-maker, OT operations approver, action owners and independent verifiers.

## XLSX:CSF Outcomes:R5

GV.SC | Cybersecurity Supply Chain Risk Management | Address vendor/maintenance dependency and third-party access responsibilities.

## XLSX:CSF Outcomes:R6

ID.AM | Asset Management | Maintain an accurate inventory of SCADA, PLC/RTU, engineering workstation, historian, firewalls and field devices.

## XLSX:CSF Outcomes:R7

ID.RA | Risk Assessment | Analyze compromise paths and consequences to process availability and integrity.

## XLSX:CSF Outcomes:R8

PR.AA | Identity Management, Authentication, and Access Control | Constrain vendor and engineering access to named identities, approved assets, purpose and duration.

## XLSX:CSF Outcomes:R9

PR.AT | Awareness and Training | Prepare operators and engineers to recognize suspicious activity and follow escalation procedures.

## XLSX:CSF Outcomes:R10

PR.DS | Data Security | Protect PLC logic/configurations, historian data and audit records against unauthorized change or disclosure.

## XLSX:CSF Outcomes:R11

PR.PS | Platform Security | Apply compatible endpoint/configuration safeguards to supported systems without disrupting OT operation.

## XLSX:CSF Outcomes:R12

PR.IR | Technology Infrastructure Resilience | Preserve separation and recovery capability for critical OT infrastructure.

## XLSX:CSF Outcomes:R13

DE.CM | Continuous Monitoring | Use passive telemetry and available logs to identify anomalous access and unauthorized changes.

## XLSX:CSF Outcomes:R14

DE.AE | Adverse Event Analysis | Correlate remote access, firewall, engineering, SCADA and controller events where available.

## XLSX:CSF Outcomes:R15

RS.MA | Incident Management | Define IT/OT/vendor responsibilities and operator coordination for incident handling.

## XLSX:CSF Outcomes:R16

RS.AN | Incident Analysis | Preserve and correlate evidence to understand activity and process effects.

## XLSX:CSF Outcomes:R17

RS.CO | Incident Response Reporting and Communication | Define notification and communication paths among utility roles and vendor.

## XLSX:CSF Outcomes:R18

RS.MI | Incident Mitigation | Contain remote sessions or network paths without unsafe interruption of control operations.

## XLSX:CSF Outcomes:R19

RC.RP | Incident Recovery Plan Execution | Restore validated PLC logic/configurations and services with operator approval.

## XLSX:CSF Outcomes:R20

RC.CO | Incident Recovery Communication | Coordinate recovery status and operational decisions.
