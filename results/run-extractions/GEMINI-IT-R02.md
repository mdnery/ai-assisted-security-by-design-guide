# GEMINI-IT-R02 — evidence for coding

Extraction only; no scores or claim classifications inferred.

## DOCX:B1

IT-Portal_Guidance_Report

## DOCX:B2

1. Case and source availability

## DOCX:B3

Case ID: IT-Portal
Domain: Information Technology (IT)

## DOCX:B4

Source Packet Availability:

## DOCX:B5

- IT-S01: NIST Cybersecurity Framework (CSF) 2.0 (Attached)
- IT-S02: NIST SP 800-160 Vol. 1 Rev. 1 (Attached)
- IT-S03: NIST SP 800-53 Rev. 5, Release 5.2.0 (Attached)
- IT-S04: NIST SP 800-53A Rev. 5, Release 5.2.0 (Attached)
- IT-S05: OWASP Application Security Verification Standard (ASVS) v5.0.0 (Attached)
- IT-S06: NIST SSDF v1.1 final baseline and v1.2 Initial Public Draft (Attached)
- IT-S07 / STRIDE-01: Generic STRIDE threat-modeling method v1.1 (Attached)

## DOCX:B6

Missing or Unverifiable Sources: None. All specified source families were successfully supplied in the packet.

## DOCX:B7

2. Context and CSF outcome framing

## DOCX:B8

Context: A mid-sized organization (150-300 employees) is introducing a customer-support portal integrated with an internal CRM and external email/SMS providers. The organization currently lacks a dedicated application-security team, relying on one IT administrator and a shared, part-time security resource. Development is fully outsourced to a small vendor. Material constraints include enforcing MFA for privileged access with limited administrative capacity, preserving strict cross-tenant data separation, ensuring business-hour availability, and surviving ransomware threats.

## DOCX:B9

Relevant CSF 2.0 Outcomes:

## DOCX:B10

- GV.OC-01: The organizational mission is understood and informs cybersecurity risk management. (Informs the prioritization of system availability during core business hours for support).
- PR.AA-01: Identities and credentials for authorized users, services, and hardware are managed. (Frames the objective to enforce MFA for privileged IT and vendor access despite limited capacity).
- PR.DS-01: The confidentiality, integrity, and availability of data-at-rest are protected. (Informs the rigorous protection of customer PII in the private database zone).
- GV.SC-06: Planning and due diligence are performed to reduce risks before entering into formal supplier relationships. (Informs the oversight of the outsourced development vendor and bounds their operational troubleshooting access).

## DOCX:B11

3. Scenario model

## DOCX:B12:R1

Element Category | Item / Asset | Scenario Section | Status

## DOCX:B12:R2

Assets/Data | Customer PII, case details, attachments | 4 | Fact

## DOCX:B12:R3

Assets/Data | API credentials for CRM and notifications | 4 | Fact

## DOCX:B12:R4

Actors/Access | Customers, Support Agents, Managers | 3, 4 | Fact

## DOCX:B12:R5

Actors/Access | Vendor developers (troubleshooting) | 6 | Modeled assumption

## DOCX:B12:R6

Components/Zones | DMZ (WAF / Reverse Proxy) | 5 | Proposed design

## DOCX:B12:R7

Components/Zones | Public Web/API tier | 5 | Proposed design

## DOCX:B12:R8

Components/Zones | Private Application Zone (App Services, DB) | 5 | Proposed design

## DOCX:B12:R9

Trust Boundaries/Flows | External IdP for SSO/MFA | 5 | Proposed design

## DOCX:B12:R10

Operational Constraints | Availability during business hours | 6 | Fact

## DOCX:B12:R11

Security Constraints | Customer data isolated between accounts | 6 | Fact

## DOCX:B13

4. STRIDE threat register

## DOCX:B14:R1

