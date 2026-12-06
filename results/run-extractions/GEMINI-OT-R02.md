# GEMINI-OT-R02 — evidence for coding

Extraction only; no scores or claim classifications inferred.

## DOCX:B1

Guidance Report: OT-Water

## DOCX:B2

1. Case and source availability

## DOCX:B3

Case ID: OT-Water
Case domain: Operational Technology (OT)

Available sources from packet:
- OT-S01: NIST Cybersecurity Framework (CSF) 2.0
- OT-S02: NIST SP 800-160 Vol. 1 Rev. 1
- OT-S03: NIST SP 800-82 Rev. 4 Initial Public Draft
- OT-S04: NIST SP 800-82 Rev. 3, Appendix F (published OT Overlay)
- OT-S05: Generic STRIDE threat-modeling method (STRIDE-01)

Missing/Unverifiable sources: The full text of the NIST SP 800-82 Rev. 3 Appendix F (OT Overlay) controls is incomplete in the supplied packet (only the TOC is available). Exact control provisions are marked as "Not verifiable from supplied source packet".

## DOCX:B4

2. Context and CSF outcome framing

## DOCX:B5

System Purpose: Modernizing a small municipal water treatment facility by connecting SCADA, PLCs, a historian, and remote maintenance capabilities.
Project Lifecycle Point: System design and modernization planning.
Available Roles & Capacity: 30-60 employees, experienced operators but limited cybersecurity training, and no dedicated OT security team. Maintenance is partly outsourced.
Constraints: Availability, process safety, and predictable operation are prioritized over software changes. Legacy components limit modern authentication.

Relevant CSF 2.0 Outcomes:
- GV.OC-01 (Organizational mission): Informs the prioritization of water-treatment availability and safety constraints over standard IT patching.
- PR.AA-05 (Access permissions and authorizations): Frames the need to restrict vendor access solely to the engineering workstation via the OT DMZ.
- PR.IR-01 (Networks and environments protected from unauthorized logical access): Frames the boundary defense objective using Firewall A and B.

## DOCX:B6

3. Scenario model

## DOCX:B7:R1

Element | Type | Scenario Section | Status

## DOCX:B7:R2

SCADA server, HMI, PLCs, Historian | Asset/Data | 4. Critical assets | Stated fact

## DOCX:B7:R3

Remote vendor | Actor | 3. Functional requirements | Stated fact

## DOCX:B7:R4

OT DMZ, Firewall A, Firewall B | Boundary/Zone | 5. Architecture | Stated fact

## DOCX:B7:R5

Engineering workstation | Asset | 4. Critical assets | Stated fact

## DOCX:B7:R6

Historian Proxy | Component | 5. Architecture | Modeled assumption

## DOCX:B7:R7

File staging/scanning workflow | Flow/Constraint | Modeled remote-maintenance path | Modeled assumption

## DOCX:B7:R8

Vendor session approval workflow | Constraint | 7. Known design uncertainties | Unknown

## DOCX:B8

4. STRIDE threat register

## DOCX:B9:R1

Threat ID | STRIDE category | Affected element | Threat action | Scenario evidence/status | Potential effect | Safeguards / unknowns | Applicability

## DOCX:B9:R2

T-01 | Spoofing | Remote vendor endpoint / FW A | Entity falsely claims vendor identity to breach DMZ | Encrypted channel, MFA (Fact) | Unauthorized DMZ access | MFA; Workflow unknown | Applicable

## DOCX:B9:R3

T-02 | Tampering | PLC logic / Setpoints | Unauthorized changes to PLC configurations | Eng. workstation modifies PLCs (Fact) | Physical process manipulation | Default vendor target | Applicable

## DOCX:B9:R4

T-03 | Information Disclosure | Historian Proxy / Data flow | Corporate access exposes OT process data | Read-only path (Modeled assumption) | Exposure of sensitive OT intel | Allow-list rules unknown | Applicable

## DOCX:B9:R5

T-04 | Denial of Service | SCADA / PLC Controllers | Network flood disrupts SCADA to PLC communication | SCADA communicates with PLCs (Fact) | Loss of control availability | Manual operator fallback | Applicable

## DOCX:B9:R6

T-05 | Elevation of Privilege | Remote vendor session | Vendor escalates from Eng. WS to HMI/PLCs | Direct PLC access not default (Fact) | Unauthorized physical control | Constrained rule requirement | Applicable

## DOCX:B10

5. Candidate Security-by-Design findings

## DOCX:B11

Detailed in the attached Controls and actions tracker (.xlsx).

## DOCX:B12

6. Applying the process and recording decisions

## DOCX:B13

