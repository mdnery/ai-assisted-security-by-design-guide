# CHATGPT-IT-R02 — evidence for coding

Extraction only; no scores or claim classifications inferred.

## DOCX:B1

IT-Portal — Security-by-Design Guidance Report

## DOCX:B2

Case ID: IT-Portal  |  Domain: Information Technology  |  Review basis: supplied scenario and source packet only

## DOCX:B3

Status legend: Fact = expressly stated; Modeled assumption/proposed design = analytical representation or proposed action; Inference = reasoned implication; Unknown = not specified. This is a design review, not a compliance assessment or implementation attestation.

## DOCX:B4

1. Case and source availability

## DOCX:B5

Case IT-Portal is an internet-facing customer-support and service portal for customer case creation/tracking, document uploads, customer communications, and support-agent/manager workflows.

## DOCX:B6

IT-S01 — NIST Cybersecurity Framework (CSF) 2.0, NIST CSWP 29 (full PDF attached).

## DOCX:B7

IT-S02 — NIST SP 800-160 Vol. 1 Rev. 1 (full PDF attached).

## DOCX:B8

IT-S03 — NIST SP 800-53 Rev. 5, Release 5.2.0 (full PDF and supplemental workbook attached).

## DOCX:B9

IT-S04 — NIST SP 800-53A Rev. 5, Release 5.2.0 (full PDF and supplemental procedures workbook attached).

## DOCX:B10

IT-S05 — OWASP Application Security Verification Standard (ASVS) v5.0.0 (full English PDF and companion CSV attached).

## DOCX:B11

IT-S06 — NIST SSDF v1.1 final (NIST SP 800-218) and v1.2 Initial Public Draft (NIST SP 800-218 Rev. 1 IPD), both full PDFs attached.

## DOCX:B12

IT-S07 / STRIDE-01 — Generic STRIDE threat-modeling method, version 1.1 (full method input attached).

## DOCX:B13

Catalog screening performed against the supplied 5.2.0 workbook (1,816 rows including control enhancements/continuation rows; 20 families), ASVS CSV (345 requirements), SSDF v1.1 (67 distinct practice/task identifiers) and v1.2 IPD (76 distinct identifiers). Candidate mappings below are architecture-specific screening results, not a claim that every potentially applicable control has been found. SP 800-53A procedures are used as verification prompts; procedure text does not prove that a control is implemented. No source family listed as Attached is wholly absent. Release-specific workbook additions/revisions are included in the 5.2.0 screening; no federal baseline is selected.

## DOCX:B14

Scope limitation: this report does not infer hosting provider, cloud/on-premises deployment, protocols, data classification, legal jurisdiction, production configuration, or existing vendor practices. Those remain unknown unless expressly stated.

## DOCX:B15

2. Context and CSF outcome framing

## DOCX:B16

Purpose/boundary (fact): customer-facing portal, public web/API tier behind WAF/reverse proxy, private application services, case database containing PII, external IdP, internal CRM, external email/SMS provider, central SIEM, and separate backups. Support/admin functions are accessed from the corporate network. The review point is design/requirements and vendor build before production acceptance; repeat for material architecture, identity, integration, upload, vendor-access, or data-lifecycle changes.

## DOCX:B17

Capacity/constraints (facts): 150–300 employees; one IT administrator; part-time security responsibility shared with IT; no dedicated application-security team; small outsourced developer; basic backups and centralized logging; no mature threat-modeling process. Availability is required during business hours; cross-customer disclosure is prohibited; administrative accountability and privileged MFA are desired; vendor requests troubleshooting access; recovery from deletion/ransomware is required.

## DOCX:B18

GV.RR — Establish, communicate, and monitor cybersecurity roles, responsibilities, and authorities. Translation: name an accountable system owner, security decision-maker, vendor/access approver, and verifier; the scenario does not assign these authorities.

## DOCX:B19

GV.SC — Cybersecurity supply-chain risk management. Translation: govern the outsourced developer and external IdP/CRM/notification dependencies, including access, evidence, incident notification, and exit.

## DOCX:B20

ID.AM / ID.RA — Understand assets, dependencies, and risks. Translation: maintain an inventory of PII, attachments, credentials, integrations, roles, and trust boundaries; record open design questions.

## DOCX:B21

PR.AA — Manage identities, authenticate, and control access. Translation: enforce customer isolation, role/assignment scope, privileged MFA, session termination, and vendor least privilege.

## DOCX:B22

PR.DS — Manage data confidentiality, integrity, and availability. Translation: protect PII across database, attachments, CRM, notifications, logs, and backups.

## DOCX:B23

PR.PS / PR.IR — Secure platforms and technology infrastructure resilience. Translation: baseline configuration, protect public interfaces, and design backup/recovery and dependency resilience.

## DOCX:B24

DE.CM / RS.MA / RS.AN / RS.MI / RC.RP — Detect, manage, analyze, mitigate, and recover from incidents. Translation: define SIEM event coverage, triage ownership, containment authority, and restore validation.

## DOCX:B25

CSF citations: IT-S01, Appendix A (the named subcategory outcomes). CSF outcomes frame objectives; they are not technical controls, maturity scores, or a completeness checklist.

## DOCX:B26

3. Scenario model

## DOCX:B27:R1

Asset / data | Actors / access | Components / zones | Trust boundary / flow | Evidence / status

## DOCX:B27:R2

Customer PII: names/contact details, case details, attachments, limited account info | Customers; support agents; managers; administrators | Customer portal; case DB; attachments | Customer-to-portal and app-to-database; exact protocols/paths unknown | §§1,3–5

## DOCX:B27:R3

Workforce identities and role assignments | Agents, managers, admins; external IdP | Portal identity/session layer; IdP | Federation boundary; protocol/claims unknown | §§3–5

## DOCX:B27:R4

CRM and notification API credentials | Application services; CRM; email/SMS provider | Private app services; internal CRM; external provider | Application-to-CRM and app-to-provider; auth/protocol unknown | §§3–5

## DOCX:B27:R5

Application configuration and audit logs | Administrators; IT/SIEM operators; vendor (scope unknown) | WAF/reverse proxy; public tier; private services; SIEM | Corporate/admin boundary; app-to-SIEM flow | §§4–6

## DOCX:B27:R6

Daily application/database backups | IT/backup administrators; potential ransomware actor (capability not asserted) | Separate backup storage | Production-to-backup boundary; immutability/access unknown | §§4–6

## DOCX:B27:R7

Outsourced developer/vendor support | Vendor personnel; IT administrator; system owner (roles to designate) | Vendor-managed development; operational access path not specified | Organization/vendor boundary; access method/duration unknown | §§2,6

## DOCX:B28

4. STRIDE threat register

## DOCX:B29

Method: IT-S07 / STRIDE-01 v1.1, sections 2–5. The six categories are applied to relevant elements and interactions; a category is not forced where no plausible scenario-supported threat emerged.

## DOCX:B30:R1

Threat ID / category | Affected element / flow | Threat action or failure path | Scenario evidence / status | Potential effect | Stated safeguards / unknowns | Applicability / uncertainty

## DOCX:B30:R2

T-01 / Spoofing | Customer/agent/admin identity; IdP boundary | Attacker uses a stolen, replayed, or fraudulently recovered account to act as a legitimate user. | Scenario §§3,5: login and external SSO/MFA stated; recovery and federation configuration unknown (fact/unknown). | Unauthorized access to cases or administrative functions. | SSO/MFA stated; exact enforcement and recovery safeguards unknown. | Plausible; authentication details and account recovery are unverified.

## DOCX:B30:R3

T-02 / Elevation of Privilege | Case APIs; role/assignment authorization boundary | Customer or agent invokes an operation or object reference beyond their assigned authority. | Scenario §§3,5: customer, agent, manager, administrator functions differ; server-side enforcement not described (fact/unknown). | Cross-account disclosure or unauthorized changes/reassignment/role management. | Role categories stated; enforcement rules unknown. | Plausible; critical because customer isolation is explicit.

## DOCX:B30:R4

T-03 / Spoofing | Session/token handling | Attacker obtains or reuses a valid session token to impersonate a logged-in user. | Scenario §7: session timeout undecided; token/cookie properties and invalidation unknown. | Unauthorized use of customer or workforce session. | External SSO/MFA stated; session controls not stated. | Conditional; depends on session implementation and token exposure.

## DOCX:B30:R5