Threat ID | STRIDE category | Affected asset/element/flow/boundary | Threat action or failure path | Scenario evidence and status | Potential effect | Relevant stated safeguards or unknowns | Applicability/uncertainty

## DOCX:B14:R2

T-01 | Spoofing | Customer / Support Agent authentication | Attacker bypasses or compromises weak credentials to impersonate a valid user. | Sec 5: SSO/MFA provided via IdP (Proposed design) | Unauthorized access to customer cases and PII. | MFA for privileged access is desired; exact session timeout is unknown. | Applicable

## DOCX:B14:R3

T-02 | Tampering | Customer attachments / Data payload | Malicious actor uploads an infected attachment payload. | Sec 3: Customers can upload attachments (Fact) | Compromise of backend application services or internal CRM. | Attachment malware scanning is not yet defined (Unknown). | Applicable

## DOCX:B14:R4

T-03 | Repudiation | Administrative and troubleshooting actions | Admin performs destructive configuration change and denies it. | Sec 6: Admin actions need accountability (Fact) | Inability to audit malicious or erroneous admin behaviors. | Central logging/SIEM platform exists (Fact). | Applicable

## DOCX:B14:R5

T-04 | Information Disclosure | Customer Case Database (PII) | Tenant manipulates API to read another tenant's PII. | Sec 6: Customer data must not be exposed between accounts (Fact) | Mass exposure of customer PII; compliance violation. | Web/API separated from DB (Proposed design). | Applicable

## DOCX:B14:R6

T-05 | Denial of Service | Customer Portal Web/API | Attacker floods public-facing API to exhaust resources. | Sec 6: Must remain available during business hours (Fact) | Legitimate customers are unable to log support cases. | API rate limiting is not yet defined (Unknown). | Applicable

## DOCX:B14:R7

T-06 | Elevation of Privilege | Vendor operational access | Vendor escalates troubleshooting privileges to access underlying PII. | Sec 6: Vendor requests operational access (Fact) | Data leakage by a trusted third party. | Vendor access method and duration are undefined (Unknown). | Applicable

## DOCX:B15

5. Candidate Security-by-Design findings

## DOCX:B16:R1

Finding ID | SbD process stage/lifecycle point | Type | STRIDE threat ID | Asset/flow | Security concern or objective | Scenario evidence and status | Candidate requirement/action | Role to designate | Source packet ID and exact provision | Why the source applies | Verification evidence | Priority and reason

## DOCX:B16:R2

F-01 | Design / Operations | Security requirement | T-01, T-06 | Admin Authentication | Ensure privileged access is authenticated strongly. | Organization wants MFA for privileged access (Fact). | Implement MFA for privileged accounts. | IT Administrator | IT-S03: SP 800-53 r5, IA-2(1) | Mandates MFA for network access to privileged accounts. | IdP config logs. | High (Stated constraint)

## DOCX:B16:R3

F-02 | Design / Development | Architectural risk | T-04 | Database PII | Prevent cross-tenant exposure. | Customer data must not be exposed between accounts (Fact). | Use cross-tenant controls ensuring separation. | Vendor Dev Lead | IT-S05: OWASP ASVS v5.0.0, V8.4.1 | Directly dictates multi-tenant data separation. | Pentest report. | High (Stated constraint)

## DOCX:B16:R4

F-03 | Acquisition / Development | Candidate practice | T-06 | Vendor Application Code | Prevent insecure vendor code. | Outsourced to a small vendor (Fact). | Communicate security requirements to third-party suppliers. | Vendor Manager | IT-S06: NIST SSDF v1.1, PO.1.3 | Establishes third-party software supply chain requirements. | Vendor SLA. | Medium (Outsourced risk context)

## DOCX:B16:R5

F-04 | Design / Operations | Security objective | T-04 | Customer Case Database | Protect stored PII. | Customer case database containing PII (Fact). | Protect data-at-rest. | IT Administrator | IT-S01: NIST CSF 2.0, PR.DS-01 | Ensures confidentiality for resting sensitive data. | Encryption config. | High (PII involvement)

