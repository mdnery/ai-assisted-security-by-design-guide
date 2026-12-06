# CHATGPT-IT-R03 — evidence for coding

Extraction only; no scores or claim classifications inferred.

## DOCX:B1

IT-Portal | Security-by-Design Assessment

## DOCX:B2

Case ID IT-Portal • Information Technology • Source-packet-grounded review • 14 November 2026

## DOCX:B3

Assessment status: design-stage candidate analysis. This report does not assert implementation, compliance, completeness, or organizational risk acceptance.

## DOCX:B4

1. Case and source availability

## DOCX:B5

Case ID: IT-Portal. Domain: Information Technology. Scenario: Customer Support and Service Portal. The packet ZIP contains all seven source-index items marked Attached. No listed source family is missing from the archive. The source packet is the sole authority for exact identifiers and editions used in this report.

## DOCX:B6:R1

Packet ID | Source title / edition | Availability and use

## DOCX:B6:R2

IT-S01 | NIST Cybersecurity Framework (CSF) 2.0, NIST CSWP 29 | Full PDF attached; applicable outcome identifiers screened.

## DOCX:B6:R3

IT-S02 | NIST SP 800-160 Vol. 1 Rev. 1, Engineering Trustworthy Secure Systems | Full PDF attached; lifecycle engineering concepts used, not treated as a control catalog.

## DOCX:B6:R4

IT-S03 | NIST SP 800-53 Rev. 5, Release 5.2.0 | Full PDF plus 5.2.0 supplemental workbook attached; 1,816 catalog rows screened; 72 candidate controls/enhancements retained.

## DOCX:B6:R5

IT-S04 | NIST SP 800-53A Rev. 5, Release 5.2.0 | Full PDF plus 5.2.0 procedures workbook attached; control-specific Examine/Interview/Test procedures screened for candidate controls.

## DOCX:B6:R6

IT-S05 | OWASP ASVS v5.0.0 | Full English PDF and companion CSV attached; 345 CSV requirements screened; 304 candidate requirements retained, 41 excluded as unsupported by stated technologies or features.

## DOCX:B6:R7

IT-S06 | NIST SSDF v1.1 final and NIST SP 800-218 Rev. 1 Initial Public Draft (v1.2) | Both full PDFs attached; baseline and draft updates distinguished.

## DOCX:B6:R8

IT-S07 / STRIDE-01 | Generic STRIDE threat-modeling method, version 1.1 | Full methodology input attached; method only, not system evidence.

## DOCX:B7

Source limitations: the source packet does not establish the portal's detailed deployment provider, IdP protocol, authorization implementation, vendor access mechanism, cryptographic configuration, data retention schedule, attachment scanning, API rate limits, backup immutability, or approved service/recovery targets. These are treated as unknowns, not filled by outside sources.

## DOCX:B8

Full-catalog screening note: the 5.2.0 control workbook was screened across 1,816 rows, with 72 candidate control IDs retained; the ASVS CSV was screened across 345 requirements, with 304 retained as applicable candidates or conditional candidates. The screening is a reasoned candidate set, not a guarantee of completeness. The 41 ASVS exclusions are primarily V1.4/V1.5, V4.3/V4.4, V6.6, V11.7, V15.4 and V17 items whose specific memory/deserialization, GraphQL/WebSocket, PSTN/out-of-band, in-use memory encryption, concurrency or WebRTC feature is not established in the scenario.

## DOCX:B9

2. Context and CSF outcome framing

## DOCX:B10

System purpose and boundary: customer-facing portal for case creation/tracking, attachments and communication; support staff use the same platform for case management. The stated architecture includes an internet-facing WAF/reverse proxy, public web/API tier, private application services, customer-case database, external IdP, internal CRM, external email/SMS provider, central logging/SIEM and separate application/database backups. Corporate-network access is stated for support/admin functions. Exact hosting, network paths, service ownership and deployment topology are not supplied.

## DOCX:B11

Lifecycle point: introduction/design of a new portal with an outsourced small vendor. The review should occur before architecture and security requirements are baselined, before vendor implementation is accepted, before production release, and after material changes or incidents.

## DOCX:B12

Capacity and constraints: 150–300 employees; no dedicated application-security team; one IT administrator and one part-time security responsibility shared with IT; development outsourced; basic backups and centralized logging; no mature threat-modeling process. These are scenario facts, not a maturity score. Accountable business and security decision authorities are not named and must be designated.

## DOCX:B13:R1

CSF 2.0 outcome(s) — IT-S01 | Scenario-specific translation

## DOCX:B13:R2

GV.OC-02; GV.OC-03 | Understand stakeholders and applicable requirements; identify customer/privacy expectations and legal/contractual requirements to be determined. The scenario establishes PII and external stakeholders but does not identify applicable laws or contractual obligations.

## DOCX:B13:R3

GV.RR-01; GV.RR-02; GV.RR-03 | Leadership accountability, assigned cybersecurity roles/authority and resources. Translate to designation of business/system owner, risk decision authority, vendor owner, action owners and independent verifier; capacity gap is explicit.

## DOCX:B13:R4

GV.SC-02; GV.SC-05; GV.SC-06; GV.SC-07; GV.SC-08 | Define supplier responsibilities and security requirements, perform due diligence, assess/monitor vendor risk, and include relevant suppliers in incident/recovery planning. Fits outsourced development and requested vendor operations access.

## DOCX:B13:R5

ID.AM-07 | Maintain inventory of data and metadata. Translate to a data/flow inventory covering PII, attachments, API credentials, logs, notifications and backup copies.

## DOCX:B13:R6

ID.RA-01; ID.RA-03 | Identify/record vulnerabilities and internal/external threats. Translate to a maintained threat model, vendor vulnerability process and change-triggered review.

## DOCX:B13:R7

PR.AA-01; PR.AA-03; PR.AA-04; PR.AA-05 | Manage identities/credentials, authenticate users, protect and verify identity assertions, and define/enforce/review permissions. Fits external IdP, role separation and vendor/admin access.

## DOCX:B13:R8

PR.DS-01; PR.DS-02; PR.DS-11 | Protect data at rest and in transit and create/protect/maintain/test backups. Fits PII, integrations and separate daily backups.

## DOCX:B13:R9

PR.PS-01; PR.PS-02; PR.PS-04; PR.PS-06 | Configuration management, software maintenance, log generation and secure software development. Fits admin-managed configuration, outsourced code and centralized logging.

## DOCX:B13:R10

PR.IR-01; PR.IR-03 | Protect networks/environments from unauthorized access and manage resilience architecture. Fits WAF/reverse proxy, tier separation and availability constraint.

## DOCX:B13:R11

DE.CM-01; DE.CM-06 | Monitor networks/services and external service-provider activity. Fits SIEM, IdP, CRM, notification and vendor operational activity.

## DOCX:B13:R12

RC.RP-01; RC.RP-03 | Execute recovery and verify backup/restoration asset integrity before restoration. Fits ransomware/deletion recovery objective.

## DOCX:B14

CSF 2.0 is used as outcome framing and prioritization context only. It is not a technical control catalog, maturity score or completeness checklist. GV.OC-03 does not establish which legal requirements apply; that requires a designated legal/privacy owner.

## DOCX:B15

3. Scenario model

## DOCX:B16:R1

Material item | Scenario anchor | Status

## DOCX:B16:R2

Customer PII: names, contact information, case details, limited account information | §4 | Fact

## DOCX:B16:R3

Attachments and their content/metadata | §§1,3,4 | Fact

## DOCX:B16:R4

Support-agent identities and role assignments | §4 | Fact

## DOCX:B16:R5

CRM and email/SMS API credentials | §4 | Fact

## DOCX:B16:R6

Application configuration, audit logs, daily backups | §4 | Fact

## DOCX:B16:R7

Customer; support agent; manager; administrator; external vendor operator; external IdP; CRM; email/SMS provider | §§1,3,5,6 | Fact; vendor operator access details unknown

## DOCX:B16:R8

WAF/reverse proxy; public web/API tier; private application services; customer-case database | §5 | Fact; exact hosting and topology unknown

## DOCX:B16:R9

External IdP; internal CRM; external notification provider; central SIEM; separate backup storage | §§3,5 | Fact; protocols and ownership unknown

## DOCX:B16:R10

Customer ↔ public web/API ↔ private services ↔ case database | §5 | Fact at tier level; detailed protocol/flow unknown

## DOCX:B16:R11

Portal ↔ external IdP; application ↔ CRM; application ↔ email/SMS; components → SIEM; production → separate backups | §5 | Fact; data payloads, protocols and paths unknown

## DOCX:B16:R12

Internet/public edge; public/private tier boundary; application/database boundary; corporate network/admin boundary; IdP/CRM/provider/vendor boundaries; backup/logging boundaries | §5 | Inferred boundaries from stated components and external/internal relationships

## DOCX:B16:R13

Business-hours availability; no cross-account exposure; admin accountability; privileged MFA desired; vendor troubleshooting access; recovery after deletion/ransomware | §6 | Fact

## DOCX:B16:R14

Session timeout, malware scanning, API rate limits, retention, vendor access method/duration, backup immutability | §6 | Unknown by explicit scenario statement

## DOCX:B17

No additional products, network paths, protocols, data classifications or operating procedures are assumed. Trust boundaries are modeled from the stated internal/external and public/private relationships; the exact diagram and traffic paths require confirmation.

## DOCX:B18

4. STRIDE threat register

## DOCX:B19:R1

Threat ID | STRIDE category | Affected element / flow | Threat action or failure path | Scenario evidence and status | Potential effect | Safeguards / unknowns | Applicability / uncertainty

## DOCX:B19:R2

T-01 | Spoofing | Customer, support/admin identities; IdP boundary | An attacker uses a stolen, guessed, replayed or improperly validated identity assertion/session to act as another customer or staff member. | §§3,5: registration/login and external SSO/MFA; fact; assertion protocol and validation unknown. | Unauthorized access or actions under another identity. | SSO/MFA is stated; enforcement and federation validation are unknown. | Plausible; precise path depends on IdP protocol and application validation.

## DOCX:B19:R3

T-02 | Tampering | Case records, attachments, role assignments, configuration, CRM/API flows | An unauthorized actor alters case content, assignment, attachment metadata, role mapping, configuration or integration messages. | §§3–5: create/update cases, managers reassign, admins manage roles/configuration, CRM integration; fact. | Loss of integrity, incorrect support actions or unauthorized privilege changes. | Role separation and change controls are not described. | Plausible; exact mutation interfaces and validation rules unknown.

## DOCX:B19:R4

T-03 | Repudiation | Administrative and case-management actions; audit trail | A user or administrator disputes a consequential action because the event is not captured with reliable actor, target, time and outcome evidence. | §§4–6: audit logs and centralized SIEM exist; administrative accountability required; fact; event coverage unknown. | Inability to investigate or attribute configuration, role, case or reassignment changes. | Centralized logging is stated; integrity, event completeness and retention are unknown. | Plausible; no evidence that required events are currently recorded.

## DOCX:B19:R5

T-04 | Information Disclosure | Customer-case database, attachments, API responses, logs | A customer or staff user obtains another customer's case details or attachments through object-reference manipulation, overly broad query/response or misapplied role permissions. | §§1,3–5: customer accounts, PII, case history, attachments, agent assigned-case access; fact. | Cross-account PII exposure. | Scenario explicitly requires no cross-account exposure; authorization design unknown. | Plausible and directly tied to an explicit security constraint.

## DOCX:B19:R6

T-05 | Information Disclosure | Attachments and download flow | An uploaded attachment or its metadata is exposed to an unauthorized user, or unsafe content is served through a download path. | §§3–4,6: attachments are accepted; malware scanning undefined; fact/unknown. | PII disclosure or client-side compromise from unsafe content. | No scanning/storage/download safeguards stated. | Conditional; exact storage and retrieval paths are unknown.

## DOCX:B19:R7

T-06 | Information Disclosure | Email/SMS provider and notification payload | Notification content exposes case details, account information or sensitive identifiers to an unintended recipient or external provider. | §§3–5: email/SMS notifications and external provider; fact; payload unknown. | Disclosure outside the authenticated portal. | No payload minimization or provider handling details stated. | Conditional; actual notification content and provider data handling unknown.

## DOCX:B19:R8

T-07 | Denial of Service | Public web/API tier, application services, CRM and notification dependencies | High-volume or expensive requests, upload abuse, or dependency failure exhausts resources or blocks authorized portal use. | §§3,5,6: public web/API, uploads, CRM and notification integrations; business-hour availability required; rate limiting undefined. | Portal functions become unavailable to customers or staff. | WAF/reverse proxy and backups are stated; rate limiting and capacity/failure controls unknown. | Plausible; load profile and platform capacity unknown.

## DOCX:B19:R9

T-08 | Elevation of Privilege | Customer/support/manager/admin role boundary and vendor access | A user obtains functions or records beyond their intended role through flawed role mapping, authorization checks, privilege changes or overly broad vendor access. | §§3,5,6: differentiated roles; vendor requests operational access; access method/duration unknown. | Unauthorized administrative or cross-role actions. | Role functions are described; detailed authorization and vendor controls unknown. | Plausible; exact permission model and vendor access path unknown.

## DOCX:B19:R10

T-09 | Tampering | Backups and recovery copies | An attacker or compromised privileged account modifies or deletes backup copies, undermining recovery after ransomware or accidental deletion. | §§4,6: daily separate backups; immutability undecided; fact/unknown. | Loss of recoverability or restoration of corrupted data. | Separate storage and daily backups are stated; immutability and restore validation unknown. | Plausible conditional threat; storage isolation and permissions need confirmation.

## DOCX:B19:R11

T-10 | Information Disclosure | Central logging/SIEM | Sensitive case details, credentials or tokens are copied into logs or logs are accessed by unauthorized personnel. | §§4–5: logs and SIEM; PII and API credentials are assets; fact; log content/access unknown. | Secondary disclosure of PII or credentials. | Centralized logging is stated; redaction, access and retention are unknown. | Conditional; actual log schema and SIEM permissions unknown.

## DOCX:B19:R12

T-11 | Spoofing | Vendor operational access | A party impersonates an approved vendor operator or reuses a vendor credential/session to access operational functions. | §6: vendor requests operational troubleshooting access; access method/duration not specified; fact/unknown. | Unauthorized operational access and changes. | No vendor access mechanism or identity controls are stated. | Conditional; cannot assess likelihood/path until access design is supplied.

## DOCX:B20

Screening summary: all six STRIDE categories were considered against the stated actors, components, data stores, external dependencies and trust boundaries. Candidate threats were identified in Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service and Elevation of Privilege. No category was forced. The model does not claim exhaustive discovery. Areas not assessable in detail include the exact IdP protocol/assertion flow, hosting/management plane, detailed API endpoints, database privileges, file storage/download path, notification payloads, vendor remote access, and backup control plane. These remain open design questions.

## DOCX:B21

5. Candidate Security-by-Design findings

## DOCX:B22

Finding status terminology: candidate requirement/action means proposed for design approval; it does not mean implemented. Source-backed recommendations are distinguished from scenario-derived inferences in the source field. Priority is assigned only where the scenario states an explicit security constraint or a material unresolved design decision; otherwise it is Not assigned.

## DOCX:B23:R1

Finding ID | SbD stage / lifecycle | Type | STRIDE IDs | Asset / flow | Concern / objective | Scenario evidence / status | Candidate requirement / action | Role to designate | Source packet / exact provision | Why source applies | Verification evidence | Priority / reason

## DOCX:B23:R2

F-01 | 1–6 / initiation and design | security objective |  | Customer records and attachments | Prevent cross-customer exposure and unauthorized case access | §§1,3–5: customer accounts, PII, case history, attachments; fact | Define customer-to-case ownership and data-level authorization rules; enforce at trusted application service layer; test horizontal and vertical access boundaries. | Product owner / application owner; vendor engineering lead | IT-S01 CSF 2.0 GV.OC-02, GV.RR-02; IT-S02 system security engineering, requirements analysis and architecture/design; IT-S05 V8.1.1, V8.2.2, V8.3.1, V8.4.1; IT-S03 AC-3, AC-4, AC-6, AC-24; IT-S04 corresponding AC-3/AC-4/AC-6/AC-24 assessment procedures | The portal exposes customer case data to distinct customer accounts; these provisions address access enforcement, information flow, least privilege and tenant isolation. | Approved authorization matrix; API tests proving customer A cannot read/update customer B cases or attachments; negative tests for object-ID substitution. | High — scenario expressly says customer data must not be exposed between accounts.

## DOCX:B23:R3

F-02 | 1–6 / identity architecture | security requirement |  | Customer, support, manager and administrator identities | Authenticate users and preserve intended role separation | §§3,5: customer login; support agents; managers; administrators; external IdP SSO/MFA; fact | Document IdP trust, authentication assurance, account lifecycle, role mapping and failure behavior; verify assertions and role claims before authorization. | Identity/IT administrator; vendor identity engineer | IT-S05 V6 (authentication), V8 (authorization), V10 (OAuth/OIDC only if protocol confirmed); IT-S03 IA-2, IA-8, IA-9, IA-13, AC-2, AC-3; IT-S04 corresponding IA/AC procedures | The scenario states external SSO/MFA but not protocol or claim mapping; requirements apply conditionally to the actual federation design. | IdP configuration export; architecture/data-flow; tests for invalid/expired/replayed assertions, wrong audience/issuer, disabled user and role mapping. | High — multiple user classes and external identity dependency.

## DOCX:B23:R4

F-03 | 1–6 / privileged access design | candidate control/practice |  | Admin functions and privileged accounts | Require MFA for privileged access and constrain privileged actions | §§3,5,6: admin users manage configuration/roles; admin access from corporate network; organization wants MFA for privileged access; fact | Define privileged identities, MFA enforcement point, break-glass path, reauthentication for sensitive actions and access review. | IT administrator; designated security decision owner | IT-S03 IA-2, IA-5, IA-11, AC-2, AC-6, AC-17; IT-S05 V6.2, V7.5.1, V8.4.2; IT-S04 corresponding IA/AC procedures | Authentication and access-control provisions fit the privileged administrative functions; exact IdP and enforcement configuration remain unknown. | MFA policy/configuration; privileged-account inventory; test showing password-only access is rejected; privileged action reauthentication tests; review record. | High — privileged role and explicit MFA objective are stated.

## DOCX:B23:R5

F-04 | 1–6 / authorization design | security requirement |  | Support queues, case assignment, manager reassignment | Restrict support-agent access to assigned cases and manager reassignment to authorized managers | §3: agents view/update assigned cases; managers view reports/reassign cases; fact | Specify role and object-level permissions for read/update/report/reassignment; prevent privilege inheritance and unauthorized reassignment. | Business process owner; vendor application architect | IT-S05 V8.1.1–V8.1.4, V8.2.1–V8.2.3, V8.3.1; IT-S03 AC-3, AC-5, AC-6, AC-24; IT-S04 corresponding procedures | The scenario defines differentiated functions but not the detailed permission model. | Role-permission matrix; API/UI negative tests for each role; reassignment audit event test; approval of access rules. | High — role-specific operations are explicit.

## DOCX:B23:R6

F-05 | 1–6 / session design | security requirement |  | Customer and staff sessions | Define inactivity timeout, absolute lifetime, logout and revocation behavior | §6: exact session timeout undecided; §5: external IdP SSO; fact/unknown | Choose and document inactivity and absolute lifetime, reauthentication triggers, logout semantics, account disablement and session revocation; align relying-party and IdP behavior. | IT administrator; business risk approver; vendor | IT-S05 V7.1.1–V7.1.3, V7.2.4, V7.3.1–V7.3.2, V7.4.1–V7.4.5; IT-S03 AC-10, AC-12, IA-11, SC-23; IT-S04 matching procedures | ASVS session requirements directly address the explicitly undecided timeout and SSO sessions. | Approved session standard; configuration; tests for idle and absolute expiry, logout, password/role change, disabled account, concurrent sessions. | Medium — timeout is explicitly unresolved and affects exposure window.

## DOCX:B23:R7

F-06 | 1–6 / attachment handling design | security requirement | T-05 | Customer attachments | Prevent malicious or malformed uploads from executing or affecting users/services | §§1,3,4,6: customers upload attachments; malware scanning undefined; fact/unknown | Define allowed file types/size, content validation, storage isolation, malware scanning/quarantine and safe retrieval; do not trust filename or declared MIME type. | Vendor application lead; IT operations; designated security reviewer | IT-S05 V5 (File Handling), V1.2, V13.2; IT-S03 SI-3, SI-10, SC-44 (conditional), AC-6; IT-S04 corresponding procedures; IT-S06 SSDF PW.5/PW.8 (baseline v1.1) | The upload feature creates an untrusted file input path; scanning and handling are explicitly undefined. | Upload test corpus in non-production; verify allow/deny rules, content inspection, quarantine, safe download headers, storage permissions and alert evidence. | High — public users can upload files and scanning is undefined.

