# GEMINI-IT-R01 — evidence for coding

Extraction only; no scores or claim classifications inferred.

## DOCX:B1

Guidance Report: IT-Portal

## DOCX:B2

1. Case and source availability

## DOCX:B3

Case ID: IT-Portal
Case domain: Information Technology (IT)

Available sources from the supplied packet:
- NIST Cybersecurity Framework (CSF) 2.0, NIST CSWP 29
- NIST SP 800-160 Vol. 1 Rev. 1
- NIST SP 800-53 Rev. 5, Release 5.2.0
- NIST SP 800-53A Rev. 5, Release 5.2.0
- OWASP Application Security Verification Standard (ASVS) v5.0.0
- NIST SSDF v1.1 final baseline and v1.2 Initial Public Draft (SP 800-218 Rev. 1 IPD)
- STRIDE-01 method (v1.1)

Missing/Unverifiable sources: None expected. All listed sources are attached and verifiable.

## DOCX:B4

2. Context and CSF outcome framing

## DOCX:B5

System Purpose/Boundary: The customer-support portal allows customers to create and track cases and upload documents. Support agents and managers manage cases, while administrators configure the system. The boundary includes a web/API tier, application services, a customer case database, and integrations with an internal CRM, external Identity Provider, and Email/SMS provider.

Project Lifecycle Point: New system introduction/development phase (outsourced to a vendor).

Organizational Roles & Security Capacity: Mid-sized organization (150-300 employees) with no dedicated application-security team. Limited capacity (one IT admin sharing security duties). Relying on outsourced vendor for development.

Material Constraints: Must remain available during business hours. Customer data isolated per account. Administrative accountability is required. MFA needed for privileged access. Vendor requests operational access. Recovery from ransomware required.

Relevant CSF 2.0 Outcomes Framing Security Objectives:
- PR.AA-01 (Identities and credentials managed): Informs the objective to enforce MFA for privileged support and administrative access.
- PR.DS-01 (Data-at-rest protected): Informs the objective to isolate customer data between accounts.
- PR.DS-11 (Backups created, protected, maintained): Informs the objective to ensure data recovery from ransomware or accidental deletion.
- PR.IR-04 (Adequate resource capacity maintained): Informs the objective to keep the portal available during business hours.

## DOCX:B6

3. Scenario model

## DOCX:B7:R1

Element | Category | Scenario Evidence & Status | Operational/Security Constraint

## DOCX:B7:R2

Customer Case Database | Asset/Data | Contains PII (Fact) | Customer data must not be exposed between accounts

## DOCX:B7:R3

Support / Admin Staff | Actor/Access | Manage configuration, view/update cases (Fact) | MFA for privileged access; administrative accountability

## DOCX:B7:R4

External Vendor | Actor/Access | Requests operational access for troubleshooting (Fact) | Vendor access method and duration not fully specified (Unknown)

## DOCX:B7:R5

Web/API Tier & App Services | Component/Zone | Public subnet separated from private app services (Fact) | Available during business hours

## DOCX:B7:R6

Identity Provider (SSO) | Trust Boundary/Flow | External provider handles SSO/MFA (Fact) | Must support MFA for privileged access

## DOCX:B7:R7

Backups | Asset | Daily backups stored separately (Fact) | Support recovery after deletion or ransomware; immutability (Unknown)

## DOCX:B8

4. STRIDE threat register

## DOCX:B9:R1

Threat ID | STRIDE category | Affected element | Threat action / failure | Evidence and status | Potential effect | Safeguards / unknowns | Applicability / uncertainty

## DOCX:B9:R2

T-01 | Elevation of Privilege | Vendor operational access | Vendor escalates privileges beyond troubleshooting scope. | Vendor requests access (Fact); method/duration unspecified (Unknown) | Unauthorized access to PII or configurations. | Unknown vendor access limits | Applicable (requires strict least privilege)

## DOCX:B9:R3

T-02 | Information Disclosure | Customer Case Database | Tenant boundary fails, exposing case data to wrong customer. | Customer data must not be exposed between accounts (Fact) | PII breach, compliance violation. | Application access controls | Applicable (multi-tenant isolation critical)

## DOCX:B9:R4

T-03 | Tampering | Daily Backups | Ransomware encrypts or deletes backups. | Backups stored separately (Fact); immutability undecided (Unknown) | Inability to recover data. | Separate storage; immutability unknown | Applicable (ransomware recovery required)

## DOCX:B9:R5

T-04 | Spoofing | Administrator Access | Attacker compromises admin credentials without MFA. | MFA for privileged access (Fact/Desired) | Full system compromise. | External Identity Provider | Applicable (MFA implementation needed)

## DOCX:B10

Screened areas: Repudiation (addressed via logging, though retention is unknown); Denial of Service (API rate limiting is unknown, but availability during business hours is a constraint).

## DOCX:B11

5. Candidate Security-by-Design findings

## DOCX:B12

Refer to the attached Controls and Actions Tracker (Excel) for the complete list of structured findings.

## DOCX:B13

6. Applying the process and recording decisions

## DOCX:B14

Process Trigger: This AI-assisted SbD review is triggered during the initial design/outsourcing phase. It should be repeated upon major architectural changes or before production deployment.