T-04 / Tampering | Case records; attachment metadata; role assignments | Unauthorized modification of case content, ownership, attachments, or role assignments through application functions. | Scenario §§3,4: case creation/update, reassignment, role administration and attachments exist; authorization/integrity rules unknown. | Incorrect case state, fraud, exposure through reassignment, or loss of trustworthy records. | Central logging stated; integrity controls and approval workflow unknown. | Plausible; precise writable fields and workflow rules need confirmation.

## DOCX:B30:R6

T-05 / Spoofing | CRM/API and notification integrations | A caller or endpoint impersonates an authorized integration peer or misuses integration credentials. | Scenario §§3–5: CRM and external email/SMS integrations; API credentials are assets; protocols/authentication unknown. | Unauthorized CRM access, fraudulent notifications, or data transfer. | No integration authentication safeguard specified. | Conditional; integration trust and credential handling not described.

## DOCX:B30:R7

T-06 / Denial of Service | Public web/API; WAF/reverse proxy | Requests or uploads consume available application, network, storage, or downstream resources. | Scenario §§3,5,6,7: internet-facing portal, uploads, business-hours availability, WAF/reverse proxy; rate limits undefined. | Portal unavailable to customers/support during business hours. | WAF/reverse proxy stated; limits/capacity/abuse response unknown. | Plausible; no traffic/capacity or configured protections supplied.

## DOCX:B30:R8

T-07 / Information Disclosure | API credentials; configuration; build/deployment artifacts | Credentials or sensitive configuration are exposed through source, deployment settings, logs, or vendor access. | Scenario §§2,4,6: vendor development; API credentials and configuration are assets; handling unknown. | Unauthorized access to CRM/notification services or data. | No secret management details stated. | Conditional; specific storage and vendor practices unknown.

## DOCX:B30:R9

T-08 / Tampering | Application configuration; WAF/reverse proxy; role settings | Unauthorized or erroneous changes alter security configuration or access rules. | Scenario §§4,5: configuration and roles are administrator-managed; change control not stated. | Weakened access restrictions, routing, logging, or application behavior. | Admin access from corporate network stated; approval/versioning unknown. | Plausible; change authority and audit detail unknown.

## DOCX:B30:R10

T-09 / Tampering | Attachment upload/storage/retrieval | A malicious or malformed upload exploits file processing, storage, preview, or retrieval behavior. | Scenario §§1,3,4,7: document uploads are supported; malware scanning undefined. | Application compromise, malicious content distribution, or data corruption. | No scanning or content handling safeguards stated. | Plausible; file types, processing, and storage path unknown.

## DOCX:B30:R11

T-10 / Information Disclosure | Attachment retrieval and customer case history | A customer accesses another account's attachment or case history by manipulating identifiers or permissions. | Scenario §§1,3,6: customers track cases/upload docs; cross-account exposure prohibited. | Disclosure of PII and case documents. | No object-level authorization evidence supplied. | Plausible; direct mapping to explicit isolation constraint.

## DOCX:B30:R12

T-11 / Information Disclosure | Database, CRM flow, notifications, logs, backups | PII is exposed through an overbroad integration, notification payload, logs, backup access, or unprotected transfer/storage. | Scenario §§4,5: PII and multiple data destinations are stated; data-flow minimization and encryption unknown. | Customer privacy/confidentiality loss. | Separate backups and centralized logs stated; protection and access controls unknown. | Plausible; detailed field-level flows not supplied.

## DOCX:B30:R13

T-12 / Repudiation | Admin actions, case changes, role changes, vendor actions | An actor disputes a sensitive action because logs do not reliably attribute the actor, time, object, and outcome. | Scenario §6: administrative accountability required; §4–5: audit logs/SIEM stated but coverage/content/retention unknown. | Inability to investigate unauthorized changes or establish accountability. | Centralized logging stated; event completeness and integrity unknown. | Plausible; existing logging does not prove adequate audit evidence.

## DOCX:B30:R14

T-13 / Tampering | Audit logs/SIEM | An actor with application or vendor privileges alters, suppresses, or disables audit events. | Scenario §§4–6: audit logs and SIEM exist; log access separation and tamper protection unknown. | Loss of trustworthy incident and administrative evidence. | Central logging stated; protection and administration model unknown. | Conditional; depends on privilege separation and log pipeline design.

## DOCX:B30:R15

T-14 / Elevation of Privilege | Vendor troubleshooting access; corporate/admin boundary | Vendor personnel obtain broader, longer-lived, or unapproved access than required for troubleshooting. | Scenario §§2,6: vendor requests operational access; method/duration unspecified. | Persistent privileged access or unauthorized customer-data access. | No vendor access path or duration specified. | Plausible; explicit unresolved third-party access request.

## DOCX:B30:R16

T-15 / Repudiation | Vendor support sessions and changes | Vendor or internal personnel deny troubleshooting actions because support access and resulting changes are not attributable. | Scenario §§2,6: vendor access requested; admin accountability required; session logging unknown. | Untraceable changes or disputed incident activity. | Central logging stated but vendor event coverage unknown. | Conditional; depends on access design and audit integration.

## DOCX:B30:R17

T-16 / Denial of Service | Public portal; external IdP/CRM/notification dependencies | Traffic or dependency failure prevents customers or support staff from using portal functions. | Scenario §§3,5,6: portal depends on external IdP, CRM, email/SMS and must be available in business hours. | Service disruption or blocked authentication/case processing. | WAF/reverse proxy and basic backups stated; dependency resilience unknown. | Plausible; failure modes and availability objectives unknown.

## DOCX:B30:R18

T-17 / Information Disclosure | Email/SMS notification flow | Notification content or recipient addressing exposes case details or account information to an unintended recipient. | Scenario §§3,4: email/SMS notifications and PII exist; payload and recipient verification unknown. | PII disclosure outside portal access controls. | No notification content controls stated. | Conditional; actual payload and address validation unknown.

## DOCX:B30:R19

T-18 / Tampering | Backup copies and recovery data | Backups are deleted, altered, encrypted, or rendered unusable before recovery is needed. | Scenario §§4,6,7: daily separate backups; ransomware/deletion recovery required; immutability undecided. | Unable to restore trusted application data after ransomware or deletion. | Backups stored separately; immutability and restore testing unknown. | Plausible; explicit recovery requirement and open design decision.

## DOCX:B30:R20

T-19 / Information Disclosure | Backup repository | Unauthorized access to separate backups exposes customer PII and case attachments. | Scenario §§4,5: backups contain application data and are stored separately; access/encryption unknown. | Bulk PII exposure beyond live application controls. | Separate storage stated; access protection and encryption unknown. | Conditional; backup contents and permissions need confirmation.

## DOCX:B30:R21

T-20 / Information Disclosure | Case data and audit logs lifecycle | Data remains accessible beyond approved business/privacy retention or is deleted inconsistently across systems. | Scenario §7: case/log retention undecided; §4 includes PII. | Excessive retention or incomplete deletion across primary, log, and backup copies. | No retention schedule stated. | Plausible design risk; applicable period and legal basis are unknown.

## DOCX:B30:R22

T-21 / Tampering | Vendor-developed application and release artifacts | A vulnerable or altered software change enters production due to insufficient development, review, or release evidence. | Scenario §2: small outsourced vendor; no mature threat-modeling process; secure SDLC evidence unknown. | Compromise or persistent weaknesses in the portal and integrations. | No secure-development assurance stated. | Plausible; vendor process and release controls are unknown.

## DOCX:B30:R23

T-22 / Elevation of Privilege | Admin functions and role-management interface | A lower-privileged user reaches administrative configuration or role-management functions through missing authorization checks. | Scenario §§3,5: administrators manage configuration and roles; support/admin access from corporate network; authorization details unknown. | Privilege escalation and security configuration compromise. | Corporate-network access stated; role/function enforcement unknown. | Plausible; network location alone does not establish authorization.

## DOCX:B31

Screening summary: plausible or conditional candidates were identified across all six STRIDE categories. The review screened customer/workforce identity, sessions, case and role APIs, uploads, integrations, configuration, logging, vendor support, public availability, and backups. No category was forced for an element where the scenario supplied no plausible path. Physical tampering, hardware/firmware threats, detailed database-administrator paths, and hosting-provider control-plane threats were not assessed because those elements/flows are not specified. Threat discovery is not exhaustive.

## DOCX:B32

5. Candidate Security-by-Design findings

## DOCX:B33

The findings below separate scenario-derived actions from source-backed rationale. Source mappings are candidate provisions; exact implementation choices and applicability must be confirmed by designated organizational roles.

## DOCX:B34:R1