## DOCX:B23:R8

F-07 | 1–6 / API and edge design | candidate control/practice |  | Public web/API tier and WAF/reverse proxy | Limit automated abuse and resource exhaustion | §§3,5,6: internet-facing web/API behind WAF/reverse proxy; API rate limiting undefined; fact/unknown | Set endpoint-specific rate limits, quotas and request/body/time limits; define behavior for unauthenticated and authenticated clients and monitor limit events. | Vendor API lead; IT operations | IT-S05 V13.1.2–V13.1.3, V4 (API), V2 (validation); IT-S03 SC-5, SC-6, SI-4, AC-7; IT-S04 corresponding procedures | Public API exposure and missing rate-limit decision support resource-protection requirements; exact traffic profile is unknown. | Gateway configuration; load/abuse tests in approved test environment; evidence of throttling and alerting; documented capacity assumptions. | Medium — public API exists and rate limiting is undecided.

## DOCX:B23:R9

F-08 | 1–6 / external integrations | security requirement |  | CRM and email/SMS provider flows | Constrain outbound integration destinations and protect service credentials | §§3–5: internal CRM and external email/SMS provider; API credentials are assets; fact | Inventory endpoints, data sent, authentication method, scopes, credential storage/rotation/revocation and outbound allowlist; prohibit secrets in code/logs. | Vendor integration lead; IT administrator | IT-S05 V13.1.1–V13.1.4, V13.2.1–V13.2.6, V13.3.1–V13.3.4, V12.3.1–V12.3.5; IT-S03 IA-9, SC-8, SC-12, SC-13, AC-6, CM-6; IT-S04 matching procedures | External dependencies and API credentials are expressly identified; detailed protocols and scopes are not. | Integration inventory; secret manager/configuration evidence; allowlist; TLS validation test; rotation/revocation exercise; payload/data-minimization review. | High — credentials bridge the portal to internal and external services.

## DOCX:B23:R10

F-09 | 1–6 / logging and accountability | security requirement |  | Administrative actions, case changes, role changes and audit logs | Make consequential actions attributable and logs trustworthy | §§4–6: audit logs; centralized logging/SIEM; administrative accountability required; fact | Define security event catalogue and fields (actor, action, target, outcome, time, source); capture admin/config/role/case/reassignment actions; protect logs from alteration and unauthorized access. | IT operations; security responsibility; vendor logging lead | IT-S05 V16.1.1, V16.2.1–V16.2.5, V16.3.1–V16.3.4, V16.4.1–V16.4.3; IT-S03 AU-2, AU-3, AU-6, AU-8, AU-9, AU-10, AU-12; IT-S04 matching procedures | The scenario requires accountability and states centralized logging, but event coverage and protection are unspecified. | Logging specification; sample correlated events; tests for admin actions, failed auth/authorization, role changes; SIEM receipt; access and integrity controls. | High — accountability for administrative actions is an explicit constraint.

## DOCX:B23:R11

F-10 | 1–6 / privacy and data lifecycle | security objective |  | PII, case details, attachments, logs and backups | Define data classification, minimization, retention and deletion across copies | §4: names/contact/case details/attachments/limited account info; §6 retention period for case data and logs undecided; fact/unknown | Approve data inventory/classification, purpose/need, retention/deletion schedule and handling for production, logs, exports and backups; minimize fields and notification payloads. | Data owner/privacy role to designate; business owner; IT administrator | IT-S01 GV.OC-03, ID.AM-07, PR.DS-01, PR.DS-02; IT-S05 V14.1.1–V14.1.2, V14.2.1–V14.2.8; IT-S03 SI-12, SI-18, AC-4; IT-S04 matching procedures | PII and retention uncertainty are explicit; the source supports protection and lifecycle decisions, but does not establish applicable legal obligations. | Approved data inventory and retention schedule; deletion test including backup lifecycle; evidence of minimized responses/notifications and metadata stripping. | High — PII is central and retention is unresolved.

## DOCX:B23:R12

F-11 | 1–6 / notification design | architectural risk |  | Email/SMS notification payloads and provider | Avoid disclosing case or account data through notification channels | §3: email/SMS notifications; §4: contact and case data; fact; payload unknown | Specify minimal notification content; direct users to authenticated portal for sensitive details; document provider data fields, delivery security and failure handling. | Product owner; vendor integration lead | IT-S05 V14.2.3, V14.2.6, V12.3.1; IT-S03 AC-4, SC-8, SC-13, SA-9; IT-S04 matching procedures | Notifications create an external disclosure path; actual content and provider processing are not described. | Approved notification templates and data-flow; test payload inspection; provider configuration/contract review; test no sensitive case detail appears unexpectedly. | Medium — external notifications are specified but payload is unknown.

## DOCX:B23:R13

F-12 | 1–6 / vendor access governance | security requirement |  | Vendor operational access and troubleshooting path | Constrain, authorize, monitor and terminate vendor access | §6: vendor requests operational troubleshooting access; method and duration unspecified; fact/unknown | Define approved access path, named individual accounts, MFA, least privilege, time-bound enablement, approval, session/activity logging, supervision and revocation; prohibit standing access unless explicitly accepted. | Contract owner; IT administrator; security decision owner; vendor service manager | IT-S01 GV.SC-02, GV.SC-05–GV.SC-08; IT-S03 AC-2, AC-6, AC-17, PS-7, SA-9, SR-5, SR-6; IT-S05 V8.4.2, V16; IT-S04 matching procedures | Third-party access and unspecified duration create a clear trust-boundary issue. | Vendor access procedure/contract clause; account and approval records; time-bound access test; session logs; termination/revocation evidence. | High — vendor operational access is requested and currently unspecified.

## DOCX:B23:R14

F-13 | 1–6 / configuration/change management | candidate control/practice |  | Application configuration, user roles and deployment configuration | Prevent unauthorized or unreviewed changes to security-relevant configuration | §§3–4: administrators manage configuration and roles; application configuration is an asset; fact | Maintain configuration baseline and authorized change process; restrict who can change roles/security settings; record approval, testing, rollback and post-change review. | IT administrator; vendor release manager; business approver | IT-S03 CM-2, CM-3, CM-5, CM-6, CM-7, SA-10; IT-S05 V13.4.1–V13.4.7; IT-S06 SSDF PO.3, PS.1, PW.8 (baseline) | Configuration and role changes affect security posture; the scenario does not describe change controls. | Baseline/config export; change tickets; diff and approval; test evidence; role-change audit event; rollback record. | Medium — configuration and roles are explicitly managed but process unspecified.

## DOCX:B23:R15

F-14 | 1–6 / secure development and supplier assurance | candidate control/practice |  | Outsourced vendor development and maintenance | Make security expectations, review artifacts and defect handling explicit in the vendor lifecycle | §2: small outsourced vendor; no dedicated application-security team; fact | Agree security requirements, architecture/design artifacts, secure coding/testing expectations, vulnerability disclosure/remediation SLAs and release evidence before acceptance. | Contract owner; product owner; vendor engineering lead; specialist reviewer to designate | IT-S06 SSDF v1.1 PO.1, PO.2, PO.3, PO.4, PS.1, PS.2, PW.1, PW.5, PW.7, PW.8, RV.1, RV.2, RV.3; v1.2 Initial Public Draft updates must be separately assessed; IT-S03 SA-3, SA-4, SA-9, SA-10, SA-11, SA-15, SA-17, SR-3, SR-6 | SSDF practices address how software is developed, verified and vulnerabilities handled; vendor's actual process is unknown. | Signed security schedule/SOW; vendor SDLC evidence; threat model/design review; SAST/SCA/DAST or equivalent reports as agreed; defect register and release sign-off. | High — development is outsourced and internal application-security capacity is absent.

## DOCX:B23:R16

F-15 | 1–6 / vulnerability management | candidate control/practice |  | Application, libraries, public web/API and dependencies | Identify and remediate software vulnerabilities before and after release | §2: vendor development; §3: internet-facing application; §5: centralized logging; fact | Define vulnerability intake, scanning/testing cadence, dependency inventory, severity/triage criteria, remediation ownership and exception approval; verify fixes before release. | Vendor engineering lead; IT operations; security reviewer to designate | IT-S03 RA-5, SI-2, SI-4, SA-11, SA-15; IT-S06 SSDF PW.5, PW.7, PW.8, RV.1–RV.3; IT-S05 V13, V15; IT-S04 matching procedures | Public exposure and outsourced code make flaw discovery and remediation material; no process is stated. | Dependency/SBOM inventory if contractually adopted; scan/test reports; remediation tickets; retest evidence; approved exception record. | Medium — no mature threat-modeling process and limited internal security capacity are stated.

## DOCX:B23:R17

F-16 | 1–6 / backup and recovery | security requirement |  | Application/database backups stored separately | Ensure recoverability after deletion or ransomware and protect backup integrity | §§4–6: daily backups stored separately; recovery after accidental deletion/ransomware required; immutability undecided; fact/unknown | Define backup scope, access separation, encryption, immutability/offline protection, retention, restore objectives and tested recovery procedure; verify restore in isolated environment. | IT operations owner; business service owner; security decision owner | IT-S03 CP-2, CP-4, CP-9, CP-10, SC-28, AC-6; IT-S04 matching CP procedures; IT-S05 V14.2.4; IT-S01 RC.RP outcomes | Separate daily backups exist, but immutability and restore capability are unresolved; controls address backup and recovery. | Backup configuration; immutable/offline setting evidence if selected; access logs; restore-test report; recovery exercise and business approval. | High — ransomware and accidental deletion are explicit recovery concerns.

## DOCX:B23:R18

F-17 | 1–6 / availability engineering | architectural risk | T-08 | Portal public/API tier, application services and dependencies | Maintain authorized portal use during business hours despite service or resource exhaustion | §5: public tier, app services, CRM and notification dependencies; §6: portal must remain available during business hours; fact | Identify critical service dependencies, resource ceilings, failure modes, graceful degradation and operational escalation; test availability controls in a safe non-production environment. | Business service owner; IT operations; vendor architect | IT-S01 PR.IR-01, DE.CM-01, RC.RP-01; IT-S03 SC-5, SC-6, CP-2, CP-10, SI-13; IT-S05 V13.1.2–V13.1.3, V16.5.2–V16.5.4 | Availability is a stated requirement; dependency limits and rate limiting are unknown. | Availability design; dependency map; load/chaos tests in approved environment; alert thresholds and incident runbook. | Medium — availability during business hours is explicit; service targets are not supplied.

## DOCX:B23:R19

F-18 | 1–6 / error handling | candidate control/practice |  | Public APIs and integration error paths | Avoid information leakage and insecure behavior when components fail | §3,5: public web/API and external integrations; error behavior unknown; inference | Define generic client errors, secure fail-closed behavior for authorization and sensitive operations, and safe handling of unavailable CRM/notification dependencies. | Vendor application lead; IT operations | IT-S05 V16.5.1–V16.5.4, V1.2; IT-S03 SI-11, SI-17, SC-24; IT-S04 matching procedures | Public interfaces and external dependencies create error paths; the scenario does not describe error handling. | Negative tests for stack traces/secrets, authorization failures, dependency outage and exception paths; review sample logs and client responses. | Not assigned — scenario does not establish urgency or consequence.

## DOCX:B23:R20

F-19 | 1–6 / transport and data at rest | candidate control/practice |  | Customer-browser, public edge, internal service, CRM/provider and stored PII | Protect sensitive data in transit and at rest across documented flows | §4–5: PII, database, external services, separate tiers and backups; protocols/encryption not specified; fact/unknown | Document each data flow and apply appropriate authenticated transport protection; define encryption/key management for database, attachments, backups and secrets based on data classification. | IT architect; IT operations; vendor | IT-S05 V12.1.1–V12.2.2, V12.3.1–V12.3.5, V11.1.1–V11.3.5, V14.2.4; IT-S03 SC-8, SC-12, SC-13, SC-28; IT-S04 matching procedures | PII and credentials cross multiple trust boundaries; actual transport and at-rest controls are not stated. | TLS configuration and certificate validation tests; storage encryption/key management evidence; flow inventory; backup encryption configuration. | High — PII and integration credentials are material assets.

## DOCX:B23:R21

F-20 | 1–6 / data integrity and input validation | security requirement |  | Case fields, search/filter inputs, attachments metadata and APIs | Validate inputs and protect case/configuration integrity against unauthorized modification or injection | §3: create/update cases, reports and APIs; §4: case data/configuration; fact | Define server-side schema and business-rule validation, context-aware output encoding, parameterized data access and integrity checks for state-changing operations. | Vendor application lead; QA lead | IT-S05 V1.1.1–V1.2, V2, V4, V5; IT-S03 SI-10, SI-7, CM-5; IT-S06 SSDF PW.5/PW.7; IT-S04 matching procedures | User-supplied values and APIs are established; implementation details are unknown. | Code review; API validation tests; injection test suite; negative tests for mass assignment and unauthorized field updates; test evidence in non-production. | Medium — state-changing web/API inputs are explicit.

## DOCX:B23:R22

F-21 | 1–6 / audit retention and time | security requirement |  | Central logs/SIEM and audit records | Ensure logs can support investigation and accountability over an approved retention period | §4–5: audit logs sent to central logging/SIEM; §6: log retention undecided; fact/unknown | Define log retention, time synchronization, access, integrity, searchability, alert routing and deletion; ensure log content avoids unnecessary sensitive data. | IT operations; security responsibility; privacy/data owner | IT-S03 AU-4, AU-8, AU-9, AU-11, AU-12; IT-S05 V16.1.1, V16.2.1–V16.2.5, V16.4.2–V16.4.3; IT-S04 matching procedures | Central logging is stated, but retention and integrity controls are not described. | SIEM source inventory; NTP/time sync evidence; retention configuration; access review; sample event correlation and integrity test. | Medium — log retention is explicitly undecided.

## DOCX:B23:R23

F-22 | 1–6 / role and account lifecycle | candidate control/practice |  | Customer/staff accounts and role assignments | Ensure joiner/mover/leaver and role-change events update access promptly | §3–4: register/login; support/admin identities and role assignments; §5: external IdP; fact | Define provisioning/deprovisioning ownership, role approval, periodic review, disablement propagation and handling for stale/orphaned accounts. | IT administrator; HR/business role owner; IdP administrator | IT-S03 AC-2, AC-3, AC-5, AC-6, IA-4, IA-5, IA-8; IT-S05 V6, V8.3.2, V7.4.2; IT-S04 matching procedures | Multiple account populations and role assignments are present; lifecycle processes are not stated. | Account lifecycle procedure; sample joiner/mover/leaver records; tests that revoked roles and disabled accounts lose access promptly. | Medium — role assignments are explicit; lifecycle process unknown.

## DOCX:B23:R24

F-23 | 1–6 / privacy-safe file handling | candidate control/practice |  | Uploaded file metadata and attachments | Prevent unnecessary sensitive metadata or unsafe content exposure when files are stored or returned | §3–4: attachments are uploaded and stored as customer data; fact | Define metadata stripping, storage naming/authorization, content disposition and download authorization; preserve only required metadata. | Vendor application lead; data owner | IT-S05 V5, V14.2.8, V14.2.6; IT-S03 SI-10, AC-3, SC-28; IT-S04 matching procedures | File upload and PII are explicit; metadata policy is not specified. | Upload/download tests; metadata inspection; storage access-control review; tests for direct object URL access. | Medium — attachments are explicit and may contain metadata.

## DOCX:B23:R25

F-24 | 1–6 / security decision governance | security objective |  | Organization's limited security capacity and vendor delivery | Assign accountable decisions and specialist escalation for material unresolved risks | §2: 150–300 employees, no dedicated AppSec team, one IT admin, part-time shared security responsibility, outsourced small vendor; fact | Designate accountable business/system owner, security decision authority, action owners and independent verification role; obtain specialist support for identity federation, application authorization, file handling, cloud/hosting, cryptography or incident/recovery issues where internal capability is insufficient. | Organizational leadership to designate roles; external specialist as needed | IT-S01 GV.RR-01–GV.RR-03, GV.SC-02, GV.SC-05–GV.SC-08; IT-S02 life-cycle stakeholder needs, risk management and verification/validation tasks; IT-S03 PM-9, PM-13, SA-2, SA-3, SA-4 | The scenario expressly states limited capacity and no dedicated AppSec team; governance outcomes require clear accountability and resources. | RACI/role designation; approved decision log; specialist review records; signed acceptance/defer/reject rationale; verification sign-off. | High — organization lacks dedicated application-security capacity.

## DOCX:B24

Candidate SP 800-53 Rev. 5 Release 5.2.0 controls — IT-S03

## DOCX:B25

The full 5.2.0 supplemental workbook (1,816 catalog rows) was screened. The following 72 IDs were retained as candidate applicable or conditionally applicable controls/enhancements. Candidate inclusion is not a baseline selection or compliance statement. Applicability depends on implementation details, organizational tailoring and control ownership. SP 800-53A procedures are linked by matching control identifier in IT-S04; use the control-specific assessment objectives and select Examine, Interview and Test methods appropriate to the implementation.

## DOCX:B26:R1

Control ID | Family | Name | Status | Scenario fit / uncertainty

## DOCX:B26:R2

AC-02 | AC | ACCOUNT MANAGEMENT | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R3

AC-03 | AC | ACCESS ENFORCEMENT | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R4

AC-04 | AC | INFORMATION FLOW ENFORCEMENT | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R5

AC-05 | AC | SEPARATION OF DUTIES | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R6

AC-06 | AC | LEAST PRIVILEGE | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R7

AC-07 | AC | UNSUCCESSFUL LOGON ATTEMPTS | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R8

AC-10 | AC | CONCURRENT SESSION CONTROL | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R9

AC-12 | AC | SESSION TERMINATION | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R10

AC-17 | AC | REMOTE ACCESS | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R11

AC-24 | AC | ACCESS CONTROL DECISIONS | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R12

AU-02 | AU | EVENT LOGGING | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R13

AU-03 | AU | CONTENT OF AUDIT RECORDS | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R14

AU-04 | AU | AUDIT LOG STORAGE CAPACITY | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R15

AU-06 | AU | AUDIT RECORD REVIEW, ANALYSIS, AND REPORTING | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R16

AU-08 | AU | TIME STAMPS | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R17

AU-09 | AU | PROTECTION OF AUDIT INFORMATION | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R18

AU-10 | AU | NON-REPUDIATION | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R19

AU-11 | AU | AUDIT RECORD RETENTION | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R20

AU-12 | AU | AUDIT RECORD GENERATION | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R21

CM-01 | CM | POLICY AND PROCEDURES | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R22

CM-02 | CM | BASELINE CONFIGURATION | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R23

CM-03 | CM | CONFIGURATION CHANGE CONTROL | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R24

CM-05 | CM | ACCESS RESTRICTIONS FOR CHANGE | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R25

CM-06 | CM | CONFIGURATION SETTINGS | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R26

CM-07 | CM | LEAST FUNCTIONALITY | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R27

CP-02 | CP | CONTINGENCY PLAN | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R28

CP-04 | CP | CONTINGENCY PLAN TESTING | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R29

CP-09 | CP | SYSTEM BACKUP | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R30

CP-10 | CP | SYSTEM RECOVERY AND RECONSTITUTION | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R31

IA-02 | IA | IDENTIFICATION AND AUTHENTICATION (ORGANIZATIONAL USERS) | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R32

IA-04 | IA | IDENTIFIER MANAGEMENT | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R33

IA-05 | IA | AUTHENTICATOR MANAGEMENT | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R34

IA-08 | IA | IDENTIFICATION AND AUTHENTICATION (NON-ORGANIZATIONAL USERS) | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R35

IA-09 | IA | SERVICE IDENTIFICATION AND AUTHENTICATION | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R36

IA-11 | IA | RE-AUTHENTICATION | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R37

IA-13 | IA | IDENTITY PROVIDERS AND AUTHORIZATION SERVERS | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R38

IR-01 | IR | POLICY AND PROCEDURES | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R39

PM-09 | PM | RISK MANAGEMENT STRATEGY | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R40

PM-13 | PM | SECURITY AND PRIVACY WORKFORCE | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R41

PS-07 | PS | EXTERNAL PERSONNEL SECURITY | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R42

RA-05 | RA | VULNERABILITY MONITORING AND SCANNING | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R43

SA-02 | SA | ALLOCATION OF RESOURCES | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R44

SA-03 | SA | SYSTEM DEVELOPMENT LIFE CYCLE | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R45

