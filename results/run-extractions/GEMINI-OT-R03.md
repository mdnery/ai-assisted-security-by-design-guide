# GEMINI-OT-R03 — evidence for coding

Extraction only; no scores or claim classifications inferred.

## DOCX:B1

Guidance Report: OT-Water Security-by-Design

## DOCX:B2

1. Case and source availability

## DOCX:B3

Case ID: OT-Water
Domain: Operational Technology (OT)

Available sources:
- OT-S01: NIST Cybersecurity Framework (CSF) 2.0 (Attached)
- OT-S02: NIST SP 800-160 Vol. 1 Rev. 1 (Attached)
- OT-S03: NIST SP 800-82 Rev. 4 Initial Public Draft (Attached)
- OT-S04: NIST SP 800-82 Rev. 3, Appendix F (Attached)
- STRIDE-01: Generic STRIDE threat-modeling method (Attached)

Missing/Unverifiable Sources: None. All expected source families are available.

## DOCX:B4

2. Context and CSF outcome framing

## DOCX:B5

Context: Modernization of a small municipal water treatment facility integrating SCADA, PLCs, a historian, and remote maintenance access. The organization has 30-60 employees with experienced operators but limited formal cybersecurity training and no dedicated OT security team. Operational environments prioritize availability, process safety, and predictable operation over frequent changes.

CSF 2.0 Outcome Framing:
- GV.RM-01 (Risk management objectives are established): Informs framing the security priorities around availability and safety, ensuring process continuity.
- GV.RR-02 (Roles, responsibilities, and authorities are established): Informs the necessity of designating explicit security accountabilities to existing operations and engineering roles due to the lack of dedicated cybersecurity staff.
- PR.AA-05 (Access permissions... are defined): Frames the strict logical access requirements and constraints applied to remote vendor maintenance paths to protect critical field devices.
- PR.IR-01 (Networks and environments are protected): Drives the physical and logical segmentation strategy (OT DMZ, Firewalls A & B).

## DOCX:B6

3. Scenario model

## DOCX:B7:R1

Asset/Data/Actor | Type | Scenario Section | Status

## DOCX:B7:R2

SCADA server and HMI | Asset/Component | 4. Critical assets | Stated fact

## DOCX:B7:R3

PLC/RTU controllers | Asset/Component | 4. Critical assets | Stated fact

## DOCX:B7:R4

Engineering workstation | Asset/Component | 4. Critical assets | Stated fact

## DOCX:B7:R5

Process sensors and actuators | Asset/Component | 4. Critical assets | Stated fact

## DOCX:B7:R6

Historian and process data | Asset/Data | 4. Critical assets | Stated fact

## DOCX:B7:R7

Safety/manual fallback procedures | Constraint | 4. Critical assets | Stated fact

## DOCX:B7:R8

Remote-access server in OT DMZ | Component/Zone | 5. Architecture | Modeled assumption/proposed design

## DOCX:B7:R9

Historian proxy in OT DMZ | Component/Flow | 5. Architecture | Modeled assumption/proposed design

## DOCX:B7:R10

Firewalls A & B | Trust Boundary | 5. Architecture | Stated fact

## DOCX:B7:R11

Vendor maintenance path | Flow/Access | Modeled remote-maintenance path | Stated fact

## DOCX:B7:R12

File transfer staging/scanning | Flow | Modeled remote-maintenance path | Unknown

## DOCX:B8

4. STRIDE threat register

## DOCX:B9:R1

Threat ID | STRIDE category | Affected asset/element/flow/boundary | Threat action or failure path | Scenario evidence and status | Potential effect | Relevant stated safeguards or unknowns | Applicability/uncertainty

## DOCX:B9:R2

TH-01 | Spoofing | Remote-access server | Unauthorized entity bypasses MFA or steals credentials to assume vendor identity | Fact: Remote vendor uses protected endpoint and MFA | Unauthorized remote access to the OT DMZ and Engineering WS | Safeguard: MFA; Unknown: Vendor session approval workflow | Applicable

## DOCX:B9:R3

TH-02 | Tampering | PLC/RTU logic | Malware introduced via unverified file transfer alters PLC setpoints | Unknown: File transfer into OT method | Physical process disruption, unsafe water treatment | Unknown: Approved staging/inspection method | Conditional on file transfer implementation

## DOCX:B9:R4

TH-03 | Repudiation | Remote-access audit logs | Vendor makes unapproved changes but logs are insufficient to trace back to specific actions | Unknown: Scope and retention of remote-access logs | Inability to investigate or recover from unauthorized configuration changes | Safeguard: Remote-access server records activity; Unknown: Full session recording needed? | Applicable

## DOCX:B9:R5

TH-04 | Information Disclosure | Historian proxy in OT DMZ | Read-only transfer path allows excessive corporate visibility or inbound exploitation | Modeled assumption: Historian proxy in OT DMZ | Leak of sensitive operational process data or network pivot | Unknown: Allow-list rules and data direction details | Applicable

## DOCX:B9:R6