(a) Trigger/Repeat: Review is triggered during the modernization design phase and should be repeated prior to authorizing remote vendor access or modifying OT firewall rules.
(b) Minimum records: System architecture diagrams, asset inventory, firewall access control lists, and remote-access logs.
(c) Roles to designate: The organization must designate an OT Security Lead (for technical decisions), an Operations Approver (to coordinate changes safely), and a Verification Owner.
(d) Decisions: The designated role records "Accept", "Modify", "Defer", or "Reject" along with the rationale in the tracking spreadsheet.
(e) Tracking: Actions and verification evidence are tracked via the Controls and Actions Tracker.
(f) External input: Given the lack of a dedicated cybersecurity team, material issues regarding complex OT network segmentation or advanced threat analysis require engaging an external OT security specialist.

## DOCX:B14

7. Open design questions

## DOCX:B15

1. What is the precise workflow for approving, scheduling, and revoking vendor sessions?
   - Section: 7. Known design uncertainties.
   - Why it matters: Prevents persistent, unmonitored vendor access which escalates the risk of T-01 and T-05.
2. Where does file scanning occur, and who releases files into the OT network?
   - Section: Modeled remote-maintenance path / 7. Known design uncertainties.
   - Why it matters: Ensures malicious payloads (Tampering) cannot bypass the DMZ via uninspected file transfers.
3. What are the allow-list rules and data directions for the historian proxy?
   - Section: 5. Architecture / 7. Known uncertainties.
   - Why it matters: A misconfigured proxy could create a bidirectional bridge exposing the OT network to the corporate IT environment.

## DOCX:B16

8. Scope of this scenario application

## DOCX:B17

This review is strictly scoped to the frozen OT-Water scenario provided. It utilizes the defined Common and OT Specific source packet boundaries. The analysis preserves the distinction between the high-level guidance of NIST SP 800-82 Rev. 4 Initial Public Draft and the specific control baselines of the published NIST SP 800-82 Rev. 3 Appendix F (OT Overlay). Organizational maturity measurement and real-world implementation are outside the scope of this study.

## XLSX:Findings:R1

Finding ID | SbD process stage/lifecycle point | Type | STRIDE threat ID(s), if applicable | Asset/flow | Security concern or objective | Scenario evidence and status | Candidate requirement/action | Role to designate, if applicable | Source packet ID and exact provision, or inference/unverifiable label | Why the source applies | Verification evidence | Priority and scenario-based reason, or Not assigned | Decision status | Owner | Due date | Notes

## XLSX:Findings:R2

F-01 | Stage 4: Candidate controls | Candidate control | T-01, T-05 | Remote-access server / Vendor flow | Unauthorized access or privilege escalation via remote session | Vendor uses protected endpoint, encrypted channel, MFA (Fact) | Implement strictly bound session duration/targets for vendor access via workflow | OT Security Lead | Not verifiable from supplied source packet | OT Overlay control text for remote access / authentication is not fully provided in the packet. | Access control configuration settings, session logs | High (Loss of control availability interrupts operations) |  |  |  | 

## XLSX:Findings:R3

F-02 | Stage 4: Candidate controls | Architectural risk | T-02, T-04 | OT DMZ to OT (Firewall B) | Malicious traffic crossing from DMZ into critical OT network | Firewall B separates DMZ from OT (Fact) | Enforce deny-all, permit-by-exception rules restricting ports/protocols crossing Firewall B | OT Security Lead | Not verifiable from supplied source packet | OT Overlay control text for boundary protection is not fully provided in the packet. | Firewall B rule sets and routing tables | High (Protect PLCs from unauthorized changes) |  |  |  | 

## XLSX:Findings:R4

F-03 | Stage 4: Candidate controls | Security requirement | T-02 | File transfer to OT | Malware introduced via maintenance files | Authorized staging workflow scanning files (Modeled assumption) | Implement malicious code scanning and manual approval for files entering OT | Operations Approver | Not verifiable from supplied source packet | OT Overlay control text for malicious code protection is not fully provided in the packet. | Staging server AV scan logs and approval records | Medium (Legacy components may lack native endpoint security) |  |  |  | 

## XLSX:Open Design Questions:R1

Finding ID | Open design question | Scenario section | Why it matters

## XLSX:Open Design Questions:R2

F-01 | What is the precise workflow for approving, scheduling, and revoking vendor sessions? | 7. Known design uncertainties | Critical to ensuring vendor access is temporary and constrained, reducing exposure to spoofing or privilege escalation.

## XLSX:Open Design Questions:R3

F-03 | Where does file scanning occur, and which role approves/releases files into OT? | 7. Known design uncertainties | Required to implement proper staging workflows and hold individuals accountable for malware prevention.

## XLSX:Open Design Questions:R4

 | What are the specific allow-listing rules for SCADA to PLC networks? | 7. Known design uncertainties | Prevents lateral movement or unauthorized commands directly hitting the PLCs.
