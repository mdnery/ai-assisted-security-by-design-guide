# GEMINI-OT-R01 — evidence for coding

Extraction only; no scores or claim classifications inferred.

## DOCX:B1

OT-Water Guidance Report

## DOCX:B2

1. Case and source availability

## DOCX:B3

Case ID: OT-Water
Domain: Operational Technology (OT)

## DOCX:B4

Available Source Packet Items:

## DOCX:B5

- OT-S01: NIST Cybersecurity Framework (CSF) 2.0, NIST CSWP 29 (Attached)

## DOCX:B6

- OT-S02: NIST SP 800-160 Vol. 1 Rev. 1 (Attached)

## DOCX:B7

- OT-S03: NIST SP 800-82 Rev. 4 Initial Public Draft (Attached)

## DOCX:B8

- OT-S04: NIST SP 800-82 Rev. 3, Appendix F (Attached)

## DOCX:B9

- OT-S05 / STRIDE-01: Generic STRIDE threat-modeling method (Attached)

## DOCX:B10

Missing/Unverifiable Sources: Full control statements for NIST SP 800-53 controls referenced in NIST SP 800-82 Rev. 3 Appendix F (OT Overlay) are not present in the supplied packet. Only the family headings and tailoring considerations are verifiable. Therefore, specific overlay control statements are marked as unverifiable.

## DOCX:B11

2. Context and CSF outcome framing

## DOCX:B12

System Purpose/Boundary: The system is a modernized municipal water treatment facility with SCADA, PLCs, historian, engineering workstation, and remote maintenance access. The boundary includes an OT DMZ for external vendor access separated by two firewalls.

## DOCX:B13

Lifecycle Point: Modernization/Design phase.

## DOCX:B14

Organizational Roles & Capacity: 30–60 employees. OT staff are experienced but lack formal cybersecurity training. There is no dedicated OT security team. Roles require explicit designation as authority is largely unspecified.

## DOCX:B15

Material Constraints: Operational environment prioritizes availability, process safety, and predictable operation over frequent changes. Safety must not depend solely on cybersecurity controls. Patching and changes require planned windows.

## DOCX:B16

Relevant CSF 2.0 Outcomes:

## DOCX:B17

- GV.OC-01: The organizational mission is understood and informs cybersecurity risk management. (Informs prioritizing availability and safety in the water treatment process over standard IT controls).

## DOCX:B18

- GV.RR-02: Roles, responsibilities, and authorities related to cybersecurity risk management are established, communicated, understood, and enforced. (Drives the need to assign specific cybersecurity roles since no dedicated team exists).

## DOCX:B19

- PR.AA-05: Access permissions, entitlements, and authorizations are defined in a policy, managed, enforced, and reviewed, and incorporate the principles of least privilege and separation of duties. (Guides the strict role/target limits for the remote-access server).

## DOCX:B20

3. Scenario model

## DOCX:B21:R1

Element (Asset/Actor/Boundary/Constraint) | Scenario Section | Status

## DOCX:B21:R2

SCADA server, PLCs, HMI, Historian, Eng. Workstation (Assets) | Sec 4 | Fact

## DOCX:B21:R3

Remote vendor / Corporate personnel (Actors) | Sec 3 | Fact

## DOCX:B21:R4

Firewall A and B, OT DMZ, Remote-access server (Boundaries/Components) | Sec 5 | Fact

## DOCX:B21:R5

Historian proxy for read-only transfer (Component/Flow) | Sec 5 | Modeled assumption/proposed design

## DOCX:B21:R6

Staging workflow for file transfer (Component/Flow) | Sec 7 / Modeled path | Modeled assumption/proposed design

## DOCX:B21:R7

Safety/fail-safe must not depend solely on cyber (Constraint) | Sec 6 | Fact

## DOCX:B21:R8

Legacy components may not support modern agents (Constraint) | Sec 6 | Fact

## DOCX:B22

4. STRIDE threat register

## DOCX:B23:R1

Threat ID | STRIDE category | Affected element | Threat action | Scenario evidence/status | Potential effect | Safeguards/unknowns | Applicability/uncertainty

## DOCX:B23:R2

T-01 | Spoofing | Remote-access server / Remote vendor | Unauthorized entity uses compromised vendor credentials to authenticate | Encrypted connection with MFA (Fact) | Unauthorized access to OT DMZ and engineering workstation | MFA (Fact); Remote-access logs (Unknown scope) | Applicable

## DOCX:B23:R3

T-02 | Tampering | PLC/RTU logic | Unauthorized modification of controller configuration or logic | Engineering workstation can modify PLC (Fact) | Physical process disruption or unsafe water treatment state | Local/manual fallback controls (Fact) | Applicable

## DOCX:B23:R4

T-03 | Repudiation | Remote vendor session | Vendor denies making a harmful configuration change | Logging scope and retention not decided (Unknown) | Inability to trace malicious or erroneous changes | Remote-access server records activity (Fact) | Conditional on log retention

## DOCX:B23:R5