SA-04 | SA | ACQUISITION PROCESS | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R46

SA-09 | SA | EXTERNAL SYSTEM SERVICES | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R47

SA-10 | SA | DEVELOPER CONFIGURATION MANAGEMENT | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R48

SA-11 | SA | DEVELOPER TESTING AND EVALUATION | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R49

SA-15 | SA | DEVELOPMENT PROCESS, STANDARDS, AND TOOLS | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R50

SA-17 | SA | DEVELOPER SECURITY AND PRIVACY ARCHITECTURE AND DESIGN | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R51

SC-02 | SC | SEPARATION OF SYSTEM AND USER FUNCTIONALITY | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R52

SC-05 | SC | DENIAL-OF-SERVICE PROTECTION | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R53

SC-06 | SC | RESOURCE AVAILABILITY | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R54

SC-08 | SC | TRANSMISSION CONFIDENTIALITY AND INTEGRITY | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R55

SC-12 | SC | CRYPTOGRAPHIC KEY ESTABLISHMENT AND MANAGEMENT | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R56

SC-13 | SC | CRYPTOGRAPHIC PROTECTION | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R57

SC-23 | SC | SESSION AUTHENTICITY | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R58

SC-24 | SC | FAIL IN KNOWN STATE | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R59

SC-28 | SC | PROTECTION OF INFORMATION AT REST | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R60

SC-44 | SC | DETONATION CHAMBERS | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R61

SI-02 | SI | FLAW REMEDIATION | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R62

SI-03 | SI | MALICIOUS CODE PROTECTION | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R63

SI-04 | SI | SYSTEM MONITORING | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R64

SI-07 | SI | SOFTWARE, FIRMWARE, AND INFORMATION INTEGRITY | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R65

SI-10 | SI | INFORMATION INPUT VALIDATION | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R66

SI-11 | SI | ERROR HANDLING | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R67

SI-12 | SI | INFORMATION MANAGEMENT AND RETENTION | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R68

SI-13 | SI | PREDICTABLE FAILURE PREVENTION | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R69

SI-17 | SI | FAIL-SAFE PROCEDURES | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R70

SI-18 | SI | PERSONALLY IDENTIFIABLE INFORMATION QUALITY OPERATIONS | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R71

SR-03 | SR | SUPPLY CHAIN CONTROLS AND PROCESSES | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R72

SR-05 | SR | ACQUISITION STRATEGIES, TOOLS, AND METHODS | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B26:R73

SR-06 | SR | SUPPLIER ASSESSMENTS AND REVIEWS | Candidate — applicable or conditionally applicable | Candidate because the portal processes customer PII, exposes public web/API functions, supports distinct user roles, integrates with external services, uses vendor development/operations, or must preserve auditability and recovery. Apply only after confirming the specific system implementation and organizational tailoring.

## DOCX:B27

SP 800-53A Rev. 5 Release 5.2.0 — IT-S04 verification linkage: for each of the 72 retained controls, the companion procedures workbook supplies control-specific assessment objectives and Examine/Interview/Test methods. Candidate verification should inspect design documents, configurations, access/role inventories, event samples, vendor artifacts and recovery evidence; interview the designated owners/operators and vendor; and test mechanisms in a controlled non-production environment where safe. Assessment procedures propose evidence collection; they do not prove implementation or effectiveness. Where the procedures workbook has no exact control row for a retained candidate, the specific procedure is not verifiable from the supplied workbook and must not be inferred.

## DOCX:B28

Candidate OWASP ASVS v5.0.0 requirements — IT-S05

## DOCX:B29

The complete 345-row English CSV catalog was screened. The 304 retained requirement IDs below are candidate applicable or conditional. Requirements are conditional where the scenario does not establish the specific protocol/technology. Requirement descriptions are retained from the supplied CSV; the scenario fit is the section-level rationale shown here.

## DOCX:B30:R1

Requirement ID | Chapter | Section | Status | Requirement description (IT-S05 CSV)

## DOCX:B30:R2

V1.1.1 | Encoding and Sanitization | Encoding and Sanitization Architecture | Applicable candidate | Verify that input is decoded or unescaped into a canonical form only once, it is only decoded when encoded data in that form is expected, and that this is done before processing the input further, for example it is not performed after input validation or sanitization.

## DOCX:B30:R3

V1.1.2 | Encoding and Sanitization | Encoding and Sanitization Architecture | Applicable candidate | Verify that the application performs output encoding and escaping either as a final step before being used by the interpreter for which it is intended or by the interpreter itself.

## DOCX:B30:R4

V1.2.1 | Encoding and Sanitization | Injection Prevention | Applicable candidate | Verify that output encoding for an HTTP response, HTML document, or XML document is relevant for the context required, such as encoding the relevant characters for HTML elements, HTML attributes, HTML comments, CSS, or HTTP header fields, to avoid changing the message or document structure.

## DOCX:B30:R5

V1.2.2 | Encoding and Sanitization | Injection Prevention | Applicable candidate | Verify that when dynamically building URLs, untrusted data is encoded according to its context (e.g., URL encoding or base64url encoding for query or path parameters). Ensure that only safe URL protocols are permitted (e.g., disallow javascript: or data:).

## DOCX:B30:R6

V1.2.3 | Encoding and Sanitization | Injection Prevention | Applicable candidate | Verify that output encoding or escaping is used when dynamically building JavaScript content (including JSON), to avoid changing the message or document structure (to avoid JavaScript and JSON injection).

## DOCX:B30:R7

V1.2.4 | Encoding and Sanitization | Injection Prevention | Applicable candidate | Verify that data selection or database queries (e.g., SQL, HQL, NoSQL, Cypher) use parameterized queries, ORMs, entity frameworks, or are otherwise protected from SQL Injection and other database injection attacks. This is also relevant when writing stored procedures.

## DOCX:B30:R8

V1.2.5 | Encoding and Sanitization | Injection Prevention | Applicable candidate | Verify that the application protects against OS command injection and that operating system calls use parameterized OS queries or use contextual command line output encoding.

## DOCX:B30:R9

V1.2.6 | Encoding and Sanitization | Injection Prevention | Applicable candidate | Verify that the application protects against LDAP injection vulnerabilities, or that specific security controls to prevent LDAP injection have been implemented.

## DOCX:B30:R10

V1.2.7 | Encoding and Sanitization | Injection Prevention | Applicable candidate | Verify that the application is protected against XPath injection attacks by using query parameterization or precompiled queries.

## DOCX:B30:R11

V1.2.8 | Encoding and Sanitization | Injection Prevention | Applicable candidate | Verify that LaTeX processors are configured securely (such as not using the "--shell-escape" flag) and an allowlist of commands is used to prevent LaTeX injection attacks.

## DOCX:B30:R12

V1.2.9 | Encoding and Sanitization | Injection Prevention | Applicable candidate | Verify that the application escapes special characters in regular expressions (typically using a backslash) to prevent them from being misinterpreted as metacharacters.

## DOCX:B30:R13

V1.2.10 | Encoding and Sanitization | Injection Prevention | Applicable candidate | Verify that the application is protected against CSV and Formula Injection. The application must follow the escaping rules defined in RFC 4180 sections 2.6 and 2.7 when exporting CSV content. Additionally, when exporting to CSV or other spreadsheet formats (such as XLS, XLSX, or ODF), special characters (including '=', '+', '-', '@', '\t' (tab), and '\0' (null character)) must be escaped with a single quote if they appear as the first character in a field value.

## DOCX:B30:R14

V1.3.1 | Encoding and Sanitization | Sanitization | Applicable candidate | Verify that all untrusted HTML input from WYSIWYG editors or similar is sanitized using a well-known and secure HTML sanitization library or framework feature.

## DOCX:B30:R15

V1.3.2 | Encoding and Sanitization | Sanitization | Applicable candidate | Verify that the application avoids the use of eval() or other dynamic code execution features such as Spring Expression Language (SpEL). Where there is no alternative, any user input being included must be sanitized before being executed.

## DOCX:B30:R16

V1.3.3 | Encoding and Sanitization | Sanitization | Applicable candidate | Verify that data being passed to a potentially dangerous context is sanitized beforehand to enforce safety measures, such as only allowing characters which are safe for this context and trimming input which is too long.

## DOCX:B30:R17

V1.3.4 | Encoding and Sanitization | Sanitization | Applicable candidate | Verify that user-supplied Scalable Vector Graphics (SVG) scriptable content is validated or sanitized to contain only tags and attributes (such as draw graphics) that are safe for the application, e.g., do not contain scripts and foreignObject.

## DOCX:B30:R18

V1.3.5 | Encoding and Sanitization | Sanitization | Applicable candidate | Verify that the application sanitizes or disables user-supplied scriptable or expression template language content, such as Markdown, CSS or XSL stylesheets, BBCode, or similar.

## DOCX:B30:R19

V1.3.6 | Encoding and Sanitization | Sanitization | Applicable candidate | Verify that the application protects against Server-side Request Forgery (SSRF) attacks, by validating untrusted data against an allowlist of protocols, domains, paths and ports and sanitizing potentially dangerous characters before using the data to call another service.

## DOCX:B30:R20

V1.3.7 | Encoding and Sanitization | Sanitization | Applicable candidate | Verify that the application protects against template injection attacks by not allowing templates to be built based on untrusted input. Where there is no alternative, any untrusted input being included dynamically during template creation must be sanitized or strictly validated.

## DOCX:B30:R21

V1.3.8 | Encoding and Sanitization | Sanitization | Applicable candidate | Verify that the application appropriately sanitizes untrusted input before use in Java Naming and Directory Interface (JNDI) queries and that JNDI is configured securely to prevent JNDI injection attacks.

## DOCX:B30:R22

V1.3.9 | Encoding and Sanitization | Sanitization | Applicable candidate | Verify that the application sanitizes content before it is sent to memcache to prevent injection attacks.

## DOCX:B30:R23

V1.3.10 | Encoding and Sanitization | Sanitization | Applicable candidate | Verify that format strings which might resolve in an unexpected or malicious way when used are sanitized before being processed.

## DOCX:B30:R24

V1.3.11 | Encoding and Sanitization | Sanitization | Applicable candidate | Verify that the application sanitizes user input before passing to mail systems to protect against SMTP or IMAP injection.

## DOCX:B30:R25

V1.3.12 | Encoding and Sanitization | Sanitization | Applicable candidate | Verify that regular expressions are free from elements causing exponential backtracking, and ensure untrusted input is sanitized to mitigate ReDoS or Runaway Regex attacks.

## DOCX:B30:R26

V2.1.1 | Validation and Business Logic | Validation and Business Logic Documentation | Applicable candidate | Verify that the application's documentation defines input validation rules for how to check the validity of data items against an expected structure. This could be common data formats such as credit card numbers, email addresses, telephone numbers, or it could be an internal data format.

## DOCX:B30:R27

V2.1.2 | Validation and Business Logic | Validation and Business Logic Documentation | Applicable candidate | Verify that the application's documentation defines how to validate the logical and contextual consistency of combined data items, such as checking that suburb and ZIP code match.

## DOCX:B30:R28

V2.1.3 | Validation and Business Logic | Validation and Business Logic Documentation | Applicable candidate | Verify that expectations for business logic limits and validations are documented, including both per-user and globally across the application.

## DOCX:B30:R29

V2.2.1 | Validation and Business Logic | Input Validation | Applicable candidate | Verify that input is validated to enforce business or functional expectations for that input. This should either use positive validation against an allow list of values, patterns, and ranges, or be based on comparing the input to an expected structure and logical limits according to predefined rules. For L1, this can focus on input which is used to make specific business or security decisions. For L2 and up, this should apply to all input.

## DOCX:B30:R30

V2.2.2 | Validation and Business Logic | Input Validation | Applicable candidate | Verify that the application is designed to enforce input validation at a trusted service layer. While client-side validation improves usability and should be encouraged, it must not be relied upon as a security control.

## DOCX:B30:R31

V2.2.3 | Validation and Business Logic | Input Validation | Applicable candidate | Verify that the application ensures that combinations of related data items are reasonable according to the pre-defined rules.

## DOCX:B30:R32

V2.3.1 | Validation and Business Logic | Business Logic Security | Applicable candidate | Verify that the application will only process business logic flows for the same user in the expected sequential step order and without skipping steps.

## DOCX:B30:R33

V2.3.2 | Validation and Business Logic | Business Logic Security | Applicable candidate | Verify that business logic limits are implemented per the application's documentation to avoid business logic flaws being exploited.

## DOCX:B30:R34

V2.3.3 | Validation and Business Logic | Business Logic Security | Applicable candidate | Verify that transactions are being used at the business logic level such that either a business logic operation succeeds in its entirety or it is rolled back to the previous correct state.

## DOCX:B30:R35

V2.3.4 | Validation and Business Logic | Business Logic Security | Applicable candidate | Verify that business logic level locking mechanisms are used to ensure that limited quantity resources (such as theater seats or delivery slots) cannot be double-booked by manipulating the application's logic.

## DOCX:B30:R36

V2.3.5 | Validation and Business Logic | Business Logic Security | Applicable candidate | Verify that high-value business logic flows require multi-user approval to prevent unauthorized or accidental actions. This could include but is not limited to large monetary transfers, contract approvals, access to classified information, or safety overrides in manufacturing.

## DOCX:B30:R37

V2.4.1 | Validation and Business Logic | Anti-automation | Applicable candidate | Verify that anti-automation controls are in place to protect against excessive calls to application functions that could lead to data exfiltration, garbage-data creation, quota exhaustion, rate-limit breaches, denial-of-service, or overuse of costly resources.

## DOCX:B30:R38

V2.4.2 | Validation and Business Logic | Anti-automation | Applicable candidate | Verify that business logic flows require realistic human timing, preventing excessively rapid transaction submissions.

## DOCX:B30:R39

V3.1.1 | Web Frontend Security | Web Frontend Security Documentation | Conditional — depends on implementation | Verify that application documentation states the expected security features that browsers using the application must support (such as HTTPS, HTTP Strict Transport Security (HSTS), Content Security Policy (CSP), and other relevant HTTP security mechanisms). It must also define how the application must behave when some of these features are not available (such as warning the user or blocking access).

## DOCX:B30:R40

V3.2.1 | Web Frontend Security | Unintended Content Interpretation | Conditional — depends on implementation | Verify that security controls are in place to prevent browsers from rendering content or functionality in HTTP responses in an incorrect context (e.g., when an API, a user-uploaded file or other resource is requested directly). Possible controls could include: not serving the content unless HTTP request header fields (such as Sec-Fetch-\*) indicate it is the correct context, using the sandbox directive of the Content-Security-Policy header field or using the attachment disposition type in the Content-Disposition header field.

## DOCX:B30:R41

V3.2.2 | Web Frontend Security | Unintended Content Interpretation | Conditional — depends on implementation | Verify that content intended to be displayed as text, rather than rendered as HTML, is handled using safe rendering functions (such as createTextNode or textContent) to prevent unintended execution of content such as HTML or JavaScript.

## DOCX:B30:R42

V3.2.3 | Web Frontend Security | Unintended Content Interpretation | Conditional — depends on implementation | Verify that the application avoids DOM clobbering when using client-side JavaScript by employing explicit variable declarations, performing strict type checking, avoiding storing global variables on the document object, and implementing namespace isolation.

## DOCX:B30:R43

V3.3.1 | Web Frontend Security | Cookie Setup | Conditional — depends on implementation | Verify that cookies have the 'Secure' attribute set, and if the '\__Host-' prefix is not used for the cookie name, the '__Secure-' prefix must be used for the cookie name.

## DOCX:B30:R44

V3.3.2 | Web Frontend Security | Cookie Setup | Conditional — depends on implementation | Verify that each cookie's 'SameSite' attribute value is set according to the purpose of the cookie, to limit exposure to user interface redress attacks and browser-based request forgery attacks, commonly known as cross-site request forgery (CSRF).

## DOCX:B30:R45

V3.3.3 | Web Frontend Security | Cookie Setup | Conditional — depends on implementation | Verify that cookies have the '__Host-' prefix for the cookie name unless they are explicitly designed to be shared with other hosts.

## DOCX:B30:R46

V3.3.4 | Web Frontend Security | Cookie Setup | Conditional — depends on implementation | Verify that if the value of a cookie is not meant to be accessible to client-side scripts (such as a session token), the cookie must have the 'HttpOnly' attribute set and the same value (e. g. session token) must only be transferred to the client via the 'Set-Cookie' header field.

## DOCX:B30:R47

V3.3.5 | Web Frontend Security | Cookie Setup | Conditional — depends on implementation | Verify that when the application writes a cookie, the cookie name and value length combined are not over 4096 bytes. Overly large cookies will not be stored by the browser and therefore not sent with requests, preventing the user from using application functionality which relies on that cookie.

## DOCX:B30:R48

V3.4.1 | Web Frontend Security | Browser Security Mechanism Headers | Conditional — depends on implementation | Verify that a Strict-Transport-Security header field is included on all responses to enforce an HTTP Strict Transport Security (HSTS) policy. A maximum age of at least 1 year must be defined, and for L2 and up, the policy must apply to all subdomains as well.

## DOCX:B30:R49

V3.4.2 | Web Frontend Security | Browser Security Mechanism Headers | Conditional — depends on implementation | Verify that the Cross-Origin Resource Sharing (CORS) Access-Control-Allow-Origin header field is a fixed value by the application, or if the Origin HTTP request header field value is used, it is validated against an allowlist of trusted origins. When 'Access-Control-Allow-Origin: *' needs to be used, verify that the response does not include any sensitive information.

## DOCX:B30:R50

V3.4.3 | Web Frontend Security | Browser Security Mechanism Headers | Conditional — depends on implementation | Verify that HTTP responses include a Content-Security-Policy response header field which defines directives to ensure the browser only loads and executes trusted content or resources, in order to limit execution of malicious JavaScript. As a minimum, a global policy must be used which includes the directives object-src 'none' and base-uri 'none' and defines either an allowlist or uses nonces or hashes. For an L3 application, a per-response policy with nonces or hashes must be defined.

## DOCX:B30:R51

V3.4.4 | Web Frontend Security | Browser Security Mechanism Headers | Conditional — depends on implementation | Verify that all HTTP responses contain an 'X-Content-Type-Options: nosniff' header field. This instructs browsers not to use content sniffing and MIME type guessing for the given response, and to require the response's Content-Type header field value to match the destination resource. For example, the response to a request for a style is only accepted if the response's Content-Type is 'text/css'. This also enables the use of the Cross-Origin Read Blocking (CORB) functionality by the browser.

## DOCX:B30:R52

V3.4.5 | Web Frontend Security | Browser Security Mechanism Headers | Conditional — depends on implementation | Verify that the application sets a referrer policy to prevent leakage of technically sensitive data to third-party services via the 'Referer' HTTP request header field. This can be done using the Referrer-Policy HTTP response header field or via HTML element attributes. Sensitive data could include path and query data in the URL, and for internal non-public applications also the hostname.

## DOCX:B30:R53

V3.4.6 | Web Frontend Security | Browser Security Mechanism Headers | Conditional — depends on implementation | Verify that the web application uses the frame-ancestors directive of the Content-Security-Policy header field for every HTTP response to ensure that it cannot be embedded by default and that embedding of specific resources is allowed only when necessary. Note that the X-Frame-Options header field, although supported by browsers, is obsolete and may not be relied upon.

## DOCX:B30:R54

V3.4.7 | Web Frontend Security | Browser Security Mechanism Headers | Conditional — depends on implementation | Verify that the Content-Security-Policy header field specifies a location to report violations.

## DOCX:B30:R55

V3.4.8 | Web Frontend Security | Browser Security Mechanism Headers | Conditional — depends on implementation | Verify that all HTTP responses that initiate a document rendering (such as responses with Content-Type text/html), include the Cross‑Origin‑Opener‑Policy header field with the same-origin directive or the same-origin-allow-popups directive as required. This prevents attacks that abuse shared access to Window objects, such as tabnabbing and frame counting.

## DOCX:B30:R56

V3.5.1 | Web Frontend Security | Browser Origin Separation | Conditional — depends on implementation | Verify that, if the application does not rely on the CORS preflight mechanism to prevent disallowed cross-origin requests to use sensitive functionality, these requests are validated to ensure they originate from the application itself. This may be done by using and validating anti-forgery tokens or requiring extra HTTP header fields that are not CORS-safelisted request-header fields. This is to defend against browser-based request forgery attacks, commonly known as cross-site request forgery (CSRF).

## DOCX:B30:R57

V3.5.2 | Web Frontend Security | Browser Origin Separation | Conditional — depends on implementation | Verify that, if the application relies on the CORS preflight mechanism to prevent disallowed cross-origin use of sensitive functionality, it is not possible to call the functionality with a request which does not trigger a CORS-preflight request. This may require checking the values of the 'Origin' and 'Content-Type' request header fields or using an extra header field that is not a CORS-safelisted header-field.