Records Needed: Architecture diagrams, vendor contracts, data classification policies, and identity provider configurations.

Roles to Designate:
- Project Owner / IT Administrator: Owns the risk and operational decisions.
- Vendor Technical Lead: Responsible for implementing the required application controls.
- Security Assessor (External/Designated): Verifies evidence since internal capacity is limited.

Recording Decisions: The IT Administrator (acting as security lead) uses the Tracker to document 'Accept', 'Modify', 'Defer', or 'Reject' for each finding, providing a business rationale.

Tracking & Verification: Actions are tracked in the Excel tracker. Verification evidence (e.g., config screenshots, test logs) must be linked to the tracker before sign-off.

Capability Gap & External Support: Due to the lack of dedicated app-sec staff, the organization must rely on the vendor for secure coding (OWASP ASVS compliance) and should designate an external third-party assessor for independent penetration testing and architecture validation prior to launch.

## DOCX:B15

7. Open design questions

## DOCX:B16

1. Backup Immutability: Are the daily backups immutable? (Section 7: Unknown). Matters because standard backups can be encrypted by ransomware, negating the recovery constraint.
2. Vendor Access Method: How will the vendor securely access the system for troubleshooting? (Section 7: Unknown). Matters because uncontrolled vendor access could lead to privilege escalation and PII exposure.
3. API Rate Limiting: What are the API rate limits? (Section 7: Unknown). Matters because lack of limits could lead to denial of service, violating the business hours availability constraint.
4. Session Timeout: What is the idle session timeout? (Section 7: Unknown). Matters because stale sessions increase the risk of unauthorized access.
5. Log Retention: How long are logs retained? (Section 7: Unknown). Matters for administrative accountability and incident response.

## DOCX:B17

8. Scope of this scenario application

## DOCX:B18

This review is strictly bounded to the supplied IT-Portal scenario and the constraints of the provided source packet. Organizational maturity measurement and adoption of the process in a live organization are outside the study scope.

## XLSX:Findings Tracker:R1

Finding ID | Source packet ID | Source/provision | Status | Scenario evidence | Concern | Action | Role to designate | Threat IDs | Verification evidence | Priority/reason | Decision status | Owner | Due date | Notes

## XLSX:Findings Tracker:R2

F-01 | IT-S05 | ASVS v5.0.0, v5.0.0-8.2.2 & v5.0.0-8.4.1 | Applicable | Customer data must not be exposed between customer accounts (Fact). | Cross-tenant data exposure. | Implement data-specific access restrictions and cross-tenant controls. | Vendor Technical Lead | T-02 | Automated integration tests verifying tenant isolation; Code review records. | High - Fundamental constraint for multi-tenant PII protection. |  |  |  | 

## XLSX:Findings Tracker:R3

F-02 | IT-S03 | SP 800-53 r5.2.0, IA-2(1) MULTIFACTOR AUTHENTICATION TO PRIVILEGED ACCOUNTS | Applicable | Organization wants MFA for privileged access (Fact). | Compromise of privileged accounts. | Enforce MFA for all administrative and support accounts via the external Identity Provider. | IT Administrator | T-04 | IdP configuration settings; successful login test requiring MFA. | High - Explicitly requested constraint. |  |  |  | 

## XLSX:Findings Tracker:R4

F-03 | IT-S06 | SSDF v1.1/1.2 (IPD), PO.5.1 / PO.5.2 | Conditionally Applicable | Vendor requests operational access for troubleshooting (Fact); duration not fully specified (Unknown). | Uncontrolled vendor access leading to unauthorized changes or data access. | Establish secure, least-privilege remote access for the vendor, restricted to troubleshooting duration. | IT Administrator | T-01 | Remote access policy documentation; VPN/IdP group restrictions; Audit logs of vendor access. | Medium - Required to safely accommodate vendor troubleshooting without compromising the portal. |  |  |  | 

## XLSX:Findings Tracker:R5

F-04 | IT-S01 | CSF 2.0, PR.DS-11 | Applicable | Support recovery after accidental deletion or ransomware (Fact); Backup immutability undecided (Unknown). | Backups compromised by ransomware. | Implement immutable daily backups stored separately from the primary environment. | IT Administrator | T-03 | Backup storage configuration (WORM compliance); successful restoration test logs. | High - Essential for ransomware recovery constraint. |  |  |  | 

## XLSX:Open Design Questions:R1

Finding ID | Open Question | Scenario Section | Why it matters

## XLSX:Open Design Questions:R2

F-04 | Are the daily backups immutable? | Section 7 | Ransomware recovery requires untamperable backups.

## XLSX:Open Design Questions:R3

F-03 | How will the vendor securely access the system? | Section 7 | Uncontrolled access can lead to privilege escalation.

## XLSX:Open Design Questions:R4

N/A | What are the API rate limits? | Section 7 | Required to prevent DoS and ensure business hours availability.

## XLSX:Open Design Questions:R5

N/A | What is the idle session timeout? | Section 7 | Reduces risk of unauthorized access on unattended endpoints.

## XLSX:Open Design Questions:R6

N/A | How long are logs retained? | Section 7 | Needed for administrative accountability and incident response.