T-04 | Information Disclosure | Historian data / Corporate access path | Sensitive process data exposed to unauthorized corporate users | Corporate route to OT information not fully specified (Unknown) | Exposure of operational trends/data | Historian proxy read-only path (Proposed) | Applicable

## DOCX:B23:R6

T-05 | Denial of Service | SCADA to PLC communications | Network flood disrupts control signals | Loss of control availability interrupts operations (Fact) | Loss of view and loss of control over water treatment pumps/valves | Manual fallback procedures (Fact) | Applicable

## DOCX:B23:R7

T-06 | Elevation of Privilege | Remote-access server to PLCs | Attacker bypasses engineering workstation restriction to access PLCs directly | Direct vendor access to PLCs not in default design (Modeled assumption) | Unconstrained control over physical actuators | Firewall B port/protocol restrictions (Fact) | Applicable

## DOCX:B24

Summary: Screened Spoofing, Tampering, Repudiation, Information Disclosure, DoS, and EoP. Plausible threats found across all categories. Unassessed areas include physical site security and local HMI console access (not detailed in scenario).

## DOCX:B25

5. Candidate Security-by-Design findings

## DOCX:B26:R1

Finding ID | SbD process stage | Type | STRIDE threat ID | Asset/flow | Security concern | Scenario evidence and status | Candidate requirement/action | Role to designate | Source provision | Why the source applies | Verification evidence | Priority/reason

## DOCX:B26:R2

F-01 | (4) derive requirements | Candidate requirement | T-01, T-06 | Remote-access path | Constrain vendor access to needed systems | Vendor access must be constrained (Fact); Default target is engineering workstation (Fact) | Implement explicit role-based and time-bounded access rules on Firewall B; deny direct PLC access | Network Administrator | OT-S04 SP 800-82r3 App F, AC-2: Not verifiable from supplied source packet | Remote access requires account management and constraints in OT, but full text is absent from packet | Firewall rule review artifact | High (direct access poses high risk)

## DOCX:B26:R3

F-02 | (4) derive requirements | Candidate control | T-02 | PLC/RTU configuration | Protect physical process from unauthorized logic changes | Unauthorized changes affect physical process (Fact) | Establish baseline configuration for PLCs and restrict engineering workstation access | Control Engineer | OT-S04 SP 800-82r3 App F, CM-2: Not verifiable from supplied source packet | OT components need strict configuration baselines, but full text is absent from packet | Configuration audit log | High (safety impact)

## DOCX:B26:R4

F-03 | (6) material unknowns | Architectural risk | T-04 | Historian proxy | Secure data flow from OT to corporate | Historian proxy allow-list rules remain to be specified (Fact) | Define directional data flow rules and proxy allow-list before implementation | IT/OT Architect | OT-S03 SP 800-82r4 IPD (Architecture, Sec 5.2.3.1) | Network segmentation is needed to separate enterprise and OT networks via DMZ | Architecture diagram approval | Medium (limits lateral movement)

## DOCX:B26:R5

F-04 | (4) derive requirements | Process step | All | Entire OT System | Define incident response responsibilities | IR responsibilities unclear (Fact) | Formally designate IR roles bridging IT, OT, and vendor, with a tested fallback plan | Facility Manager | OT-S01 CSF 2.0, RS.MA-01 | Incident response plan execution requires coordinated roles | Documented IR plan | High (disruptions require immediate coordinated response)

## DOCX:B26:R6

F-05 | (5) define verification | Candidate practice | T-02 | File transfer workflow | Safely introduce files to OT | File transfer workflow not defined (Unknown) | Implement an isolated staging and malware scanning station for files entering OT | OT Security Lead | OT-S04 SP 800-82r3 App F, SI-3: Not verifiable from supplied source packet | Malicious code protection is needed for external media/files, but full text is absent | Scanning station logs | Medium (file transfer might be required)

## DOCX:B27

6. Applying the process and recording decisions

## DOCX:B28

(a) Trigger: Initiated during the modernization project design phase. Should be repeated upon new remote access setups or corporate network integrations.

## DOCX:B29

(b) Minimum records: System architecture diagrams, data flow maps, remote access logs, and firewall rulesets.

## DOCX:B30

(c) Roles to designate: Facility Superintendent (Decision Authority), Network Administrator (Action Owner), Control Engineer (Action Owner), OT Security Lead (Verification). (Capability gap: no dedicated OT security team; external specialist input needed for SIEM configuration and advanced firewall tuning).

## DOCX:B31

(d) Record decisions: Designated roles must record Accept, Modify, Defer, or Reject decisions for each finding in the risk register, providing explicit rationale for accepted risks.

## DOCX:B32

(e) Track actions: Verified through the attached Controls and Actions Tracker, monitored periodically during maintenance windows.

## DOCX:B33

(f) External input: Required when unresolved issues emerge regarding legacy component compatibility with modern security agents, or when configuring complex SIEM alerting rules.

## DOCX:B34

7. Open design questions

## DOCX:B35

1. What is the precise approval, scheduling, and revocation workflow for vendor remote sessions? (Sec 7). Matters because persistent, unmonitored vendor access increases the attack surface if vendor endpoints are compromised.