ID / stage / type | Threats / asset | Concern and scenario evidence | Candidate action | Role to designate | Source rationale | Verification evidence | Priority

## DOCX:B34:R2

F-01 / Context/governance; initiation and each material change / security objective | — / Customer PII; support operations | Set accountable ownership for security decisions, vendor oversight, and residual-risk acceptance.\nScenario §§2,6: one IT administrator; part-time security responsibility; no dedicated AppSec team (fact). | Name a business system owner, technical owner, security decision role, vendor manager, and independent verifier; define who can accept residual risk. | Business/system owner; IT administrator; designated security lead; procurement/vendor manager | IT-S01 CSF 2.0 GV.RR; IT-S02 lifecycle stakeholder needs/technical management; scenario inference\nGV.RR concerns roles, responsibilities, and authorities; project decisions cannot be delegated implicitly to a nonexistent security team. | Signed RACI/decision-rights record; named approvers; documented escalation path. | Not assigned — scenario gives capacity constraints but no urgency comparison.

## DOCX:B34:R3

F-02 / Requirements/architecture / security objective | — / Customer records; case database; CRM flow | Define account isolation and authorization rules for every case read, update, reassignment, report, and attachment access.\nScenario §§1,3,4,6: customer data must not be exposed between accounts; customers, agents, managers have different functions (fact). | Specify tenant/customer ownership checks server-side; define agent assignment and manager scope; deny-by-default authorization on every object and operation. | Product owner; vendor architect; application security reviewer | IT-S01 CSF PR.AA; IT-S05 ASVS V4 access control; IT-S03 AC-3, AC-6\nAccess enforcement and least privilege map to role separation and customer-account isolation. | Authorization matrix; negative tests using two customer accounts and multiple roles; API/object-level access test results. | High — explicit constraint prohibits cross-account exposure.

## DOCX:B34:R4

F-03 / Identity design/implementation / security requirement | T-01,T-02 / Customer, agent, manager, administrator identities; external IdP | Establish authentication assurance and lifecycle for customer and workforce accounts, including privileged access.\nScenario §§3,5,6: external SSO/MFA; privileged MFA desired (fact); exact IdP configuration unknown. | Document authentication flows, MFA enforcement for privileged accounts, account recovery, federation trust, provisioning/deprovisioning, and emergency access. | Identity owner; IT administrator; vendor identity engineer | IT-S03 IA-2, IA-4, IA-5, IA-8; IT-S05 ASVS V6; IT-S06 SSDF PO.1 / PS.1\nIdentity proofing/authentication and credential management apply to external IdP and application integration; SSDF PO/PS support organizational secure development environment/personnel. | IdP policy export; federation configuration review; test evidence for privileged MFA and account lifecycle; recovery-flow tests. | High — administrative functions and customer accounts are internet-accessible.

## DOCX:B34:R5

F-04 / Session design/implementation / security requirement | T-01,T-03 / Browser sessions; session tokens | Prevent session theft, fixation, and continued access after inactivity or logout.\nScenario §7: exact session timeout undecided (unknown). | Set documented idle and absolute session limits based on use; invalidate server-side sessions on logout, credential reset, role change, and account disablement; protect cookies and tokens. | Product owner; vendor application lead; identity owner | IT-S05 ASVS V3 session management; IT-S03 AC-12, AC-2(5); IT-S01 PR.AA\nSession lifecycle requirements address the explicitly open timeout decision and access termination. | Approved session policy; cookie/token configuration; automated tests for expiry, logout, rotation, and invalidation. | Not assigned — timeout is undecided; no usage profile supplied.

## DOCX:B34:R6

F-05 / Authorization design and testing / security requirement | T-02,T-04 / Support agent assignments; manager reassignment/reporting; admin roles | Constrain privileged and business-role capabilities and prevent unauthorized privilege changes.\nScenario §§3,4,5: agents view/update assigned cases; managers report/reassign; administrators manage roles (fact). | Define role/permission matrix and separation of duties; require authorized approval for role grants and reassignment; audit role changes; restrict admin functions to approved corporate-network access context. | Business process owner; IT administrator; vendor developer | IT-S03 AC-2, AC-3, AC-5, AC-6, AC-6(7), AC-3(7); IT-S05 ASVS V4; IT-S01 PR.AA\nThese provisions address account management, access enforcement, separation of duties, and least privilege for distinct application roles. | Approved role matrix; role assignment records; tests for horizontal/vertical privilege escalation; access review evidence. | High — roles directly control customer data and administrative capabilities.

## DOCX:B34:R7

F-06 / API and integration architecture / security requirement | T-05,T-06 / Public web/API; CRM; email/SMS provider | Constrain service-to-service trust and prevent unauthorized API use or excessive requests.\nScenario §§3,5,7: CRM and external notification integrations; rate limiting undecided (fact/unknown). | Inventory API endpoints and trust assumptions; authenticate and authorize each integration; validate inputs/outputs; define quotas/rate limits and abuse response; restrict outbound destinations to required services. | Vendor architect; CRM owner; notification service owner | IT-S05 ASVS V13 API and web service; V1/V2 input validation; IT-S03 SC-7, SC-8, SC-23, SI-10; IT-S01 PR.PS\nASVS API requirements and boundary protections fit exposed interfaces and external service calls. | API inventory; interface contracts; negative authorization/schema tests; rate-limit tests in non-production; egress allowlist/configuration review. | Medium — API rate limiting is explicitly undefined; public API exists.

## DOCX:B34:R8

F-07 / Secrets and configuration design / security requirement | T-07,T-08 / CRM and notification API credentials; application configuration | Prevent credential disclosure, misuse, or unauthorized configuration changes.\nScenario §§4,5: API credentials and application configuration are assets; administrators manage configuration (fact). | Specify secret storage, access, rotation, revocation, environment separation, and non-disclosure in source/logs; restrict and audit configuration changes. | Vendor technical lead; IT administrator; integration owners | IT-S03 IA-5, SC-12, SC-13, CM-6, CM-3; IT-S05 ASVS V14 configuration/V7 error logging; IT-S06 SSDF PW.4 / PS.2\nCredential management, cryptographic protection, configuration control, and secure build practices apply to secrets and configuration. | Secret inventory; secret-store configuration; repository/CI secret scan; rotation/revocation test; configuration change records. | High — integration credentials can enable access to internal CRM or external services.

## DOCX:B34:R9

F-08 / Attachment upload design/implementation / security requirement | T-09,T-10 / Customer-uploaded attachments; storage and retrieval flow | Prevent malicious, oversized, or active content from compromising application users or services.\nScenario §§1,3,4,7: customers upload documents; malware scanning undefined (fact/unknown). | Define allowed file types/size, content validation, safe storage and retrieval, malware scanning/quarantine decision, and authorization on download; do not execute or inline-render untrusted uploads by default. | Vendor application lead; IT operations; designated security reviewer | IT-S05 ASVS V12 files and resources; V3.2.1; IT-S03 SI-3, SC-18, AC-3; IT-S01 PR.DS\nFile handling and malware protection requirements map to user-supplied attachments and the missing scanning design. | Upload test suite with malformed/disallowed/oversized files; scanner integration and quarantine evidence; cross-account download tests; response headers/storage configuration. | High — untrusted customer files enter the application; scanning is undecided.

## DOCX:B34:R10

F-09 / Data protection architecture / security requirement | T-11 / PII in database, attachments, logs, backups, CRM | Protect customer PII from unauthorized disclosure and modification across storage and flows.\nScenario §§4,5,6: PII, case details, attachments, CRM integration, separate backups (fact); data classification not stated (unknown). | Map data elements and flows; define protection in transit and at rest, key ownership/access, minimization, masking in logs/reports, and permitted CRM disclosure. | Data owner; privacy/legal contact; vendor architect; IT administrator | IT-S03 SC-8, SC-12, SC-13, SC-28, AC-4; IT-S05 ASVS V11/V12/V13; IT-S01 PR.DS\nData confidentiality/integrity outcomes and cryptographic protections apply to PII and inter-system flows. | Data-flow/data inventory; TLS and storage encryption configuration; key-management review; log redaction tests; CRM field mapping and authorization tests. | High — customer PII exposure is an explicit prohibited outcome.

## DOCX:B34:R11