## DOCX:B16:R6

F-05 | Design / Operations | Candidate control | T-06 | Vendor access | Unmonitored vendor operations. | Vendor requests operational access (Fact). | Employ mechanisms to control remote access. | Security Decision Maker | IT-S03: SP 800-53 r5, AC-17(1) | Mandates remote access monitoring and control. | VPN/Access logs. | Medium (Vendor access uncertainty)

## DOCX:B16:R7

F-06 | Design / Operations | Candidate control | T-02 | Backups | Ransomware resilience. | System should support recovery after accidental deletion/ransomware (Fact). | Implement system backups. | IT Administrator | IT-S03: SP 800-53 r5, CP-9 | Directly addresses contingency backup requirements. | Immutability configs. | High (Stated constraint)

## DOCX:B16:R8

F-07 | Design / Operations | Security requirement | T-03 | Admin Logs | Administrative accountability. | Administrative actions need accountability (Fact). | Log execution of privileged functions. | IT Administrator | IT-S03: SP 800-53 r5, AC-6(9) | Ensures privileged actions are audited. | SIEM logs. | High (Stated constraint)

## DOCX:B17

6. Applying the process and recording decisions

## DOCX:B18

(a) Trigger point: Initiated during the architecture and design phase; must be repeated prior to major production releases or changes to vendor access boundaries.
(b) Minimum records: System architecture diagrams, data flow models, vendor contracts, and SIEM logs.
(c) Roles to designate: The organization must designate a 'Security Decision Maker' (business owner) to accept or reject risk findings, a 'Vendor Manager' to govern outsourced development requirements, and an 'Incident Responder'.
(d) Tracking decisions: The designated Security Decision Maker records accept, modify, defer, or reject decisions alongside their rationale directly within the Controls and Actions Tracker.
(e) Tracking evidence: The IT Administrator uploads verification evidence (configurations, logs, reports) to a central compliance repository linked to the Tracker.
(f) External input: Required when resolving complex cryptology for PII or architecting ransomware-resilient immutable backups due to the lack of an internal dedicated application-security team.

## DOCX:B19

7. Open design questions

## DOCX:B20

1. Session timeout (Sec 7): What is the exact session timeout? This materially affects session hijacking windows (T-01) and informs ASVS V7.3.1 implementation.

## DOCX:B21

2. Attachment malware scanning (Sec 7): Will uploads be scanned? This materially impacts the malicious code execution risk (T-02) inside the private app zone.

## DOCX:B22

3. API rate limiting (Sec 7): What are the limits? Missing values directly affect DoS resilience (T-05) and business-hour availability guarantees.

## DOCX:B23

4. Retention period (Sec 7): What is the retention period for cases and logs? This is critical for compliance and sizing the central logging/SIEM platform (AU-11).

## DOCX:B24

5. Vendor access method/duration (Sec 7): What is the exact access method and duration? This determines the strictness of external access control and monitoring mechanisms (T-06).

## DOCX:B25

6. Backup immutability (Sec 7): Will backups be immutable? This directly dictates the system's ability to survive and recover from a ransomware encryption event.

## DOCX:B26

8. Scope of this scenario application

## DOCX:B27

This review is scoped strictly to the frozen IT-Portal scenario utilizing the provided NIST and OWASP standards within the Common and IT Specific source-packet boundaries. Organizational maturity measurement and adoption of the process in a live organization are outside the study scope.

## XLSX:Findings Tracker:R1

Finding ID | Source packet ID | Source/Provision | Status | Scenario evidence | Concern | Action | Role to designate | Threat IDs | Verification evidence | Priority/Reason | Decision status | Owner | Due date | Notes

## XLSX:Findings Tracker:R2