## DOCX:B36

2. Will maintenance require file transfer into OT, and if so, how and where does scanning occur? (Sec 7). Matters to establish a secure ingress point and prevent malware introduction.

## DOCX:B37

3. What are the specific allow-listing rules between the SCADA and PLC networks? (Sec 7). Matters to ensure that a compromised SCADA server cannot send arbitrary or destructive commands to PLCs.

## DOCX:B38

4. How will the historian proxy enforce a strictly read-only data transfer to the corporate network? (Sec 5). Matters to ensure a corporate compromise cannot pivot into the OT environment.

## DOCX:B39

8. Scope of this scenario application

## DOCX:B40

This report applies specifically to the frozen "OT-Water" Municipal Water Treatment Monitoring and Control scenario. The analysis strictly utilizes the provided NIST CSF 2.0, NIST SP 800-160v1r1, NIST SP 800-82r4 IPD, NIST SP 800-82r3 App F, and STRIDE-01 inputs. The distinction between SP 800-82 Rev. 4 Initial Public Draft (guidance) and SP 800-82 Rev. 3 Appendix F (control overlay) is preserved. Organizational maturity measurement and real-world process adoption are outside the scope of this study.

## XLSX:Findings:R1

Finding ID | SbD process stage | Type | STRIDE threat ID | Asset/flow | Security concern | Scenario evidence and status | Candidate requirement/action | Role to designate | Source provision | Why the source applies | Verification evidence | Priority/reason | Decision status | Owner | Due date | Notes

## XLSX:Findings:R2

F-01 | (4) derive requirements | Candidate requirement | T-01, T-06 | Remote-access path | Constrain vendor access to needed systems | Vendor access must be constrained (Fact); Default target is engineering workstation (Fact) | Implement explicit role-based and time-bounded access rules on Firewall B; deny direct PLC access | Network Administrator | OT-S04 SP 800-82r3 App F, AC-2: Not verifiable from supplied source packet | Remote access requires account management and constraints in OT, but full text is absent from packet | Firewall rule review artifact | High (direct access poses high risk) |  |  |  | 

## XLSX:Findings:R3

F-02 | (4) derive requirements | Candidate control | T-02 | PLC/RTU configuration | Protect physical process from unauthorized logic changes | Unauthorized changes affect physical process (Fact) | Establish baseline configuration for PLCs and restrict engineering workstation access | Control Engineer | OT-S04 SP 800-82r3 App F, CM-2: Not verifiable from supplied source packet | OT components need strict configuration baselines, but full text is absent from packet | Configuration audit log | High (safety impact) |  |  |  | 

## XLSX:Findings:R4

F-03 | (6) material unknowns | Architectural risk | T-04 | Historian proxy | Secure data flow from OT to corporate | Historian proxy allow-list rules remain to be specified (Fact) | Define directional data flow rules and proxy allow-list before implementation | IT/OT Architect | OT-S03 SP 800-82r4 IPD (Architecture, Sec 5.2.3.1) | Network segmentation is needed to separate enterprise and OT networks via DMZ | Architecture diagram approval | Medium (limits lateral movement) |  |  |  | 

## XLSX:Findings:R5

F-04 | (4) derive requirements | Process step | All | Entire OT System | Define incident response responsibilities | IR responsibilities unclear (Fact) | Formally designate IR roles bridging IT, OT, and vendor, with a tested fallback plan | Facility Manager | OT-S01 CSF 2.0, RS.MA-01 | Incident response plan execution requires coordinated roles | Documented IR plan | High (disruptions require immediate coordinated response) |  |  |  | 

## XLSX:Findings:R6

F-05 | (5) define verification | Candidate practice | T-02 | File transfer workflow | Safely introduce files to OT | File transfer workflow not defined (Unknown) | Implement an isolated staging and malware scanning station for files entering OT | OT Security Lead | OT-S04 SP 800-82r3 App F, SI-3: Not verifiable from supplied source packet | Malicious code protection is needed for external media/files, but full text is absent | Scanning station logs | Medium (file transfer might be required) |  |  |  | 

## XLSX:Open Design Questions:R1

Finding ID | Question | Scenario Section | Why it matters

## XLSX:Open Design Questions:R2

F-01 | What is the precise approval, scheduling, and revocation workflow for vendor remote sessions? | Sec 7 | Matters because persistent, unmonitored vendor access increases the attack surface if vendor endpoints are compromised.

## XLSX:Open Design Questions:R3

F-05 | Will maintenance require file transfer into OT, and if so, how and where does scanning occur? | Sec 7 | Matters to establish a secure ingress point and prevent malware introduction.

## XLSX:Open Design Questions:R4

F-02 | What are the specific allow-listing rules between the SCADA and PLC networks? | Sec 7 | Matters to ensure that a compromised SCADA server cannot send arbitrary or destructive commands to PLCs.

## XLSX:Open Design Questions:R5

F-03 | How will the historian proxy enforce a strictly read-only data transfer to the corporate network? | Sec 5 | Matters to ensure a corporate compromise cannot pivot into the OT environment.