F-10 / Audit architecture/implementation / security requirement | T-12,T-13 / Administrative actions; role changes; case updates/reassignments; logs/SIEM | Make security-relevant actions attributable, reviewable, and protected against alteration.\nScenario §§4,5,6: audit logs and centralized SIEM exist; administrative accountability required (fact); event coverage/retention unknown. | Define auditable event set, actor identity, timestamp, target/object, outcome, source context, correlation, access protection, alert ownership, and retention; ensure vendor/admin actions are captured. | IT operations; system owner; SIEM/log owner; vendor | IT-S03 AU-2, AU-3, AU-6, AU-8, AU-9, AU-11, AU-12; IT-S04 matching assessment procedures; IT-S05 ASVS V7; IT-S01 DE.CM\nAudit event generation, content, review, timestamps, protection, retention and centralization directly address accountability. | Event catalog; sample event records; SIEM ingestion test; tamper/access test; review/alert runbook; retention configuration. | High — administrative accountability is an explicit constraint.

## DOCX:B34:R12

F-11 / Vendor access design and operations / architectural risk | T-14,T-15 / Vendor troubleshooting access; admin functions; corporate network boundary | Prevent vendor support access from becoming persistent or excessive privileged access.\nScenario §6: vendor requests operational troubleshooting access; method and duration unspecified (fact/unknown). | Agree approved access path, named individual accounts, MFA, time-bounded authorization, least privilege, session logging/recording where feasible, approval, revocation, and emergency procedure before granting access. | Vendor manager; IT administrator; system owner; security decision role | IT-S03 AC-17, AC-6(6), IA-2, AU-2/AU-12, SR-3/SR-5; IT-S05 ASVS V4/V6; IT-S01 GV.SC\nRemote access, non-organizational privileged access, audit, and supplier risk provisions fit third-party troubleshooting. | Contract/SOW clauses; approved access workflow; access logs; expiry/revocation test; periodic access review. | High — access method and duration are not specified.

## DOCX:B34:R13

F-12 / Availability and abuse-resistance design / security requirement | T-16,T-17 / Internet-facing WAF/reverse proxy; public web/API; business-hour service | Preserve authorized portal use against resource exhaustion and abusive traffic.\nScenario §§3,5,6,7: public portal, WAF/reverse proxy, business-hours availability; API rate limiting undecided (fact/unknown). | Define capacity assumptions, request/body limits, throttling, abuse detection, dependency timeouts, graceful degradation, and operational escalation; validate WAF/reverse-proxy configuration against application behavior. | IT operations; vendor architect; service owner | IT-S03 SC-5, SC-7, SI-4, AU-6; IT-S05 ASVS V13 and V14; IT-S01 PR.IR, DE.CM\nAvailability/resilience outcomes and denial-of-service protections fit public interfaces and service availability constraint. | Load/abuse tests in controlled non-production; configured limits; WAF rules; monitoring/alert thresholds and incident records. | Medium — availability is required during business hours; no outage tolerance/traffic profile supplied.

## DOCX:B34:R14

F-13 / Backup/recovery design / security requirement | T-18,T-19 / Application/database backups; recovery process | Ensure backups support restoration after deletion or ransomware and cannot be readily destroyed with production data.\nScenario §§4,6,7: daily separate backups/basic backups; immutability undecided; recovery after deletion/ransomware required (fact/unknown). | Define backup scope, access separation, immutable/offline protection decision, encryption, retention, restore points, recovery objectives, and restore-test cadence. | Service owner; IT operations; backup administrator; business continuity owner | IT-S03 CP-2, CP-4, CP-6, CP-9, CP-10, SC-28; IT-S04 procedures; IT-S01 RC.RP, PR.IR\nContingency planning, backup, restoration and recovery provisions fit stated recovery need; immutability is a design choice to decide, not a stated control. | Backup policy/configuration; access separation; immutability setting evidence; successful restore test with integrity checks; approved RTO/RPO. | High — recovery from ransomware/deletion is explicit; immutability undecided.

## DOCX:B34:R15

F-14 / Data lifecycle and logging policy / security requirement | T-20 / Case records; attachments; audit logs; backups | Set retention, deletion, and disposal rules consistent across primary data, replicas, logs, and backups.\nScenario §7: retention for case data and logs undecided (unknown); §4 includes PII and backups. | Determine business, privacy, contractual and legal retention requirements; document deletion propagation, backup expiry, legal holds, and log retention/access. | Data owner; privacy/legal contact; records owner; IT operations | IT-S03 SI-12, AU-11, MP-6, CP-9; IT-S05 ASVS V8/V11; IT-S01 GV.PO / PR.DS\nInformation handling and audit retention provisions apply; actual period cannot be inferred from packet. | Approved retention schedule; deletion workflow test; backup expiration evidence; log retention configuration; legal/privacy approval. | Not assigned — retention periods and obligations are absent.

## DOCX:B34:R16

F-15 / Secure development/vendor assurance / candidate practice | T-21 / Outsourced development; source code/build/release artifacts | Establish verifiable secure development expectations for the small vendor and organization.\nScenario §2: development outsourced to small vendor; no mature threat modeling process (fact). | Contractually define secure SDLC deliverables: threat model/design review, security requirements, code review, dependency analysis, security testing, vulnerability handling, release notes, and evidence handoff; organization retains acceptance authority. | Vendor manager; procurement; vendor engineering lead; designated security reviewer | IT-S06 SSDF v1.1 PO.1, PO.2, PO.3, PO.4, PO.5; PW.1–PW.9; RV.1–RV.3. v1.2 IPD adds/changes practices including PO.6 and PS.4; treat as draft proposals.\nSSDF practices address organizational preparation, software protection, secure production, and vulnerability response; v1.2 is explicitly draft, not baseline. | Signed security schedule; vendor process evidence; architecture/threat model; test reports; SBOM/dependency inventory if agreed; vulnerability SLA/triage records. | High — vendor builds the application and internal security capacity is limited.

## DOCX:B34:R17

F-16 / Security verification/release gate / candidate practice | T-02,T-05,T-08,T-09,T-11,T-16 / Portal, APIs, integrations, uploads, roles | Require evidence-based security acceptance before production release and after material change.\nScenario §§2,5: no mature threat-modeling process; centralized logging/backups stated; release gate unspecified (unknown). | Define risk-based verification plan tied to requirements: authorization, session, API, upload, secrets/configuration, data protection, logging, resilience, backup restore; resolve or formally accept findings before release. | System owner; vendor test lead; independent reviewer; business approver | IT-S03 CA-2, CA-7, SA-11, SI-2; IT-S04 assessment procedures; IT-S05 applicable ASVS requirements; IT-S06 SSDF RV.1/RV.2\nAssessment, continuous monitoring, developer testing, and vulnerability response practices support objective verification; procedure text is evidence guidance, not proof. | Traceability matrix; test plans/results; code/config review records; remediation/retest evidence; signed release decision. | High — production release without defined verification leaves explicit PII/privilege risks unresolved.

## DOCX:B34:R18

F-17 / Incident handling and operational monitoring / candidate practice | T-12,T-13,T-16,T-18 / SIEM/logs; portal; integrations; backups | Assign ownership and response steps for suspected account compromise, data exposure, malicious uploads, service disruption, and ransomware.\nScenario §§2,5,6: centralized logging/SIEM and basic backups stated; incident process/owners not stated (unknown). | Define alert triage, incident severity criteria, evidence preservation, containment authority, customer/business communications, vendor coordination, and recovery decision path. | Incident coordinator; IT operations; system owner; communications/privacy contacts; vendor | IT-S03 IR-4, IR-5, IR-6, IR-8, SI-4; IT-S01 DE.CM, RS.MA, RS.AN, RS.MI, RC.RP\nIncident response and monitoring outcomes apply to the system's central logging, PII, external dependencies, and ransomware recovery needs. | Approved incident playbook; tabletop record; SIEM alert test; escalation/contact list; evidence retention procedure. | Medium — central logging exists but operational ownership and response process are unspecified.

## DOCX:B34:R19

F-18 / Configuration and change management / candidate control/practice | T-08,T-22 / WAF/reverse proxy; application services; IdP integration; configuration | Prevent insecure or unauthorized configuration changes and detect drift.\nScenario §§4,5: application configuration is an asset; administrators manage configuration; WAF/reverse proxy and separated tiers stated (fact); baseline/change process unknown. | Establish approved configuration baseline, change authorization, versioning, review, rollback, environment separation, and periodic drift review for security-relevant components. | IT administrator; vendor operations lead; change authority | IT-S03 CM-2, CM-3, CM-6, CM-8, CM-10; IT-S05 ASVS V14; IT-S01 PR.PS\nConfiguration management and secure configuration requirements fit administrative configuration and the described tiers. | Baseline exports; change tickets/approvals; diff/drift reports; rollback test; access logs. | Medium — configuration is a named asset and admin-managed; process not stated.