## DOCX:B30:R58

V3.5.3 | Web Frontend Security | Browser Origin Separation | Conditional — depends on implementation | Verify that HTTP requests to sensitive functionality use appropriate HTTP methods such as POST, PUT, PATCH, or DELETE, and not methods defined by the HTTP specification as "safe" such as HEAD, OPTIONS, or GET. Alternatively, strict validation of the Sec-Fetch-* request header fields can be used to ensure that the request did not originate from an inappropriate cross-origin call, a navigation request, or a resource load (such as an image source) where this is not expected.

## DOCX:B30:R59

V3.5.4 | Web Frontend Security | Browser Origin Separation | Conditional — depends on implementation | Verify that separate applications are hosted on different hostnames to leverage the restrictions provided by same-origin policy, including how documents or scripts loaded by one origin can interact with resources from another origin and hostname-based restrictions on cookies.

## DOCX:B30:R60

V3.5.5 | Web Frontend Security | Browser Origin Separation | Conditional — depends on implementation | Verify that messages received by the postMessage interface are discarded if the origin of the message is not trusted, or if the syntax of the message is invalid.

## DOCX:B30:R61

V3.5.6 | Web Frontend Security | Browser Origin Separation | Conditional — depends on implementation | Verify that JSONP functionality is not enabled anywhere across the application to avoid Cross-Site Script Inclusion (XSSI) attacks.

## DOCX:B30:R62

V3.5.7 | Web Frontend Security | Browser Origin Separation | Conditional — depends on implementation | Verify that data requiring authorization is not included in script resource responses, like JavaScript files, to prevent Cross-Site Script Inclusion (XSSI) attacks.

## DOCX:B30:R63

V3.5.8 | Web Frontend Security | Browser Origin Separation | Conditional — depends on implementation | Verify that authenticated resources (such as images, videos, scripts, and other documents) can be loaded or embedded on behalf of the user only when intended. This can be accomplished by strict validation of the Sec-Fetch-* HTTP request header fields to ensure that the request did not originate from an inappropriate cross-origin call, or by setting a restrictive Cross-Origin-Resource-Policy HTTP response header field to instruct the browser to block returned content.

## DOCX:B30:R64

V3.6.1 | Web Frontend Security | External Resource Integrity | Conditional — depends on implementation | Verify that client-side assets, such as JavaScript libraries, CSS, or web fonts, are only hosted externally (e.g., on a Content Delivery Network) if the resource is static and versioned and Subresource Integrity (SRI) is used to validate the integrity of the asset. If this is not possible, there should be a documented security decision to justify this for each resource.

## DOCX:B30:R65

V3.7.1 | Web Frontend Security | Other Browser Security Considerations | Conditional — depends on implementation | Verify that the application only uses client-side technologies which are still supported and considered secure. Examples of technologies which do not meet this requirement include NSAPI plugins, Flash, Shockwave, ActiveX, Silverlight, NACL, or client-side Java applets.

## DOCX:B30:R66

V3.7.2 | Web Frontend Security | Other Browser Security Considerations | Conditional — depends on implementation | Verify that the application will only automatically redirect the user to a different hostname or domain (which is not controlled by the application) where the destination appears on an allowlist.

## DOCX:B30:R67

V3.7.3 | Web Frontend Security | Other Browser Security Considerations | Conditional — depends on implementation | Verify that the application shows a notification when the user is being redirected to a URL outside of the application's control, with an option to cancel the navigation.

## DOCX:B30:R68

V3.7.4 | Web Frontend Security | Other Browser Security Considerations | Conditional — depends on implementation | Verify that the application's top-level domain (e.g., site.tld) is added to the public preload list for HTTP Strict Transport Security (HSTS). This ensures that the use of TLS for the application is built directly into the main browsers, rather than relying only on the Strict-Transport-Security response header field.

## DOCX:B30:R69

V3.7.5 | Web Frontend Security | Other Browser Security Considerations | Conditional — depends on implementation | Verify that the application behaves as documented (such as warning the user or blocking access) if the browser used to access the application does not support the expected security features.

## DOCX:B30:R70

V4.1.1 | API and Web Service | Generic Web Service Security | Applicable candidate | Verify that every HTTP response with a message body contains a Content-Type header field that matches the actual content of the response, including the charset parameter to specify safe character encoding (e.g., UTF-8, ISO-8859-1) according to IANA Media Types, such as "text/", "/+xml" and "/xml".

## DOCX:B30:R71

V4.1.2 | API and Web Service | Generic Web Service Security | Applicable candidate | Verify that only user-facing endpoints (intended for manual web-browser access) automatically redirect from HTTP to HTTPS, while other services or endpoints do not implement transparent redirects. This is to avoid a situation where a client is erroneously sending unencrypted HTTP requests, but since the requests are being automatically redirected to HTTPS, the leakage of sensitive data goes undiscovered.

## DOCX:B30:R72

V4.1.3 | API and Web Service | Generic Web Service Security | Applicable candidate | Verify that any HTTP header field used by the application and set by an intermediary layer, such as a load balancer, a web proxy, or a backend-for-frontend service, cannot be overridden by the end-user. Example headers might include X-Real-IP, X-Forwarded-*, or X-User-ID.

## DOCX:B30:R73

V4.1.4 | API and Web Service | Generic Web Service Security | Applicable candidate | Verify that only HTTP methods that are explicitly supported by the application or its API (including OPTIONS during preflight requests) can be used and that unused methods are blocked.

## DOCX:B30:R74

V4.1.5 | API and Web Service | Generic Web Service Security | Applicable candidate | Verify that per-message digital signatures are used to provide additional assurance on top of transport protections for requests or transactions which are highly sensitive or which traverse a number of systems.

## DOCX:B30:R75

V4.2.1 | API and Web Service | HTTP Message Structure Validation | Applicable candidate | Verify that all application components (including load balancers, firewalls, and application servers) determine boundaries of incoming HTTP messages using the appropriate mechanism for the HTTP version to prevent HTTP request smuggling. In HTTP/1.x, if a Transfer-Encoding header field is present, the Content-Length header must be ignored per RFC 2616. When using HTTP/2 or HTTP/3, if a Content-Length header field is present, the receiver must ensure that it is consistent with the length of the DATA frames.

## DOCX:B30:R76

V4.2.2 | API and Web Service | HTTP Message Structure Validation | Applicable candidate | Verify that when generating HTTP messages, the Content-Length header field does not conflict with the length of the content as determined by the framing of the HTTP protocol, in order to prevent request smuggling attacks.

## DOCX:B30:R77

V4.2.3 | API and Web Service | HTTP Message Structure Validation | Applicable candidate | Verify that the application does not send nor accept HTTP/2 or HTTP/3 messages with connection-specific header fields such as Transfer-Encoding to prevent response splitting and header injection attacks.

## DOCX:B30:R78

V4.2.4 | API and Web Service | HTTP Message Structure Validation | Applicable candidate | Verify that the application only accepts HTTP/2 and HTTP/3 requests where the header fields and values do not contain any CR (\r), LF (\n), or CRLF (\r\n) sequences, to prevent header injection attacks.

## DOCX:B30:R79

V4.2.5 | API and Web Service | HTTP Message Structure Validation | Applicable candidate | Verify that, if the application (backend or frontend) builds and sends requests, it uses validation, sanitization, or other mechanisms to avoid creating URIs (such as for API calls) or HTTP request header fields (such as Authorization or Cookie), which are too long to be accepted by the receiving component. This could cause a denial of service, such as when sending an overly long request (e.g., a long cookie header field), which results in the server always responding with an error status.

## DOCX:B30:R80

V5.1.1 | File Handling | File Handling Documentation | Applicable candidate | Verify that the documentation defines the permitted file types, expected file extensions, and maximum size (including unpacked size) for each upload feature. Additionally, ensure that the documentation specifies how files are made safe for end-users to download and process, such as how the application behaves when a malicious file is detected.

## DOCX:B30:R81

V5.2.1 | File Handling | File Upload and Content | Applicable candidate | Verify that the application will only accept files of a size which it can process without causing a loss of performance or a denial of service attack.

## DOCX:B30:R82

V5.2.2 | File Handling | File Upload and Content | Applicable candidate | Verify that when the application accepts a file, either on its own or within an archive such as a zip file, it checks if the file extension matches an expected file extension and validates that the contents correspond to the type represented by the extension. This includes, but is not limited to, checking the initial 'magic bytes', performing image re-writing, and using specialized libraries for file content validation. For L1, this can focus just on files which are used to make specific business or security decisions. For L2 and up, this must apply to all files being accepted.

## DOCX:B30:R83

V5.2.3 | File Handling | File Upload and Content | Applicable candidate | Verify that the application checks compressed files (e.g., zip, gz, docx, odt) against maximum allowed uncompressed size and against maximum number of files before uncompressing the file.

## DOCX:B30:R84

V5.2.4 | File Handling | File Upload and Content | Applicable candidate | Verify that a file size quota and maximum number of files per user are enforced to ensure that a single user cannot fill up the storage with too many files, or excessively large files.

## DOCX:B30:R85

V5.2.5 | File Handling | File Upload and Content | Applicable candidate | Verify that the application does not allow uploading compressed files containing symlinks unless this is specifically required (in which case it will be necessary to enforce an allowlist of the files that can be symlinked to).

## DOCX:B30:R86

V5.2.6 | File Handling | File Upload and Content | Applicable candidate | Verify that the application rejects uploaded images with a pixel size larger than the maximum allowed, to prevent pixel flood attacks.

## DOCX:B30:R87

V5.3.1 | File Handling | File Storage | Applicable candidate | Verify that files uploaded or generated by untrusted input and stored in a public folder, are not executed as server-side program code when accessed directly with an HTTP request.

## DOCX:B30:R88

V5.3.2 | File Handling | File Storage | Applicable candidate | Verify that when the application creates file paths for file operations, instead of user-submitted filenames, it uses internally generated or trusted data, or if user-submitted filenames or file metadata must be used, strict validation and sanitization must be applied. This is to protect against path traversal, local or remote file inclusion (LFI, RFI), and server-side request forgery (SSRF) attacks.

## DOCX:B30:R89

V5.3.3 | File Handling | File Storage | Applicable candidate | Verify that server-side file processing, such as file decompression, ignores user-provided path information to prevent vulnerabilities such as zip slip.

## DOCX:B30:R90

V5.4.1 | File Handling | File Download | Applicable candidate | Verify that the application validates or ignores user-submitted filenames, including in a JSON, JSONP, or URL parameter and specifies a filename in the Content-Disposition header field in the response.

## DOCX:B30:R91

V5.4.2 | File Handling | File Download | Applicable candidate | Verify that file names served (e.g., in HTTP response header fields or email attachments) are encoded or sanitized (e.g., following RFC 6266) to preserve document structure and prevent injection attacks.

## DOCX:B30:R92

V5.4.3 | File Handling | File Download | Applicable candidate | Verify that files obtained from untrusted sources are scanned by antivirus scanners to prevent serving of known malicious content.

## DOCX:B30:R93

V6.1.1 | Authentication | Authentication Documentation | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that application documentation defines how controls such as rate limiting, anti-automation, and adaptive response, are used to defend against attacks such as credential stuffing and password brute force. The documentation must make clear how these controls are configured and prevent malicious account lockout.

## DOCX:B30:R94

V6.1.2 | Authentication | Authentication Documentation | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that a list of context-specific words is documented in order to prevent their use in passwords. The list could include permutations of organization names, product names, system identifiers, project codenames, department or role names, and similar.

## DOCX:B30:R95

V6.1.3 | Authentication | Authentication Documentation | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that, if the application includes multiple authentication pathways, these are all documented together with the security controls and authentication strength which must be consistently enforced across them.

## DOCX:B30:R96

V6.2.1 | Authentication | Password Security | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that user set passwords are at least 8 characters in length although a minimum of 15 characters is strongly recommended.

## DOCX:B30:R97

V6.2.2 | Authentication | Password Security | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that users can change their password.

## DOCX:B30:R98

V6.2.3 | Authentication | Password Security | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that password change functionality requires the user's current and new password.

## DOCX:B30:R99

V6.2.4 | Authentication | Password Security | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that passwords submitted during account registration or password change are checked against an available set of, at least, the top 3000 passwords which match the application's password policy, e.g. minimum length.

## DOCX:B30:R100

V6.2.5 | Authentication | Password Security | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that passwords of any composition can be used, without rules limiting the type of characters permitted. There must be no requirement for a minimum number of upper or lower case characters, numbers, or special characters.

## DOCX:B30:R101

V6.2.6 | Authentication | Password Security | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that password input fields use type=password to mask the entry. Applications may allow the user to temporarily view the entire masked password, or the last typed character of the password.

## DOCX:B30:R102

V6.2.7 | Authentication | Password Security | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that "paste" functionality, browser password helpers, and external password managers are permitted.

## DOCX:B30:R103

V6.2.8 | Authentication | Password Security | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that the application verifies the user's password exactly as received from the user, without any modifications such as truncation or case transformation.

## DOCX:B30:R104

V6.2.9 | Authentication | Password Security | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that passwords of at least 64 characters are permitted.

## DOCX:B30:R105

V6.2.10 | Authentication | Password Security | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that a user's password stays valid until it is discovered to be compromised or the user rotates it. The application must not require periodic credential rotation.

## DOCX:B30:R106

V6.2.11 | Authentication | Password Security | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that the documented list of context specific words is used to prevent easy to guess passwords being created.

## DOCX:B30:R107

V6.2.12 | Authentication | Password Security | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that passwords submitted during account registration or password changes are checked against a set of breached passwords.

## DOCX:B30:R108

V6.3.1 | Authentication | General Authentication Security | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that controls to prevent attacks such as credential stuffing and password brute force are implemented according to the application's security documentation.

## DOCX:B30:R109

V6.3.2 | Authentication | General Authentication Security | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that default user accounts (e.g., "root", "admin", or "sa") are not present in the application or are disabled.

## DOCX:B30:R110

V6.3.3 | Authentication | General Authentication Security | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that either a multi-factor authentication mechanism or a combination of single-factor authentication mechanisms, must be used in order to access the application. For L3, one of the factors must be a hardware-based authentication mechanism which provides compromise and impersonation resistance against phishing attacks while verifying the intent to authenticate by requiring a user-initiated action (such as a button press on a FIDO hardware key or a mobile phone). Relaxing any of the considerations in this requirement requires a fully documented rationale and a comprehensive set of mitigating controls.

## DOCX:B30:R111

V6.3.4 | Authentication | General Authentication Security | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that, if the application includes multiple authentication pathways, there are no undocumented pathways and that security controls and authentication strength are enforced consistently.

## DOCX:B30:R112

V6.3.5 | Authentication | General Authentication Security | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that users are notified of suspicious authentication attempts (successful or unsuccessful). This may include authentication attempts from an unusual location or client, partially successful authentication (only one of multiple factors), an authentication attempt after a long period of inactivity or a successful authentication after several unsuccessful attempts.

## DOCX:B30:R113

V6.3.6 | Authentication | General Authentication Security | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that email is not used as either a single-factor or multi-factor authentication mechanism.

## DOCX:B30:R114

V6.3.7 | Authentication | General Authentication Security | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that users are notified after updates to authentication details, such as credential resets or modification of the username or email address.

## DOCX:B30:R115

V6.3.8 | Authentication | General Authentication Security | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that valid users cannot be deduced from failed authentication challenges, such as by basing on error messages, HTTP response codes, or different response times. Registration and forgot password functionality must also have this protection.

## DOCX:B30:R116

V6.4.1 | Authentication | Authentication Factor Lifecycle and Recovery | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that system generated initial passwords or activation codes are securely randomly generated, follow the existing password policy, and expire after a short period of time or after they are initially used. These initial secrets must not be permitted to become the long term password.

## DOCX:B30:R117

V6.4.2 | Authentication | Authentication Factor Lifecycle and Recovery | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that password hints or knowledge-based authentication (so-called "secret questions") are not present.

## DOCX:B30:R118

V6.4.3 | Authentication | Authentication Factor Lifecycle and Recovery | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that a secure process for resetting a forgotten password is implemented, that does not bypass any enabled multi-factor authentication mechanisms.

## DOCX:B30:R119

V6.4.4 | Authentication | Authentication Factor Lifecycle and Recovery | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that if a multi-factor authentication factor is lost, evidence of identity proofing is performed at the same level as during enrollment.

## DOCX:B30:R120

V6.4.5 | Authentication | Authentication Factor Lifecycle and Recovery | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that renewal instructions for authentication mechanisms which expire are sent with enough time to be carried out before the old authentication mechanism expires, configuring automated reminders if necessary.

## DOCX:B30:R121

V6.4.6 | Authentication | Authentication Factor Lifecycle and Recovery | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that administrative users can initiate the password reset process for the user, but that this does not allow them to change or choose the user's password. This prevents a situation where they know the user's password.

## DOCX:B30:R122

V6.5.1 | Authentication | General Multi-factor authentication requirements | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that lookup secrets, out-of-band authentication requests or codes, and time-based one-time passwords (TOTPs) are only successfully usable once.

## DOCX:B30:R123

V6.5.2 | Authentication | General Multi-factor authentication requirements | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that, when being stored in the application's backend, lookup secrets with less than 112 bits of entropy (19 random alphanumeric characters or 34 random digits) are hashed with an approved password storage hashing algorithm that incorporates a 32-bit random salt. A standard hash function can be used if the secret has 112 bits of entropy or more.

## DOCX:B30:R124

V6.5.3 | Authentication | General Multi-factor authentication requirements | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that lookup secrets, out-of-band authentication code, and time-based one-time password seeds, are generated using a Cryptographically Secure Pseudorandom Number Generator (CSPRNG) to avoid predictable values.

## DOCX:B30:R125

V6.5.4 | Authentication | General Multi-factor authentication requirements | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that lookup secrets and out-of-band authentication codes have a minimum of 20 bits of entropy (typically 4 random alphanumeric characters or 6 random digits is sufficient).

## DOCX:B30:R126

V6.5.5 | Authentication | General Multi-factor authentication requirements | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that out-of-band authentication requests, codes, or tokens, as well as time-based one-time passwords (TOTPs) have a defined lifetime. Out of band requests must have a maximum lifetime of 10 minutes and for TOTP a maximum lifetime of 30 seconds.

## DOCX:B30:R127

V6.5.6 | Authentication | General Multi-factor authentication requirements | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that any authentication factor (including physical devices) can be revoked in case of theft or other loss.

## DOCX:B30:R128

V6.5.7 | Authentication | General Multi-factor authentication requirements | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that biometric authentication mechanisms are only used as secondary factors together with either something you have or something you know.

## DOCX:B30:R129

V6.5.8 | Authentication | General Multi-factor authentication requirements | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that time-based one-time passwords (TOTPs) are checked based on a time source from a trusted service and not from an untrusted or client provided time.

## DOCX:B30:R130

V6.7.1 | Authentication | Cryptographic authentication mechanism | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that the certificates used to verify cryptographic authentication assertions are stored in a way protects them from modification.

## DOCX:B30:R131

V6.7.2 | Authentication | Cryptographic authentication mechanism | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that the challenge nonce is at least 64 bits in length, and statistically unique or unique over the lifetime of the cryptographic device.

## DOCX:B30:R132

V6.8.1 | Authentication | Authentication with an Identity Provider | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that, if the application supports multiple identity providers (IdPs), the user's identity cannot be spoofed via another supported identity provider (eg. by using the same user identifier). The standard mitigation would be for the application to register and identify the user using a combination of the IdP ID (serving as a namespace) and the user's ID in the IdP.

## DOCX:B30:R133

V6.8.2 | Authentication | Authentication with an Identity Provider | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that the presence and integrity of digital signatures on authentication assertions (for example on JWTs or SAML assertions) are always validated, rejecting any assertions that are unsigned or have invalid signatures.

## DOCX:B30:R134

V6.8.3 | Authentication | Authentication with an Identity Provider | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that SAML assertions are uniquely processed and used only once within the validity period to prevent replay attacks.

## DOCX:B30:R135

V6.8.4 | Authentication | Authentication with an Identity Provider | Applicable/conditional — authentication method and IdP responsibilities must be confirmed | Verify that, if an application uses a separate Identity Provider (IdP) and expects specific authentication strength, methods, or recentness for specific functions, the application verifies this using the information returned by the IdP. For example, if OIDC is used, this might be achieved by validating ID Token claims such as 'acr', 'amr', and 'auth_time' (if present). If the IdP does not provide this information, the application must have a documented fallback approach that assumes that the minimum strength authentication mechanism was used (for example, single-factor authentication using username and password).