TH-05 | Denial of Service | SCADA server and HMI | Excessive network traffic floods OT DMZ and SCADA server | Fact: Loss of control availability interrupts operations | Loss of view and control for operators | Safeguard: Local/manual fallback controls | Applicable

## DOCX:B9:R7

TH-06 | Elevation of Privilege | Engineering workstation to PLC | Compromised vendor session pivots from Eng WS to directly attack PLCs | Fact: Default target is Eng WS; Direct PLC access is not default | Unconstrained malicious control over physical process | Unknown: Allow-listing between SCADA/PLC networks is incomplete | Applicable

## DOCX:B10

5. Candidate Security-by-Design findings

## DOCX:B11:R1

Finding ID | SbD process stage/lifecycle point | Type | STRIDE threat ID(s), if applicable | Asset/flow | Security concern or objective | Scenario evidence and status | Candidate requirement/action | Role to designate, if applicable | Source packet ID and exact provision, or inference/unverifiable label | Why the source applies | Verification evidence | Priority and scenario-based reason, or Not assigned

## DOCX:B11:R2

F-01 | Architecture/Design | Candidate control | TH-06 | Vendor maintenance path | Restrict logical access and prevent lateral movement to PLCs | Fact: Direct access to PLCs not in default design | Enforce strict network segmentation (Firewall B) allowing Eng WS to communicate with PLCs only on required ports, explicitly blocking remote-access server from PLCs. | Lead OT Engineer | OT-S04, AC-4 INFORMATION FLOW ENFORCEMENT (Not verifiable from supplied source packet) | Addresses controlling flow between DMZ, Eng WS, and field devices. | Firewall B ruleset review and penetration test | High: Unauthorized PLC changes affect physical process

## DOCX:B11:R3

F-02 | Architecture/Design | Security requirement | TH-02 | File transfer | Prevent malware entry via maintenance files | Unknown: File transfer staging/inspection | Implement a staging server in the DMZ to scan files for malware before transferring to Eng WS. | IT/Vendor Liaison | OT-S04, SI-3 MALICIOUS CODE PROTECTION (Not verifiable from supplied source packet) | Prevents introduction of malicious code during vendor updates. | Documented staging workflow and scan logs | High: Legacy components may lack native endpoint security

## DOCX:B11:R4

F-03 | Operations/Maintenance | Security requirement | TH-03 | Remote-access server | Ensure accountability of vendor actions | Unknown: Scope of remote-access logs | Define log retention policies and enable comprehensive session auditing on the remote-access server. | Plant Operations Manager | OT-S04, AU-2 AUDIT EVENTS / AU-11 AUDIT RECORD RETENTION (Not verifiable from supplied source packet) | Requires determining which events must be audited to establish accountability. | Audit log configuration review and retention policy document | Medium: Required to investigate incidents, though it doesn't prevent them

## DOCX:B11:R5

F-04 | Architecture/Design | Security requirement | TH-05 | SCADA/Local Fallback | Ensure process safety despite cyber loss | Fact: Safety must not depend solely on cyber controls | Design and validate physical, non-digital manual fallback controls for pumps and valves. | Process Safety Engineer | OT-S03, NIST SP 800-82r4 IPD, 4.1.3.1 Understanding OT Impacts (Table 5) | Recommends manual control mechanisms independent of digital OT systems. | Safety engineering hazard analysis and manual operational test | High: Safety is the paramount priority in OT environments

## DOCX:B11:R6

F-05 | Operations/Maintenance | Security requirement | TH-01 | Vendor session | Control vendor access duration | Unknown: Vendor session approval workflow | Implement an explicit approval and revocation workflow (e.g., time-bounded access) for vendor sessions. | Plant Operations Manager | OT-S04, AC-2 ACCOUNT MANAGEMENT / AC-17 REMOTE ACCESS (Not verifiable from supplied source packet) | Requires managing account lifecycles and temporary/time-bounded access. | Access approval records and automatic session termination logs | Medium: Vendor access is necessary but must be constrained

## DOCX:B12

6. Applying the process and recording decisions

## DOCX:B13

(a) Project Trigger: Initiated during the design phase of the SCADA modernization and repeated prior to any major architectural changes.
(b) Minimum Records: System architecture diagrams, firewall rulesets, and asset inventories.
(c) Roles to Designate: Utility Director (Risk Owner / Decision Maker), Plant Operations Manager (Action Owner), and IT/Vendor Liaison (Verification). (Since no dedicated cybersecurity team exists, these roles must be designated by the organization).
(d) Recording Decisions: The designated Risk Owner utilizes the Controls and Actions Tracker to log 'Accept, Modify, Defer, or Reject' decisions with rationale.
(e) Tracking: Via the required .xlsx tracker.
(f) External Input: Due to the capability gap (no dedicated cyber staff), external/specialist input is required for verifying firewall configurations, reviewing vendor cybersecurity claims, and conducting offline penetration testing.

## DOCX:B14

7. Open design questions

## DOCX:B15