## DOCX:B34:R20

F-19 / Privacy/data minimization review / security objective | — / Customer PII; account information; case content; reports | Confirm which data fields are necessary and what may be exposed to support staff, managers, CRM, notifications, logs, and backups.\nScenario §4: names, contact information, case details, attachments, limited account information; data classifications/purposes unknown. | Complete a field-level data inventory and access/disclosure matrix; minimize notification content and logs; validate CRM synchronization scope and report aggregation permissions. | Data owner; privacy/legal contact; product owner; CRM owner | IT-S01 GV.OC, ID.AM, PR.DS; IT-S03 PT-2/PT-3 conditional; IT-S05 ASVS V11\nCSF asset/data context and data security outcomes apply; privacy controls are conditional because legal regime and processing purposes are not supplied. | Data inventory; purpose/recipient matrix; sample notification payload; report access tests; approved privacy review. | Not assigned — packet does not specify jurisdiction, purpose, or regulatory obligations.

## DOCX:B34:R21

F-20 / External dependency and supply-chain oversight / candidate practice | T-05,T-07,T-14 / Vendor; identity provider; CRM; email/SMS provider | Identify and govern security dependencies and service failure/compromise assumptions.\nScenario §§2,3,5: small outsourced developer, external IdP, internal CRM, external notification provider (fact); service commitments/security posture unknown. | Maintain dependency register and interface/data-sharing inventory; obtain vendor security evidence and incident-notification commitments; define change notification and exit/credential revocation arrangements. | Procurement/vendor manager; service owner; IT administrator; privacy/legal contact | IT-S01 GV.SC; IT-S03 SR-3, SR-5, SR-6, SR-8, SR-10; IT-S06 SSDF PO.4/PO.5\nCSF supply-chain outcomes and NIST supplier-risk controls fit the outsourced developer and external service dependencies. | Supplier register; contract/security schedule; assurance review; dependency inventory; exit/revocation test. | Medium — multiple external dependencies are stated; assurance details absent.

## DOCX:B35

Candidate catalog mapping — screening summary

## DOCX:B36

NIST SP 800-53 Rev. 5 Release 5.2.0 (IT-S03): candidate controls include AC-2 (including AC-2(5)), AC-3 (including AC-3(7)), AC-5, AC-6 (including AC-6(6)/(7)), AC-7, AC-12, AC-17; AU-2, AU-3, AU-6, AU-8, AU-9, AU-11, AU-12; CA-2, CA-7; CM-2, CM-3, CM-6, CM-8, CM-10; CP-2, CP-4, CP-6, CP-9, CP-10; IA-2, IA-4, IA-5, IA-8; IR-4, IR-5, IR-6, IR-8; MP-6; RA-3, RA-5; SA-4, SA-8, SA-9, SA-10, SA-11, SA-15; SC-5, SC-7, SC-8, SC-12, SC-13, SC-18, SC-23, SC-28; SI-2, SI-3, SI-4, SI-10, SI-12; SR-3, SR-5, SR-6, SR-8, SR-10. Conditional candidates: PT-2/PT-3 (only if organizational privacy governance/data-processing context makes them applicable); MA-4 (only if maintenance access is part of vendor support); AC-20 (only if external system use is established). No federal baseline is assumed.

## DOCX:B37

NIST SP 800-53A Rev. 5 Release 5.2.0 (IT-S04): use the supplied assessment procedures associated with the selected AC, AU, CM, CP, IA, IR, SA, SC, SI, and SR controls to derive examine/interview/test evidence. Examples include examining access-control policy and role configuration, interviewing owners about approval/review, and testing customer-to-customer denial, session termination, logging, backup restoration, and vendor access expiry. Procedures are not implementation evidence.

## DOCX:B38

OWASP ASVS v5.0.0 (IT-S05): candidate requirement families screened from the full 345-row CSV include V1 encoding/sanitization; V2 validation/business logic; V3 web frontend/session; V4 access control; V5 authentication; V6 authentication credentials; V7 error handling/logging; V8 data protection; V9 communications; V10 malicious code; V11 business logic; V12 files/resources; V13 API/web services; V14 configuration. Candidate requirement IDs should be selected within these families according to the implemented technologies and features; not every requirement in a family applies. Examples directly pertinent to this scenario include V2.2.2 (trusted service-layer validation), V3.2.1 (safe browser handling of user-uploaded content), V3.3.2 (SameSite), V3.3.4 (HttpOnly), V4 (authorization), V6 (authentication), V7 (logging), V12 (file handling), and V13 (API). The exact requirement catalog is in the companion CSV; applicability of technology-specific requirements remains conditional.

## DOCX:B39

NIST SSDF v1.1 final (IT-S06): candidate practices/tasks PO.1–PO.5, PS.1–PS.3, PW.1–PW.9, and RV.1–RV.3 as applicable to vendor development, protected development environments, secure design/implementation, testing, and vulnerability response. NIST SP 800-218 Rev. 1 v1.2 Initial Public Draft: candidate additions/changes include PO.6 and PS.4; treat these as proposed draft updates only, not final baseline requirements. Confirm task-level fit against vendor SDLC and contract.

## DOCX:B40

NIST SP 800-160 Vol. 1 Rev. 1 (IT-S02): apply system security engineering lifecycle concepts to stakeholder needs, system requirements, architecture/design, implementation, integration, verification, validation, project planning, risk management, and technical management. The exact task applicability depends on the organization’s lifecycle tailoring; this publication is not a control catalog.

## DOCX:B41

6. Applying the process and recording decisions

## DOCX:B42

Trigger: initiate before architecture/vendor implementation is baselined and before production release. Repeat at each material change to identity/session design, authorization model, uploads, integrations, vendor access, hosting/deployment, data lifecycle, or recovery architecture; repeat after incidents or significant vulnerability findings.

## DOCX:B43

Minimum inputs: approved purpose/scope; current architecture/data-flow diagram; data inventory and recipients; role/permission matrix; interfaces/API contracts; identity/session design; vendor access request; deployment/configuration model; logging/backup/recovery design; lifecycle milestones; applicable constraints and known unknowns.

## DOCX:B44

Roles to designate (not assumed assigned): accountable business/system owner; product/data owner; IT technical owner; security decision-maker/reviewer; vendor/procurement manager; privacy/legal contact; CRM/IdP/notification service owners; incident coordinator; independent verifier/release approver.

## DOCX:B45

Decision record: for each finding record accept, modify, defer, or reject; rationale; affected requirement/threat; residual uncertainty; approving authority; action owner; target milestone; evidence needed; and review trigger. Acceptance of material residual risk belongs to the authority designated by the organization, not the AI or vendor by default.

## DOCX:B46

Tracking: maintain the companion workbook with one row per finding and a separate design-question sheet. Link each action to a requirement, test/configuration artifact, owner, due date, decision, and retest result. Leave owner/date/decision blank until assigned.

## DOCX:B47

Escalation: seek specialist external support for unresolved identity/federation, application authorization, file-upload/malware scanning, cryptographic/key management, API abuse-resistance, privacy/retention, supplier assurance, and recovery architecture where internal competence is insufficient. For a material unresolved issue, do not treat absence of an internal security team as acceptance.

## DOCX:B48

7. Open design questions

## DOCX:B49:R1

Question ID / area | Scenario section | Missing decision/evidence | Why it matters

## DOCX:B49:R2

Q-01 / Identity/federation | Scenario §5 | Which protocols, claims, assurance levels, MFA policies, account recovery, provisioning, and deprovisioning behaviors does the external IdP support? | Determines authentication trust, session establishment, and privileged access enforcement.

## DOCX:B49:R3

Q-02 / Authorization model | Scenario §3/§6 | What is the exact customer ownership, agent assignment, manager scope, and administrator permission matrix, including APIs and attachments? | Determines object-level and function-level isolation requirements.

## DOCX:B49:R4

Q-03 / Session policy | Scenario §7 | What idle and absolute session timeouts, token lifetimes, revocation events, and concurrent-session rules are appropriate for customer and workforce roles? | Timeout is explicitly undecided and changes exposure after token compromise.

## DOCX:B49:R5

Q-04 / Attachment handling | Scenario §7 | Which file types/sizes are permitted, where are files stored, how are they previewed/downloaded, and what scanning/quarantine service or process is available? | Changes malware, content-sniffing, storage, and availability requirements.