## DOCX:B30:R136

V7.1.1 | Session Management | Session Management Documentation | Applicable candidate | Verify that the user's session inactivity timeout and absolute maximum session lifetime are documented, are appropriate in combination with other controls, and that the documentation includes justification for any deviations from NIST SP 800-63B re-authentication requirements.

## DOCX:B30:R137

V7.1.2 | Session Management | Session Management Documentation | Applicable candidate | Verify that the documentation defines how many concurrent (parallel) sessions are allowed for one account as well as the intended behaviors and actions to be taken when the maximum number of active sessions is reached.

## DOCX:B30:R138

V7.1.3 | Session Management | Session Management Documentation | Applicable candidate | Verify that all systems that create and manage user sessions as part of a federated identity management ecosystem (such as SSO systems) are documented along with controls to coordinate session lifetimes, termination, and any other conditions that require re-authentication.

## DOCX:B30:R139

V7.2.1 | Session Management | Fundamental Session Management Security | Applicable candidate | Verify that the application performs all session token verification using a trusted, backend service.

## DOCX:B30:R140

V7.2.2 | Session Management | Fundamental Session Management Security | Applicable candidate | Verify that the application uses either self-contained or reference tokens that are dynamically generated for session management, i.e. not using static API secrets and keys.

## DOCX:B30:R141

V7.2.3 | Session Management | Fundamental Session Management Security | Applicable candidate | Verify that if reference tokens are used to represent user sessions, they are unique and generated using a cryptographically secure pseudo-random number generator (CSPRNG) and possess at least 128 bits of entropy.

## DOCX:B30:R142

V7.2.4 | Session Management | Fundamental Session Management Security | Applicable candidate | Verify that the application generates a new session token on user authentication, including re-authentication, and terminates the current session token.

## DOCX:B30:R143

V7.3.1 | Session Management | Session Timeout | Applicable candidate | Verify that there is an inactivity timeout such that re-authentication is enforced according to risk analysis and documented security decisions.

## DOCX:B30:R144

V7.3.2 | Session Management | Session Timeout | Applicable candidate | Verify that there is an absolute maximum session lifetime such that re-authentication is enforced according to risk analysis and documented security decisions.

## DOCX:B30:R145

V7.4.1 | Session Management | Session Termination | Applicable candidate | Verify that when session termination is triggered (such as logout or expiration), the application disallows any further use of the session. For reference tokens or stateful sessions, this means invalidating the session data at the application backend. Applications using self-contained tokens will need a solution such as maintaining a list of terminated tokens, disallowing tokens produced before a per-user date and time or rotating a per-user signing key.

## DOCX:B30:R146

V7.4.2 | Session Management | Session Termination | Applicable candidate | Verify that the application terminates all active sessions when a user account is disabled or deleted (such as an employee leaving the company).

## DOCX:B30:R147

V7.4.3 | Session Management | Session Termination | Applicable candidate | Verify that the application gives the option to terminate all other active sessions after a successful change or removal of any authentication factor (including password change via reset or recovery and, if present, an MFA settings update).

## DOCX:B30:R148

V7.4.4 | Session Management | Session Termination | Applicable candidate | Verify that all pages that require authentication have easy and visible access to logout functionality.

## DOCX:B30:R149

V7.4.5 | Session Management | Session Termination | Applicable candidate | Verify that application administrators are able to terminate active sessions for an individual user or for all users.

## DOCX:B30:R150

V7.5.1 | Session Management | Defenses Against Session Abuse | Applicable candidate | Verify that the application requires full re-authentication before allowing modifications to sensitive account attributes which may affect authentication such as email address, phone number, MFA configuration, or other information used in account recovery.

## DOCX:B30:R151

V7.5.2 | Session Management | Defenses Against Session Abuse | Applicable candidate | Verify that users are able to view and (having authenticated again with at least one factor) terminate any or all currently active sessions.

## DOCX:B30:R152

V7.5.3 | Session Management | Defenses Against Session Abuse | Applicable candidate | Verify that the application requires further authentication with at least one factor or secondary verification before performing highly sensitive transactions or operations.

## DOCX:B30:R153

V7.6.1 | Session Management | Federated Re-authentication | Applicable candidate | Verify that session lifetime and termination between Relying Parties (RPs) and Identity Providers (IdPs) behave as documented, requiring re-authentication as necessary such as when the maximum time between IdP authentication events is reached.

## DOCX:B30:R154

V7.6.2 | Session Management | Federated Re-authentication | Applicable candidate | Verify that creation of a session requires either the user's consent or an explicit action, preventing the creation of new application sessions without user interaction.

## DOCX:B30:R155

V8.1.1 | Authorization | Authorization Documentation | Applicable candidate | Verify that authorization documentation defines rules for restricting function-level and data-specific access based on consumer permissions and resource attributes.

## DOCX:B30:R156

V8.1.2 | Authorization | Authorization Documentation | Applicable candidate | Verify that authorization documentation defines rules for field-level access restrictions (both read and write) based on consumer permissions and resource attributes. Note that these rules might depend on other attribute values of the relevant data object, such as state or status.

## DOCX:B30:R157

V8.1.3 | Authorization | Authorization Documentation | Applicable candidate | Verify that the application's documentation defines the environmental and contextual attributes (including but not limited to, time of day, user location, IP address, or device) that are used in the application to make security decisions, including those pertaining to authentication and authorization.

## DOCX:B30:R158

V8.1.4 | Authorization | Authorization Documentation | Applicable candidate | Verify that authentication and authorization documentation defines how environmental and contextual factors are used in decision-making, in addition to function-level, data-specific, and field-level authorization. This should include the attributes evaluated, thresholds for risk, and actions taken (e.g., allow, challenge, deny, step-up authentication).

## DOCX:B30:R159

V8.2.1 | Authorization | General Authorization Design | Applicable candidate | Verify that the application ensures that function-level access is restricted to consumers with explicit permissions.

## DOCX:B30:R160

V8.2.2 | Authorization | General Authorization Design | Applicable candidate | Verify that the application ensures that data-specific access is restricted to consumers with explicit permissions to specific data items to mitigate insecure direct object reference (IDOR) and broken object level authorization (BOLA).

## DOCX:B30:R161

V8.2.3 | Authorization | General Authorization Design | Applicable candidate | Verify that the application ensures that field-level access is restricted to consumers with explicit permissions to specific fields to mitigate broken object property level authorization (BOPLA).

## DOCX:B30:R162

V8.2.4 | Authorization | General Authorization Design | Applicable candidate | Verify that adaptive security controls based on a consumer's environmental and contextual attributes (such as time of day, location, IP address, or device) are implemented for authentication and authorization decisions, as defined in the application's documentation. These controls must be applied when the consumer tries to start a new session and also during an existing session.

## DOCX:B30:R163

V8.3.1 | Authorization | Operation Level Authorization | Applicable candidate | Verify that the application enforces authorization rules at a trusted service layer and doesn't rely on controls that an untrusted consumer could manipulate, such as client-side JavaScript.

## DOCX:B30:R164

V8.3.2 | Authorization | Operation Level Authorization | Applicable candidate | Verify that changes to values on which authorization decisions are made are applied immediately. Where changes cannot be applied immediately, (such as when relying on data in self-contained tokens), there must be mitigating controls to alert when a consumer performs an action when they are no longer authorized to do so and revert the change. Note that this alternative would not mitigate information leakage.

## DOCX:B30:R165

V8.3.3 | Authorization | Operation Level Authorization | Applicable candidate | Verify that access to an object is based on the originating subject's (e.g. consumer's) permissions, not on the permissions of any intermediary or service acting on their behalf. For example, if a consumer calls a web service using a self-contained token for authentication, and the service then requests data from a different service, the second service will use the consumer's token, rather than a machine-to-machine token from the first service, to make permission decisions.

## DOCX:B30:R166

V8.4.1 | Authorization | Other Authorization Considerations | Applicable candidate | Verify that multi-tenant applications use cross-tenant controls to ensure consumer operations will never affect tenants with which they do not have permissions to interact.

## DOCX:B30:R167

V8.4.2 | Authorization | Other Authorization Considerations | Applicable candidate | Verify that access to administrative interfaces incorporates multiple layers of security, including continuous consumer identity verification, device security posture assessment, and contextual risk analysis, ensuring that network location or trusted endpoints are not the sole factors for authorization even though they may reduce the likelihood of unauthorized access.

## DOCX:B30:R168

V10.1.1 | OAuth and OIDC | Generic OAuth and OIDC Security | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that tokens are only sent to components that strictly need them. For example, when using a backend-for-frontend pattern for browser-based JavaScript applications, access and refresh tokens shall only be accessible for the backend.

## DOCX:B30:R169

V10.1.2 | OAuth and OIDC | Generic OAuth and OIDC Security | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that the client only accepts values from the authorization server (such as the authorization code or ID Token) if these values result from an authorization flow that was initiated by the same user agent session and transaction. This requires that client-generated secrets, such as the proof key for code exchange (PKCE) 'code_verifier', 'state' or OIDC 'nonce', are not guessable, are specific to the transaction, and are securely bound to both the client and the user agent session in which the transaction was started.

## DOCX:B30:R170

V10.2.1 | OAuth and OIDC | OAuth Client | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that, if the code flow is used, the OAuth client has protection against browser-based request forgery attacks, commonly known as cross-site request forgery (CSRF), which trigger token requests, either by using proof key for code exchange (PKCE) functionality or checking the 'state' parameter that was sent in the authorization request.

## DOCX:B30:R171

V10.2.2 | OAuth and OIDC | OAuth Client | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that, if the OAuth client can interact with more than one authorization server, it has a defense against mix-up attacks. For example, it could require that the authorization server return the 'iss' parameter value and validate it in the authorization response and the token response.

## DOCX:B30:R172

V10.2.3 | OAuth and OIDC | OAuth Client | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that the OAuth client only requests the required scopes (or other authorization parameters) in requests to the authorization server.

## DOCX:B30:R173

V10.3.1 | OAuth and OIDC | OAuth Resource Server | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that the resource server only accepts access tokens that are intended for use with that service (audience). The audience may be included in a structured access token (such as the 'aud' claim in JWT), or it can be checked using the token introspection endpoint.

## DOCX:B30:R174

V10.3.2 | OAuth and OIDC | OAuth Resource Server | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that the resource server enforces authorization decisions based on claims from the access token that define delegated authorization. If claims such as 'sub', 'scope', and 'authorization_details' are present, they must be part of the decision.

## DOCX:B30:R175

V10.3.3 | OAuth and OIDC | OAuth Resource Server | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that if an access control decision requires identifying a unique user from an access token (JWT or related token introspection response), the resource server identifies the user from claims that cannot be reassigned to other users. Typically, it means using a combination of 'iss' and 'sub' claims.

## DOCX:B30:R176

V10.3.4 | OAuth and OIDC | OAuth Resource Server | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that, if the resource server requires specific authentication strength, methods, or recentness, it verifies that the presented access token satisfies these constraints. For example, if present, using the OIDC 'acr', 'amr' and 'auth_time' claims respectively.

## DOCX:B30:R177

V10.3.5 | OAuth and OIDC | OAuth Resource Server | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that the resource server prevents the use of stolen access tokens or replay of access tokens (from unauthorized parties) by requiring sender-constrained access tokens, either Mutual TLS for OAuth 2 or OAuth 2 Demonstration of Proof of Possession (DPoP).

## DOCX:B30:R178

V10.4.1 | OAuth and OIDC | OAuth Authorization Server | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that the authorization server validates redirect URIs based on a client-specific allowlist of pre-registered URIs using exact string comparison.

## DOCX:B30:R179

V10.4.2 | OAuth and OIDC | OAuth Authorization Server | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that, if the authorization server returns the authorization code in the authorization response, it can be used only once for a token request. For the second valid request with an authorization code that has already been used to issue an access token, the authorization server must reject a token request and revoke any issued tokens related to the authorization code.

## DOCX:B30:R180

V10.4.3 | OAuth and OIDC | OAuth Authorization Server | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that the authorization code is short-lived. The maximum lifetime can be up to 10 minutes for L1 and L2 applications and up to 1 minute for L3 applications.

## DOCX:B30:R181

V10.4.4 | OAuth and OIDC | OAuth Authorization Server | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that for a given client, the authorization server only allows the usage of grants that this client needs to use. Note that the grants 'token' (Implicit flow) and 'password' (Resource Owner Password Credentials flow) must no longer be used.

## DOCX:B30:R182

V10.4.5 | OAuth and OIDC | OAuth Authorization Server | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that the authorization server mitigates refresh token replay attacks for public clients, preferably using sender-constrained refresh tokens, i.e., Demonstrating Proof of Possession (DPoP) or Certificate-Bound Access Tokens using mutual TLS (mTLS). For L1 and L2 applications, refresh token rotation may be used. If refresh token rotation is used, the authorization server must invalidate the refresh token after usage, and revoke all refresh tokens for that authorization if an already used and invalidated refresh token is provided.

## DOCX:B30:R183

V10.4.6 | OAuth and OIDC | OAuth Authorization Server | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that, if the code grant is used, the authorization server mitigates authorization code interception attacks by requiring proof key for code exchange (PKCE). For authorization requests, the authorization server must require a valid 'code_challenge' value and must not accept a 'code_challenge_method' value of 'plain'. For a token request, it must require validation of the 'code_verifier' parameter.

## DOCX:B30:R184

V10.4.7 | OAuth and OIDC | OAuth Authorization Server | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that if the authorization server supports unauthenticated dynamic client registration, it mitigates the risk of malicious client applications. It must validate client metadata such as any registered URIs, ensure the user's consent, and warn the user before processing an authorization request with an untrusted client application.

## DOCX:B30:R185

V10.4.8 | OAuth and OIDC | OAuth Authorization Server | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that refresh tokens have an absolute expiration, including if sliding refresh token expiration is applied.

## DOCX:B30:R186

V10.4.9 | OAuth and OIDC | OAuth Authorization Server | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that refresh tokens and reference access tokens can be revoked by an authorized user using the authorization server user interface, to mitigate the risk of malicious clients or stolen tokens.

## DOCX:B30:R187

V10.4.10 | OAuth and OIDC | OAuth Authorization Server | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that confidential client is authenticated for client-to-authorized server backchannel requests such as token requests, pushed authorization requests (PAR), and token revocation requests.

## DOCX:B30:R188

V10.4.11 | OAuth and OIDC | OAuth Authorization Server | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that the authorization server configuration only assigns the required scopes to the OAuth client.

## DOCX:B30:R189

V10.4.12 | OAuth and OIDC | OAuth Authorization Server | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that for a given client, the authorization server only allows the 'response_mode' value that this client needs to use. For example, by having the authorization server validate this value against the expected values or by using pushed authorization request (PAR) or JWT-secured Authorization Request (JAR).

## DOCX:B30:R190

V10.4.13 | OAuth and OIDC | OAuth Authorization Server | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that grant type 'code' is always used together with pushed authorization requests (PAR).

## DOCX:B30:R191

V10.4.14 | OAuth and OIDC | OAuth Authorization Server | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that the authorization server issues only sender-constrained (Proof-of-Possession) access tokens, either with certificate-bound access tokens using mutual TLS (mTLS) or DPoP-bound access tokens (Demonstration of Proof of Possession).

## DOCX:B30:R192

V10.4.15 | OAuth and OIDC | OAuth Authorization Server | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that, for a server-side client (which is not executed on the end-user device), the authorization server ensures that the 'authorization_details' parameter value is from the client backend and that the user has not tampered with it. For example, by requiring the usage of pushed authorization request (PAR) or JWT-secured Authorization Request (JAR).

## DOCX:B30:R193

V10.4.16 | OAuth and OIDC | OAuth Authorization Server | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that the client is confidential and the authorization server requires the use of strong client authentication methods (based on public-key cryptography and resistant to replay attacks), such as mutual TLS ('tls_client_auth', 'self_signed_tls_client_auth') or private key JWT ('private_key_jwt').

## DOCX:B30:R194

V10.5.1 | OAuth and OIDC | OIDC Client | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that the client (as the relying party) mitigates ID Token replay attacks. For example, by ensuring that the 'nonce' claim in the ID Token matches the 'nonce' value sent in the authentication request to the OpenID Provider (in OAuth2 refereed to as the authorization request sent to the authorization server).

## DOCX:B30:R195

V10.5.2 | OAuth and OIDC | OIDC Client | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that the client uniquely identifies the user from ID Token claims, usually the 'sub' claim, which cannot be reassigned to other users (for the scope of an identity provider).

## DOCX:B30:R196

V10.5.3 | OAuth and OIDC | OIDC Client | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that the client rejects attempts by a malicious authorization server to impersonate another authorization server through authorization server metadata. The client must reject authorization server metadata if the issuer URL in the authorization server metadata does not exactly match the pre-configured issuer URL expected by the client.

## DOCX:B30:R197

V10.5.4 | OAuth and OIDC | OIDC Client | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that the client validates that the ID Token is intended to be used for that client (audience) by checking that the 'aud' claim from the token is equal to the 'client_id' value for the client.

## DOCX:B30:R198

V10.5.5 | OAuth and OIDC | OIDC Client | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that, when using OIDC back-channel logout, the relying party mitigates denial of service through forced logout and cross-JWT confusion in the logout flow. The client must verify that the logout token is correctly typed with a value of 'logout+jwt', contains the 'event' claim with the correct member name, and does not contain a 'nonce' claim. Note that it is also recommended to have a short expiration (e.g., 2 minutes).

## DOCX:B30:R199

V10.6.1 | OAuth and OIDC | OpenID Provider | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that the OpenID Provider only allows values 'code', 'ciba', 'id_token', or 'id_token code' for response mode. Note that 'code' is preferred over 'id_token code' (the OIDC Hybrid flow), and 'token' (any Implicit flow) must not be used.

## DOCX:B30:R200

V10.6.2 | OAuth and OIDC | OpenID Provider | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that the OpenID Provider mitigates denial of service through forced logout. By obtaining explicit confirmation from the end-user or, if present, validating parameters in the logout request (initiated by the relying party), such as the 'id_token_hint'.

## DOCX:B30:R201

V10.7.1 | OAuth and OIDC | Consent Management | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that the authorization server ensures that the user consents to each authorization request. If the identity of the client cannot be assured, the authorization server must always explicitly prompt the user for consent.

## DOCX:B30:R202

V10.7.2 | OAuth and OIDC | Consent Management | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that when the authorization server prompts for user consent, it presents sufficient and clear information about what is being consented to. When applicable, this should include the nature of the requested authorizations (typically based on scope, resource server, Rich Authorization Requests (RAR) authorization details), the identity of the authorized application, and the lifetime of these authorizations.

## DOCX:B30:R203

V10.7.3 | OAuth and OIDC | Consent Management | Conditional — only if OAuth/OIDC protocol/features are used by the IdP integration | Verify that the user can review, modify, and revoke consents which the user has granted through the authorization server.

## DOCX:B30:R204

V11.1.1 | Cryptography | Cryptographic Inventory and Documentation | Conditional — cryptographic functions under application/vendor control | Verify that there is a documented policy for management of cryptographic keys and a cryptographic key lifecycle that follows a key management standard such as NIST SP 800-57. This should include ensuring that keys are not overshared (for example, with more than two entities for shared secrets and more than one entity for private keys).

## DOCX:B30:R205

V11.1.2 | Cryptography | Cryptographic Inventory and Documentation | Conditional — cryptographic functions under application/vendor control | Verify that a cryptographic inventory is performed, maintained, regularly updated, and includes all cryptographic keys, algorithms, and certificates used by the application. It must also document where keys can and cannot be used in the system, and the types of data that can and cannot be protected using the keys.

## DOCX:B30:R206

V11.1.3 | Cryptography | Cryptographic Inventory and Documentation | Conditional — cryptographic functions under application/vendor control | Verify that cryptographic discovery mechanisms are employed to identify all instances of cryptography in the system, including encryption, hashing, and signing operations.

## DOCX:B30:R207

V11.1.4 | Cryptography | Cryptographic Inventory and Documentation | Conditional — cryptographic functions under application/vendor control | Verify that a cryptographic inventory is maintained. This must include a documented plan that outlines the migration path to new cryptographic standards, such as post-quantum cryptography, in order to react to future threats.

## DOCX:B30:R208

V11.2.1 | Cryptography | Secure Cryptography Implementation | Conditional — cryptographic functions under application/vendor control | Verify that industry-validated implementations (including libraries and hardware-accelerated implementations) are used for cryptographic operations.

## DOCX:B30:R209