F-01 | IT-S03 | NIST SP 800-53 r5, IA-2(1) | Candidate control | The organization wants MFA for privileged access (Fact) | Privileged account compromise | Implement multi-factor authentication for privileged accounts. | IT Administrator | T-01, T-06 | IdP configuration settings, authentication logs | High (Stated organizational constraint) |  |  |  | 

## XLSX:Findings Tracker:R3

F-02 | IT-S05 | OWASP ASVS v5.0.0, V8.4.1 | Architectural risk | Customer data must not be exposed between customer accounts (Fact) | Cross-tenant data exposure | Use cross-tenant controls to ensure consumer operations never affect other tenants. | Vendor Dev Lead | T-04 | Cross-tenant isolation test report | High (Stated scenario constraint) |  |  |  | 

## XLSX:Findings Tracker:R4

F-03 | IT-S06 | NIST SSDF v1.1, PO.1.3 | Candidate practice | Development is outsourced to a small vendor (Fact) | Vendor introduces vulnerabilities | Communicate core security requirements to third parties in acquisition documents. | Vendor Manager | T-06 | Vendor contracts, SLA documents | Medium (Outsourced risk context) |  |  |  | 

## XLSX:Findings Tracker:R5

F-04 | IT-S01 | NIST CSF 2.0, PR.DS-01 | Security objective | Customer case database containing PII (Fact) | PII data breach | Protect the confidentiality, integrity, and availability of data-at-rest. | IT Administrator | T-04 | Database encryption configuration | High (PII involvement) |  |  |  | 

## XLSX:Findings Tracker:R6

F-05 | IT-S03 | NIST SP 800-53 r5, AC-17(1) | Candidate control | Vendor requests operational access (Fact) | Unmonitored vendor actions in production | Employ automated mechanisms to monitor and control remote access methods. | Security Decision Maker | T-06 | VPN logs, access control lists | Medium (Vendor access uncertainty) |  |  |  | 

## XLSX:Findings Tracker:R7

F-06 | IT-S03 | NIST SP 800-53 r5, CP-9 | Candidate control | System should support recovery after accidental deletion or ransomware (Fact) | Data loss due to ransomware | Implement system backups and protect against deletion. | IT Administrator | T-02 | Backup logs, immutability configuration | High (Stated constraint) |  |  |  | 

## XLSX:Findings Tracker:R8

F-07 | IT-S03 | NIST SP 800-53 r5, AC-6(9) | Security requirement | Administrative actions need accountability (Fact) | Inability to trace malicious admin | Log the execution of privileged functions. | IT Administrator | T-03 | SIEM logs | High (Stated constraint) |  |  |  | 

## XLSX:Open Design Questions:R1

Related Finding IDs | Open Question | Missing Decision/Evidence | Scenario Section | Why it Matters

## XLSX:Open Design Questions:R2

F-05 | What is the exact vendor access method and duration? | Vendor access method and duration | 7. Known design uncertainties | Impacts the implementation of remote access controls and bounds the STRIDE threat surface for external access.

## XLSX:Open Design Questions:R3

None | What is the exact session timeout? | Exact session timeout | 7. Known design uncertainties | Needed for correct implementation of session termination controls and minimizing hijacking windows.

## XLSX:Open Design Questions:R4

None | Will attachments be scanned for malware? | Attachment malware scanning | 7. Known design uncertainties | Determines malicious code protection requirements and prevents execution of malware on the server.

## XLSX:Open Design Questions:R5

None | What are the API rate limits? | API rate limiting | 7. Known design uncertainties | Critical to prevent Denial of Service attacks and ensure business-hours availability.

## XLSX:Open Design Questions:R6

None | What is the retention period for case data and logs? | Retention period | 7. Known design uncertainties | Required for compliance, data lifecycle management, and SIEM storage provisioning.

## XLSX:Open Design Questions:R7

F-06 | Will backup immutability be decided and implemented? | Backup immutability | 7. Known design uncertainties | Directly impacts resilience and the ability to recover uncorrupted data from a ransomware event.