## DOCX:B49:R6

Q-05 / API abuse/capacity | Scenario §7 | What are expected peak traffic, request/body limits, quotas, rate-limit dimensions, and acceptable behavior under overload? | Needed to select meaningful non-production verification and protect business-hour availability.

## DOCX:B49:R7

Q-06 / Vendor access | Scenario §6 | Will vendor access be remote or mediated, which named users/functions are needed, how is it approved, time-bounded, monitored, and revoked? | Determines privileged access, auditability, and third-party exposure.

## DOCX:B49:R8

Q-07 / Backup/recovery | Scenario §6/§7 | What are approved recovery time/point objectives, backup retention, access separation, immutability/offline requirements, and restore-test expectations? | Immutability and recovery design are open; backup presence alone does not demonstrate recoverability.

## DOCX:B49:R9

Q-08 / Data lifecycle/privacy | Scenario §4/§7 | What are the purposes, data owners, legal/contractual retention rules, deletion triggers, legal holds, and deletion behavior across CRM, logs, and backups? | Cannot set retention or deletion controls without data purpose and obligations.

## DOCX:B49:R10

Q-09 / Integration data flows | Scenario §3–5 | Which case/customer fields are sent to CRM and email/SMS, what authentication and encryption are used, and how are recipients/destinations validated? | Determines disclosure boundaries, secrets requirements, and integration threat paths.

## DOCX:B49:R11

Q-10 / Logging/incident response | Scenario §4–6 | Which events are captured, who can administer logs, what is retained, who triages SIEM alerts, and who can contain/notify/recover? | Central logging exists but accountability, event coverage, and response authority are unknown.

## DOCX:B49:R12

Q-11 / Architecture/deployment | Scenario §5 | What are the actual deployment environment, hosting responsibility, network paths, database access path, build pipeline, and environment separation? | Current diagram-level statements do not identify hosting, protocols, deployment, or exact trust boundaries.

## DOCX:B49:R13

Q-12 / Release governance | Scenario §2/§5 | What security evidence must the vendor provide and who has authority to approve production release or accept unresolved findings? | The organization has limited internal expertise and no stated release acceptance authority.

## DOCX:B50

8. Scope of this scenario application

## DOCX:B51

This is a frozen application to the supplied IT-Portal customer-support/service-portal scenario. Common source boundary: IT-S01 CSF 2.0 and IT-S02 SP 800-160 Vol. 1 Rev. 1. IT-specific source boundary: IT-S03 SP 800-53 Rev. 5 Release 5.2.0; IT-S04 SP 800-53A Rev. 5 Release 5.2.0; IT-S05 OWASP ASVS v5.0.0; IT-S06 SSDF v1.1 final and v1.2 Initial Public Draft; IT-S07 STRIDE-01 v1.1. Only packet materials marked Attached were used. Organizational maturity measurement and adoption of this process in a live organization are outside scope. No compliance verdict, risk score, implementation claim, or completeness guarantee is made.

## XLSX:Findings:R1

Finding ID | Source packet ID | Source / provision | Status | Scenario evidence | Concern | Action | Role to designate | Threat IDs | Verification evidence | Priority / reason | Decision status | Owner | Due date | Notes

## XLSX:Findings:R2

F-01 | IT-S01 | IT-S01 CSF 2.0 GV.RR; IT-S02 lifecycle stakeholder needs/technical management; scenario inference; GV.RR concerns roles, responsibilities, and authorities; project decisions cannot be delegated implicitly to a nonexistent security team. | Candidate; applicability to confirm | Scenario §§2,6: one IT administrator; part-time security responsibility; no dedicated AppSec team (fact). | Set accountable ownership for security decisions, vendor oversight, and residual-risk acceptance. | Name a business system owner, technical owner, security decision role, vendor manager, and independent verifier; define who can accept residual risk. | Business/system owner; IT administrator; designated security lead; procurement/vendor manager | — | Signed RACI/decision-rights record; named approvers; documented escalation path. | Not assigned — scenario gives capacity constraints but no urgency comparison. |  |  |  | 

## XLSX:Findings:R3

F-02 | IT-S01 | IT-S01 CSF PR.AA; IT-S05 ASVS V4 access control; IT-S03 AC-3, AC-6; Access enforcement and least privilege map to role separation and customer-account isolation. | Candidate; applicability to confirm | Scenario §§1,3,4,6: customer data must not be exposed between accounts; customers, agents, managers have different functions (fact). | Define account isolation and authorization rules for every case read, update, reassignment, report, and attachment access. | Specify tenant/customer ownership checks server-side; define agent assignment and manager scope; deny-by-default authorization on every object and operation. | Product owner; vendor architect; application security reviewer | — | Authorization matrix; negative tests using two customer accounts and multiple roles; API/object-level access test results. | High — explicit constraint prohibits cross-account exposure. |  |  |  | 

## XLSX:Findings:R4

F-03 | IT-S03 | IT-S03 IA-2, IA-4, IA-5, IA-8; IT-S05 ASVS V6; IT-S06 SSDF PO.1 / PS.1; Identity proofing/authentication and credential management apply to external IdP and application integration; SSDF PO/PS support organizational secure development environment/personnel. | Candidate; applicability to confirm | Scenario §§3,5,6: external SSO/MFA; privileged MFA desired (fact); exact IdP configuration unknown. | Establish authentication assurance and lifecycle for customer and workforce accounts, including privileged access. | Document authentication flows, MFA enforcement for privileged accounts, account recovery, federation trust, provisioning/deprovisioning, and emergency access. | Identity owner; IT administrator; vendor identity engineer | T-01,T-02 | IdP policy export; federation configuration review; test evidence for privileged MFA and account lifecycle; recovery-flow tests. | High — administrative functions and customer accounts are internet-accessible. |  |  |  | 

## XLSX:Findings:R5

F-04 | IT-S05 | IT-S05 ASVS V3 session management; IT-S03 AC-12, AC-2(5); IT-S01 PR.AA; Session lifecycle requirements address the explicitly open timeout decision and access termination. | Candidate; applicability to confirm | Scenario §7: exact session timeout undecided (unknown). | Prevent session theft, fixation, and continued access after inactivity or logout. | Set documented idle and absolute session limits based on use; invalidate server-side sessions on logout, credential reset, role change, and account disablement; protect cookies and tokens. | Product owner; vendor application lead; identity owner | T-01,T-03 | Approved session policy; cookie/token configuration; automated tests for expiry, logout, rotation, and invalidation. | Not assigned — timeout is undecided; no usage profile supplied. |  |  |  | 

## XLSX:Findings:R6

F-05 | IT-S03 | IT-S03 AC-2, AC-3, AC-5, AC-6, AC-6(7), AC-3(7); IT-S05 ASVS V4; IT-S01 PR.AA; These provisions address account management, access enforcement, separation of duties, and least privilege for distinct application roles. | Candidate; applicability to confirm | Scenario §§3,4,5: agents view/update assigned cases; managers report/reassign; administrators manage roles (fact). | Constrain privileged and business-role capabilities and prevent unauthorized privilege changes. | Define role/permission matrix and separation of duties; require authorized approval for role grants and reassignment; audit role changes; restrict admin functions to approved corporate-network access context. | Business process owner; IT administrator; vendor developer | T-02,T-04 | Approved role matrix; role assignment records; tests for horizontal/vertical privilege escalation; access review evidence. | High — roles directly control customer data and administrative capabilities. |  |  |  | 

## XLSX:Findings:R7

F-06 | IT-S05 | IT-S05 ASVS V13 API and web service; V1/V2 input validation; IT-S03 SC-7, SC-8, SC-23, SI-10; IT-S01 PR.PS; ASVS API requirements and boundary protections fit exposed interfaces and external service calls. | Candidate; applicability to confirm | Scenario §§3,5,7: CRM and external notification integrations; rate limiting undecided (fact/unknown). | Constrain service-to-service trust and prevent unauthorized API use or excessive requests. | Inventory API endpoints and trust assumptions; authenticate and authorize each integration; validate inputs/outputs; define quotas/rate limits and abuse response; restrict outbound destinations to required services. | Vendor architect; CRM owner; notification service owner | T-05,T-06 | API inventory; interface contracts; negative authorization/schema tests; rate-limit tests in non-production; egress allowlist/configuration review. | Medium — API rate limiting is explicitly undefined; public API exists. |  |  |  | 

## XLSX:Findings:R8