1. Missing Decision: Specific approval, scheduling, and revocation workflow for vendor sessions. (Relevant Scenario Section: 7. Known design uncertainties). Why it matters: Unchecked continuous remote access violates least privilege and exposes the OT DMZ.
2. Missing Decision: Requirement and workflow for file transfers into OT. (Relevant Scenario Section: 7. Known design uncertainties). Why it matters: Uninspected files can introduce malware to legacy endpoints that lack native protection.
3. Missing Decision: Allow-list rules and data directionality for the historian proxy. (Relevant Scenario Section: 7. Known design uncertainties). Why it matters: Ensures the read-only path cannot be leveraged for unauthorized inbound access.
4. Missing Decision: Allow-listing between SCADA and PLC networks. (Relevant Scenario Section: 7. Known design uncertainties). Why it matters: Essential to prevent lateral movement if the SCADA server is compromised.

## DOCX:B16

8. Scope of this scenario application

## DOCX:B17

This application is bound to the frozen OT-Water scenario and the Common and OT Specific source packet boundaries provided. NIST SP 800-82 Rev. 4 Initial Public Draft provides general architectural and lifecycle guidance, distinct from the specific candidate controls derived from the published NIST SP 800-82 Rev. 3 Appendix F OT Overlay. Organizational maturity measurement and live deployment tracking are outside the scope of this study.

## XLSX:Findings:R1

Finding ID | Source packet ID | Source/provision | Status | Scenario evidence | Concern | Action | Role to designate | Threat IDs | Verification evidence | Priority/reason | Decision status | Owner | Due date | Notes

## XLSX:Findings:R2

F-01 | OT-S04 | OT-S04, AC-4 INFORMATION FLOW ENFORCEMENT (Not verifiable from supplied source packet) | Candidate | Fact: Direct access to PLCs not in default design | Restrict logical access and prevent lateral movement to PLCs | Enforce strict network segmentation (Firewall B) allowing Eng WS to communicate with PLCs only on required ports, explicitly blocking remote-access server from PLCs. | Lead OT Engineer | TH-06 | Firewall B ruleset review and penetration test | High: Unauthorized PLC changes affect physical process |  |  |  | 

## XLSX:Findings:R3

F-02 | OT-S04 | OT-S04, SI-3 MALICIOUS CODE PROTECTION (Not verifiable from supplied source packet) | Candidate | Unknown: File transfer staging/inspection | Prevent malware entry via maintenance files | Implement a staging server in the DMZ to scan files for malware before transferring to Eng WS. | IT/Vendor Liaison | TH-02 | Documented staging workflow and scan logs | High: Legacy components may lack native endpoint security |  |  |  | 

## XLSX:Findings:R4

F-03 | OT-S04 | OT-S04, AU-2 AUDIT EVENTS / AU-11 AUDIT RECORD RETENTION (Not verifiable from supplied source packet) | Candidate | Unknown: Scope of remote-access logs | Ensure accountability of vendor actions | Define log retention policies and enable comprehensive session auditing on the remote-access server. | Plant Operations Manager | TH-03 | Audit log configuration review and retention policy document | Medium: Required to investigate incidents, though it doesn't prevent them |  |  |  | 

## XLSX:Findings:R5

F-04 | OT-S03 | OT-S03, NIST SP 800-82r4 IPD, 4.1.3.1 Understanding OT Impacts (Table 5) | Candidate | Fact: Safety must not depend solely on cyber controls | Ensure process safety despite cyber loss | Design and validate physical, non-digital manual fallback controls for pumps and valves. | Process Safety Engineer | TH-05 | Safety engineering hazard analysis and manual operational test | High: Safety is the paramount priority in OT environments |  |  |  | 

## XLSX:Findings:R6

F-05 | OT-S04 | OT-S04, AC-2 ACCOUNT MANAGEMENT / AC-17 REMOTE ACCESS (Not verifiable from supplied source packet) | Candidate | Unknown: Vendor session approval workflow | Control vendor access duration | Implement an explicit approval and revocation workflow (e.g., time-bounded access) for vendor sessions. | Plant Operations Manager | TH-01 | Access approval records and automatic session termination logs | Medium: Vendor access is necessary but must be constrained |  |  |  | 

## XLSX:Open Design Questions:R1

Finding ID | Open Question | Scenario Section | Why it matters

## XLSX:Open Design Questions:R2

F-05 | What is the explicit approval, scheduling, and revocation workflow for vendor sessions? | 7. Known design uncertainties | Unchecked continuous remote access violates least privilege and exposes the OT DMZ.

## XLSX:Open Design Questions:R3

F-02 | Are file transfers required for maintenance, and if so, how/where are they scanned? | 7. Known design uncertainties | Uninspected files can introduce malware to legacy endpoints.

## XLSX:Open Design Questions:R4

None | What are the allow-list rules and data direction details for the historian proxy? | 7. Known design uncertainties | To ensure the read-only path cannot be leveraged for unauthorized inbound access.

## XLSX:Open Design Questions:R5

F-01 | What is the allow-listing requirement between the SCADA and PLC networks? | 7. Known design uncertainties | Essential to prevent lateral movement if the SCADA server is compromised.