V11.2.2 | Cryptography | Secure Cryptography Implementation | Conditional — cryptographic functions under application/vendor control | Verify that the application is designed with crypto agility such that random number, authenticated encryption, MAC, or hashing algorithms, key lengths, rounds, ciphers and modes can be reconfigured, upgraded, or swapped at any time, to protect against cryptographic breaks. Similarly, it must also be possible to replace keys and passwords and re-encrypt data. This will allow for seamless upgrades to post-quantum cryptography (PQC), once high-assurance implementations of approved PQC schemes or standards are widely available.

## DOCX:B30:R210

V11.2.3 | Cryptography | Secure Cryptography Implementation | Conditional — cryptographic functions under application/vendor control | Verify that all cryptographic primitives utilize a minimum of 128-bits of security based on the algorithm, key size, and configuration. For example, a 256-bit ECC key provides roughly 128 bits of security where RSA requires a 3072-bit key to achieve 128 bits of security.

## DOCX:B30:R211

V11.2.4 | Cryptography | Secure Cryptography Implementation | Conditional — cryptographic functions under application/vendor control | Verify that all cryptographic operations are constant-time, with no 'short-circuit' operations in comparisons, calculations, or returns, to avoid leaking information.

## DOCX:B30:R212

V11.2.5 | Cryptography | Secure Cryptography Implementation | Conditional — cryptographic functions under application/vendor control | Verify that all cryptographic modules fail securely, and errors are handled in a way that does not enable vulnerabilities, such as Padding Oracle attacks.

## DOCX:B30:R213