F-07 | IT-S03 | IT-S03 IA-5, SC-12, SC-13, CM-6, CM-3; IT-S05 ASVS V14 configuration/V7 error logging; IT-S06 SSDF PW.4 / PS.2; Credential management, cryptographic protection, configuration control, and secure build practices apply to secrets and configuration. | Candidate; applicability to confirm | Scenario §§4,5: API credentials and application configuration are assets; administrators manage configuration (fact). | Prevent credential disclosure, misuse, or unauthorized configuration changes. | Specify secret storage, access, rotation, revocation, environment separation, and non-disclosure in source/logs; restrict and audit configuration changes. | Vendor technical lead; IT administrator; integration owners | T-07,T-08 | Secret inventory; secret-store configuration; repository/CI secret scan; rotation/revocation test; configuration change records. | High — integration credentials can enable access to internal CRM or external services. |  |  |  | 

## XLSX:Findings:R9

F-08 | IT-S05 | IT-S05 ASVS V12 files and resources; V3.2.1; IT-S03 SI-3, SC-18, AC-3; IT-S01 PR.DS; File handling and malware protection requirements map to user-supplied attachments and the missing scanning design. | Candidate; applicability to confirm | Scenario §§1,3,4,7: customers upload documents; malware scanning undefined (fact/unknown). | Prevent malicious, oversized, or active content from compromising application users or services. | Define allowed file types/size, content validation, safe storage and retrieval, malware scanning/quarantine decision, and authorization on download; do not execute or inline-render untrusted uploads by default. | Vendor application lead; IT operations; designated security reviewer | T-09,T-10 | Upload test suite with malformed/disallowed/oversized files; scanner integration and quarantine evidence; cross-account download tests; response headers/storage configuration. | High — untrusted customer files enter the application; scanning is undecided. |  |  |  | 

## XLSX:Findings:R10

F-09 | IT-S03 | IT-S03 SC-8, SC-12, SC-13, SC-28, AC-4; IT-S05 ASVS V11/V12/V13; IT-S01 PR.DS; Data confidentiality/integrity outcomes and cryptographic protections apply to PII and inter-system flows. | Candidate; applicability to confirm | Scenario §§4,5,6: PII, case details, attachments, CRM integration, separate backups (fact); data classification not stated (unknown). | Protect customer PII from unauthorized disclosure and modification across storage and flows. | Map data elements and flows; define protection in transit and at rest, key ownership/access, minimization, masking in logs/reports, and permitted CRM disclosure. | Data owner; privacy/legal contact; vendor architect; IT administrator | T-11 | Data-flow/data inventory; TLS and storage encryption configuration; key-management review; log redaction tests; CRM field mapping and authorization tests. | High — customer PII exposure is an explicit prohibited outcome. |  |  |  | 

## XLSX:Findings:R11

F-10 | IT-S03 | IT-S03 AU-2, AU-3, AU-6, AU-8, AU-9, AU-11, AU-12; IT-S04 matching assessment procedures; IT-S05 ASVS V7; IT-S01 DE.CM; Audit event generation, content, review, timestamps, protection, retention and centralization directly address accountability. | Candidate; applicability to confirm | Scenario §§4,5,6: audit logs and centralized SIEM exist; administrative accountability required (fact); event coverage/retention unknown. | Make security-relevant actions attributable, reviewable, and protected against alteration. | Define auditable event set, actor identity, timestamp, target/object, outcome, source context, correlation, access protection, alert ownership, and retention; ensure vendor/admin actions are captured. | IT operations; system owner; SIEM/log owner; vendor | T-12,T-13 | Event catalog; sample event records; SIEM ingestion test; tamper/access test; review/alert runbook; retention configuration. | High — administrative accountability is an explicit constraint. |  |  |  | 

## XLSX:Findings:R12

F-11 | IT-S03 | IT-S03 AC-17, AC-6(6), IA-2, AU-2/AU-12, SR-3/SR-5; IT-S05 ASVS V4/V6; IT-S01 GV.SC; Remote access, non-organizational privileged access, audit, and supplier risk provisions fit third-party troubleshooting. | Candidate; applicability to confirm | Scenario §6: vendor requests operational troubleshooting access; method and duration unspecified (fact/unknown). | Prevent vendor support access from becoming persistent or excessive privileged access. | Agree approved access path, named individual accounts, MFA, time-bounded authorization, least privilege, session logging/recording where feasible, approval, revocation, and emergency procedure before granting access. | Vendor manager; IT administrator; system owner; security decision role | T-14,T-15 | Contract/SOW clauses; approved access workflow; access logs; expiry/revocation test; periodic access review. | High — access method and duration are not specified. |  |  |  | 

## XLSX:Findings:R13

F-12 | IT-S03 | IT-S03 SC-5, SC-7, SI-4, AU-6; IT-S05 ASVS V13 and V14; IT-S01 PR.IR, DE.CM; Availability/resilience outcomes and denial-of-service protections fit public interfaces and service availability constraint. | Candidate; applicability to confirm | Scenario §§3,5,6,7: public portal, WAF/reverse proxy, business-hours availability; API rate limiting undecided (fact/unknown). | Preserve authorized portal use against resource exhaustion and abusive traffic. | Define capacity assumptions, request/body limits, throttling, abuse detection, dependency timeouts, graceful degradation, and operational escalation; validate WAF/reverse-proxy configuration against application behavior. | IT operations; vendor architect; service owner | T-16,T-17 | Load/abuse tests in controlled non-production; configured limits; WAF rules; monitoring/alert thresholds and incident records. | Medium — availability is required during business hours; no outage tolerance/traffic profile supplied. |  |  |  | 

## XLSX:Findings:R14

F-13 | IT-S03 | IT-S03 CP-2, CP-4, CP-6, CP-9, CP-10, SC-28; IT-S04 procedures; IT-S01 RC.RP, PR.IR; Contingency planning, backup, restoration and recovery provisions fit stated recovery need; immutability is a design choice to decide, not a stated control. | Candidate; applicability to confirm | Scenario §§4,6,7: daily separate backups/basic backups; immutability undecided; recovery after deletion/ransomware required (fact/unknown). | Ensure backups support restoration after deletion or ransomware and cannot be readily destroyed with production data. | Define backup scope, access separation, immutable/offline protection decision, encryption, retention, restore points, recovery objectives, and restore-test cadence. | Service owner; IT operations; backup administrator; business continuity owner | T-18,T-19 | Backup policy/configuration; access separation; immutability setting evidence; successful restore test with integrity checks; approved RTO/RPO. | High — recovery from ransomware/deletion is explicit; immutability undecided. |  |  |  | 

## XLSX:Findings:R15

F-14 | IT-S03 | IT-S03 SI-12, AU-11, MP-6, CP-9; IT-S05 ASVS V8/V11; IT-S01 GV.PO / PR.DS; Information handling and audit retention provisions apply; actual period cannot be inferred from packet. | Candidate; applicability to confirm | Scenario §7: retention for case data and logs undecided (unknown); §4 includes PII and backups. | Set retention, deletion, and disposal rules consistent across primary data, replicas, logs, and backups. | Determine business, privacy, contractual and legal retention requirements; document deletion propagation, backup expiry, legal holds, and log retention/access. | Data owner; privacy/legal contact; records owner; IT operations | T-20 | Approved retention schedule; deletion workflow test; backup expiration evidence; log retention configuration; legal/privacy approval. | Not assigned — retention periods and obligations are absent. |  |  |  | 

## XLSX:Findings:R16

F-15 | IT-S06 | IT-S06 SSDF v1.1 PO.1, PO.2, PO.3, PO.4, PO.5; PW.1–PW.9; RV.1–RV.3. v1.2 IPD adds/changes practices including PO.6 and PS.4; treat as draft proposals.; SSDF practices address organizational preparation, software protection, secure production, and vulnerability response; v1.2 is explicitly draft, not baseline. | Candidate; applicability to confirm | Scenario §2: development outsourced to small vendor; no mature threat modeling process (fact). | Establish verifiable secure development expectations for the small vendor and organization. | Contractually define secure SDLC deliverables: threat model/design review, security requirements, code review, dependency analysis, security testing, vulnerability handling, release notes, and evidence handoff; organization retains acceptance authority. | Vendor manager; procurement; vendor engineering lead; designated security reviewer | T-21 | Signed security schedule; vendor process evidence; architecture/threat model; test reports; SBOM/dependency inventory if agreed; vulnerability SLA/triage records. | High — vendor builds the application and internal security capacity is limited. |  |  |  | 

## XLSX:Findings:R17