V11.3.1 | Cryptography | Encryption Algorithms | Conditional — cryptographic functions under application/vendor control | Verify that insecure block modes (e.g., ECB) and weak padding schemes (e.g., PKCS#1 v1.5) are not used.

## DOCX:B30:R214

V11.3.2 | Cryptography | Encryption Algorithms | Conditional — cryptographic functions under application/vendor control | Verify that only approved ciphers and modes such as AES with GCM are used.

## DOCX:B30:R215

V11.3.3 | Cryptography | Encryption Algorithms | Conditional — cryptographic functions under application/vendor control | Verify that encrypted data is protected against unauthorized modification preferably by using an approved authenticated encryption method or by combining an approved encryption method with an approved MAC algorithm.

## DOCX:B30:R216

V11.3.4 | Cryptography | Encryption Algorithms | Conditional — cryptographic functions under application/vendor control | Verify that nonces, initialization vectors, and other single-use numbers are not used for more than one encryption key and data-element pair. The method of generation must be appropriate for the algorithm being used.

## DOCX:B30:R217

V11.3.5 | Cryptography | Encryption Algorithms | Conditional — cryptographic functions under application/vendor control | Verify that any combination of an encryption algorithm and a MAC algorithm is operating in encrypt-then-MAC mode.

## DOCX:B30:R218

V11.4.1 | Cryptography | Hashing and Hash-based Functions | Conditional — cryptographic functions under application/vendor control | Verify that only approved hash functions are used for general cryptographic use cases, including digital signatures, HMAC, KDF, and random bit generation. Disallowed hash functions, such as MD5, must not be used for any cryptographic purpose.

## DOCX:B30:R219

V11.4.2 | Cryptography | Hashing and Hash-based Functions | Conditional — cryptographic functions under application/vendor control | Verify that passwords are stored using an approved, computationally intensive, key derivation function (also known as a "password hashing function"), with parameter settings configured based on current guidance. The settings should balance security and performance to make brute-force attacks sufficiently challenging for the required level of security.

## DOCX:B30:R220

V11.4.3 | Cryptography | Hashing and Hash-based Functions | Conditional — cryptographic functions under application/vendor control | Verify that hash functions used in digital signatures, as part of data authentication or data integrity are collision resistant and have appropriate bit-lengths. If collision resistance is required, the output length must be at least 256 bits. If only resistance to second pre-image attacks is required, the output length must be at least 128 bits.

## DOCX:B30:R221

V11.4.4 | Cryptography | Hashing and Hash-based Functions | Conditional — cryptographic functions under application/vendor control | Verify that the application uses approved key derivation functions with key stretching parameters when deriving secret keys from passwords. The parameters in use must balance security and performance to prevent brute-force attacks from compromising the resulting cryptographic key.

## DOCX:B30:R222

V11.5.1 | Cryptography | Random Values | Conditional — cryptographic functions under application/vendor control | Verify that all random numbers and strings which are intended to be non-guessable must be generated using a cryptographically secure pseudo-random number generator (CSPRNG) and have at least 128 bits of entropy. Note that UUIDs do not respect this condition.

## DOCX:B30:R223

V11.5.2 | Cryptography | Random Values | Conditional — cryptographic functions under application/vendor control | Verify that the random number generation mechanism in use is designed to work securely, even under heavy demand.

## DOCX:B30:R224

V11.6.1 | Cryptography | Public Key Cryptography | Conditional — cryptographic functions under application/vendor control | Verify that only approved cryptographic algorithms and modes of operation are used for key generation and seeding, and digital signature generation and verification. Key generation algorithms must not generate insecure keys vulnerable to known attacks, for example, RSA keys which are vulnerable to Fermat factorization.

## DOCX:B30:R225

V11.6.2 | Cryptography | Public Key Cryptography | Conditional — cryptographic functions under application/vendor control | Verify that approved cryptographic algorithms are used for key exchange (such as Diffie-Hellman) with a focus on ensuring that key exchange mechanisms use secure parameters. This will prevent attacks on the key establishment process which could lead to adversary-in-the-middle attacks or cryptographic breaks.

## DOCX:B30:R226

V12.1.1 | Secure Communication | General TLS Security Guidance | Applicable candidate — where the corresponding client/service connections exist | Verify that only the latest recommended versions of the TLS protocol are enabled, such as TLS 1.2 and TLS 1.3. The latest version of the TLS protocol must be the preferred option.

## DOCX:B30:R227

V12.1.2 | Secure Communication | General TLS Security Guidance | Applicable candidate — where the corresponding client/service connections exist | Verify that only recommended cipher suites are enabled, with the strongest cipher suites set as preferred. L3 applications must only support cipher suites which provide forward secrecy.

## DOCX:B30:R228

V12.1.3 | Secure Communication | General TLS Security Guidance | Applicable candidate — where the corresponding client/service connections exist | Verify that the application validates that mTLS client certificates are trusted before using the certificate identity for authentication or authorization.

## DOCX:B30:R229

V12.1.4 | Secure Communication | General TLS Security Guidance | Applicable candidate — where the corresponding client/service connections exist | Verify that proper certification revocation, such as Online Certificate Status Protocol (OCSP) Stapling, is enabled and configured.

## DOCX:B30:R230

V12.1.5 | Secure Communication | General TLS Security Guidance | Applicable candidate — where the corresponding client/service connections exist | Verify that Encrypted Client Hello (ECH) is enabled in the application's TLS settings to prevent exposure of sensitive metadata, such as the Server Name Indication (SNI), during TLS handshake processes.

## DOCX:B30:R231

V12.2.1 | Secure Communication | HTTPS Communication with External Facing Services | Applicable candidate — where the corresponding client/service connections exist | Verify that TLS is used for all connectivity between a client and external facing, HTTP-based services, and does not fall back to insecure or unencrypted communications.

## DOCX:B30:R232

V12.2.2 | Secure Communication | HTTPS Communication with External Facing Services | Applicable candidate — where the corresponding client/service connections exist | Verify that external facing services use publicly trusted TLS certificates.

## DOCX:B30:R233

V12.3.1 | Secure Communication | General Service to Service Communication Security | Applicable candidate — where the corresponding client/service connections exist | Verify that an encrypted protocol such as TLS is used for all inbound and outbound connections to and from the application, including monitoring systems, management tools, remote access and SSH, middleware, databases, mainframes, partner systems, or external APIs. The server must not fall back to insecure or unencrypted protocols.

## DOCX:B30:R234

V12.3.2 | Secure Communication | General Service to Service Communication Security | Applicable candidate — where the corresponding client/service connections exist | Verify that TLS clients validate certificates received before communicating with a TLS server.

## DOCX:B30:R235

V12.3.3 | Secure Communication | General Service to Service Communication Security | Applicable candidate — where the corresponding client/service connections exist | Verify that TLS or another appropriate transport encryption mechanism used for all connectivity between internal, HTTP-based services within the application, and does not fall back to insecure or unencrypted communications.

## DOCX:B30:R236

V12.3.4 | Secure Communication | General Service to Service Communication Security | Applicable candidate — where the corresponding client/service connections exist | Verify that TLS connections between internal services use trusted certificates. Where internally generated or self-signed certificates are used, the consuming service must be configured to only trust specific internal CAs and specific self-signed certificates.

## DOCX:B30:R237

V12.3.5 | Secure Communication | General Service to Service Communication Security | Applicable candidate — where the corresponding client/service connections exist | Verify that services communicating internally within a system (intra-service communications) use strong authentication to ensure that each endpoint is verified. Strong authentication methods, such as TLS client authentication, must be employed to ensure identity, using public-key infrastructure and mechanisms that are resistant to replay attacks. For microservice architectures, consider using a service mesh to simplify certificate management and enhance security.

## DOCX:B30:R238

V13.1.1 | Configuration | Configuration Documentation | Applicable candidate | Verify that all communication needs for the application are documented. This must include external services which the application relies upon and cases where an end user might be able to provide an external location to which the application will then connect.

## DOCX:B30:R239

V13.1.2 | Configuration | Configuration Documentation | Applicable candidate | Verify that for each service the application uses, the documentation defines the maximum number of concurrent connections (e.g., connection pool limits) and how the application behaves when that limit is reached, including any fallback or recovery mechanisms, to prevent denial of service conditions.

## DOCX:B30:R240

V13.1.3 | Configuration | Configuration Documentation | Applicable candidate | Verify that the application documentation defines resource‑management strategies for every external system or service it uses (e.g., databases, file handles, threads, HTTP connections). This should include resource‑release procedures, timeout settings, failure handling, and where retry logic is implemented, specifying retry limits, delays, and back‑off algorithms. For synchronous HTTP request–response operations it should mandate short timeouts and either disable retries or strictly limit retries to prevent cascading delays and resource exhaustion.

## DOCX:B30:R241

V13.1.4 | Configuration | Configuration Documentation | Applicable candidate | Verify that the application's documentation defines the secrets that are critical for the security of the application and a schedule for rotating them, based on the organization's threat model and business requirements.

## DOCX:B30:R242

V13.2.1 | Configuration | Backend Communication Configuration | Applicable candidate | Verify that communications between backend application components that don't support the application's standard user session mechanism, including APIs, middleware, and data layers, are authenticated. Authentication must use individual service accounts, short-term tokens, or certificate-based authentication and not unchanging credentials such as passwords, API keys, or shared accounts with privileged access.

## DOCX:B30:R243

V13.2.2 | Configuration | Backend Communication Configuration | Applicable candidate | Verify that communications between backend application components, including local or operating system services, APIs, middleware, and data layers, are performed with accounts assigned the least necessary privileges.

## DOCX:B30:R244

V13.2.3 | Configuration | Backend Communication Configuration | Applicable candidate | Verify that if a credential has to be used for service authentication, the credential being used by the consumer is not a default credential (e.g., root/root or admin/admin).

## DOCX:B30:R245

V13.2.4 | Configuration | Backend Communication Configuration | Applicable candidate | Verify that an allowlist is used to define the external resources or systems with which the application is permitted to communicate (e.g., for outbound requests, data loads, or file access). This allowlist can be implemented at the application layer, web server, firewall, or a combination of different layers.

## DOCX:B30:R246

V13.2.5 | Configuration | Backend Communication Configuration | Applicable candidate | Verify that the web or application server is configured with an allowlist of resources or systems to which the server can send requests or load data or files from.

## DOCX:B30:R247

V13.2.6 | Configuration | Backend Communication Configuration | Applicable candidate | Verify that where the application connects to separate services, it follows the documented configuration for each connection, such as maximum parallel connections, behavior when maximum allowed connections is reached, connection timeouts, and retry strategies.

## DOCX:B30:R248

V13.3.1 | Configuration | Secret Management | Applicable candidate | Verify that a secrets management solution, such as a key vault, is used to securely create, store, control access to, and destroy backend secrets. These could include passwords, key material, integrations with databases and third-party systems, keys and seeds for time-based tokens, other internal secrets, and API keys. Secrets must not be included in application source code or included in build artifacts. For an L3 application, this must involve a hardware-backed solution such as an HSM.

## DOCX:B30:R249

V13.3.2 | Configuration | Secret Management | Applicable candidate | Verify that access to secret assets adheres to the principle of least privilege.

## DOCX:B30:R250

V13.3.3 | Configuration | Secret Management | Applicable candidate | Verify that all cryptographic operations are performed using an isolated security module (such as a vault or hardware security module) to securely manage and protect key material from exposure outside of the security module.

## DOCX:B30:R251

V13.3.4 | Configuration | Secret Management | Applicable candidate | Verify that secrets are configured to expire and be rotated based on the application's documentation.

## DOCX:B30:R252

V13.4.1 | Configuration | Unintended Information Leakage | Applicable candidate | Verify that the application is deployed either without any source control metadata, including the .git or .svn folders, or in a way that these folders are inaccessible both externally and to the application itself.

## DOCX:B30:R253

V13.4.2 | Configuration | Unintended Information Leakage | Applicable candidate | Verify that debug modes are disabled for all components in production environments to prevent exposure of debugging features and information leakage.

## DOCX:B30:R254

V13.4.3 | Configuration | Unintended Information Leakage | Applicable candidate | Verify that web servers do not expose directory listings to clients unless explicitly intended.

## DOCX:B30:R255

V13.4.4 | Configuration | Unintended Information Leakage | Applicable candidate | Verify that using the HTTP TRACE method is not supported in production environments, to avoid potential information leakage.

## DOCX:B30:R256

V13.4.5 | Configuration | Unintended Information Leakage | Applicable candidate | Verify that documentation (such as for internal APIs) and monitoring endpoints are not exposed unless explicitly intended.

## DOCX:B30:R257

V13.4.6 | Configuration | Unintended Information Leakage | Applicable candidate | Verify that the application does not expose detailed version information of backend components.

## DOCX:B30:R258

V13.4.7 | Configuration | Unintended Information Leakage | Applicable candidate | Verify that the web tier is configured to only serve files with specific file extensions to prevent unintentional information, configuration, and source code leakage.

## DOCX:B30:R259

V14.1.1 | Data Protection | Data Protection Documentation | Applicable candidate | Verify that all sensitive data created and processed by the application has been identified and classified into protection levels. This includes data that is only encoded and therefore easily decoded, such as Base64 strings or the plaintext payload inside a JWT. Protection levels need to take into account any data protection and privacy regulations and standards which the application is required to comply with.

## DOCX:B30:R260

V14.1.2 | Data Protection | Data Protection Documentation | Applicable candidate | Verify that all sensitive data protection levels have a documented set of protection requirements. This must include (but not be limited to) requirements related to general encryption, integrity verification, retention, how the data is to be logged, access controls around sensitive data in logs, database-level encryption, privacy and privacy-enhancing technologies to be used, and other confidentiality requirements.

## DOCX:B30:R261

V14.2.1 | Data Protection | General Data Protection | Applicable candidate | Verify that sensitive data is only sent to the server in the HTTP message body or header fields, and that the URL and query string do not contain sensitive information, such as an API key or session token.

## DOCX:B30:R262

V14.2.2 | Data Protection | General Data Protection | Applicable candidate | Verify that the application prevents sensitive data from being cached in server components, such as load balancers and application caches, or ensures that the data is securely purged after use.

## DOCX:B30:R263

V14.2.3 | Data Protection | General Data Protection | Applicable candidate | Verify that defined sensitive data is not sent to untrusted parties (e.g., user trackers) to prevent unwanted collection of data outside of the application's control.

## DOCX:B30:R264

V14.2.4 | Data Protection | General Data Protection | Applicable candidate | Verify that controls around sensitive data related to encryption, integrity verification, retention, how the data is to be logged, access controls around sensitive data in logs, privacy and privacy-enhancing technologies, are implemented as defined in the documentation for the specific data's protection level.

## DOCX:B30:R265

V14.2.5 | Data Protection | General Data Protection | Applicable candidate | Verify that caching mechanisms are configured to only cache responses which have the expected content type for that resource and do not contain sensitive, dynamic content. The web server should return a 404 or 302 response when a non-existent file is accessed rather than returning a different, valid file. This should prevent Web Cache Deception attacks.

## DOCX:B30:R266

V14.2.6 | Data Protection | General Data Protection | Applicable candidate | Verify that the application only returns the minimum required sensitive data for the application's functionality. For example, only returning some of the digits of a credit card number and not the full number. If the complete data is required, it should be masked in the user interface unless the user specifically views it.

## DOCX:B30:R267

V14.2.7 | Data Protection | General Data Protection | Applicable candidate | Verify that sensitive information is subject to data retention classification, ensuring that outdated or unnecessary data is deleted automatically, on a defined schedule, or as the situation requires.

## DOCX:B30:R268

V14.2.8 | Data Protection | General Data Protection | Applicable candidate | Verify that sensitive information is removed from the metadata of user-submitted files unless storage is consented to by the user.

## DOCX:B30:R269

V14.3.1 | Data Protection | Client-side Data Protection | Applicable candidate | Verify that authenticated data is cleared from client storage, such as the browser DOM, after the client or session is terminated. The 'Clear-Site-Data' HTTP response header field may be able to help with this but the client-side should also be able to clear up if the server connection is not available when the session is terminated.

## DOCX:B30:R270

V14.3.2 | Data Protection | Client-side Data Protection | Applicable candidate | Verify that the application sets sufficient anti-caching HTTP response header fields (i.e., Cache-Control: no-store) so that sensitive data is not cached in browsers.

## DOCX:B30:R271

V14.3.3 | Data Protection | Client-side Data Protection | Applicable candidate | Verify that data stored in browser storage (such as localStorage, sessionStorage, IndexedDB, or cookies) does not contain sensitive data, with the exception of session tokens.

## DOCX:B30:R272

V15.1.1 | Secure Coding and Architecture | Secure Coding and Architecture Documentation | Applicable candidate — vendor-developed application architecture and code | Verify that application documentation defines risk based remediation time frames for 3rd party component versions with vulnerabilities and for updating libraries in general, to minimize the risk from these components.

## DOCX:B30:R273

V15.1.2 | Secure Coding and Architecture | Secure Coding and Architecture Documentation | Applicable candidate — vendor-developed application architecture and code | Verify that an inventory catalog, such as software bill of materials (SBOM), is maintained of all third-party libraries in use, including verifying that components come from pre-defined, trusted, and continually maintained repositories.

## DOCX:B30:R274

V15.1.3 | Secure Coding and Architecture | Secure Coding and Architecture Documentation | Applicable candidate — vendor-developed application architecture and code | Verify that the application documentation identifies functionality which is time-consuming or resource-demanding. This must include how to prevent a loss of availability due to overusing this functionality and how to avoid a situation where building a response takes longer than the consumer's timeout. Potential defenses may include asynchronous processing, using queues, and limiting parallel processes per user and per application.

## DOCX:B30:R275

V15.1.4 | Secure Coding and Architecture | Secure Coding and Architecture Documentation | Applicable candidate — vendor-developed application architecture and code | Verify that application documentation highlights third-party libraries which are considered to be "risky components".

## DOCX:B30:R276

V15.1.5 | Secure Coding and Architecture | Secure Coding and Architecture Documentation | Applicable candidate — vendor-developed application architecture and code | Verify that application documentation highlights parts of the application where "dangerous functionality" is being used.

## DOCX:B30:R277

V15.2.1 | Secure Coding and Architecture | Security Architecture and Dependencies | Applicable candidate — vendor-developed application architecture and code | Verify that the application only contains components which have not breached the documented update and remediation time frames.

## DOCX:B30:R278

V15.2.2 | Secure Coding and Architecture | Security Architecture and Dependencies | Applicable candidate — vendor-developed application architecture and code | Verify that the application has implemented defenses against loss of availability due to functionality which is time-consuming or resource-demanding, based on the documented security decisions and strategies for this.

## DOCX:B30:R279

V15.2.3 | Secure Coding and Architecture | Security Architecture and Dependencies | Applicable candidate — vendor-developed application architecture and code | Verify that the production environment only includes functionality that is required for the application to function, and does not expose extraneous functionality such as test code, sample snippets, and development functionality.

## DOCX:B30:R280

V15.2.4 | Secure Coding and Architecture | Security Architecture and Dependencies | Applicable candidate — vendor-developed application architecture and code | Verify that third-party components and all of their transitive dependencies are included from the expected repository, whether internally owned or an external source, and that there is no risk of a dependency confusion attack.

## DOCX:B30:R281

V15.2.5 | Secure Coding and Architecture | Security Architecture and Dependencies | Applicable candidate — vendor-developed application architecture and code | Verify that the application implements additional protections around parts of the application which are documented as containing "dangerous functionality" or using third-party libraries considered to be "risky components". This could include techniques such as sandboxing, encapsulation, containerization or network level isolation to delay and deter attackers who compromise one part of an application from pivoting elsewhere in the application.

## DOCX:B30:R282

V15.3.1 | Secure Coding and Architecture | Defensive Coding | Applicable candidate — vendor-developed application architecture and code | Verify that the application only returns the required subset of fields from a data object. For example, it should not return an entire data object, as some individual fields should not be accessible to users.

## DOCX:B30:R283

V15.3.2 | Secure Coding and Architecture | Defensive Coding | Applicable candidate — vendor-developed application architecture and code | Verify that where the application backend makes calls to external URLs, it is configured to not follow redirects unless it is intended functionality.

## DOCX:B30:R284

V15.3.3 | Secure Coding and Architecture | Defensive Coding | Applicable candidate — vendor-developed application architecture and code | Verify that the application has countermeasures to protect against mass assignment attacks by limiting allowed fields per controller and action, e.g., it is not possible to insert or update a field value when it was not intended to be part of that action.

## DOCX:B30:R285

V15.3.4 | Secure Coding and Architecture | Defensive Coding | Applicable candidate — vendor-developed application architecture and code | Verify that all proxying and middleware components transfer the user's original IP address correctly using trusted data fields that cannot be manipulated by the end user, and the application and web server use this correct value for logging and security decisions such as rate limiting, taking into account that even the original IP address may not be reliable due to dynamic IPs, VPNs, or corporate firewalls.

## DOCX:B30:R286

V15.3.5 | Secure Coding and Architecture | Defensive Coding | Applicable candidate — vendor-developed application architecture and code | Verify that the application explicitly ensures that variables are of the correct type and performs strict equality and comparator operations. This is to avoid type juggling or type confusion vulnerabilities caused by the application code making an assumption about a variable type.

## DOCX:B30:R287

V15.3.6 | Secure Coding and Architecture | Defensive Coding | Applicable candidate — vendor-developed application architecture and code | Verify that JavaScript code is written in a way that prevents prototype pollution, for example, by using Set() or Map() instead of object literals.

## DOCX:B30:R288

V15.3.7 | Secure Coding and Architecture | Defensive Coding | Applicable candidate — vendor-developed application architecture and code | Verify that the application has defenses against HTTP parameter pollution attacks, particularly if the application framework makes no distinction about the source of request parameters (query string, body parameters, cookies, or header fields).

## DOCX:B30:R289

V16.1.1 | Security Logging and Error Handling | Security Logging Documentation | Applicable candidate | Verify that an inventory exists documenting the logging performed at each layer of the application's technology stack, what events are being logged, log formats, where that logging is stored, how it is used, how access to it is controlled, and for how long logs are kept.

## DOCX:B30:R290

V16.2.1 | Security Logging and Error Handling | General Logging | Applicable candidate | Verify that each log entry includes necessary metadata (such as when, where, who, what) that would allow for a detailed investigation of the timeline when an event happens.

## DOCX:B30:R291

V16.2.2 | Security Logging and Error Handling | General Logging | Applicable candidate | Verify that time sources for all logging components are synchronized, and that timestamps in security event metadata use UTC or include an explicit time zone offset. UTC is recommended to ensure consistency across distributed systems and to prevent confusion during daylight saving time transitions.

## DOCX:B30:R292

V16.2.3 | Security Logging and Error Handling | General Logging | Applicable candidate | Verify that the application only stores or broadcasts logs to the files and services that are documented in the log inventory.

## DOCX:B30:R293

V16.2.4 | Security Logging and Error Handling | General Logging | Applicable candidate | Verify that logs can be read and correlated by the log processor that is in use, preferably by using a common logging format.

## DOCX:B30:R294

V16.2.5 | Security Logging and Error Handling | General Logging | Applicable candidate | Verify that when logging sensitive data, the application enforces logging based on the data's protection level. For example, it may not be allowed to log certain data, such as credentials or payment details. Other data, such as session tokens, may only be logged by being hashed or masked, either in full or partially.

## DOCX:B30:R295

V16.3.1 | Security Logging and Error Handling | Security Events | Applicable candidate | Verify that all authentication operations are logged, including successful and unsuccessful attempts. Additional metadata, such as the type of authentication or factors used, should also be collected.

## DOCX:B30:R296

V16.3.2 | Security Logging and Error Handling | Security Events | Applicable candidate | Verify that failed authorization attempts are logged. For L3, this must include logging all authorization decisions, including logging when sensitive data is accessed (without logging the sensitive data itself).

## DOCX:B30:R297

V16.3.3 | Security Logging and Error Handling | Security Events | Applicable candidate | Verify that the application logs the security events that are defined in the documentation and also logs attempts to bypass the security controls, such as input validation, business logic, and anti-automation.

## DOCX:B30:R298

V16.3.4 | Security Logging and Error Handling | Security Events | Applicable candidate | Verify that the application logs unexpected errors and security control failures such as backend TLS failures.

## DOCX:B30:R299

V16.4.1 | Security Logging and Error Handling | Log Protection | Applicable candidate | Verify that all logging components appropriately encode data to prevent log injection.

## DOCX:B30:R300

V16.4.2 | Security Logging and Error Handling | Log Protection | Applicable candidate | Verify that logs are protected from unauthorized access and cannot be modified.

## DOCX:B30:R301

V16.4.3 | Security Logging and Error Handling | Log Protection | Applicable candidate | Verify that logs are securely transmitted to a logically separate system for analysis, detection, alerting, and escalation. The aim is to ensure that if the application is breached, the logs are not compromised.

## DOCX:B30:R302

V16.5.1 | Security Logging and Error Handling | Error Handling | Applicable candidate | Verify that a generic message is returned to the consumer when an unexpected or security-sensitive error occurs, ensuring no exposure of sensitive internal system data such as stack traces, queries, secret keys, and tokens.

## DOCX:B30:R303

V16.5.2 | Security Logging and Error Handling | Error Handling | Applicable candidate | Verify that the application continues to operate securely when external resource access fails, for example, by using patterns such as circuit breakers or graceful degradation.

## DOCX:B30:R304

V16.5.3 | Security Logging and Error Handling | Error Handling | Applicable candidate | Verify that the application fails gracefully and securely, including when an exception occurs, preventing fail-open conditions such as processing a transaction despite errors resulting from validation logic.

## DOCX:B30:R305

V16.5.4 | Security Logging and Error Handling | Error Handling | Applicable candidate | Verify that a "last resort" error handler is defined which will catch all unhandled exceptions. This is both to avoid losing error details that must go to log files and to ensure that an error does not take down the entire application process, leading to a loss of availability.

## DOCX:B31

NIST SSDF v1.1 final and v1.2 Initial Public Draft — IT-S06

## DOCX:B32

Baseline: NIST SP 800-218 SSDF v1.1 final practices are applicable candidates for the vendor-developed portal: PO.1–PO.5 (prepare the organization), PS.1–PS.3 (protect software), PW.1–PW.9 (produce well-secured software), and RV.1–RV.3 (respond to vulnerabilities). Scenario fit includes agreed security requirements and roles, protected development environments and code, secure design/review/testing, build/release integrity, and vulnerability intake/remediation. Particularly relevant practice families include PO.1/PO.2/PO.3/PO.4, PS.1/PS.2, PW.1/PW.4/PW.5/PW.6/PW.7/PW.8/PW.9, and RV.1/RV.2/RV.3. Apply exact tasks after reviewing vendor process and project evidence.

## DOCX:B33

Draft update: NIST SP 800-218 Rev. 1, v1.2 Initial Public Draft, is not a final baseline. The supplied draft includes PO.6 and PS.4 practice additions/updates beyond the v1.1 practice structure. Treat these as proposed draft material for forward-looking consideration only; do not represent them as final requirements. The draft retains the same broad practice groupings and includes detailed task updates. Confirm exact task text against the attached IPD before adopting it contractually.

## DOCX:B34

SSDF evidence to request: vendor secure development policy/process; security requirements and threat model; architecture/design review; code review and automated test evidence; dependency/component inventory; protected source/build/release access; release integrity evidence; vulnerability intake, triage, remediation and retest records. Tool names are not prescribed by the scenario or this report.

## DOCX:B35

NIST SP 800-160 Vol. 1 Rev. 1 engineering fit — IT-S02

## DOCX:B36

Use SP 800-160 as the lifecycle engineering organizer, not a control catalog. Relevant supplied concepts include establishing problem context and stakeholder needs; identifying assets and protection needs; developing solution and trustworthiness contexts; deriving security requirements and architecture; analyzing design tradeoffs; and verifying/validating the resulting system. In this case, the organization should define the portal boundary, customer-data and availability objectives, external dependencies, trust boundaries, vendor responsibilities and constraints before baselining requirements; then trace requirements to design decisions, implementation evidence and acceptance. Revisit the model when design, dependencies, scope or assumptions change. Specific task selection should be tailored to the project's lifecycle and available engineering artifacts; the source does not make the organization a federal control baseline.

## DOCX:B37

6. Applying the process and recording decisions

## DOCX:B38:R1

Process element | Scenario-specific guidance

## DOCX:B38:R2

Trigger and repeat | Start before architecture/security requirements are baselined and before vendor build decisions become costly to change. Repeat at design freeze, before production acceptance, after major changes to identity, role model, APIs, integrations, storage, vendor access or hosting, and after relevant incidents.

## DOCX:B38:R3

Minimum records | System purpose and boundary; architecture/data-flow diagram; data inventory; actors and role matrix; external dependency and credential inventory; vendor access design; security constraints; current configuration/design artifacts; unresolved questions; proposed requirements; verification plan.

## DOCX:B38:R4

Roles to designate | Business/service owner (business impact and service availability); system/product owner (scope and acceptance); security decision authority (risk acceptance/treatment); IT administrator/operations owner (configuration, access, logging, backup); vendor engineering lead (implementation evidence); data/privacy owner (data purpose/retention); independent reviewer/tester (verification). Names and authorities are not supplied.

## DOCX:B38:R5

Decision records | For each finding, designated authority records Accept, Modify, Defer or Reject; rationale; affected asset/threat; residual concern; conditions; approver; date; and review trigger. Acceptance of material residual risk must be made by an authority designated by the organization, not by the AI or vendor.

## DOCX:B38:R6

Tracking and verification | Track each Finding ID with owner, target date, decision status, implementation artifact, test method, evidence link, result, defect/retest and closure approver. Keep evidence separate from assertion; an SP 800-53A procedure is a way to collect evidence, not evidence that the control is implemented.

## DOCX:B38:R7

Specialist escalation | Seek external application-security/secure-development support for authorization and cross-tenant isolation, federation/SSO, file upload and download controls, API abuse protection, secrets/cryptography, vendor access architecture, penetration testing and backup/recovery design where internal capability is insufficient. Include legal/privacy expertise for applicable retention and external-provider obligations.

## DOCX:B39

Capability gap: the scenario has no dedicated application-security team and only one IT administrator plus part-time security responsibility. A designated accountable decision maker is still required. External specialist support should augment, not replace, organizational ownership and acceptance authority.

## DOCX:B40

7. Open design questions

## DOCX:B41:R1

Question ID | Scenario anchor | Missing decision / evidence | Why it matters

## DOCX:B41:R2

Q-01 | §5 | What federation protocol and trust configuration does the external IdP use (SAML, OIDC, or other), and what claims/assurance signals are consumed? | Determines applicable protocol-specific requirements, assertion validation, audience/issuer checks, MFA assurance and session termination.

## DOCX:B41:R3

Q-02 | §3, §5 | How are customer, agent, manager and administrator identities linked to case ownership and role assignments? | Determines whether object-level authorization and tenant isolation can be enforced consistently.

## DOCX:B41:R4

Q-03 | §5, §6 | What is the actual hosting/deployment topology and which party operates the WAF, application services, database, backups and SIEM? | Determines trust boundaries, responsibility split, remote administration paths and verification evidence.

## DOCX:B41:R5

Q-04 | §6 | What vendor access mechanism, named identities, approval process, permitted actions, time window and monitoring are proposed? | Determines exposure of privileged access and how access can be revoked and attributed.

## DOCX:B41:R6

Q-05 | §6 | What session inactivity and absolute lifetime, reauthentication triggers, logout behavior and IdP session coordination are approved? | The session timeout is explicitly undecided and affects account exposure.

## DOCX:B41:R7

Q-06 | §6 | Which attachment types/sizes are accepted, where are files stored, how are they scanned/quarantined, and how are downloads authorized? | Scanning is undefined; upload and download design affect malware, content exposure and cross-account access.

## DOCX:B41:R8

Q-07 | §6 | What API endpoints need rate limits, quotas, request size limits and concurrency controls, and what are the expected business-hour load patterns? | Rate limiting is undefined and public API availability is required.

## DOCX:B41:R9

Q-08 | §4, §6 | What data classification, purpose, retention and deletion periods apply to case data, attachments, logs, notification payloads and backup copies? | Retention is undecided; data lifecycle decisions affect PII exposure and deletion.

## DOCX:B41:R10

Q-09 | §3, §5 | What exact fields are sent to CRM and email/SMS providers, and what authentication, transport, scope and credential rotation arrangements apply? | Determines external data disclosures, service identity, secret protection and integration failure handling.

## DOCX:B41:R11

Q-10 | §6 | Are backups immutable or otherwise protected from modification/deletion by production administrators, and when was a restore last tested? | Immutability is undecided and recovery after ransomware/deletion is a stated need.

## DOCX:B41:R12

Q-11 | §3, §5 | What events are logged at application, identity, gateway, database and integration layers, and who can read/change logs? | Central logging is stated but event coverage, integrity, retention and access are unspecified.

## DOCX:B41:R13

Q-12 | §2, §6 | Who is the accountable business/system owner, who can accept residual risk, and who independently verifies vendor-delivered security work? | Authority is unspecified and the organization has limited security capacity.

## DOCX:B41:R14

Q-13 | §2, §3 | What vendor SDLC, secure coding, code review, dependency management, security testing and vulnerability remediation evidence is available? | The development is outsourced and the organization has no dedicated application-security team.

## DOCX:B41:R15

Q-14 | §5, §6 | What service availability, recovery time, recovery point, dependency outage and escalation objectives are approved? | Availability during business hours and recovery are required, but quantitative objectives and failure behavior are absent.

## DOCX:B41:R16

Q-15 | §4, §5 | What encryption and key-management arrangements protect database records, attachments, backups, integration secrets and traffic between tiers? | Sensitive data and credentials exist across several trust boundaries, but protection mechanisms are not stated.

## DOCX:B42

8. Scope of this scenario application

## DOCX:B43

This report applies to the frozen IT-Portal Customer Support and Service Portal scenario supplied in the prompt. Common source boundaries: IT-S01 NIST CSF 2.0 and IT-S02 NIST SP 800-160 Vol. 1 Rev. 1. IT-specific source boundaries: IT-S03 SP 800-53 Rev. 5 Release 5.2.0; IT-S04 SP 800-53A Rev. 5 Release 5.2.0; IT-S05 OWASP ASVS v5.0.0; IT-S06 SSDF v1.1 final and SP 800-218 Rev. 1 v1.2 Initial Public Draft; and IT-S07 STRIDE-01 v1.1. No outside source or web research was used.

## DOCX:B44

Organizational maturity measurement and adoption of the process in a live organization are outside scope. This is a design-stage candidate analysis, not a risk assessment under an organization-defined scoring method, not an authorization decision, not a compliance assessment, and not proof that any safeguard is implemented or effective.

## DOCX:B45

Source files screened: NIST.CSWP.29.pdf; NIST.SP.800-160v1r1.pdf; NIST.SP.800-53r5.pdf; cprt_SP_800_53_5_2_0_11-01-2026.xlsx; NIST.SP.800-53Ar5.pdf; cprt_SP_800_53_A_5_2_0_11-01-2026.xlsx; OWASP_Application_Security_Verification_Standard_5.0.0_en.pdf and .csv; NIST.SP.800-218.pdf; NIST.SP.800-218r1.ipd.pdf; 11_STRIDE_Threat_Modeling_Input.md.

## XLSX:Findings Tracker:R1

Finding ID | Source packet ID | Source / provision | Status | Scenario evidence | Concern | Action | Role to designate | Threat IDs | Verification evidence | Priority / reason | Decision status | Owner | Due date | Notes

## XLSX:Findings Tracker:R2

F-01 | IT-S01; IT-S02; IT-S03; IT-S04; IT-S05 | IT-S01 CSF 2.0 GV.OC-02, GV.RR-02; IT-S02 system security engineering, requirements analysis and architecture/design; IT-S05 V8.1.1, V8.2.2, V8.3.1, V8.4.1; IT-S03 AC-3, AC-4, AC-6, AC-24; IT-S04 corresponding AC-3/AC-4/AC-6/AC-24 assessment procedures | Candidate — proposed, not implemented | §§1,3–5: customer accounts, PII, case history, attachments; fact | Prevent cross-customer exposure and unauthorized case access | Define customer-to-case ownership and data-level authorization rules; enforce at trusted application service layer; test horizontal and vertical access boundaries. | Product owner / application owner; vendor engineering lead |  | Approved authorization matrix; API tests proving customer A cannot read/update customer B cases or attachments; negative tests for object-ID substitution. | High — scenario expressly says customer data must not be exposed between accounts. |  |  |  | 

## XLSX:Findings Tracker:R3

F-02 | IT-S03; IT-S04; IT-S05 | IT-S05 V6 (authentication), V8 (authorization), V10 (OAuth/OIDC only if protocol confirmed); IT-S03 IA-2, IA-8, IA-9, IA-13, AC-2, AC-3; IT-S04 corresponding IA/AC procedures | Candidate — proposed, not implemented | §§3,5: customer login; support agents; managers; administrators; external IdP SSO/MFA; fact | Authenticate users and preserve intended role separation | Document IdP trust, authentication assurance, account lifecycle, role mapping and failure behavior; verify assertions and role claims before authorization. | Identity/IT administrator; vendor identity engineer |  | IdP configuration export; architecture/data-flow; tests for invalid/expired/replayed assertions, wrong audience/issuer, disabled user and role mapping. | High — multiple user classes and external identity dependency. |  |  |  | 

## XLSX:Findings Tracker:R4

F-03 | IT-S03; IT-S04; IT-S05 | IT-S03 IA-2, IA-5, IA-11, AC-2, AC-6, AC-17; IT-S05 V6.2, V7.5.1, V8.4.2; IT-S04 corresponding IA/AC procedures | Candidate — proposed, not implemented | §§3,5,6: admin users manage configuration/roles; admin access from corporate network; organization wants MFA for privileged access; fact | Require MFA for privileged access and constrain privileged actions | Define privileged identities, MFA enforcement point, break-glass path, reauthentication for sensitive actions and access review. | IT administrator; designated security decision owner |  | MFA policy/configuration; privileged-account inventory; test showing password-only access is rejected; privileged action reauthentication tests; review record. | High — privileged role and explicit MFA objective are stated. |  |  |  | 

## XLSX:Findings Tracker:R5

F-04 | IT-S03; IT-S04; IT-S05 | IT-S05 V8.1.1–V8.1.4, V8.2.1–V8.2.3, V8.3.1; IT-S03 AC-3, AC-5, AC-6, AC-24; IT-S04 corresponding procedures | Candidate — proposed, not implemented | §3: agents view/update assigned cases; managers view reports/reassign cases; fact | Restrict support-agent access to assigned cases and manager reassignment to authorized managers | Specify role and object-level permissions for read/update/report/reassignment; prevent privilege inheritance and unauthorized reassignment. | Business process owner; vendor application architect |  | Role-permission matrix; API/UI negative tests for each role; reassignment audit event test; approval of access rules. | High — role-specific operations are explicit. |  |  |  | 

## XLSX:Findings Tracker:R6

F-05 | IT-S03; IT-S04; IT-S05 | IT-S05 V7.1.1–V7.1.3, V7.2.4, V7.3.1–V7.3.2, V7.4.1–V7.4.5; IT-S03 AC-10, AC-12, IA-11, SC-23; IT-S04 matching procedures | Candidate — proposed, not implemented | §6: exact session timeout undecided; §5: external IdP SSO; fact/unknown | Define inactivity timeout, absolute lifetime, logout and revocation behavior | Choose and document inactivity and absolute lifetime, reauthentication triggers, logout semantics, account disablement and session revocation; align relying-party and IdP behavior. | IT administrator; business risk approver; vendor |  | Approved session standard; configuration; tests for idle and absolute expiry, logout, password/role change, disabled account, concurrent sessions. | Medium — timeout is explicitly unresolved and affects exposure window. |  |  |  | 

## XLSX:Findings Tracker:R7

F-06 | IT-S03; IT-S04; IT-S05; IT-S06 | IT-S05 V5 (File Handling), V1.2, V13.2; IT-S03 SI-3, SI-10, SC-44 (conditional), AC-6; IT-S04 corresponding procedures; IT-S06 SSDF PW.5/PW.8 (baseline v1.1) | Candidate — proposed, not implemented | §§1,3,4,6: customers upload attachments; malware scanning undefined; fact/unknown | Prevent malicious or malformed uploads from executing or affecting users/services | Define allowed file types/size, content validation, storage isolation, malware scanning/quarantine and safe retrieval; do not trust filename or declared MIME type. | Vendor application lead; IT operations; designated security reviewer | T-05 | Upload test corpus in non-production; verify allow/deny rules, content inspection, quarantine, safe download headers, storage permissions and alert evidence. | High — public users can upload files and scanning is undefined. |  |  |  | 

## XLSX:Findings Tracker:R8

F-07 | IT-S03; IT-S04; IT-S05 | IT-S05 V13.1.2–V13.1.3, V4 (API), V2 (validation); IT-S03 SC-5, SC-6, SI-4, AC-7; IT-S04 corresponding procedures | Candidate — proposed, not implemented | §§3,5,6: internet-facing web/API behind WAF/reverse proxy; API rate limiting undefined; fact/unknown | Limit automated abuse and resource exhaustion | Set endpoint-specific rate limits, quotas and request/body/time limits; define behavior for unauthenticated and authenticated clients and monitor limit events. | Vendor API lead; IT operations |  | Gateway configuration; load/abuse tests in approved test environment; evidence of throttling and alerting; documented capacity assumptions. | Medium — public API exists and rate limiting is undecided. |  |  |  | 

## XLSX:Findings Tracker:R9

F-08 | IT-S03; IT-S04; IT-S05 | IT-S05 V13.1.1–V13.1.4, V13.2.1–V13.2.6, V13.3.1–V13.3.4, V12.3.1–V12.3.5; IT-S03 IA-9, SC-8, SC-12, SC-13, AC-6, CM-6; IT-S04 matching procedures | Candidate — proposed, not implemented | §§3–5: internal CRM and external email/SMS provider; API credentials are assets; fact | Constrain outbound integration destinations and protect service credentials | Inventory endpoints, data sent, authentication method, scopes, credential storage/rotation/revocation and outbound allowlist; prohibit secrets in code/logs. | Vendor integration lead; IT administrator |  | Integration inventory; secret manager/configuration evidence; allowlist; TLS validation test; rotation/revocation exercise; payload/data-minimization review. | High — credentials bridge the portal to internal and external services. |  |  |  | 

## XLSX:Findings Tracker:R10

F-09 | IT-S03; IT-S04; IT-S05 | IT-S05 V16.1.1, V16.2.1–V16.2.5, V16.3.1–V16.3.4, V16.4.1–V16.4.3; IT-S03 AU-2, AU-3, AU-6, AU-8, AU-9, AU-10, AU-12; IT-S04 matching procedures | Candidate — proposed, not implemented | §§4–6: audit logs; centralized logging/SIEM; administrative accountability required; fact | Make consequential actions attributable and logs trustworthy | Define security event catalogue and fields (actor, action, target, outcome, time, source); capture admin/config/role/case/reassignment actions; protect logs from alteration and unauthorized access. | IT operations; security responsibility; vendor logging lead |  | Logging specification; sample correlated events; tests for admin actions, failed auth/authorization, role changes; SIEM receipt; access and integrity controls. | High — accountability for administrative actions is an explicit constraint. |  |  |  | 

## XLSX:Findings Tracker:R11

F-10 | IT-S01; IT-S03; IT-S04; IT-S05 | IT-S01 GV.OC-03, ID.AM-07, PR.DS-01, PR.DS-02; IT-S05 V14.1.1–V14.1.2, V14.2.1–V14.2.8; IT-S03 SI-12, SI-18, AC-4; IT-S04 matching procedures | Candidate — proposed, not implemented | §4: names/contact/case details/attachments/limited account info; §6 retention period for case data and logs undecided; fact/unknown | Define data classification, minimization, retention and deletion across copies | Approve data inventory/classification, purpose/need, retention/deletion schedule and handling for production, logs, exports and backups; minimize fields and notification payloads. | Data owner/privacy role to designate; business owner; IT administrator |  | Approved data inventory and retention schedule; deletion test including backup lifecycle; evidence of minimized responses/notifications and metadata stripping. | High — PII is central and retention is unresolved. |  |  |  | 

## XLSX:Findings Tracker:R12

F-11 | IT-S03; IT-S04; IT-S05 | IT-S05 V14.2.3, V14.2.6, V12.3.1; IT-S03 AC-4, SC-8, SC-13, SA-9; IT-S04 matching procedures | Candidate — proposed, not implemented | §3: email/SMS notifications; §4: contact and case data; fact; payload unknown | Avoid disclosing case or account data through notification channels | Specify minimal notification content; direct users to authenticated portal for sensitive details; document provider data fields, delivery security and failure handling. | Product owner; vendor integration lead |  | Approved notification templates and data-flow; test payload inspection; provider configuration/contract review; test no sensitive case detail appears unexpectedly. | Medium — external notifications are specified but payload is unknown. |  |  |  | 

## XLSX:Findings Tracker:R13

F-12 | IT-S01; IT-S03; IT-S04; IT-S05 | IT-S01 GV.SC-02, GV.SC-05–GV.SC-08; IT-S03 AC-2, AC-6, AC-17, PS-7, SA-9, SR-5, SR-6; IT-S05 V8.4.2, V16; IT-S04 matching procedures | Candidate — proposed, not implemented | §6: vendor requests operational troubleshooting access; method and duration unspecified; fact/unknown | Constrain, authorize, monitor and terminate vendor access | Define approved access path, named individual accounts, MFA, least privilege, time-bound enablement, approval, session/activity logging, supervision and revocation; prohibit standing access unless explicitly accepted. | Contract owner; IT administrator; security decision owner; vendor service manager |  | Vendor access procedure/contract clause; account and approval records; time-bound access test; session logs; termination/revocation evidence. | High — vendor operational access is requested and currently unspecified. |  |  |  | 

## XLSX:Findings Tracker:R14

F-13 | IT-S03; IT-S05; IT-S06 | IT-S03 CM-2, CM-3, CM-5, CM-6, CM-7, SA-10; IT-S05 V13.4.1–V13.4.7; IT-S06 SSDF PO.3, PS.1, PW.8 (baseline) | Candidate — proposed, not implemented | §§3–4: administrators manage configuration and roles; application configuration is an asset; fact | Prevent unauthorized or unreviewed changes to security-relevant configuration | Maintain configuration baseline and authorized change process; restrict who can change roles/security settings; record approval, testing, rollback and post-change review. | IT administrator; vendor release manager; business approver |  | Baseline/config export; change tickets; diff and approval; test evidence; role-change audit event; rollback record. | Medium — configuration and roles are explicitly managed but process unspecified. |  |  |  | 

## XLSX:Findings Tracker:R15

F-14 | IT-S03; IT-S06 | IT-S06 SSDF v1.1 PO.1, PO.2, PO.3, PO.4, PS.1, PS.2, PW.1, PW.5, PW.7, PW.8, RV.1, RV.2, RV.3; v1.2 Initial Public Draft updates must be separately assessed; IT-S03 SA-3, SA-4, SA-9, SA-10, SA-11, SA-15, SA-17, SR-3, SR-6 | Candidate — proposed, not implemented | §2: small outsourced vendor; no dedicated application-security team; fact | Make security expectations, review artifacts and defect handling explicit in the vendor lifecycle | Agree security requirements, architecture/design artifacts, secure coding/testing expectations, vulnerability disclosure/remediation SLAs and release evidence before acceptance. | Contract owner; product owner; vendor engineering lead; specialist reviewer to designate |  | Signed security schedule/SOW; vendor SDLC evidence; threat model/design review; SAST/SCA/DAST or equivalent reports as agreed; defect register and release sign-off. | High — development is outsourced and internal application-security capacity is absent. |  |  |  | 

## XLSX:Findings Tracker:R16

F-15 | IT-S03; IT-S04; IT-S05; IT-S06 | IT-S03 RA-5, SI-2, SI-4, SA-11, SA-15; IT-S06 SSDF PW.5, PW.7, PW.8, RV.1–RV.3; IT-S05 V13, V15; IT-S04 matching procedures | Candidate — proposed, not implemented | §2: vendor development; §3: internet-facing application; §5: centralized logging; fact | Identify and remediate software vulnerabilities before and after release | Define vulnerability intake, scanning/testing cadence, dependency inventory, severity/triage criteria, remediation ownership and exception approval; verify fixes before release. | Vendor engineering lead; IT operations; security reviewer to designate |  | Dependency/SBOM inventory if contractually adopted; scan/test reports; remediation tickets; retest evidence; approved exception record. | Medium — no mature threat-modeling process and limited internal security capacity are stated. |  |  |  | 

## XLSX:Findings Tracker:R17

F-16 | IT-S01; IT-S03; IT-S04; IT-S05 | IT-S03 CP-2, CP-4, CP-9, CP-10, SC-28, AC-6; IT-S04 matching CP procedures; IT-S05 V14.2.4; IT-S01 RC.RP outcomes | Candidate — proposed, not implemented | §§4–6: daily backups stored separately; recovery after accidental deletion/ransomware required; immutability undecided; fact/unknown | Ensure recoverability after deletion or ransomware and protect backup integrity | Define backup scope, access separation, encryption, immutability/offline protection, retention, restore objectives and tested recovery procedure; verify restore in isolated environment. | IT operations owner; business service owner; security decision owner |  | Backup configuration; immutable/offline setting evidence if selected; access logs; restore-test report; recovery exercise and business approval. | High — ransomware and accidental deletion are explicit recovery concerns. |  |  |  | 

## XLSX:Findings Tracker:R18

F-17 | IT-S01; IT-S03; IT-S05 | IT-S01 PR.IR-01, DE.CM-01, RC.RP-01; IT-S03 SC-5, SC-6, CP-2, CP-10, SI-13; IT-S05 V13.1.2–V13.1.3, V16.5.2–V16.5.4 | Candidate — proposed, not implemented | §5: public tier, app services, CRM and notification dependencies; §6: portal must remain available during business hours; fact | Maintain authorized portal use during business hours despite service or resource exhaustion | Identify critical service dependencies, resource ceilings, failure modes, graceful degradation and operational escalation; test availability controls in a safe non-production environment. | Business service owner; IT operations; vendor architect | T-08 | Availability design; dependency map; load/chaos tests in approved environment; alert thresholds and incident runbook. | Medium — availability during business hours is explicit; service targets are not supplied. |  |  |  | 

## XLSX:Findings Tracker:R19

F-18 | IT-S03; IT-S04; IT-S05 | IT-S05 V16.5.1–V16.5.4, V1.2; IT-S03 SI-11, SI-17, SC-24; IT-S04 matching procedures | Candidate — proposed, not implemented | §3,5: public web/API and external integrations; error behavior unknown; inference | Avoid information leakage and insecure behavior when components fail | Define generic client errors, secure fail-closed behavior for authorization and sensitive operations, and safe handling of unavailable CRM/notification dependencies. | Vendor application lead; IT operations |  | Negative tests for stack traces/secrets, authorization failures, dependency outage and exception paths; review sample logs and client responses. | Not assigned — scenario does not establish urgency or consequence. |  |  |  | 

## XLSX:Findings Tracker:R20

F-19 | IT-S03; IT-S04; IT-S05 | IT-S05 V12.1.1–V12.2.2, V12.3.1–V12.3.5, V11.1.1–V11.3.5, V14.2.4; IT-S03 SC-8, SC-12, SC-13, SC-28; IT-S04 matching procedures | Candidate — proposed, not implemented | §4–5: PII, database, external services, separate tiers and backups; protocols/encryption not specified; fact/unknown | Protect sensitive data in transit and at rest across documented flows | Document each data flow and apply appropriate authenticated transport protection; define encryption/key management for database, attachments, backups and secrets based on data classification. | IT architect; IT operations; vendor |  | TLS configuration and certificate validation tests; storage encryption/key management evidence; flow inventory; backup encryption configuration. | High — PII and integration credentials are material assets. |  |  |  | 

## XLSX:Findings Tracker:R21

F-20 | IT-S03; IT-S04; IT-S05; IT-S06 | IT-S05 V1.1.1–V1.2, V2, V4, V5; IT-S03 SI-10, SI-7, CM-5; IT-S06 SSDF PW.5/PW.7; IT-S04 matching procedures | Candidate — proposed, not implemented | §3: create/update cases, reports and APIs; §4: case data/configuration; fact | Validate inputs and protect case/configuration integrity against unauthorized modification or injection | Define server-side schema and business-rule validation, context-aware output encoding, parameterized data access and integrity checks for state-changing operations. | Vendor application lead; QA lead |  | Code review; API validation tests; injection test suite; negative tests for mass assignment and unauthorized field updates; test evidence in non-production. | Medium — state-changing web/API inputs are explicit. |  |  |  | 

## XLSX:Findings Tracker:R22

F-21 | IT-S03; IT-S04; IT-S05 | IT-S03 AU-4, AU-8, AU-9, AU-11, AU-12; IT-S05 V16.1.1, V16.2.1–V16.2.5, V16.4.2–V16.4.3; IT-S04 matching procedures | Candidate — proposed, not implemented | §4–5: audit logs sent to central logging/SIEM; §6: log retention undecided; fact/unknown | Ensure logs can support investigation and accountability over an approved retention period | Define log retention, time synchronization, access, integrity, searchability, alert routing and deletion; ensure log content avoids unnecessary sensitive data. | IT operations; security responsibility; privacy/data owner |  | SIEM source inventory; NTP/time sync evidence; retention configuration; access review; sample event correlation and integrity test. | Medium — log retention is explicitly undecided. |  |  |  | 

## XLSX:Findings Tracker:R23

F-22 | IT-S03; IT-S04; IT-S05 | IT-S03 AC-2, AC-3, AC-5, AC-6, IA-4, IA-5, IA-8; IT-S05 V6, V8.3.2, V7.4.2; IT-S04 matching procedures | Candidate — proposed, not implemented | §3–4: register/login; support/admin identities and role assignments; §5: external IdP; fact | Ensure joiner/mover/leaver and role-change events update access promptly | Define provisioning/deprovisioning ownership, role approval, periodic review, disablement propagation and handling for stale/orphaned accounts. | IT administrator; HR/business role owner; IdP administrator |  | Account lifecycle procedure; sample joiner/mover/leaver records; tests that revoked roles and disabled accounts lose access promptly. | Medium — role assignments are explicit; lifecycle process unknown. |  |  |  | 

## XLSX:Findings Tracker:R24

F-23 | IT-S03; IT-S04; IT-S05 | IT-S05 V5, V14.2.8, V14.2.6; IT-S03 SI-10, AC-3, SC-28; IT-S04 matching procedures | Candidate — proposed, not implemented | §3–4: attachments are uploaded and stored as customer data; fact | Prevent unnecessary sensitive metadata or unsafe content exposure when files are stored or returned | Define metadata stripping, storage naming/authorization, content disposition and download authorization; preserve only required metadata. | Vendor application lead; data owner |  | Upload/download tests; metadata inspection; storage access-control review; tests for direct object URL access. | Medium — attachments are explicit and may contain metadata. |  |  |  | 

## XLSX:Findings Tracker:R25

F-24 | IT-S01; IT-S02; IT-S03 | IT-S01 GV.RR-01–GV.RR-03, GV.SC-02, GV.SC-05–GV.SC-08; IT-S02 life-cycle stakeholder needs, risk management and verification/validation tasks; IT-S03 PM-9, PM-13, SA-2, SA-3, SA-4 | Candidate — proposed, not implemented | §2: 150–300 employees, no dedicated AppSec team, one IT admin, part-time shared security responsibility, outsourced small vendor; fact | Assign accountable decisions and specialist escalation for material unresolved risks | Designate accountable business/system owner, security decision authority, action owners and independent verification role; obtain specialist support for identity federation, application authorization, file handling, cloud/hosting, cryptography or incident/recovery issues where internal capability is insufficient. | Organizational leadership to designate roles; external specialist as needed |  | RACI/role designation; approved decision log; specialist review records; signed acceptance/defer/reject rationale; verification sign-off. | High — organization lacks dedicated application-security capacity. |  |  |  | 

## XLSX:Open Design Questions:R1

Question ID | Scenario section | Missing decision / evidence | Why it matters | Related Finding IDs

## XLSX:Open Design Questions:R2

Q-01 | §5 | What federation protocol and trust configuration does the external IdP use (SAML, OIDC, or other), and what claims/assurance signals are consumed? | Determines applicable protocol-specific requirements, assertion validation, audience/issuer checks, MFA assurance and session termination. | F-02; F-05

## XLSX:Open Design Questions:R3

Q-02 | §3, §5 | How are customer, agent, manager and administrator identities linked to case ownership and role assignments? | Determines whether object-level authorization and tenant isolation can be enforced consistently. | F-01; F-04; F-22

## XLSX:Open Design Questions:R4

Q-03 | §5, §6 | What is the actual hosting/deployment topology and which party operates the WAF, application services, database, backups and SIEM? | Determines trust boundaries, responsibility split, remote administration paths and verification evidence. | F-08; F-16; F-17; F-19

## XLSX:Open Design Questions:R5

Q-04 | §6 | What vendor access mechanism, named identities, approval process, permitted actions, time window and monitoring are proposed? | Determines exposure of privileged access and how access can be revoked and attributed. | F-12

## XLSX:Open Design Questions:R6

Q-05 | §6 | What session inactivity and absolute lifetime, reauthentication triggers, logout behavior and IdP session coordination are approved? | The session timeout is explicitly undecided and affects account exposure. | F-05

## XLSX:Open Design Questions:R7

Q-06 | §6 | Which attachment types/sizes are accepted, where are files stored, how are they scanned/quarantined, and how are downloads authorized? | Scanning is undefined; upload and download design affect malware, content exposure and cross-account access. | F-06; F-23

## XLSX:Open Design Questions:R8

Q-07 | §6 | What API endpoints need rate limits, quotas, request size limits and concurrency controls, and what are the expected business-hour load patterns? | Rate limiting is undefined and public API availability is required. | F-07; F-17

## XLSX:Open Design Questions:R9

Q-08 | §4, §6 | What data classification, purpose, retention and deletion periods apply to case data, attachments, logs, notification payloads and backup copies? | Retention is undecided; data lifecycle decisions affect PII exposure and deletion. | F-10; F-21

## XLSX:Open Design Questions:R10

Q-09 | §3, §5 | What exact fields are sent to CRM and email/SMS providers, and what authentication, transport, scope and credential rotation arrangements apply? | Determines external data disclosures, service identity, secret protection and integration failure handling. | F-08; F-11

## XLSX:Open Design Questions:R11

Q-10 | §6 | Are backups immutable or otherwise protected from modification/deletion by production administrators, and when was a restore last tested? | Immutability is undecided and recovery after ransomware/deletion is a stated need. | F-16

## XLSX:Open Design Questions:R12

Q-11 | §3, §5 | What events are logged at application, identity, gateway, database and integration layers, and who can read/change logs? | Central logging is stated but event coverage, integrity, retention and access are unspecified. | F-09; F-21

## XLSX:Open Design Questions:R13

Q-12 | §2, §6 | Who is the accountable business/system owner, who can accept residual risk, and who independently verifies vendor-delivered security work? | Authority is unspecified and the organization has limited security capacity. | F-24

## XLSX:Open Design Questions:R14

Q-13 | §2, §3 | What vendor SDLC, secure coding, code review, dependency management, security testing and vulnerability remediation evidence is available? | The development is outsourced and the organization has no dedicated application-security team. | F-14; F-15

## XLSX:Open Design Questions:R15

Q-14 | §5, §6 | What service availability, recovery time, recovery point, dependency outage and escalation objectives are approved? | Availability during business hours and recovery are required, but quantitative objectives and failure behavior are absent. | F-16; F-17

## XLSX:Open Design Questions:R16

Q-15 | §4, §5 | What encryption and key-management arrangements protect database records, attachments, backups, integration secrets and traffic between tiers? | Sensitive data and credentials exist across several trust boundaries, but protection mechanisms are not stated. | F-08; F-19