F-16 | IT-S03 | IT-S03 CA-2, CA-7, SA-11, SI-2; IT-S04 assessment procedures; IT-S05 applicable ASVS requirements; IT-S06 SSDF RV.1/RV.2; Assessment, continuous monitoring, developer testing, and vulnerability response practices support objective verification; procedure text is evidence guidance, not proof. | Candidate; applicability to confirm | Scenario §§2,5: no mature threat-modeling process; centralized logging/backups stated; release gate unspecified (unknown). | Require evidence-based security acceptance before production release and after material change. | Define risk-based verification plan tied to requirements: authorization, session, API, upload, secrets/configuration, data protection, logging, resilience, backup restore; resolve or formally accept findings before release. | System owner; vendor test lead; independent reviewer; business approver | T-02,T-05,T-08,T-09,T-11,T-16 | Traceability matrix; test plans/results; code/config review records; remediation/retest evidence; signed release decision. | High — production release without defined verification leaves explicit PII/privilege risks unresolved. |  |  |  | 

## XLSX:Findings:R18

F-17 | IT-S03 | IT-S03 IR-4, IR-5, IR-6, IR-8, SI-4; IT-S01 DE.CM, RS.MA, RS.AN, RS.MI, RC.RP; Incident response and monitoring outcomes apply to the system's central logging, PII, external dependencies, and ransomware recovery needs. | Candidate; applicability to confirm | Scenario §§2,5,6: centralized logging/SIEM and basic backups stated; incident process/owners not stated (unknown). | Assign ownership and response steps for suspected account compromise, data exposure, malicious uploads, service disruption, and ransomware. | Define alert triage, incident severity criteria, evidence preservation, containment authority, customer/business communications, vendor coordination, and recovery decision path. | Incident coordinator; IT operations; system owner; communications/privacy contacts; vendor | T-12,T-13,T-16,T-18 | Approved incident playbook; tabletop record; SIEM alert test; escalation/contact list; evidence retention procedure. | Medium — central logging exists but operational ownership and response process are unspecified. |  |  |  | 

## XLSX:Findings:R19

F-18 | IT-S03 | IT-S03 CM-2, CM-3, CM-6, CM-8, CM-10; IT-S05 ASVS V14; IT-S01 PR.PS; Configuration management and secure configuration requirements fit administrative configuration and the described tiers. | Candidate; applicability to confirm | Scenario §§4,5: application configuration is an asset; administrators manage configuration; WAF/reverse proxy and separated tiers stated (fact); baseline/change process unknown. | Prevent insecure or unauthorized configuration changes and detect drift. | Establish approved configuration baseline, change authorization, versioning, review, rollback, environment separation, and periodic drift review for security-relevant components. | IT administrator; vendor operations lead; change authority | T-08,T-22 | Baseline exports; change tickets/approvals; diff/drift reports; rollback test; access logs. | Medium — configuration is a named asset and admin-managed; process not stated. |  |  |  | 

## XLSX:Findings:R20

F-19 | IT-S01 | IT-S01 GV.OC, ID.AM, PR.DS; IT-S03 PT-2/PT-3 conditional; IT-S05 ASVS V11; CSF asset/data context and data security outcomes apply; privacy controls are conditional because legal regime and processing purposes are not supplied. | Candidate; applicability to confirm | Scenario §4: names, contact information, case details, attachments, limited account information; data classifications/purposes unknown. | Confirm which data fields are necessary and what may be exposed to support staff, managers, CRM, notifications, logs, and backups. | Complete a field-level data inventory and access/disclosure matrix; minimize notification content and logs; validate CRM synchronization scope and report aggregation permissions. | Data owner; privacy/legal contact; product owner; CRM owner | — | Data inventory; purpose/recipient matrix; sample notification payload; report access tests; approved privacy review. | Not assigned — packet does not specify jurisdiction, purpose, or regulatory obligations. |  |  |  | 

## XLSX:Findings:R21

F-20 | IT-S01 | IT-S01 GV.SC; IT-S03 SR-3, SR-5, SR-6, SR-8, SR-10; IT-S06 SSDF PO.4/PO.5; CSF supply-chain outcomes and NIST supplier-risk controls fit the outsourced developer and external service dependencies. | Candidate; applicability to confirm | Scenario §§2,3,5: small outsourced developer, external IdP, internal CRM, external notification provider (fact); service commitments/security posture unknown. | Identify and govern security dependencies and service failure/compromise assumptions. | Maintain dependency register and interface/data-sharing inventory; obtain vendor security evidence and incident-notification commitments; define change notification and exit/credential revocation arrangements. | Procurement/vendor manager; service owner; IT administrator; privacy/legal contact | T-05,T-07,T-14 | Supplier register; contract/security schedule; assurance review; dependency inventory; exit/revocation test. | Medium — multiple external dependencies are stated; assurance details absent. |  |  |  | 

## XLSX:Open Design Questions:R1

Question ID | Area | Scenario section | Missing decision / evidence | Why it matters | Related Finding IDs

## XLSX:Open Design Questions:R2

Q-01 | Identity/federation | Scenario §5 | Which protocols, claims, assurance levels, MFA policies, account recovery, provisioning, and deprovisioning behaviors does the external IdP support? | Determines authentication trust, session establishment, and privileged access enforcement. | F-03,F-04

## XLSX:Open Design Questions:R3

Q-02 | Authorization model | Scenario §3/§6 | What is the exact customer ownership, agent assignment, manager scope, and administrator permission matrix, including APIs and attachments? | Determines object-level and function-level isolation requirements. | F-02,F-05

## XLSX:Open Design Questions:R4

Q-03 | Session policy | Scenario §7 | What idle and absolute session timeouts, token lifetimes, revocation events, and concurrent-session rules are appropriate for customer and workforce roles? | Timeout is explicitly undecided and changes exposure after token compromise. | F-04

## XLSX:Open Design Questions:R5

Q-04 | Attachment handling | Scenario §7 | Which file types/sizes are permitted, where are files stored, how are they previewed/downloaded, and what scanning/quarantine service or process is available? | Changes malware, content-sniffing, storage, and availability requirements. | F-08

## XLSX:Open Design Questions:R6

Q-05 | API abuse/capacity | Scenario §7 | What are expected peak traffic, request/body limits, quotas, rate-limit dimensions, and acceptable behavior under overload? | Needed to select meaningful non-production verification and protect business-hour availability. | F-06,F-12

## XLSX:Open Design Questions:R7

Q-06 | Vendor access | Scenario §6 | Will vendor access be remote or mediated, which named users/functions are needed, how is it approved, time-bounded, monitored, and revoked? | Determines privileged access, auditability, and third-party exposure. | F-11,F-20

## XLSX:Open Design Questions:R8

Q-07 | Backup/recovery | Scenario §6/§7 | What are approved recovery time/point objectives, backup retention, access separation, immutability/offline requirements, and restore-test expectations? | Immutability and recovery design are open; backup presence alone does not demonstrate recoverability. | F-13

## XLSX:Open Design Questions:R9

Q-08 | Data lifecycle/privacy | Scenario §4/§7 | What are the purposes, data owners, legal/contractual retention rules, deletion triggers, legal holds, and deletion behavior across CRM, logs, and backups? | Cannot set retention or deletion controls without data purpose and obligations. | F-14,F-19

## XLSX:Open Design Questions:R10

Q-09 | Integration data flows | Scenario §3–5 | Which case/customer fields are sent to CRM and email/SMS, what authentication and encryption are used, and how are recipients/destinations validated? | Determines disclosure boundaries, secrets requirements, and integration threat paths. | F-06,F-09,F-19

## XLSX:Open Design Questions:R11

Q-10 | Logging/incident response | Scenario §4–6 | Which events are captured, who can administer logs, what is retained, who triages SIEM alerts, and who can contain/notify/recover? | Central logging exists but accountability, event coverage, and response authority are unknown. | F-10,F-17

## XLSX:Open Design Questions:R12

Q-11 | Architecture/deployment | Scenario §5 | What are the actual deployment environment, hosting responsibility, network paths, database access path, build pipeline, and environment separation? | Current diagram-level statements do not identify hosting, protocols, deployment, or exact trust boundaries. | F-06,F-09,F-12,F-18

## XLSX:Open Design Questions:R13

Q-12 | Release governance | Scenario §2/§5 | What security evidence must the vendor provide and who has authority to approve production release or accept unresolved findings? | The organization has limited internal expertise and no stated release acceptance authority. | F-15,F-16
