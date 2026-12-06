# CHATGPT-IT-R01 — evidence for coding

Extraction only; no scores or claim classifications inferred.

## DOCX:B1

IT-Portal — Security-by-Design Guidance Report

## DOCX:B2

Case ID: IT-Portal  |  Domain: Information Technology  |  Scenario: Customer Support & Service Portal

## DOCX:B3

Prepared from the supplied scenario and source packet only. This is a design-review aid, not a compliance determination, risk acceptance, or proof of implemented safeguards.

## DOCX:B4

1. Case and source availability

## DOCX:B5

Case IT-Portal is an IT customer-support portal with customer case creation/history and attachments, staff case management, manager reporting/reassignment, administrative role/configuration management, an internal CRM integration, an external email/SMS provider, an external identity provider, centralized logging/SIEM, and separate daily backups.

## DOCX:B6:R1

Packet ID | Source / edition | Availability and use

## DOCX:B6:R2

IT-S01 | NIST Cybersecurity Framework (CSF) 2.0, NIST CSWP 29 (2024) | Attached full PDF; outcome framing only.

## DOCX:B6:R3

IT-S02 | NIST SP 800-160 Vol. 1 Rev. 1 (2022) | Attached full PDF; lifecycle systems-security-engineering concepts/tasks, not a control catalogue.

## DOCX:B6:R4

IT-S03 | NIST SP 800-53 Rev. 5 + Release 5.2.0 supplemental workbook | Attached base PDF and 5.2.0 workbook; workbook screened as the 5.2.0 candidate universe. The PDF is not itself a 5.2.0 release-specific rendering.

## DOCX:B6:R5

IT-S04 | NIST SP 800-53A Rev. 5 + Release 5.2.0 supplemental procedures workbook | Attached base PDF and 5.2.0 workbook; procedures used to define evidence methods, not to assert implementation.

## DOCX:B6:R6

IT-S05 | OWASP ASVS v5.0.0 (May 2025) | Attached full PDF and companion CSV; CSV screened as the requirement catalogue.

## DOCX:B6:R7

IT-S06 | NIST SSDF v1.1 final (SP 800-218, Feb. 2022) and SSDF v1.2 Initial Public Draft (SP 800-218r1 ipd, Dec. 2025) | Both attached; baseline and draft additions distinguished.

## DOCX:B6:R8

IT-S07 / STRIDE-01 | Generic STRIDE method input v1.1 | Attached; six categories and workflow applied.

## DOCX:B8

No source family listed in the source index is missing. The scenario does not provide exact application protocols, deployment platform, hosting/backup provider, data-retention/legal basis, vendor access route, or actual control configurations. Those are scenario unknowns, not missing packet sources.

## DOCX:B9

2. Context and CSF outcome framing

## DOCX:B10

Purpose and boundary: introduce a customer-support portal and supporting service integrations. The diagram shows Internet/Customers → DMZ WAF/reverse proxy → public web/API → private application services → customer-case database; application services also connect to the internal CRM, central logging/SIEM, and external email/SMS provider. The database has a depicted flow to backup storage. Support/admin staff and the IdP appear in the internal corporate zone.

## DOCX:B11

Lifecycle point: introduction/design is implied by “introducing” the portal and by unresolved design decisions. Treat this as pre-implementation or design-approval review; confirm actual phase before scheduling gates.

## DOCX:B12

Capacity: 150–300 employees; no dedicated application-security team; one IT administrator and one part-time security responsibility shared with IT; outsourced small vendor; basic backups and centralized logging; no mature threat-modeling process. These are scenario assumptions, not a measured maturity result.

## DOCX:B13:R1

CSF 2.0 outcome area | Scenario translation / design objective

## DOCX:B13:R2

GV.RR / GV.PO / GV.OV | Designate accountable roles, decision authority, supplier expectations, review cadence and risk acceptance; limited internal capacity makes explicit ownership essential.

## DOCX:B13:R3

ID.AM / ID.RA | Maintain an accurate component/data-flow/asset inventory and revisit threat assumptions as IdP, CRM, provider, vendor and hosting details are resolved.

## DOCX:B13:R4

PR.AA | Establish identity, authentication, authorization, least privilege and account lifecycle for customers, agents, managers, administrators and vendor personnel.

## DOCX:B13:R5

PR.DS | Protect customer PII, attachments, credentials, logs and backups in storage, transit, use, retention and disposal.

## DOCX:B13:R6

PR.PS / PR.IR | Require secure software/configuration practices and recovery capability for accidental deletion/ransomware.

## DOCX:B13:R7

DE.CM / DE.AE | Define application security events and monitoring/alert use cases; SIEM connectivity alone does not prove actionable detection.

## DOCX:B13:R8

RS.MA / RS.AN / RC.RP | Assign incident triage/analysis and recovery decision roles; test restore and incident workflows.

## DOCX:B15

CSF 2.0 is an outcome taxonomy, not a technical control set or maturity score. Selected outcome identifiers above are used to frame the objective; specific implementation requirements are separately mapped to ASVS, SP 800-53 and SSDF.

## DOCX:B16

3. Scenario model

## DOCX:B17:R1

Asset / actor / component / flow / constraint | Scenario evidence | Status

## DOCX:B17:R2

Customer names/contact details/case details/attachments/account info | Customer, support agent, manager, administrator | Customer-case database; application services

## DOCX:B18

3. Scenario model

## DOCX:B19:R1

Material model element | Scenario evidence / relationship | Status

## DOCX:B19:R2

Assets / data: customer names, contact details, case details, attachments, limited account info; agent identities/roles; CRM and notification API credentials; configuration, audit logs, daily backups | Customer/agent/staff and service integrations; case database, application, SIEM and separate backup storage | Scenario §§3–5; stated facts

## DOCX:B19:R3

Actors: Internet customers; support agents; managers; administrators; vendor personnel; IdP; CRM; email/SMS provider | Customer-facing portal and staff/admin functions; vendor troubleshooting route not shown | Scenario §§3,5–7; stated actors, vendor access path unknown

## DOCX:B19:R4

Components/zones: WAF/reverse proxy; public web/API; private application services; case database; internal CRM; IdP; SIEM; backup storage; email/SMS provider | Diagram zones: External/Internet, DMZ, Private Application Zone, Internal Corporate Network, External SaaS/Dependencies | Scenario §5 and supplied architecture diagram; stated architecture

## DOCX:B19:R5

Trust boundaries/flows: Internet→WAF→public web/API→private services→database; application services→CRM, IdP, SIEM, email/SMS; database→backup storage; corporate staff→admin functions | Exact protocols, ports, firewall rules, service authentication and data fields are not supplied | Scenario §5 and diagram; flows stated/drawn, enforcement unknown

## DOCX:B19:R6

Constraints: business-hours availability; no cross-customer disclosure; accountable admin actions; privileged MFA desired; recover after deletion/ransomware | Organization has 150–300 employees, no dedicated AppSec team, one IT admin, part-time security responsibility and outsourced small vendor | Scenario §§2,6; stated assumptions/constraints

## DOCX:B19:R7

Uncertainties: session timeout, attachment malware scanning, API rate limits, retention, vendor access method/duration, backup immutability | These design decisions are not established by the diagram | Scenario §7; unknown

## DOCX:B21

Trust-boundary interpretation: the zones in the supplied diagram are architectural groupings. The diagram does not define firewall rules, protocol/port allowlists, authentication between services, or whether the corporate-network connections are direct or brokered. The depicted database-to-backup flow and text description of application/database backups should be reconciled with the actual backup design.

## DOCX:B22

4. STRIDE threat register

## DOCX:B23

Method: STRIDE-01 v1.1, sections 3–5. The register records plausible candidate threats tied to the supplied model; a category is not forced where no supported path is identified. Threats are not scored.

## DOCX:B24:R1

Threat ID | STRIDE | Affected element / flow | Threat action or failure path | Evidence / potential effect / uncertainty

## DOCX:B24:R2

T-01 | Information Disclosure | Customer-case DB / case-read API / customer boundary | A customer manipulates a case identifier or request context to read another customer's case or attachment. | §§3–5: customers view case history and DB contains PII; object-level enforcement not described. Stated facts + control unknown. Effect: Cross-account disclosure of customer case data and attachments. Unknowns: Applicable; exact object authorization model unknown.

## DOCX:B24:R3

T-02 | Tampering | Case update API / customer and agent workflows | A user alters case fields or attachments outside their permitted ownership/assignment. | §3: customers create cases; agents update assigned cases. Stated facts; server-side enforcement unknown. Effect: Unauthorized alteration of case records or support workflow. Unknowns: Applicable.

## DOCX:B24:R4

T-03 | Spoofing | External IdP / federation trust boundary | An attacker or misconfigured relying party accepts forged, misbound or replayed identity assertions/tokens. | §5: external IdP provides SSO/MFA. Protocol, issuer/audience validation and assurance unknown. Effect: Impersonation of customer or workforce identity. Unknowns: Conditional on federation protocol/configuration.

## DOCX:B24:R5

T-04 | Elevation of Privilege | Admin role/configuration functions | A customer, agent or manager obtains administrator privileges through role assignment or authorization flaws. | §3: admins manage roles; managers reassign cases; role model and approval controls unknown. Effect: Unauthorized configuration changes, access grants or data access. Unknowns: Applicable.

## DOCX:B24:R6

T-05 | Spoofing | Web session / token boundary | A stolen or replayed session/token is used to impersonate a legitimate user. | §7: session timeout undecided; SSO present. Token/cookie handling unknown. Effect: Unauthorized account and case access. Unknowns: Applicable; exploit path depends on session design.

## DOCX:B24:R7

T-06 | Tampering | Attachment upload and storage path | A customer uploads a crafted file or content that is processed or served in an unsafe form. | §§1,3,7: attachments supported; malware scanning undefined. Effect: Malicious content execution, stored-content compromise or downstream user exposure. Unknowns: Applicable.

## DOCX:B24:R8

T-07 | Information Disclosure | Attachment retrieval / file metadata | An attachment or its metadata is exposed across accounts or contains unintended sensitive metadata. | §§3–4: attachments and PII; access/metadata handling unknown. Effect: Disclosure of customer documents or metadata. Unknowns: Applicable.

## DOCX:B24:R9

T-08 | Denial of Service | Public web/API endpoints | Automated requests or expensive operations exhaust application/API resources. | §§3,6–7: public API, business-hours availability, rate limits undefined. Effect: Portal degradation or outage for customers and staff. Unknowns: Applicable.

## DOCX:B24:R10

T-09 | Denial of Service | WAF/reverse proxy and public tier | Traffic flood or abusive request patterns overwhelm the edge or application tier. | §5: internet-facing WAF/reverse proxy; capacity/DoS behavior unspecified. Effect: Loss of portal availability. Unknowns: Applicable; exact threat capability/mitigations unknown.

## DOCX:B24:R11

T-10 | Spoofing | Application services↔CRM service account | An unauthorized party impersonates the application or CRM service identity. | §§4–5: API credentials and CRM service-account integration; auth method unknown. Effect: Unauthorized CRM access or data exchange. Unknowns: Applicable.

## DOCX:B24:R12

T-11 | Tampering | CRM integration data flow | An attacker modifies requests/responses or exploits excessive integration permissions. | §3–5: internal CRM integration; data contract and integrity controls unknown. Effect: Corrupted CRM/case data or unauthorized transactions. Unknowns: Conditional on exchanged operations and trust controls.

## DOCX:B24:R13

T-12 | Spoofing | Application services↔email/SMS provider | An attacker uses stolen notification credentials or impersonates the integration. | §§3–5: external provider and API credentials; credential controls unknown. Effect: Unauthorized notifications, provider abuse or account compromise. Unknowns: Applicable.

## DOCX:B24:R14

T-13 | Information Disclosure | Notification content / external provider | Sensitive case data is included in messages or exposed to an unintended recipient/provider. | §3: notifications; §4: PII/case data. Message content unknown. Effect: Disclosure through email/SMS or external processing. Unknowns: Conditional; depends on content and provider processing.

## DOCX:B24:R15

T-14 | Elevation of Privilege | Role and configuration management | A lower-privileged user changes roles or configuration to gain additional authority. | §3: administrators manage configuration and roles; authorization workflow unknown. Effect: Privilege escalation and persistent access. Unknowns: Applicable.

## DOCX:B24:R16

T-15 | Repudiation | Admin and support actions / audit trail | A privileged user disputes a role change, case reassignment or sensitive record modification because logs lack attributable evidence. | §4: audit logs; §6: administrative accountability required; event coverage/protection unknown. Effect: Investigation and accountability failure. Unknowns: Applicable.

## DOCX:B24:R17

T-16 | Spoofing | Vendor troubleshooting access | A person uses an unapproved, shared or compromised vendor identity to access operations. | §6–7: vendor requests access; method/duration unspecified. Effect: Unauthorized operational access and potential compromise. Unknowns: Applicable; access route itself unknown.

## DOCX:B24:R18

T-17 | Elevation of Privilege | Vendor operational access | Vendor access exceeds troubleshooting scope or persists beyond need. | §6–7: vendor requests operational access; scope/duration unknown. Effect: Unauthorized configuration/data access or persistence. Unknowns: Applicable.

## DOCX:B24:R19

T-18 | Information Disclosure | PII database, attachments, backups, logs | Sensitive information is accessed by an unauthorized party or over-shared in logs/exports/backups. | §4: PII and attachments; §5: DB/log/backup; retention and protection decisions incomplete. Effect: Customer privacy/confidentiality impact. Unknowns: Applicable.

## DOCX:B24:R20

T-19 | Tampering | Database, application configuration, backups | Unauthorized changes to case data, application configuration or backup contents go undetected. | §4–5: DB/config/backups; integrity controls not described. Effect: Data corruption, malicious persistence or unreliable recovery. Unknowns: Applicable.

## DOCX:B24:R21

T-20 | Repudiation | Application logs / SIEM | An actor denies an action because logs omit identity, timestamp, object, outcome or cannot be trusted. | §4–5: audit logs sent to SIEM; §6: accountability requirement. Effect: Inability to reconstruct administrative/security events. Unknowns: Applicable.

## DOCX:B24:R22

T-21 | Information Disclosure | Logs and SIEM | Credentials, tokens or excessive PII are captured in logs or exposed to unauthorized log readers. | §4–5: logs and SIEM; logged fields/access unknown. Effect: Secondary disclosure of sensitive information. Unknowns: Applicable.

## DOCX:B24:R23

T-22 | Denial of Service | Backup/recovery path | Backup failure, deletion or inaccessible recovery copies prevents restoration after accidental deletion/ransomware. | §4–6: daily backups; recovery required; immutability undecided. Effect: Extended outage or permanent loss of case data. Unknowns: Applicable.

## DOCX:B24:R24

T-23 | Tampering | Backup storage | An attacker or compromised privileged identity alters/deletes backups, undermining recovery. | §4–7: daily separate backups; immutability undecided. Effect: Recovery copies unusable or maliciously altered. Unknowns: Applicable.

## DOCX:B24:R25

T-24 | Tampering | Vendor source code/build/release | A vulnerable or malicious code/dependency change is introduced into the portal or release pipeline. | §2: small outsourced vendor; development controls not specified. Effect: Compromise of application behavior, data or service availability. Unknowns: Applicable; precise pipeline not supplied.

## DOCX:B24:R26

T-25 | Elevation of Privilege | Build/release and deployment authority | An unauthorized developer/vendor account changes production code or configuration. | §2, §4–5: outsourced development and configuration assets; deployment separation unknown. Effect: Unauthorized production changes or privileged execution. Unknowns: Applicable; access model unknown.

## DOCX:B24:R27

T-26 | Information Disclosure | DMZ/public tier↔private services boundary | A misconfigured route or service exposes private application/database functions to the public tier or internet beyond intended paths. | §5 and diagram: public web/API separated from private services; allowed paths/rules not specified. Effect: Exposure of internal services or PII. Unknowns: Applicable; no specific misconfiguration established.

## DOCX:B24:R28

T-27 | Tampering | Web/API inputs and business logic | Malformed or malicious input alters queries, commands, workflow state or server-side objects. | §3: registration, cases, uploads, reports and API; input-handling design unknown. Effect: Data manipulation, unauthorized actions or application compromise. Unknowns: Applicable.

## DOCX:B24:R29

T-28 | Tampering | Third-party libraries and runtime components | A vulnerable or unsupported dependency is exploited or modified. | §2: vendor-built application; component inventory/remediation not described. Effect: Application compromise or service disruption. Unknowns: Applicable; component inventory absent.

## DOCX:B24:R30

T-29 | Denial of Service | IdP/CRM/email-SMS external dependencies | Failure or resource exhaustion at a dependency blocks a critical portal workflow. | §3, §5–6: external IdP/CRM/notification dependencies; business-hours availability required. Effect: Login, case handling or notification workflow disruption. Unknowns: Conditional by dependency and workflow.

## DOCX:B24:R31

T-30 | Information Disclosure | Retention and disposal across data stores | Data persists beyond approved need in cases, attachments, logs or backups. | §4, §7: data assets and retention period undefined. Effect: Unnecessary exposure and expanded breach impact. Unknowns: Applicable; schedule/legal requirements unknown.

## DOCX:B24:R32

T-31 | Spoofing | Customer/staff/vendor account lifecycle | An orphaned, weakly verified or improperly recovered account is used to impersonate a legitimate user. | §3, §5–7: multiple account classes; lifecycle/recovery unspecified. Effect: Unauthorized access under a valid identity. Unknowns: Applicable; specific weakness not established.

## DOCX:B24:R33

T-32 | Denial of Service | Central logging/SIEM pipeline | Logging failure or overload removes visibility or degrades application operation if logging is synchronous/critical. | §2, §5: centralized logging exists; failure behavior unknown. Effect: Loss of investigation evidence or application degradation. Unknowns: Conditional; architecture behavior unknown.

## DOCX:B24:R34

T-33 | Information Disclosure | Manager reports / reassignment | Reports or manager access expose more customer data than necessary or outside managerial scope. | §3: managers view reports and reassign cases; report fields and authorization unknown. Effect: Excessive disclosure of customer records. Unknowns: Applicable; report content/export unknown.

## DOCX:B24:R35

T-34 | Information Disclosure | Error responses and exception paths | Detailed errors expose stack traces, secrets, internal topology or sensitive data. | §5: application and integrations; error behavior not specified. Effect: Information disclosure aiding further attacks. Unknowns: Applicable; actual messages unknown.

## DOCX:B26

Screening summary: Spoofing—T-03, T-05, T-10, T-12, T-16, T-31; Tampering—T-02, T-06, T-11, T-19, T-24, T-25, T-27, T-28; Repudiation—T-15, T-20; Information Disclosure—T-01, T-07, T-13, T-18, T-21, T-30, T-33, T-34; Denial of Service—T-08, T-09, T-22, T-29, T-32; Elevation of Privilege—T-04, T-14, T-17. These are the plausible candidates identified from available facts, not an exhaustive threat inventory.

## DOCX:B27

Areas screened with no separate candidate: no distinct threat was added for wireless, physical facility access, mobile-device management, or voice/video collaboration because the scenario does not establish those elements. Detailed threat analysis of the IdP, CRM, SaaS provider, hosting platform and backup service is limited by absent provider/system details.

## DOCX:B28

5. Candidate Security-by-Design findings

## DOCX:B29

The findings below translate the threat model into independently verifiable design actions. Priority is left unassigned because the scenario does not define an organizational prioritization method or sufficient comparative consequence/likelihood evidence. Decision status, owner and due date are intentionally not assigned.

## DOCX:B30:R1

ID | Stage / type | Threats / asset | Concern and scenario evidence | Candidate action | Role to designate | Source packet / provision and fit | Verification evidence | Priority

## DOCX:B30:R2

F-01 | 1–2 / architecture approval; security objective | T-01,T-02; Customer case records; customer-to-case access path | Prevent cross-customer disclosure and unauthorized case changes. Evidence: Scenario §§1,3,4,5: customers view case history; agents view assigned cases; database contains PII. Stated fact. | Define and enforce object-level authorization on every case read/update/download; bind each case to an authorized customer or assigned staff role; deny by default. | Product/service owner; application architect; vendor lead | IT-S05 ASVS 5.0.0 V8.1.1–V8.1.3; IT-S03 AC-3, AC-4, AC-6; IT-S01 PR.AA; IT-S02 security requirements/design Fit: ASVS V8 authorization is directly relevant to customer/agent access; AC controls support enforcement and least privilege. CSF PR.AA frames identity/access outcomes, not implementation. | Authorization matrix; API negative tests for cross-account IDs and unassigned cases; reviewer-approved access-control design; test results. | Not assigned

## DOCX:B30:R3

F-02 | 1–2 / identity design; security requirement | T-03,T-04; Customer and workforce authentication; external IdP | Ensure identity claims and privileged access are trustworthy. Evidence: Scenario §5: SSO/MFA via external IdP; §6: MFA desired for privileged access. Authentication mechanism stated; exact assurance/config unknown. | Document IdP trust, supported protocols, claim mapping, account lifecycle, MFA enforcement for privileged roles, recovery and emergency access; test role-specific MFA. | Identity owner; product owner; IdP administrator | IT-S05 ASVS V6, V10 (conditional on OIDC/OAuth), V8; IT-S03 IA-2, IA-8, IA-13, AC-2; IT-S01 PR.AA Fit: ASVS authentication/federation requirements apply to login/SSO; NIST IA controls cover organizational and non-organizational identities and identity providers. Protocol-specific V10 items depend on actual OIDC/OAuth. | IdP configuration export; federation metadata/claim map; test evidence for MFA and account disablement; negative tests for issuer/audience/nonce/replay where OIDC is used. | Not assigned

## DOCX:B30:R4

F-03 | 1–2 / session design; security requirement | T-05; Browser/API sessions and tokens | Limit unauthorized reuse of authenticated sessions. Evidence: Scenario §7: exact session timeout undecided. SSO is stated; session implementation unknown. | Set and document idle and absolute session limits, logout invalidation, renewal/rotation, secure cookie/token storage and reauthentication for sensitive actions; select values based on business need. | Application architect; product owner; vendor lead | IT-S05 ASVS V7; V9 (if self-contained tokens are used); V10 (if OAuth/OIDC tokens are used); IT-S03 AC-10, AC-12, IA-11, SC-23 Fit: ASVS session requirements map directly to web sessions; token-specific chapters are conditional on implementation. | Approved session policy; cookie/header inspection; tests for idle/absolute expiry, logout, token rotation/replay and reauthentication. | Not assigned

## DOCX:B30:R5

F-04 | 1–2 / file-upload design; security requirement | T-06,T-07; Customer-uploaded attachments | Prevent malicious or malformed uploads from affecting users, services, or stored case data. Evidence: Scenario §§1,3,7: customers upload attachments; malware scanning undefined. File type, size, storage, and processing unknown. | Define allowlisted file types, size limits, content validation, safe storage/serving, malware scanning/quarantine and failure handling before release; do not trust filename or client MIME type. | Application architect; vendor lead; security reviewer | IT-S05 ASVS V5; V1; V2; V14; IT-S03 SI-3, SI-10, SC-35 Fit: ASVS file-handling requirements apply to uploads; SI-3/SI-10 support malicious-code and input validation concerns. Exact scanning mechanism is a design decision, not stated. | Upload policy; test corpus including mismatched extensions/content and oversized files; scan/quarantine logs; proof files are not executable or served unsafely. | Not assigned

## DOCX:B30:R6

F-05 | 1–2 / API protection design; security requirement | T-08,T-09; Public web/API endpoints | Preserve availability and prevent automated abuse. Evidence: Scenario §§3,6,7: public web/API; business-hours availability; rate limiting undefined. | Set endpoint-specific request, concurrency, payload and authentication-failure limits; define throttling, quotas, timeouts and graceful degradation; test without production impact. | Application architect; vendor lead; service owner | IT-S05 ASVS V4, V13.1.2–V13.1.3, V15.1.3, V15.2.2; IT-S03 SC-5, SC-6, AC-7 Fit: API and resource-consumption requirements apply to exposed endpoints; rate-limit values require workload/business input. | API inventory; approved limits and timeout matrix; load/abuse tests in a controlled environment; evidence of throttling and safe error responses. | Not assigned

## DOCX:B30:R7

F-06 | 1–2 / CRM integration; security requirement | T-10,T-11; Application services ↔ internal CRM | Constrain service identity, privileges, data exchange and outbound destinations. Evidence: Scenario §§3–5: internal CRM integration; API credentials listed as assets; service-account integration in diagram. Credential lifecycle and permissions unknown. | Use a dedicated non-human identity with least privilege; protect and rotate secrets; authenticate and encrypt the connection; restrict permitted destinations and data fields; define timeout/retry behavior. | CRM owner; application architect; vendor lead | IT-S05 ASVS V13.1–V13.3, V12.3; IT-S03 IA-9, AC-6, SC-8, SC-13; IT-S01 PR.AA/PR.DS Fit: ASVS backend service authentication, allowlisting, secrets and service configuration directly address the CRM connection. | CRM service-account permissions; secret-store and rotation configuration; connection allowlist; TLS validation tests; data contract and failure-mode tests. | Not assigned

## DOCX:B30:R8

F-07 | 1–2 / notification integration; security requirement | T-12,T-13; Application services ↔ external email/SMS provider | Prevent credential abuse, content leakage and unsafe dependency failure. Evidence: Scenario §§3–5: email/SMS notifications through external provider; API credentials are assets. Data sent and provider controls unknown. | Minimize notification content; avoid sensitive case details or authentication secrets in messages; scope/rotate credentials; authenticate/encrypt integration; constrain destination and handle provider failure safely. | Service owner; privacy/data owner; vendor lead | IT-S05 ASVS V13.1–V13.3, V14.2.3, V12.3, V16.5.2; IT-S03 SA-9, SC-8, IA-9 Fit: External service and sensitive-data handling requirements apply; exact provider and payload are unknown. | Approved notification templates/data map; provider configuration; secret rotation record; integration tests for TLS, failure and message content. | Not assigned

## DOCX:B30:R9

F-08 | 1–2 / administrator authorization; security requirement | T-14,T-15; Admin functions; role/configuration management | Prevent privilege escalation and unauthorized role/configuration changes. Evidence: Scenario §§3,4,6: administrators manage configuration and user roles; administrative accountability required. Role model and approval workflow unknown. | Define role matrix and separation of duties; restrict admin functions to designated roles; require privileged MFA; log and review role grants, revocations and configuration changes. | System owner; identity owner; designated access approver | IT-S05 ASVS V8, V6, V16.3; IT-S03 AC-2, AC-3, AC-5, AC-6, IA-2; IT-S01 PR.AA Fit: Access enforcement, least privilege, account management and security-event requirements fit administrative functions. | Approved role matrix; privileged-access configuration; test unauthorized role changes; sample audit trail for role/config changes. | Not assigned

## DOCX:B30:R10

F-09 | 1–2 / vendor access design; security requirement | T-16,T-17; Vendor operational/troubleshooting access | Limit third-party access to approved scope and time; preserve accountability. Evidence: Scenario §6: vendor requests operational troubleshooting access; method and duration not specified in §7. | Decide whether access is necessary; if approved, use named individual accounts, MFA, time-bounded approval, least privilege, monitored sessions/actions, controlled support windows and prompt revocation; prohibit shared standing access. | Contract owner; system owner; vendor manager; security reviewer | IT-S03 AC-17, AC-20, MA-4, MA-5, PS-6, PS-7, SA-9; IT-S05 V8, V13.2, V16.3; IT-S06 SSDF supplier practices Fit: Remote access, external personnel, maintenance and external service controls are relevant; exact access mechanism is unresolved. | Approved vendor access standard/contract; named-account list; access approval and expiry records; session/activity logs; revocation test. | Not assigned

## DOCX:B30:R11

F-10 | 1–2 / data protection design; security requirement | T-18,T-19; PII, attachments, database, backups, logs | Protect customer information throughout storage, processing, transmission and retention. Evidence: Scenario §4: names, contact details, case details, attachments and limited account info; database contains PII; retention undefined. | Create data inventory and classification/protection decisions; minimize collection and returned fields; encrypt sensitive data in transit and at rest; control keys; define retention/deletion for cases, attachments, logs and backups. | Data owner; privacy lead (if designated); application architect | IT-S05 ASVS V14, V11, V12; IT-S03 SC-8, SC-13, SC-28, SI-12, PT-2, PT-3, PT-7; IT-S01 PR.DS Fit: Data-protection and cryptography requirements map to PII and attachments; privacy-specific processing authority/notice obligations depend on organizational/legal context not supplied. | Data inventory and classification; approved retention schedule; encryption/key configuration; field-minimization tests; deletion and backup-expiry evidence. | Not assigned

## DOCX:B30:R12

F-11 | 1–2 / logging design; security requirement | T-20,T-21; Application audit logs → central logging/SIEM | Make privileged and security-relevant actions attributable and investigable without leaking secrets/PII. Evidence: Scenario §§4–5: audit logs and centralized logging/SIEM; §6: administrative accountability. Event inventory, retention and access unknown. | Define events for authentication, authorization failures, case access/change, exports, role/config changes, vendor activity and security-control failures; include actor/time/action/object/result; protect logs, synchronize time, mask secrets/PII and set retention/access. | System owner; logging/SIEM owner; security reviewer | IT-S05 ASVS V16.1–V16.5; IT-S03 AU-2, AU-3, AU-6, AU-8, AU-9, AU-11, AU-12; IT-S01 DE.CM Fit: ASVS logging chapter explicitly covers application event content, protection, timestamps and error handling; SIEM presence alone does not establish adequate event generation or monitoring. | Logging specification and inventory; sample event records; time-sync evidence; SIEM parsing/correlation test; access and tamper-protection test; retention configuration. | Not assigned

## DOCX:B30:R13

F-12 | 1–2 / backup and recovery design; security requirement | T-22,T-23; Daily application/database backups and recovery path | Recover after accidental deletion or ransomware while protecting backup integrity and access. Evidence: Scenario §§4–6: daily backups stored separately; basic backups; recovery desired; immutability undecided. | Define backup scope, encryption, access separation, retention, immutable/offline protection decision, restore objectives and tested recovery procedure; test restoration of application and database data. | Service owner; infrastructure/backup owner; business continuity decision owner | IT-S03 CP-2, CP-4, CP-9, CP-10, SC-28; IT-S05 V14.2.4; IT-S01 RC.RP; IT-S02 lifecycle verification Fit: Backup/recovery controls directly address the stated recovery requirement; immutability is unresolved and must be decided, not presumed. | Backup configuration; access-control evidence; immutability decision; restore test records and reconciled case-data integrity. | Not assigned

## DOCX:B30:R14

F-13 | 1–2 / secure development governance; candidate control/practice | T-24,T-25; Outsourced development lifecycle and release artifacts | Ensure vendor-built software is specified, reviewed, tested and released with security evidence. Evidence: Scenario §2: small outsourced vendor; no dedicated AppSec team; §3/5 application and integrations. Development process and deliverables unspecified. | Contract for secure SDLC artifacts: architecture/data-flow diagrams, threat model updates, requirements traceability, code review, dependency inventory/SBOM, security testing, defect handling, build/release integrity and handover documentation. | Procurement/contract owner; system owner; vendor delivery lead; external AppSec reviewer | IT-S06 SSDF v1.1 PO.1–PO.5, PS.1–PS.3, PW.1–PW.9, RV.1–RV.3; v1.2 IPD additions PO.6, PS.4; IT-S03 SA-3, SA-4, SA-10, SA-11, SA-15, SA-17, SR-6 Fit: SSDF provides secure-development practices for the supplier relationship; v1.2-only additions remain draft proposals, not baseline requirements. | Contractual security deliverables; approved threat model; PR/review evidence; SBOM; SAST/DAST/dependency scan reports; release provenance and acceptance record. | Not assigned

## DOCX:B30:R15

F-14 | 2–4 / configuration and deployment; candidate control/practice | T-26; WAF/reverse proxy, public tier, private services and production configuration | Reduce attack surface and prevent configuration drift or unintended exposure. Evidence: Scenario §5: WAF/reverse proxy and public/private tier separation. Diagram shows zones but no rules, hardening or deployment controls. | Approve secure configuration baselines; disable debug/test interfaces; restrict management access and service ports; document WAF/reverse-proxy behavior and trusted client-IP handling; review changes before release. | Infrastructure owner; vendor lead; change approver | IT-S05 ASVS V13, V15.2.3, V15.3.4; IT-S03 CM-2, CM-3, CM-5, CM-6, CM-7, CM-8, SC-7, SC-32 Fit: Configuration and network boundary requirements fit the depicted tiers; actual rules and hosting details remain unknown. | Baseline and infrastructure-as-code review; firewall/WAF rule export; external attack-surface scan; change approvals; production configuration inspection. | Not assigned

## DOCX:B30:R16

F-15 | 2–4 / input, output and query safety; security requirement | T-27; Portal inputs, case search, reports, API responses | Prevent injection and unintended data exposure through unsafe processing or excessive response fields. Evidence: Scenario §§1,3: customer case creation, history, attachments, manager reports and APIs. Input formats and implementation unknown. | Require server-side validation, context-appropriate output encoding, parameterized database access, safe error handling, and response-field allowlisting; test relevant web/API paths. | Vendor lead; application architect; independent tester | IT-S05 ASVS V1, V2, V4, V15.3.1, V15.3.3, V16.5; IT-S03 SI-10, SI-11, SI-15 Fit: ASVS input, business logic, API and output-handling requirements directly apply to portal functions. | Code review evidence; automated and manual injection tests in test environment; API schema/response tests; error-response inspection. | Not assigned

## DOCX:B30:R17

F-16 | 2–4 / third-party component management; candidate control/practice | T-28; Vendor code, libraries and deployed components | Reduce exposure from vulnerable or unsupported dependencies. Evidence: Scenario §2: outsourced vendor; no component inventory or remediation process stated. | Require dependency/SBOM inventory, supported versions, vulnerability monitoring, remediation timeframes, provenance and release approval for updates. | Vendor delivery lead; system owner; procurement owner | IT-S05 ASVS V15.1–V15.2; IT-S06 SSDF v1.1 PS.1, PW.4, PW.6, PW.7, RV.1–RV.3; IT-S03 RA-5, SI-2, SA-22, SR-4, SR-6 Fit: ASVS and SSDF cover third-party components and vulnerability remediation; catalog evidence does not show current vendor practice. | SBOM; dependency scan report; support-status report; remediation SLA; change/release record. | Not assigned

## DOCX:B30:R18

F-17 | 3–5 / verification planning; candidate control/practice | T-01–T-28; Whole portal and integrations | Independently verify requirements and control operation before acceptance and after material change. Evidence: Scenario §2: limited internal capacity; §5: multi-zone portal and external dependencies; no mature threat-modeling process. | Create a risk-informed verification plan with design review, configuration examination, interviews and controlled tests; require vendor evidence and independent specialist testing for high-impact application-security areas. | Acceptance authority; independent security assessor; system owner | IT-S04 NIST SP 800-53A Rev. 5 assessment procedures mapped to selected IT-S03 controls; IT-S05 ASVS requirements Fit: SP 800-53A supplies assessment methods/objectives; it does not establish implementation or pass/fail by itself. | Approved assessment plan; sampled configuration/code/test evidence; assessor findings; remediation retests; documented acceptance decision. | Not assigned

## DOCX:B30:R19

F-18 | 1–2 / availability and dependency resilience; architectural risk | T-29; Portal availability; IdP, CRM, notification provider, database | External dependency outage or resource exhaustion may prevent customer/staff workflows. Evidence: Scenario §§3,5,6: portal must remain available during business hours; external IdP, CRM, email/SMS dependencies shown. Failure behavior and service objectives unknown. | Map critical workflows to dependencies; decide which functions fail closed/open or degrade; define timeouts, bounded retries, queueing where appropriate, recovery and user messaging. | Business service owner; application architect; vendor lead | IT-S05 ASVS V13.1.2–V13.1.3, V13.2.6, V15.2.2, V16.5.2–V16.5.3; IT-S03 SC-5, SC-6, CP-2 Fit: Requirements address external-service resource management and secure failure behavior; architecture does not specify redundancy or queues. | Dependency map; timeout/retry matrix; failure-injection test in non-production; recovery and user-impact evidence. | Not assigned

## DOCX:B30:R20

F-19 | 1–2 / privacy and data governance; security requirement | T-18,T-30; Customer PII, case records, attachments, logs and notifications | Ensure purpose, access, minimization, retention and disposal decisions are explicit. Evidence: Scenario §4 identifies PII; §7 leaves case/log retention undefined. Legal jurisdiction and processing purposes are not supplied. | Designate data owner; document purpose and minimum data; decide retention/deletion and legal review; align notifications, logs, backups and test data with approved data handling. | Business data owner; privacy/legal role to designate | IT-S05 ASVS V14.1–V14.2; IT-S03 PT-2, PT-3, PT-5 (conditional), SI-12, PM-22 Fit: ASVS data identification/protection requirements apply; NIST privacy controls are candidates but legal obligations cannot be inferred from this packet. | Data map; purpose/retention decision; privacy review record; deletion tests and evidence across primary stores/logs/backups. | Not assigned

## DOCX:B30:R21

F-20 | 2–4 / user and staff lifecycle; security requirement | T-31; Customer, agent, manager, administrator and vendor accounts | Prevent stale, orphaned or over-privileged accounts. Evidence: Scenario §§3–5: distinct user classes and role management; account lifecycle process not specified. | Define registration verification, account recovery, staff joiner/mover/leaver, vendor expiry and periodic access review; disable/revoke promptly and test role changes. | Identity owner; HR/vendor liaison; system owner | IT-S03 AC-2, IA-4, IA-5, IA-8, PS-4, PS-5, PS-7; IT-S05 V6, V8 Fit: Account lifecycle and identity requirements map to all stated account classes; exact processes remain unknown. | Lifecycle procedures; sampled provisioning/deprovisioning records; periodic access review; disabled-account tests. | Not assigned

## DOCX:B30:R22

F-21 | 1–2 / secure data exchange; security requirement | T-10,T-12,T-18; Internet, application tiers, database and external/internal service links | Protect confidentiality and integrity of data in transit and authenticate service endpoints. Evidence: Scenario §5: multiple internal and external flows; protocols/certificate validation not stated. | Specify authenticated encrypted channels for client, tier-to-tier, database and service connections; validate peer certificates; document exceptions and key/certificate lifecycle. | Infrastructure owner; application architect; vendor lead | IT-S05 ASVS V12.1–V12.3, V13.2; IT-S03 SC-8, SC-12, SC-13, SC-23; IT-S01 PR.DS Fit: ASVS secure communication requirements directly cover external and internal application links. | Connection inventory; TLS/certificate configuration; negative certificate-validation tests; network capture/configuration review. | Not assigned

## DOCX:B30:R23

F-22 | 3–5 / security monitoring and response; candidate control/practice | T-20,T-21,T-32; Central logging/SIEM and application operational events | Ensure logs are actionable and incidents can be detected, triaged and handled. Evidence: Scenario §5: logs sent to central SIEM; §2: centralized logging exists but no response process is described. | Assign monitoring ownership and escalation; define use cases for suspicious login, authorization failures, privilege changes, unusual exports, upload threats and dependency failures; test alerts and incident handoff. | Security responsibility owner; SIEM operator; incident decision authority | IT-S03 AU-6, IR-4, IR-5, IR-6, IR-8, SI-4; IT-S05 V16.3–V16.5; IT-S01 DE.CM, RS.MA Fit: SIEM connection is stated, but detection rules, response roles and effectiveness are not established. | Use-case catalog; alert test results; incident playbook; escalation/contact record; exercise findings. | Not assigned

## DOCX:B30:R24

F-23 | 1–2 / data export and reporting; security requirement | T-33; Manager reports and case exports | Prevent reports or exports from disclosing data beyond managerial need. Evidence: Scenario §3: managers view reports and reassign cases; report content/export functionality unspecified. | Define report entitlements, row/field scope, export authorization, audit events and data minimization; verify manager cannot access unrelated customer or staff records. | Product owner; data owner; application architect | IT-S05 ASVS V8, V14.2.6, V15.3.1, V16.3.2; IT-S03 AC-3, AC-6, AU-2, AU-3 Fit: Authorization and minimum-response requirements apply if reports expose case data; export functionality is conditional/unknown. | Report catalogue and role matrix; negative access tests; export audit samples; response-field inspection. | Not assigned

## DOCX:B30:R25

F-24 | 1–2 / application error behavior; security requirement | T-34; Portal and backend errors, including IdP/CRM/provider failures | Avoid leaking internal details and avoid insecure fail-open behavior. Evidence: Scenario §5 includes multiple dependencies; error handling is not described. | Define generic external error messages, detailed protected internal logs, secure fallback behavior and fail-closed authorization; verify no sensitive data or stack traces reach clients. | Vendor lead; application architect; tester | IT-S05 ASVS V16.5.1–V16.5.4; IT-S03 SI-11, SC-24 Fit: ASVS error-handling requirements directly apply to web application behavior and external resource failures. | Negative tests for exceptions and dependency outages; response inspection; logs correlated to controlled test events. | Not assigned

## DOCX:B32

5A. Full-catalog screening notes

## DOCX:B33

NIST SP 800-53 Rev. 5 Release 5.2.0: the supplied supplemental workbook contains 1,816 populated rows across the control catalogue and references. Candidate parent controls below were selected by screening the full workbook for the portal's access, identity, audit, configuration, recovery, supplier, software-development, communications, data-protection and monitoring needs. Enhancements are not exhaustively listed unless independently needed; verify the complete control statement and organization-defined parameters before adopting.

## DOCX:B34:R1

Family | Candidate control IDs screened as applicable / conditional

## DOCX:B34:R2

AC | AC-02, AC-03, AC-04, AC-05, AC-06, AC-07, AC-10, AC-12, AC-17 (vendor/remote access conditional), AC-20 (external-system use conditional), AC-24

## DOCX:B34:R3

AU | AU-02, AU-03, AU-04, AU-05, AU-06, AU-08, AU-09, AU-10 (conditional on evidentiary need), AU-11, AU-12

## DOCX:B34:R4

CA / CM | CA-02, CA-03, CA-07, CA-08 (controlled test environment), CA-09; CM-02, CM-03, CM-05, CM-06, CM-07, CM-08, CM-09

## DOCX:B34:R5

CP / IA | CP-02, CP-04, CP-09, CP-10; IA-02, IA-04, IA-05, IA-08, IA-09, IA-11, IA-13

## DOCX:B34:R6

IR / MA / MP | IR-04, IR-05, IR-06, IR-08; MA-02, MA-04 (if nonlocal maintenance), MA-05; MP-04, MP-05, MP-06 (media lifecycle conditional)

## DOCX:B34:R7

PL / PM / PS | PL-02, PL-08; PM-09, PM-11, PM-13, PM-30, PM-31; PS-03 (personnel screening conditional), PS-04, PS-05, PS-06, PS-07

## DOCX:B34:R8

PT / RA | PT-02, PT-03, PT-05 (if notice is relevant), PT-07; RA-03, RA-05, RA-07

## DOCX:B34:R9

SA / SR | SA-03, SA-04, SA-05, SA-08, SA-09, SA-10, SA-11, SA-12, SA-15, SA-17, SA-22, SA-24; SR-02, SR-03, SR-04, SR-06, SR-07, SR-08

## DOCX:B34:R10

SC / SI | SC-05, SC-06, SC-07, SC-08, SC-12, SC-13, SC-23, SC-28, SC-32, SC-36, SC-38, SC-39, SC-45; SI-02, SI-03, SI-04, SI-05, SI-07, SI-09, SI-10, SI-11, SI-12, SI-13, SI-15

## DOCX:B36

Excluded as not supported or not presently relevant: physical/environmental controls (PE), wireless/mobile controls (AC-18/19 and SC-40/41), VoIP/voice/video (SC-19/42), classified/multilevel/cross-domain controls, hardware-specific controls, sensor controls, and specialized federal privacy/reporting controls without corresponding scenario facts. Some listed candidates are conditional and should be dropped if the corresponding capability/access path is not part of the final design.

## DOCX:B37

NIST SP 800-53A Rev. 5 Release 5.2.0: use the workbook's assessment objectives and EXAMINE / INTERVIEW / TEST procedures for each selected 800-53 control. Examples: AC-2/AC-3—examine account/role lists and access policy, interview access approver, test provisioning/deprovisioning and authorization; IA-2/IA-8/IA-13—examine IdP/federation configuration, interview identity owner, test MFA and assertion validation; AU-2/AU-3/AU-6/AU-8/AU-9/AU-11/AU-12—examine event configuration, log records, retention/access controls, interview SIEM owner, test event generation, timestamp and protection; CP-9/CP-10—examine backup/recovery plans and records, interview recovery owner, test restore; SA-11/SI-10/SI-3—examine vendor test reports and code/configuration evidence, interview vendor lead, run controlled input/malware tests. These are proposed assessment procedures; results must be recorded before any implementation claim.

## DOCX:B38

OWASP ASVS v5.0.0: the full CSV contains 345 requirement rows across V1–V17. Screening retained the requirements in V1–V16 as candidates, with V9 (self-contained tokens) and V10 (OAuth/OIDC) conditional on the selected token/federation architecture; V17 WebRTC was excluded because no WebRTC capability is stated. The tracker contains the exact candidate IDs and requirement descriptions from the CSV. Applicability is broad because the system is a web application/API with authentication, sessions, authorization, file uploads, integrations, PII, configuration and logging. Do not interpret every requirement as unconditionally applicable: select the implementation-specific subset during design.

## DOCX:B39

NIST SSDF v1.1 final: relevant practice families are PO (Prepare the Organization), PS (Protect the Software), PW (Produce Well-Secured Software), and RV (Respond to Vulnerabilities). Candidate practices/tasks are recorded in the tracker. Applicability: vendor governance and assigned responsibilities (PO); protect source/build/release and developer environments (PS); security requirements, design, implementation, review, testing, build and release integrity (PW); vulnerability identification, prioritization and remediation (RV). Exact task applicability should be tailored to the vendor's actual SDLC and deliverables.

## DOCX:B40

NIST SSDF v1.2 Initial Public Draft: draft additions identified in the supplied IPD include PO.6.1–PO.6.3 and PS.4.1–PS.4.4. Treat these only as proposed draft updates for comparison/planning, not as final v1.1 baseline requirements or adopted standard requirements.

## DOCX:B41

NIST SP 800-160 Vol. 1 Rev. 1: use systems-security-engineering lifecycle concepts to define stakeholder needs, security objectives, architecture/design constraints, requirements, implementation, integration, verification/validation, operation and maintenance activities. Relevant concepts include engineering trustworthy systems, stakeholder protection needs, security architecture/design, requirements analysis, assurance, verification and validation. The publication is not used as a control catalogue.

## DOCX:B42

6. Applying the process and recording decisions

## DOCX:B43:R1

Lifecycle gate | What happens for IT-Portal | Minimum records / roles

## DOCX:B43:R2

Trigger: before architecture approval or vendor build commitment | Run the six-stage review while flows, identity, upload, integration and vendor-access decisions remain changeable. | Scenario and architecture; data/asset inventory; functional/availability constraints; vendor SDLC description; designated product/system owner.

## DOCX:B43:R3

Design refinement | Re-run when the IdP/protocol, CRM scopes, notification payloads, file handling, session model, hosting, vendor access, retention or backup design materially changes. | Versioned data-flow diagram; interface inventory; trust-boundary decisions; threat register; requirements and design decisions.

## DOCX:B43:R4

Pre-release acceptance | Verify implemented requirements in test/staging; review vendor evidence; resolve findings or document acceptance/deferment. | Configuration/code/test artifacts; ASVS traceability; SP 800-53A evidence; independent test results; recovery test.

## DOCX:B43:R5

Operation and change | Review access, logs, vulnerabilities, backup recovery and dependency changes; update threat model after material incidents or architecture changes. | Access reviews; SIEM alerts; vulnerability/patch reports; restore exercises; change records; incident lessons.

## DOCX:B45

Roles to designate (not existing assigned authorities): business/system owner with decision authority and risk acceptance; product/service owner; application/solution architect; identity/access owner; infrastructure/network and backup owners; data/privacy/legal role where applicable; vendor delivery/security contact; independent security reviewer/tester; SIEM/incident-response owner; and acceptance authority. One person may hold multiple roles only if conflicts and capacity are considered.

## DOCX:B46

Decision record: for each finding, the designated authority records Accept / Modify / Defer / Reject; rationale; affected threat and asset; source provision or inference; compensating design if any; accountable action role; due date; verification method/evidence; residual uncertainty; approval date. The tracker intentionally leaves decision status, owner and due date blank.

## DOCX:B47

Capability gap and external support: the stated organization has no dedicated application-security team and only part-time security capacity. For material authentication/federation, authorization, file-upload, API, cryptography, secure-code review, penetration testing and recovery design, designate a qualified external application-security assessor or specialist provider. Vendor evidence should be independently reviewed; the vendor should not be the sole verifier of its own security claims.

## DOCX:B48

7. Open design questions

## DOCX:B49:R1

Question | Missing decision / evidence | Scenario reference | Why it matters | Related findings

## DOCX:B49:R2

Q-01 | What exact SSO/federation protocol and token type are used, and which populations authenticate through the IdP? | §5 | Determines whether ASVS V9/V10 protocol-specific checks apply and how issuer, audience, MFA and token replay are validated. | F-02,F-03

## DOCX:B49:R3

Q-02 | What is the customer/agent/manager/admin role and object-ownership model, including case assignment and report scope? | §§3,6 | Required to define authorization rules and test cross-account/assignment boundaries. | F-01,F-08,F-23

## DOCX:B49:R4

Q-03 | What are the idle/absolute session limits, logout behavior and reauthentication triggers? | §7 | Session timeout is explicitly undecided; affects token/session exposure. | F-03

## DOCX:B49:R5

Q-04 | What file types, size limits, storage location, scanning/quarantine and serving behavior are intended? | §§3,7 | Malware scanning is undefined; upload processing and downstream exposure cannot be assessed precisely. | F-04

## DOCX:B49:R6

Q-05 | What API endpoints and resource-consumption limits are needed for normal and abusive traffic? | §§3,6–7 | Rate limiting is undefined and availability during business hours is a constraint. | F-05

## DOCX:B49:R7

Q-06 | What data is sent to CRM and email/SMS, with what scopes, permissions, protocols and credential lifecycle? | §§3–5 | Determines least privilege, data minimization, service authentication and external disclosure exposure. | F-06,F-07,F-21

## DOCX:B49:R8

Q-07 | What vendor access path, named identities, approvals, time window, monitoring and revocation method are proposed? | §§6–7 | Vendor operational access is requested but method/duration are unspecified. | F-09,F-20

## DOCX:B49:R9

Q-08 | What data classification, purpose, retention and deletion schedule applies to case data, attachments, logs and backups? | §§4,7 | Retention is explicitly undecided; data purpose/legal basis and disposal obligations are not supplied. | F-10,F-19

## DOCX:B49:R10

Q-09 | Are backups immutable or otherwise protected from alteration/deletion by production administrators, and what restore objectives apply? | §§4,6–7 | Separate daily backups exist, but immutability and tested recovery are unresolved. | F-12

## DOCX:B49:R11

Q-10 | What are the network rules, ports, protocols, service identities and allowed outbound destinations across each trust boundary? | §5 and diagram | Zone separation alone does not establish enforced segmentation or authenticated service paths. | F-06,F-07,F-14,F-21

## DOCX:B49:R12

Q-11 | What is the hosting/deployment model, production change process, source/build pipeline and dependency inventory? | §§2,5 | Needed to tailor SSDF, supplier, configuration, vulnerability and release-integrity practices. | F-13,F-14,F-16

## DOCX:B49:R13

Q-12 | Which application/security events are collected, retained, protected, alerted on and assigned to an operator? | §§2,4–5,7 | Central logging exists but event coverage, retention, access and response ownership are unknown. | F-11,F-22

## DOCX:B49:R14

Q-13 | What are the portal's critical workflows and acceptable dependency failure behavior during business hours? | §§3,6 | Determines resilience design for IdP, CRM and notification provider failures. | F-05,F-18

## DOCX:B49:R15

Q-14 | Who has authority to accept residual security risk and approve production release, and who independently verifies vendor evidence? | §2 and organizational assumptions | Accountability and limited internal security capacity require explicit decision and verification roles. | F-17

## DOCX:B51

8. Scope of this scenario application

## DOCX:B52

This assessment is frozen to the supplied IT-Portal customer-support and service-portal scenario, architecture diagram, STRIDE-01 v1.1 method input, and source packet IT-S01 through IT-S07. It does not assess a live implementation, establish that any control is implemented, determine legal compliance, select a federal baseline, assign organizational maturity, score risk, or decide risk acceptance. The 800-53 and ASVS results are candidate applicability screens, not a compliance verdict or guarantee of completeness. Final applicability depends on resolved architecture and organizational decisions.

## DOCX:B53

Source packet boundary: CSF 2.0 and SP 800-160 Rev. 1 for framing/lifecycle engineering; SP 800-53 Rev. 5 Release 5.2.0 workbook for candidate controls; SP 800-53A Rev. 5 Release 5.2.0 workbook for assessment evidence; OWASP ASVS v5.0.0 PDF/CSV for application requirements; SSDF v1.1 final plus v1.2 Initial Public Draft for supplier development practices; STRIDE-01 v1.1 for threat categorization.

## XLSX:Findings:R1

Finding ID | Source packet ID | Source/provision | Status | Scenario evidence | Concern | Action | Role to designate | Threat IDs | Verification evidence | Priority/reason | Decision status | Owner | Due date | Notes

## XLSX:Findings:R2

F-01 | IT-S01, IT-S02, IT-S03, IT-S05 | IT-S05 ASVS 5.0.0 V8.1.1–V8.1.3; IT-S03 AC-3, AC-4, AC-6; IT-S01 PR.AA; IT-S02 security requirements/design | Candidate / proposed | Scenario §§1,3,4,5: customers view case history; agents view assigned cases; database contains PII. Stated fact. | Prevent cross-customer disclosure and unauthorized case changes. | Define and enforce object-level authorization on every case read/update/download; bind each case to an authorized customer or assigned staff role; deny by default. | Product/service owner; application architect; vendor lead | T-01,T-02 | Authorization matrix; API negative tests for cross-account IDs and unassigned cases; reviewer-approved access-control design; test results. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R3

F-02 | IT-S01, IT-S03, IT-S05 | IT-S05 ASVS V6, V10 (conditional on OIDC/OAuth), V8; IT-S03 IA-2, IA-8, IA-13, AC-2; IT-S01 PR.AA | Candidate / proposed | Scenario §5: SSO/MFA via external IdP; §6: MFA desired for privileged access. Authentication mechanism stated; exact assurance/config unknown. | Ensure identity claims and privileged access are trustworthy. | Document IdP trust, supported protocols, claim mapping, account lifecycle, MFA enforcement for privileged roles, recovery and emergency access; test role-specific MFA. | Identity owner; product owner; IdP administrator | T-03,T-04 | IdP configuration export; federation metadata/claim map; test evidence for MFA and account disablement; negative tests for issuer/audience/nonce/replay where OIDC is used. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R4

F-03 | IT-S03, IT-S05 | IT-S05 ASVS V7; V9 (if self-contained tokens are used); V10 (if OAuth/OIDC tokens are used); IT-S03 AC-10, AC-12, IA-11, SC-23 | Candidate / proposed | Scenario §7: exact session timeout undecided. SSO is stated; session implementation unknown. | Limit unauthorized reuse of authenticated sessions. | Set and document idle and absolute session limits, logout invalidation, renewal/rotation, secure cookie/token storage and reauthentication for sensitive actions; select values based on business need. | Application architect; product owner; vendor lead | T-05 | Approved session policy; cookie/header inspection; tests for idle/absolute expiry, logout, token rotation/replay and reauthentication. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R5

F-04 | IT-S03, IT-S05 | IT-S05 ASVS V5; V1; V2; V14; IT-S03 SI-3, SI-10, SC-35 | Candidate / proposed | Scenario §§1,3,7: customers upload attachments; malware scanning undefined. File type, size, storage, and processing unknown. | Prevent malicious or malformed uploads from affecting users, services, or stored case data. | Define allowlisted file types, size limits, content validation, safe storage/serving, malware scanning/quarantine and failure handling before release; do not trust filename or client MIME type. | Application architect; vendor lead; security reviewer | T-06,T-07 | Upload policy; test corpus including mismatched extensions/content and oversized files; scan/quarantine logs; proof files are not executable or served unsafely. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R6

F-05 | IT-S03, IT-S05 | IT-S05 ASVS V4, V13.1.2–V13.1.3, V15.1.3, V15.2.2; IT-S03 SC-5, SC-6, AC-7 | Candidate / proposed | Scenario §§3,6,7: public web/API; business-hours availability; rate limiting undefined. | Preserve availability and prevent automated abuse. | Set endpoint-specific request, concurrency, payload and authentication-failure limits; define throttling, quotas, timeouts and graceful degradation; test without production impact. | Application architect; vendor lead; service owner | T-08,T-09 | API inventory; approved limits and timeout matrix; load/abuse tests in a controlled environment; evidence of throttling and safe error responses. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R7

F-06 | IT-S01, IT-S03, IT-S05 | IT-S05 ASVS V13.1–V13.3, V12.3; IT-S03 IA-9, AC-6, SC-8, SC-13; IT-S01 PR.AA/PR.DS | Candidate / proposed | Scenario §§3–5: internal CRM integration; API credentials listed as assets; service-account integration in diagram. Credential lifecycle and permissions unknown. | Constrain service identity, privileges, data exchange and outbound destinations. | Use a dedicated non-human identity with least privilege; protect and rotate secrets; authenticate and encrypt the connection; restrict permitted destinations and data fields; define timeout/retry behavior. | CRM owner; application architect; vendor lead | T-10,T-11 | CRM service-account permissions; secret-store and rotation configuration; connection allowlist; TLS validation tests; data contract and failure-mode tests. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R8

F-07 | IT-S03, IT-S05 | IT-S05 ASVS V13.1–V13.3, V14.2.3, V12.3, V16.5.2; IT-S03 SA-9, SC-8, IA-9 | Candidate / proposed | Scenario §§3–5: email/SMS notifications through external provider; API credentials are assets. Data sent and provider controls unknown. | Prevent credential abuse, content leakage and unsafe dependency failure. | Minimize notification content; avoid sensitive case details or authentication secrets in messages; scope/rotate credentials; authenticate/encrypt integration; constrain destination and handle provider failure safely. | Service owner; privacy/data owner; vendor lead | T-12,T-13 | Approved notification templates/data map; provider configuration; secret rotation record; integration tests for TLS, failure and message content. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R9

F-08 | IT-S01, IT-S03, IT-S05 | IT-S05 ASVS V8, V6, V16.3; IT-S03 AC-2, AC-3, AC-5, AC-6, IA-2; IT-S01 PR.AA | Candidate / proposed | Scenario §§3,4,6: administrators manage configuration and user roles; administrative accountability required. Role model and approval workflow unknown. | Prevent privilege escalation and unauthorized role/configuration changes. | Define role matrix and separation of duties; restrict admin functions to designated roles; require privileged MFA; log and review role grants, revocations and configuration changes. | System owner; identity owner; designated access approver | T-14,T-15 | Approved role matrix; privileged-access configuration; test unauthorized role changes; sample audit trail for role/config changes. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R10

F-09 | IT-S03, IT-S05, IT-S06 | IT-S03 AC-17, AC-20, MA-4, MA-5, PS-6, PS-7, SA-9; IT-S05 V8, V13.2, V16.3; IT-S06 SSDF supplier practices | Candidate / proposed | Scenario §6: vendor requests operational troubleshooting access; method and duration not specified in §7. | Limit third-party access to approved scope and time; preserve accountability. | Decide whether access is necessary; if approved, use named individual accounts, MFA, time-bounded approval, least privilege, monitored sessions/actions, controlled support windows and prompt revocation; prohibit shared standing access. | Contract owner; system owner; vendor manager; security reviewer | T-16,T-17 | Approved vendor access standard/contract; named-account list; access approval and expiry records; session/activity logs; revocation test. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R11

F-10 | IT-S01, IT-S03, IT-S05 | IT-S05 ASVS V14, V11, V12; IT-S03 SC-8, SC-13, SC-28, SI-12, PT-2, PT-3, PT-7; IT-S01 PR.DS | Candidate / proposed | Scenario §4: names, contact details, case details, attachments and limited account info; database contains PII; retention undefined. | Protect customer information throughout storage, processing, transmission and retention. | Create data inventory and classification/protection decisions; minimize collection and returned fields; encrypt sensitive data in transit and at rest; control keys; define retention/deletion for cases, attachments, logs and backups. | Data owner; privacy lead (if designated); application architect | T-18,T-19 | Data inventory and classification; approved retention schedule; encryption/key configuration; field-minimization tests; deletion and backup-expiry evidence. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R12

F-11 | IT-S01, IT-S03, IT-S05 | IT-S05 ASVS V16.1–V16.5; IT-S03 AU-2, AU-3, AU-6, AU-8, AU-9, AU-11, AU-12; IT-S01 DE.CM | Candidate / proposed | Scenario §§4–5: audit logs and centralized logging/SIEM; §6: administrative accountability. Event inventory, retention and access unknown. | Make privileged and security-relevant actions attributable and investigable without leaking secrets/PII. | Define events for authentication, authorization failures, case access/change, exports, role/config changes, vendor activity and security-control failures; include actor/time/action/object/result; protect logs, synchronize time, mask secrets/PII and set retention/access. | System owner; logging/SIEM owner; security reviewer | T-20,T-21 | Logging specification and inventory; sample event records; time-sync evidence; SIEM parsing/correlation test; access and tamper-protection test; retention configuration. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R13

F-12 | IT-S01, IT-S02, IT-S03, IT-S05 | IT-S03 CP-2, CP-4, CP-9, CP-10, SC-28; IT-S05 V14.2.4; IT-S01 RC.RP; IT-S02 lifecycle verification | Candidate / proposed | Scenario §§4–6: daily backups stored separately; basic backups; recovery desired; immutability undecided. | Recover after accidental deletion or ransomware while protecting backup integrity and access. | Define backup scope, encryption, access separation, retention, immutable/offline protection decision, restore objectives and tested recovery procedure; test restoration of application and database data. | Service owner; infrastructure/backup owner; business continuity decision owner | T-22,T-23 | Backup configuration; access-control evidence; immutability decision; restore test records and reconciled case-data integrity. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R14

F-13 | IT-S03, IT-S06 | IT-S06 SSDF v1.1 PO.1–PO.5, PS.1–PS.3, PW.1–PW.9, RV.1–RV.3; v1.2 IPD additions PO.6, PS.4; IT-S03 SA-3, SA-4, SA-10, SA-11, SA-15, SA-17, SR-6 | Candidate / proposed | Scenario §2: small outsourced vendor; no dedicated AppSec team; §3/5 application and integrations. Development process and deliverables unspecified. | Ensure vendor-built software is specified, reviewed, tested and released with security evidence. | Contract for secure SDLC artifacts: architecture/data-flow diagrams, threat model updates, requirements traceability, code review, dependency inventory/SBOM, security testing, defect handling, build/release integrity and handover documentation. | Procurement/contract owner; system owner; vendor delivery lead; external AppSec reviewer | T-24,T-25 | Contractual security deliverables; approved threat model; PR/review evidence; SBOM; SAST/DAST/dependency scan reports; release provenance and acceptance record. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R15

F-14 | IT-S03, IT-S05 | IT-S05 ASVS V13, V15.2.3, V15.3.4; IT-S03 CM-2, CM-3, CM-5, CM-6, CM-7, CM-8, SC-7, SC-32 | Candidate / proposed | Scenario §5: WAF/reverse proxy and public/private tier separation. Diagram shows zones but no rules, hardening or deployment controls. | Reduce attack surface and prevent configuration drift or unintended exposure. | Approve secure configuration baselines; disable debug/test interfaces; restrict management access and service ports; document WAF/reverse-proxy behavior and trusted client-IP handling; review changes before release. | Infrastructure owner; vendor lead; change approver | T-26 | Baseline and infrastructure-as-code review; firewall/WAF rule export; external attack-surface scan; change approvals; production configuration inspection. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R16

F-15 | IT-S03, IT-S05 | IT-S05 ASVS V1, V2, V4, V15.3.1, V15.3.3, V16.5; IT-S03 SI-10, SI-11, SI-15 | Candidate / proposed | Scenario §§1,3: customer case creation, history, attachments, manager reports and APIs. Input formats and implementation unknown. | Prevent injection and unintended data exposure through unsafe processing or excessive response fields. | Require server-side validation, context-appropriate output encoding, parameterized database access, safe error handling, and response-field allowlisting; test relevant web/API paths. | Vendor lead; application architect; independent tester | T-27 | Code review evidence; automated and manual injection tests in test environment; API schema/response tests; error-response inspection. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R17

F-16 | IT-S03, IT-S05, IT-S06 | IT-S05 ASVS V15.1–V15.2; IT-S06 SSDF v1.1 PS.1, PW.4, PW.6, PW.7, RV.1–RV.3; IT-S03 RA-5, SI-2, SA-22, SR-4, SR-6 | Candidate / proposed | Scenario §2: outsourced vendor; no component inventory or remediation process stated. | Reduce exposure from vulnerable or unsupported dependencies. | Require dependency/SBOM inventory, supported versions, vulnerability monitoring, remediation timeframes, provenance and release approval for updates. | Vendor delivery lead; system owner; procurement owner | T-28 | SBOM; dependency scan report; support-status report; remediation SLA; change/release record. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R18

F-17 | IT-S03, IT-S04, IT-S05 | IT-S04 NIST SP 800-53A Rev. 5 assessment procedures mapped to selected IT-S03 controls; IT-S05 ASVS requirements | Candidate / proposed | Scenario §2: limited internal capacity; §5: multi-zone portal and external dependencies; no mature threat-modeling process. | Independently verify requirements and control operation before acceptance and after material change. | Create a risk-informed verification plan with design review, configuration examination, interviews and controlled tests; require vendor evidence and independent specialist testing for high-impact application-security areas. | Acceptance authority; independent security assessor; system owner | T-01–T-28 | Approved assessment plan; sampled configuration/code/test evidence; assessor findings; remediation retests; documented acceptance decision. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R19

F-18 | IT-S03, IT-S05 | IT-S05 ASVS V13.1.2–V13.1.3, V13.2.6, V15.2.2, V16.5.2–V16.5.3; IT-S03 SC-5, SC-6, CP-2 | Candidate / proposed | Scenario §§3,5,6: portal must remain available during business hours; external IdP, CRM, email/SMS dependencies shown. Failure behavior and service objectives unknown. | External dependency outage or resource exhaustion may prevent customer/staff workflows. | Map critical workflows to dependencies; decide which functions fail closed/open or degrade; define timeouts, bounded retries, queueing where appropriate, recovery and user messaging. | Business service owner; application architect; vendor lead | T-29 | Dependency map; timeout/retry matrix; failure-injection test in non-production; recovery and user-impact evidence. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R20

F-19 | IT-S03, IT-S05 | IT-S05 ASVS V14.1–V14.2; IT-S03 PT-2, PT-3, PT-5 (conditional), SI-12, PM-22 | Candidate / proposed | Scenario §4 identifies PII; §7 leaves case/log retention undefined. Legal jurisdiction and processing purposes are not supplied. | Ensure purpose, access, minimization, retention and disposal decisions are explicit. | Designate data owner; document purpose and minimum data; decide retention/deletion and legal review; align notifications, logs, backups and test data with approved data handling. | Business data owner; privacy/legal role to designate | T-18,T-30 | Data map; purpose/retention decision; privacy review record; deletion tests and evidence across primary stores/logs/backups. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R21

F-20 | IT-S03, IT-S05 | IT-S03 AC-2, IA-4, IA-5, IA-8, PS-4, PS-5, PS-7; IT-S05 V6, V8 | Candidate / proposed | Scenario §§3–5: distinct user classes and role management; account lifecycle process not specified. | Prevent stale, orphaned or over-privileged accounts. | Define registration verification, account recovery, staff joiner/mover/leaver, vendor expiry and periodic access review; disable/revoke promptly and test role changes. | Identity owner; HR/vendor liaison; system owner | T-31 | Lifecycle procedures; sampled provisioning/deprovisioning records; periodic access review; disabled-account tests. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R22

F-21 | IT-S01, IT-S03, IT-S05 | IT-S05 ASVS V12.1–V12.3, V13.2; IT-S03 SC-8, SC-12, SC-13, SC-23; IT-S01 PR.DS | Candidate / proposed | Scenario §5: multiple internal and external flows; protocols/certificate validation not stated. | Protect confidentiality and integrity of data in transit and authenticate service endpoints. | Specify authenticated encrypted channels for client, tier-to-tier, database and service connections; validate peer certificates; document exceptions and key/certificate lifecycle. | Infrastructure owner; application architect; vendor lead | T-10,T-12,T-18 | Connection inventory; TLS/certificate configuration; negative certificate-validation tests; network capture/configuration review. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R23

F-22 | IT-S01, IT-S03, IT-S05 | IT-S03 AU-6, IR-4, IR-5, IR-6, IR-8, SI-4; IT-S05 V16.3–V16.5; IT-S01 DE.CM, RS.MA | Candidate / proposed | Scenario §5: logs sent to central SIEM; §2: centralized logging exists but no response process is described. | Ensure logs are actionable and incidents can be detected, triaged and handled. | Assign monitoring ownership and escalation; define use cases for suspicious login, authorization failures, privilege changes, unusual exports, upload threats and dependency failures; test alerts and incident handoff. | Security responsibility owner; SIEM operator; incident decision authority | T-20,T-21,T-32 | Use-case catalog; alert test results; incident playbook; escalation/contact record; exercise findings. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R24

F-23 | IT-S03, IT-S05 | IT-S05 ASVS V8, V14.2.6, V15.3.1, V16.3.2; IT-S03 AC-3, AC-6, AU-2, AU-3 | Candidate / proposed | Scenario §3: managers view reports and reassign cases; report content/export functionality unspecified. | Prevent reports or exports from disclosing data beyond managerial need. | Define report entitlements, row/field scope, export authorization, audit events and data minimization; verify manager cannot access unrelated customer or staff records. | Product owner; data owner; application architect | T-33 | Report catalogue and role matrix; negative access tests; export audit samples; response-field inspection. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Findings:R25

F-24 | IT-S03, IT-S05 | IT-S05 ASVS V16.5.1–V16.5.4; IT-S03 SI-11, SC-24 | Candidate / proposed | Scenario §5 includes multiple dependencies; error handling is not described. | Avoid leaking internal details and avoid insecure fail-open behavior. | Define generic external error messages, detailed protected internal logs, secure fallback behavior and fail-closed authorization; verify no sensitive data or stack traces reach clients. | Vendor lead; application architect; tester | T-34 | Negative tests for exceptions and dependency outages; response inspection; logs correlated to controlled test events. | Not assigned — scenario does not establish comparative urgency |  |  |  | 

## XLSX:Open Design Questions:R1

Question ID | Missing decision / evidence | Scenario reference | Why it matters | Related Finding IDs | Decision / response | Owner | Due date | Notes

## XLSX:Open Design Questions:R2

Q-01 | What exact SSO/federation protocol and token type are used, and which populations authenticate through the IdP? | §5 | Determines whether ASVS V9/V10 protocol-specific checks apply and how issuer, audience, MFA and token replay are validated. | F-02,F-03 |  |  |  | 

## XLSX:Open Design Questions:R3

Q-02 | What is the customer/agent/manager/admin role and object-ownership model, including case assignment and report scope? | §§3,6 | Required to define authorization rules and test cross-account/assignment boundaries. | F-01,F-08,F-23 |  |  |  | 

## XLSX:Open Design Questions:R4

Q-03 | What are the idle/absolute session limits, logout behavior and reauthentication triggers? | §7 | Session timeout is explicitly undecided; affects token/session exposure. | F-03 |  |  |  | 

## XLSX:Open Design Questions:R5

Q-04 | What file types, size limits, storage location, scanning/quarantine and serving behavior are intended? | §§3,7 | Malware scanning is undefined; upload processing and downstream exposure cannot be assessed precisely. | F-04 |  |  |  | 

## XLSX:Open Design Questions:R6

Q-05 | What API endpoints and resource-consumption limits are needed for normal and abusive traffic? | §§3,6–7 | Rate limiting is undefined and availability during business hours is a constraint. | F-05 |  |  |  | 

## XLSX:Open Design Questions:R7

Q-06 | What data is sent to CRM and email/SMS, with what scopes, permissions, protocols and credential lifecycle? | §§3–5 | Determines least privilege, data minimization, service authentication and external disclosure exposure. | F-06,F-07,F-21 |  |  |  | 

## XLSX:Open Design Questions:R8

Q-07 | What vendor access path, named identities, approvals, time window, monitoring and revocation method are proposed? | §§6–7 | Vendor operational access is requested but method/duration are unspecified. | F-09,F-20 |  |  |  | 

## XLSX:Open Design Questions:R9

Q-08 | What data classification, purpose, retention and deletion schedule applies to case data, attachments, logs and backups? | §§4,7 | Retention is explicitly undecided; data purpose/legal basis and disposal obligations are not supplied. | F-10,F-19 |  |  |  | 

## XLSX:Open Design Questions:R10

Q-09 | Are backups immutable or otherwise protected from alteration/deletion by production administrators, and what restore objectives apply? | §§4,6–7 | Separate daily backups exist, but immutability and tested recovery are unresolved. | F-12 |  |  |  | 

## XLSX:Open Design Questions:R11

Q-10 | What are the network rules, ports, protocols, service identities and allowed outbound destinations across each trust boundary? | §5 and diagram | Zone separation alone does not establish enforced segmentation or authenticated service paths. | F-06,F-07,F-14,F-21 |  |  |  | 

## XLSX:Open Design Questions:R12

Q-11 | What is the hosting/deployment model, production change process, source/build pipeline and dependency inventory? | §§2,5 | Needed to tailor SSDF, supplier, configuration, vulnerability and release-integrity practices. | F-13,F-14,F-16 |  |  |  | 

## XLSX:Open Design Questions:R13

Q-12 | Which application/security events are collected, retained, protected, alerted on and assigned to an operator? | §§2,4–5,7 | Central logging exists but event coverage, retention, access and response ownership are unknown. | F-11,F-22 |  |  |  | 

## XLSX:Open Design Questions:R14

Q-13 | What are the portal's critical workflows and acceptable dependency failure behavior during business hours? | §§3,6 | Determines resilience design for IdP, CRM and notification provider failures. | F-05,F-18 |  |  |  | 

## XLSX:Open Design Questions:R15

Q-14 | Who has authority to accept residual security risk and approve production release, and who independently verifies vendor evidence? | §2 and organizational assumptions | Accountability and limited internal security capacity require explicit decision and verification roles. | F-17 |  |  |  | 

## XLSX:53 Candidate Controls:R1

Control ID | Control name (5.2.0 workbook) | Applicability status | Scenario evidence | Scenario-specific rationale / uncertainty | Related findings

## XLSX:53 Candidate Controls:R2

AC-02 | Account Management | Applicable / conditional | Scenario §§3,5–7: customer/staff/admin/vendor identities and roles; administrative role management; vendor access requested. | Access enforcement, least privilege and account/session restrictions apply. Remote/external-system items are conditional on the final vendor and integration access paths. | F-01,F-02,F-03,F-08,F-09,F-20,F-23

## XLSX:53 Candidate Controls:R3

AC-03 | Access Enforcement | Applicable / conditional | Scenario §§3,5–7: customer/staff/admin/vendor identities and roles; administrative role management; vendor access requested. | Access enforcement, least privilege and account/session restrictions apply. Remote/external-system items are conditional on the final vendor and integration access paths. | F-01,F-02,F-03,F-08,F-09,F-20,F-23

## XLSX:53 Candidate Controls:R4

AC-04 | Information Flow Enforcement | Applicable / conditional | Scenario §§3,5–7: customer/staff/admin/vendor identities and roles; administrative role management; vendor access requested. | Access enforcement, least privilege and account/session restrictions apply. Remote/external-system items are conditional on the final vendor and integration access paths. | F-01,F-02,F-03,F-08,F-09,F-20,F-23

## XLSX:53 Candidate Controls:R5

AC-05 | Separation Of Duties | Applicable / conditional | Scenario §§3,5–7: customer/staff/admin/vendor identities and roles; administrative role management; vendor access requested. | Access enforcement, least privilege and account/session restrictions apply. Remote/external-system items are conditional on the final vendor and integration access paths. | F-01,F-02,F-03,F-08,F-09,F-20,F-23

## XLSX:53 Candidate Controls:R6

AC-06 | Least Privilege | Applicable / conditional | Scenario §§3,5–7: customer/staff/admin/vendor identities and roles; administrative role management; vendor access requested. | Access enforcement, least privilege and account/session restrictions apply. Remote/external-system items are conditional on the final vendor and integration access paths. | F-01,F-02,F-03,F-08,F-09,F-20,F-23

## XLSX:53 Candidate Controls:R7

AC-07 | Unsuccessful Logon Attempts | Applicable / conditional | Scenario §§3,5–7: customer/staff/admin/vendor identities and roles; administrative role management; vendor access requested. | Access enforcement, least privilege and account/session restrictions apply. Remote/external-system items are conditional on the final vendor and integration access paths. | F-01,F-02,F-03,F-08,F-09,F-20,F-23

## XLSX:53 Candidate Controls:R8

AC-10 | Concurrent Session Control | Applicable / conditional | Scenario §§3,5–7: customer/staff/admin/vendor identities and roles; administrative role management; vendor access requested. | Access enforcement, least privilege and account/session restrictions apply. Remote/external-system items are conditional on the final vendor and integration access paths. | F-01,F-02,F-03,F-08,F-09,F-20,F-23

## XLSX:53 Candidate Controls:R9

AC-12 | Session Termination | Applicable / conditional | Scenario §§3,5–7: customer/staff/admin/vendor identities and roles; administrative role management; vendor access requested. | Access enforcement, least privilege and account/session restrictions apply. Remote/external-system items are conditional on the final vendor and integration access paths. | F-01,F-02,F-03,F-08,F-09,F-20,F-23

## XLSX:53 Candidate Controls:R10

AC-17 | Remote Access | Conditional | Scenario §§3,5–7: customer/staff/admin/vendor identities and roles; administrative role management; vendor access requested. | Access enforcement, least privilege and account/session restrictions apply. Remote/external-system items are conditional on the final vendor and integration access paths. | F-01,F-02,F-03,F-08,F-09,F-20,F-23

## XLSX:53 Candidate Controls:R11

AC-20 | Use Of External Systems | Conditional | Scenario §§3,5–7: customer/staff/admin/vendor identities and roles; administrative role management; vendor access requested. | Access enforcement, least privilege and account/session restrictions apply. Remote/external-system items are conditional on the final vendor and integration access paths. | F-01,F-02,F-03,F-08,F-09,F-20,F-23

## XLSX:53 Candidate Controls:R12

AC-24 | Access Control Decisions | Applicable / conditional | Scenario §§3,5–7: customer/staff/admin/vendor identities and roles; administrative role management; vendor access requested. | Access enforcement, least privilege and account/session restrictions apply. Remote/external-system items are conditional on the final vendor and integration access paths. | F-01,F-02,F-03,F-08,F-09,F-20,F-23

## XLSX:53 Candidate Controls:R13

AU-02 | Event Logging | Applicable | Scenario §§4–5: audit logs and central SIEM; §6 administrative accountability; retention unknown. | Event generation, content, review, timestamps, protection, retention and log availability are needed. AU-10 is conditional on the organization's evidentiary/non-repudiation needs. | F-11,F-22

## XLSX:53 Candidate Controls:R14

AU-03 | Content Of Audit Records | Applicable | Scenario §§4–5: audit logs and central SIEM; §6 administrative accountability; retention unknown. | Event generation, content, review, timestamps, protection, retention and log availability are needed. AU-10 is conditional on the organization's evidentiary/non-repudiation needs. | F-11,F-22

## XLSX:53 Candidate Controls:R15

AU-04 | Audit Log Storage Capacity | Applicable | Scenario §§4–5: audit logs and central SIEM; §6 administrative accountability; retention unknown. | Event generation, content, review, timestamps, protection, retention and log availability are needed. AU-10 is conditional on the organization's evidentiary/non-repudiation needs. | F-11,F-22

## XLSX:53 Candidate Controls:R16

AU-05 | Response To Audit Logging Process Failures | Applicable | Scenario §§4–5: audit logs and central SIEM; §6 administrative accountability; retention unknown. | Event generation, content, review, timestamps, protection, retention and log availability are needed. AU-10 is conditional on the organization's evidentiary/non-repudiation needs. | F-11,F-22

## XLSX:53 Candidate Controls:R17

AU-06 | Audit Record Review, Analysis, And Reporting | Applicable | Scenario §§4–5: audit logs and central SIEM; §6 administrative accountability; retention unknown. | Event generation, content, review, timestamps, protection, retention and log availability are needed. AU-10 is conditional on the organization's evidentiary/non-repudiation needs. | F-11,F-22

## XLSX:53 Candidate Controls:R18

AU-08 | Time Stamps | Applicable | Scenario §§4–5: audit logs and central SIEM; §6 administrative accountability; retention unknown. | Event generation, content, review, timestamps, protection, retention and log availability are needed. AU-10 is conditional on the organization's evidentiary/non-repudiation needs. | F-11,F-22

## XLSX:53 Candidate Controls:R19

AU-09 | Protection Of Audit Information | Applicable | Scenario §§4–5: audit logs and central SIEM; §6 administrative accountability; retention unknown. | Event generation, content, review, timestamps, protection, retention and log availability are needed. AU-10 is conditional on the organization's evidentiary/non-repudiation needs. | F-11,F-22

## XLSX:53 Candidate Controls:R20

AU-10 | Non-Repudiation | Conditional | Scenario §§4–5: audit logs and central SIEM; §6 administrative accountability; retention unknown. | Event generation, content, review, timestamps, protection, retention and log availability are needed. AU-10 is conditional on the organization's evidentiary/non-repudiation needs. | F-11,F-22

## XLSX:53 Candidate Controls:R21

AU-11 | Audit Record Retention | Applicable | Scenario §§4–5: audit logs and central SIEM; §6 administrative accountability; retention unknown. | Event generation, content, review, timestamps, protection, retention and log availability are needed. AU-10 is conditional on the organization's evidentiary/non-repudiation needs. | F-11,F-22

## XLSX:53 Candidate Controls:R22

AU-12 | Audit Record Generation | Applicable | Scenario §§4–5: audit logs and central SIEM; §6 administrative accountability; retention unknown. | Event generation, content, review, timestamps, protection, retention and log availability are needed. AU-10 is conditional on the organization's evidentiary/non-repudiation needs. | F-11,F-22

## XLSX:53 Candidate Controls:R23

CA-02 | Control Assessments | Applicable / conditional | Scenario §2: limited internal security capacity and outsourced vendor; §5 multi-tier architecture. | Independent control assessment and continuous monitoring fit pre-release/operational assurance. Penetration testing is to be performed in controlled environments; internal/external connection assessment depends on final topology. | F-17,F-22

## XLSX:53 Candidate Controls:R24

CA-03 | Information Exchange | Applicable / conditional | Scenario §2: limited internal security capacity and outsourced vendor; §5 multi-tier architecture. | Independent control assessment and continuous monitoring fit pre-release/operational assurance. Penetration testing is to be performed in controlled environments; internal/external connection assessment depends on final topology. | F-17,F-22

## XLSX:53 Candidate Controls:R25

CA-07 | Continuous Monitoring | Applicable / conditional | Scenario §2: limited internal security capacity and outsourced vendor; §5 multi-tier architecture. | Independent control assessment and continuous monitoring fit pre-release/operational assurance. Penetration testing is to be performed in controlled environments; internal/external connection assessment depends on final topology. | F-17,F-22

## XLSX:53 Candidate Controls:R26

CA-08 | Penetration Testing | Conditional | Scenario §2: limited internal security capacity and outsourced vendor; §5 multi-tier architecture. | Independent control assessment and continuous monitoring fit pre-release/operational assurance. Penetration testing is to be performed in controlled environments; internal/external connection assessment depends on final topology. | F-17,F-22

## XLSX:53 Candidate Controls:R27

CA-09 | Internal System Connections | Applicable / conditional | Scenario §2: limited internal security capacity and outsourced vendor; §5 multi-tier architecture. | Independent control assessment and continuous monitoring fit pre-release/operational assurance. Penetration testing is to be performed in controlled environments; internal/external connection assessment depends on final topology. | F-17,F-22

## XLSX:53 Candidate Controls:R28

CM-02 | Baseline Configuration | Applicable | Scenario §5: WAF/reverse proxy, public and private tiers, application services, database and configuration; deployment details unknown. | Configuration baselines, change control, access restriction, hardening and component inventory are needed to preserve intended separation and secure deployment. | F-13,F-14,F-16

## XLSX:53 Candidate Controls:R29

CM-03 | Configuration Change Control | Applicable | Scenario §5: WAF/reverse proxy, public and private tiers, application services, database and configuration; deployment details unknown. | Configuration baselines, change control, access restriction, hardening and component inventory are needed to preserve intended separation and secure deployment. | F-13,F-14,F-16

## XLSX:53 Candidate Controls:R30

CM-05 | Access Restrictions For Change | Applicable | Scenario §5: WAF/reverse proxy, public and private tiers, application services, database and configuration; deployment details unknown. | Configuration baselines, change control, access restriction, hardening and component inventory are needed to preserve intended separation and secure deployment. | F-13,F-14,F-16

## XLSX:53 Candidate Controls:R31

CM-06 | Configuration Settings | Applicable | Scenario §5: WAF/reverse proxy, public and private tiers, application services, database and configuration; deployment details unknown. | Configuration baselines, change control, access restriction, hardening and component inventory are needed to preserve intended separation and secure deployment. | F-13,F-14,F-16

## XLSX:53 Candidate Controls:R32

CM-07 | Least Functionality | Applicable | Scenario §5: WAF/reverse proxy, public and private tiers, application services, database and configuration; deployment details unknown. | Configuration baselines, change control, access restriction, hardening and component inventory are needed to preserve intended separation and secure deployment. | F-13,F-14,F-16

## XLSX:53 Candidate Controls:R33

CM-08 | System Component Inventory | Applicable | Scenario §5: WAF/reverse proxy, public and private tiers, application services, database and configuration; deployment details unknown. | Configuration baselines, change control, access restriction, hardening and component inventory are needed to preserve intended separation and secure deployment. | F-13,F-14,F-16

## XLSX:53 Candidate Controls:R34

CM-09 | Configuration Management Plan | Applicable | Scenario §5: WAF/reverse proxy, public and private tiers, application services, database and configuration; deployment details unknown. | Configuration baselines, change control, access restriction, hardening and component inventory are needed to preserve intended separation and secure deployment. | F-13,F-14,F-16

## XLSX:53 Candidate Controls:R35

CP-02 | Contingency Plan | Applicable | Scenario §§4,6–7: daily separate backups; recovery after accidental deletion/ransomware; immutability undecided. | Contingency planning, backup, restore testing and recovery/reconstitution directly address stated recovery need. Alternate sites are not assumed. | F-12,F-18

## XLSX:53 Candidate Controls:R36

CP-04 | Contingency Plan Testing | Applicable | Scenario §§4,6–7: daily separate backups; recovery after accidental deletion/ransomware; immutability undecided. | Contingency planning, backup, restore testing and recovery/reconstitution directly address stated recovery need. Alternate sites are not assumed. | F-12,F-18

## XLSX:53 Candidate Controls:R37

CP-09 | System Backup | Applicable | Scenario §§4,6–7: daily separate backups; recovery after accidental deletion/ransomware; immutability undecided. | Contingency planning, backup, restore testing and recovery/reconstitution directly address stated recovery need. Alternate sites are not assumed. | F-12,F-18

## XLSX:53 Candidate Controls:R38

CP-10 | System Recovery And Reconstitution | Applicable | Scenario §§4,6–7: daily separate backups; recovery after accidental deletion/ransomware; immutability undecided. | Contingency planning, backup, restore testing and recovery/reconstitution directly address stated recovery need. Alternate sites are not assumed. | F-12,F-18

## XLSX:53 Candidate Controls:R39

IA-02 | Identification And Authentication (Organizational Users) | Applicable / conditional | Scenario §5: external IdP with SSO/MFA; §6 privileged MFA desired; API credentials listed in §4. | Identity proofing/authentication, authenticators, service identity and reauthentication apply. Organizational/non-organizational identity and IdP-specific controls depend on population/protocol. | F-02,F-03,F-06,F-07,F-20

## XLSX:53 Candidate Controls:R40

IA-04 | Identifier Management | Applicable / conditional | Scenario §5: external IdP with SSO/MFA; §6 privileged MFA desired; API credentials listed in §4. | Identity proofing/authentication, authenticators, service identity and reauthentication apply. Organizational/non-organizational identity and IdP-specific controls depend on population/protocol. | F-02,F-03,F-06,F-07,F-20

## XLSX:53 Candidate Controls:R41

IA-05 | Authenticator Management | Applicable / conditional | Scenario §5: external IdP with SSO/MFA; §6 privileged MFA desired; API credentials listed in §4. | Identity proofing/authentication, authenticators, service identity and reauthentication apply. Organizational/non-organizational identity and IdP-specific controls depend on population/protocol. | F-02,F-03,F-06,F-07,F-20

## XLSX:53 Candidate Controls:R42

IA-08 | Identification And Authentication (Non-Organizational Users) | Applicable / conditional | Scenario §5: external IdP with SSO/MFA; §6 privileged MFA desired; API credentials listed in §4. | Identity proofing/authentication, authenticators, service identity and reauthentication apply. Organizational/non-organizational identity and IdP-specific controls depend on population/protocol. | F-02,F-03,F-06,F-07,F-20

## XLSX:53 Candidate Controls:R43

IA-09 | Service Identification And Authentication | Applicable / conditional | Scenario §5: external IdP with SSO/MFA; §6 privileged MFA desired; API credentials listed in §4. | Identity proofing/authentication, authenticators, service identity and reauthentication apply. Organizational/non-organizational identity and IdP-specific controls depend on population/protocol. | F-02,F-03,F-06,F-07,F-20

## XLSX:53 Candidate Controls:R44

IA-11 | Re-Authentication | Applicable / conditional | Scenario §5: external IdP with SSO/MFA; §6 privileged MFA desired; API credentials listed in §4. | Identity proofing/authentication, authenticators, service identity and reauthentication apply. Organizational/non-organizational identity and IdP-specific controls depend on population/protocol. | F-02,F-03,F-06,F-07,F-20

## XLSX:53 Candidate Controls:R45

IA-13 | Identity Providers And Authorization Servers | Applicable / conditional | Scenario §5: external IdP with SSO/MFA; §6 privileged MFA desired; API credentials listed in §4. | Identity proofing/authentication, authenticators, service identity and reauthentication apply. Organizational/non-organizational identity and IdP-specific controls depend on population/protocol. | F-02,F-03,F-06,F-07,F-20

## XLSX:53 Candidate Controls:R46

IR-04 | Incident Handling | Applicable | Scenario §§2,5: centralized SIEM exists; no response process or assigned response owner is stated. | Incident handling, monitoring, reporting and response planning are needed to make security events actionable; the scenario does not establish current capability. | F-22

## XLSX:53 Candidate Controls:R47

IR-05 | Incident Monitoring | Applicable | Scenario §§2,5: centralized SIEM exists; no response process or assigned response owner is stated. | Incident handling, monitoring, reporting and response planning are needed to make security events actionable; the scenario does not establish current capability. | F-22

## XLSX:53 Candidate Controls:R48

IR-06 | Incident Reporting | Applicable | Scenario §§2,5: centralized SIEM exists; no response process or assigned response owner is stated. | Incident handling, monitoring, reporting and response planning are needed to make security events actionable; the scenario does not establish current capability. | F-22

## XLSX:53 Candidate Controls:R49

IR-08 | Incident Response Plan | Applicable | Scenario §§2,5: centralized SIEM exists; no response process or assigned response owner is stated. | Incident handling, monitoring, reporting and response planning are needed to make security events actionable; the scenario does not establish current capability. | F-22

## XLSX:53 Candidate Controls:R50

MA-02 | Controlled Maintenance | Conditional | Scenario §6: vendor requests operational troubleshooting access; exact access method is unknown. | Maintenance and nonlocal maintenance/personnel controls apply if vendor troubleshooting constitutes maintenance or remote support. | F-09

## XLSX:53 Candidate Controls:R51

MA-04 | Nonlocal Maintenance | Conditional | Scenario §6: vendor requests operational troubleshooting access; exact access method is unknown. | Maintenance and nonlocal maintenance/personnel controls apply if vendor troubleshooting constitutes maintenance or remote support. | F-09

## XLSX:53 Candidate Controls:R52

MA-05 | Maintenance Personnel | Conditional | Scenario §6: vendor requests operational troubleshooting access; exact access method is unknown. | Maintenance and nonlocal maintenance/personnel controls apply if vendor troubleshooting constitutes maintenance or remote support. | F-09

## XLSX:53 Candidate Controls:R53

MP-04 | Media Storage | Conditional | Scenario §§4–5: backups stored separately; physical/media transport and disposal details absent. | Media storage, transport and sanitization apply if backup or exported data is written to removable/physical media; do not assume this is the architecture. | F-10,F-12

## XLSX:53 Candidate Controls:R54

MP-05 | Media Transport | Conditional | Scenario §§4–5: backups stored separately; physical/media transport and disposal details absent. | Media storage, transport and sanitization apply if backup or exported data is written to removable/physical media; do not assume this is the architecture. | F-10,F-12

## XLSX:53 Candidate Controls:R55

MP-06 | Media Sanitization | Conditional | Scenario §§4–5: backups stored separately; physical/media transport and disposal details absent. | Media storage, transport and sanitization apply if backup or exported data is written to removable/physical media; do not assume this is the architecture. | F-10,F-12

## XLSX:53 Candidate Controls:R56

PL-02 | System Security And Privacy Plans | Applicable | Scenario §2: no mature threat-modeling process; §5 architecture diagram and unresolved design decisions. | A system security plan and security architecture record support design traceability and lifecycle review; document scope and decisions proportionately. | F-13,F-17

## XLSX:53 Candidate Controls:R57

PL-08 | Security And Privacy Architectures | Applicable | Scenario §2: no mature threat-modeling process; §5 architecture diagram and unresolved design decisions. | A system security plan and security architecture record support design traceability and lifecycle review; document scope and decisions proportionately. | F-13,F-17

## XLSX:53 Candidate Controls:R58

PM-09 | Risk Management Strategy | Applicable / conditional | Scenario §2: 150–300 employees, no dedicated AppSec team, part-time security responsibility, outsourced vendor. | Risk management, roles/resources, supplier risk and continuous-monitoring strategy require organizational designation. Enterprise-wide program requirements are conditional on organization policy/scope. | F-13,F-17,F-22

## XLSX:53 Candidate Controls:R59

PM-11 | Mission And Business Process Definition | Applicable / conditional | Scenario §2: 150–300 employees, no dedicated AppSec team, part-time security responsibility, outsourced vendor. | Risk management, roles/resources, supplier risk and continuous-monitoring strategy require organizational designation. Enterprise-wide program requirements are conditional on organization policy/scope. | F-13,F-17,F-22

## XLSX:53 Candidate Controls:R60

PM-13 | Security And Privacy Workforce | Applicable / conditional | Scenario §2: 150–300 employees, no dedicated AppSec team, part-time security responsibility, outsourced vendor. | Risk management, roles/resources, supplier risk and continuous-monitoring strategy require organizational designation. Enterprise-wide program requirements are conditional on organization policy/scope. | F-13,F-17,F-22

## XLSX:53 Candidate Controls:R61

PM-30 | Supply Chain Risk Management Strategy | Applicable / conditional | Scenario §2: 150–300 employees, no dedicated AppSec team, part-time security responsibility, outsourced vendor. | Risk management, roles/resources, supplier risk and continuous-monitoring strategy require organizational designation. Enterprise-wide program requirements are conditional on organization policy/scope. | F-13,F-17,F-22

## XLSX:53 Candidate Controls:R62

PM-31 | Continuous Monitoring Strategy | Applicable / conditional | Scenario §2: 150–300 employees, no dedicated AppSec team, part-time security responsibility, outsourced vendor. | Risk management, roles/resources, supplier risk and continuous-monitoring strategy require organizational designation. Enterprise-wide program requirements are conditional on organization policy/scope. | F-13,F-17,F-22

## XLSX:53 Candidate Controls:R63

PS-03 | Personnel Screening | Conditional | Scenario §2 and §6: outsourced vendor and requested operational access; personnel lifecycle details absent. | Personnel screening, termination/transfer and access agreements are conditional on the organization's workforce/vendor arrangements and contractual controls. | F-09,F-20

## XLSX:53 Candidate Controls:R64

PS-04 | Personnel Termination | Conditional | Scenario §2 and §6: outsourced vendor and requested operational access; personnel lifecycle details absent. | Personnel screening, termination/transfer and access agreements are conditional on the organization's workforce/vendor arrangements and contractual controls. | F-09,F-20

## XLSX:53 Candidate Controls:R65

PS-05 | Personnel Transfer | Conditional | Scenario §2 and §6: outsourced vendor and requested operational access; personnel lifecycle details absent. | Personnel screening, termination/transfer and access agreements are conditional on the organization's workforce/vendor arrangements and contractual controls. | F-09,F-20

## XLSX:53 Candidate Controls:R66

PS-06 | Access Agreements | Conditional | Scenario §2 and §6: outsourced vendor and requested operational access; personnel lifecycle details absent. | Personnel screening, termination/transfer and access agreements are conditional on the organization's workforce/vendor arrangements and contractual controls. | F-09,F-20

## XLSX:53 Candidate Controls:R67

PS-07 | External Personnel Security | Conditional | Scenario §2 and §6: outsourced vendor and requested operational access; personnel lifecycle details absent. | Personnel screening, termination/transfer and access agreements are conditional on the organization's workforce/vendor arrangements and contractual controls. | F-09,F-20

## XLSX:53 Candidate Controls:R68

PT-02 | Authority To Process Personally Identifiable Information | Conditional | Scenario §4: customer PII; data purpose, consent/notice and jurisdiction are not provided. | PII processing authority, purpose and notice controls may apply, but legal basis/notice duties cannot be inferred from this packet. Data categories and purpose need owner/legal review. | F-10,F-19

## XLSX:53 Candidate Controls:R69

PT-03 | Personally Identifiable Information Processing Purposes | Conditional | Scenario §4: customer PII; data purpose, consent/notice and jurisdiction are not provided. | PII processing authority, purpose and notice controls may apply, but legal basis/notice duties cannot be inferred from this packet. Data categories and purpose need owner/legal review. | F-10,F-19

## XLSX:53 Candidate Controls:R70

PT-05 | Privacy Notice | Conditional | Scenario §4: customer PII; data purpose, consent/notice and jurisdiction are not provided. | PII processing authority, purpose and notice controls may apply, but legal basis/notice duties cannot be inferred from this packet. Data categories and purpose need owner/legal review. | F-10,F-19

## XLSX:53 Candidate Controls:R71

PT-07 | Specific Categories Of Personally Identifiable Information | Conditional | Scenario §4: customer PII; data purpose, consent/notice and jurisdiction are not provided. | PII processing authority, purpose and notice controls may apply, but legal basis/notice duties cannot be inferred from this packet. Data categories and purpose need owner/legal review. | F-10,F-19

## XLSX:53 Candidate Controls:R72

RA-03 | Risk Assessment | Applicable | Scenario §2: no mature threat-modeling process; §5 complex portal/integrations; vulnerability process not described. | Risk assessment, vulnerability monitoring and risk response support design and supplier review. Scanning cadence and acceptance criteria need organizational decisions. | F-13,F-16,F-17

## XLSX:53 Candidate Controls:R73

RA-05 | Vulnerability Monitoring And Scanning | Applicable | Scenario §2: no mature threat-modeling process; §5 complex portal/integrations; vulnerability process not described. | Risk assessment, vulnerability monitoring and risk response support design and supplier review. Scanning cadence and acceptance criteria need organizational decisions. | F-13,F-16,F-17

## XLSX:53 Candidate Controls:R74

RA-07 | Risk Response | Applicable | Scenario §2: no mature threat-modeling process; §5 complex portal/integrations; vulnerability process not described. | Risk assessment, vulnerability monitoring and risk response support design and supplier review. Scanning cadence and acceptance criteria need organizational decisions. | F-13,F-16,F-17

## XLSX:53 Candidate Controls:R75

SA-03 | System Development Life Cycle | Applicable | Scenario §2: small outsourced vendor; §5 portal and integrations; §7 design decisions unresolved. | SDLC, acquisition, engineering principles, external services, developer configuration/testing, architecture/design and unsupported components directly relate to vendor-built software. | F-13,F-14,F-16,F-17

## XLSX:53 Candidate Controls:R76

SA-04 | Acquisition Process | Applicable | Scenario §2: small outsourced vendor; §5 portal and integrations; §7 design decisions unresolved. | SDLC, acquisition, engineering principles, external services, developer configuration/testing, architecture/design and unsupported components directly relate to vendor-built software. | F-13,F-14,F-16,F-17

## XLSX:53 Candidate Controls:R77

SA-05 | System Documentation | Applicable | Scenario §2: small outsourced vendor; §5 portal and integrations; §7 design decisions unresolved. | SDLC, acquisition, engineering principles, external services, developer configuration/testing, architecture/design and unsupported components directly relate to vendor-built software. | F-13,F-14,F-16,F-17

## XLSX:53 Candidate Controls:R78

SA-08 | Security And Privacy Engineering Principles | Applicable | Scenario §2: small outsourced vendor; §5 portal and integrations; §7 design decisions unresolved. | SDLC, acquisition, engineering principles, external services, developer configuration/testing, architecture/design and unsupported components directly relate to vendor-built software. | F-13,F-14,F-16,F-17

## XLSX:53 Candidate Controls:R79

SA-09 | External System Services | Applicable | Scenario §2: small outsourced vendor; §5 portal and integrations; §7 design decisions unresolved. | SDLC, acquisition, engineering principles, external services, developer configuration/testing, architecture/design and unsupported components directly relate to vendor-built software. | F-13,F-14,F-16,F-17

## XLSX:53 Candidate Controls:R80

SA-10 | Developer Configuration Management | Applicable | Scenario §2: small outsourced vendor; §5 portal and integrations; §7 design decisions unresolved. | SDLC, acquisition, engineering principles, external services, developer configuration/testing, architecture/design and unsupported components directly relate to vendor-built software. | F-13,F-14,F-16,F-17

## XLSX:53 Candidate Controls:R81

SA-11 | Developer Testing And Evaluation | Applicable | Scenario §2: small outsourced vendor; §5 portal and integrations; §7 design decisions unresolved. | SDLC, acquisition, engineering principles, external services, developer configuration/testing, architecture/design and unsupported components directly relate to vendor-built software. | F-13,F-14,F-16,F-17

## XLSX:53 Candidate Controls:R82

SA-12 | Supply Chain Protection | Applicable | Scenario §2: small outsourced vendor; §5 portal and integrations; §7 design decisions unresolved. | SDLC, acquisition, engineering principles, external services, developer configuration/testing, architecture/design and unsupported components directly relate to vendor-built software. | F-13,F-14,F-16,F-17

## XLSX:53 Candidate Controls:R83

SA-15 | Development Process, Standards, And Tools | Applicable | Scenario §2: small outsourced vendor; §5 portal and integrations; §7 design decisions unresolved. | SDLC, acquisition, engineering principles, external services, developer configuration/testing, architecture/design and unsupported components directly relate to vendor-built software. | F-13,F-14,F-16,F-17

## XLSX:53 Candidate Controls:R84

SA-17 | Developer Security And Privacy Architecture And Design | Applicable | Scenario §2: small outsourced vendor; §5 portal and integrations; §7 design decisions unresolved. | SDLC, acquisition, engineering principles, external services, developer configuration/testing, architecture/design and unsupported components directly relate to vendor-built software. | F-13,F-14,F-16,F-17

## XLSX:53 Candidate Controls:R85

SA-22 | Unsupported System Components | Conditional | Scenario §2: small outsourced vendor; §5 portal and integrations; §7 design decisions unresolved. | SDLC, acquisition, engineering principles, external services, developer configuration/testing, architecture/design and unsupported components directly relate to vendor-built software. | F-13,F-14,F-16,F-17

## XLSX:53 Candidate Controls:R86

SA-24 | Design For Cyber Resiliency  | Applicable | Scenario §2: small outsourced vendor; §5 portal and integrations; §7 design decisions unresolved. | SDLC, acquisition, engineering principles, external services, developer configuration/testing, architecture/design and unsupported components directly relate to vendor-built software. | F-13,F-14,F-16,F-17

## XLSX:53 Candidate Controls:R87

SC-05 | Denial-Of-Service Protection | Applicable / conditional | Scenario §5 and diagram: internet edge, DMZ, public/private tiers, database, IdP, CRM, SIEM, external provider and backups. | Boundary protection, communications confidentiality/integrity, crypto, session authenticity, at-rest protection, partitioning and service isolation apply. Some controls depend on selected hosting/network architecture. | F-06,F-07,F-10,F-12,F-14,F-18,F-21

## XLSX:53 Candidate Controls:R88

SC-06 | Resource Availability | Applicable / conditional | Scenario §5 and diagram: internet edge, DMZ, public/private tiers, database, IdP, CRM, SIEM, external provider and backups. | Boundary protection, communications confidentiality/integrity, crypto, session authenticity, at-rest protection, partitioning and service isolation apply. Some controls depend on selected hosting/network architecture. | F-06,F-07,F-10,F-12,F-14,F-18,F-21

## XLSX:53 Candidate Controls:R89

SC-07 | Boundary Protection | Applicable / conditional | Scenario §5 and diagram: internet edge, DMZ, public/private tiers, database, IdP, CRM, SIEM, external provider and backups. | Boundary protection, communications confidentiality/integrity, crypto, session authenticity, at-rest protection, partitioning and service isolation apply. Some controls depend on selected hosting/network architecture. | F-06,F-07,F-10,F-12,F-14,F-18,F-21

## XLSX:53 Candidate Controls:R90

SC-08 | Transmission Confidentiality And Integrity | Applicable / conditional | Scenario §5 and diagram: internet edge, DMZ, public/private tiers, database, IdP, CRM, SIEM, external provider and backups. | Boundary protection, communications confidentiality/integrity, crypto, session authenticity, at-rest protection, partitioning and service isolation apply. Some controls depend on selected hosting/network architecture. | F-06,F-07,F-10,F-12,F-14,F-18,F-21

## XLSX:53 Candidate Controls:R91

SC-12 | Cryptographic Key Establishment And Management | Applicable / conditional | Scenario §5 and diagram: internet edge, DMZ, public/private tiers, database, IdP, CRM, SIEM, external provider and backups. | Boundary protection, communications confidentiality/integrity, crypto, session authenticity, at-rest protection, partitioning and service isolation apply. Some controls depend on selected hosting/network architecture. | F-06,F-07,F-10,F-12,F-14,F-18,F-21

## XLSX:53 Candidate Controls:R92

SC-13 | Cryptographic Protection | Applicable / conditional | Scenario §5 and diagram: internet edge, DMZ, public/private tiers, database, IdP, CRM, SIEM, external provider and backups. | Boundary protection, communications confidentiality/integrity, crypto, session authenticity, at-rest protection, partitioning and service isolation apply. Some controls depend on selected hosting/network architecture. | F-06,F-07,F-10,F-12,F-14,F-18,F-21

## XLSX:53 Candidate Controls:R93

SC-23 | Session Authenticity | Applicable / conditional | Scenario §5 and diagram: internet edge, DMZ, public/private tiers, database, IdP, CRM, SIEM, external provider and backups. | Boundary protection, communications confidentiality/integrity, crypto, session authenticity, at-rest protection, partitioning and service isolation apply. Some controls depend on selected hosting/network architecture. | F-06,F-07,F-10,F-12,F-14,F-18,F-21

## XLSX:53 Candidate Controls:R94

SC-28 | Protection Of Information At Rest | Applicable / conditional | Scenario §5 and diagram: internet edge, DMZ, public/private tiers, database, IdP, CRM, SIEM, external provider and backups. | Boundary protection, communications confidentiality/integrity, crypto, session authenticity, at-rest protection, partitioning and service isolation apply. Some controls depend on selected hosting/network architecture. | F-06,F-07,F-10,F-12,F-14,F-18,F-21

## XLSX:53 Candidate Controls:R95

SC-32 | System Partitioning | Applicable / conditional | Scenario §5 and diagram: internet edge, DMZ, public/private tiers, database, IdP, CRM, SIEM, external provider and backups. | Boundary protection, communications confidentiality/integrity, crypto, session authenticity, at-rest protection, partitioning and service isolation apply. Some controls depend on selected hosting/network architecture. | F-06,F-07,F-10,F-12,F-14,F-18,F-21

## XLSX:53 Candidate Controls:R96

SC-36 | Distributed Processing And Storage | Applicable / conditional | Scenario §5 and diagram: internet edge, DMZ, public/private tiers, database, IdP, CRM, SIEM, external provider and backups. | Boundary protection, communications confidentiality/integrity, crypto, session authenticity, at-rest protection, partitioning and service isolation apply. Some controls depend on selected hosting/network architecture. | F-06,F-07,F-10,F-12,F-14,F-18,F-21

## XLSX:53 Candidate Controls:R97

SC-38 | Operations Security | Applicable / conditional | Scenario §5 and diagram: internet edge, DMZ, public/private tiers, database, IdP, CRM, SIEM, external provider and backups. | Boundary protection, communications confidentiality/integrity, crypto, session authenticity, at-rest protection, partitioning and service isolation apply. Some controls depend on selected hosting/network architecture. | F-06,F-07,F-10,F-12,F-14,F-18,F-21

## XLSX:53 Candidate Controls:R98

SC-39 | Process Isolation | Applicable / conditional | Scenario §5 and diagram: internet edge, DMZ, public/private tiers, database, IdP, CRM, SIEM, external provider and backups. | Boundary protection, communications confidentiality/integrity, crypto, session authenticity, at-rest protection, partitioning and service isolation apply. Some controls depend on selected hosting/network architecture. | F-06,F-07,F-10,F-12,F-14,F-18,F-21

## XLSX:53 Candidate Controls:R99

SC-45 | System Time Synchronization | Applicable / conditional | Scenario §5 and diagram: internet edge, DMZ, public/private tiers, database, IdP, CRM, SIEM, external provider and backups. | Boundary protection, communications confidentiality/integrity, crypto, session authenticity, at-rest protection, partitioning and service isolation apply. Some controls depend on selected hosting/network architecture. | F-06,F-07,F-10,F-12,F-14,F-18,F-21

## XLSX:53 Candidate Controls:R100

SI-02 | Flaw Remediation | Applicable | Scenario §§3–5: public API, file uploads, PII, logs and application services; malware scanning and retention undefined. | Flaw remediation, malicious-code protection, monitoring, input validation, error handling, retention and integrity apply to application operation and uploaded content. | F-04,F-05,F-11,F-15,F-16,F-22,F-24

## XLSX:53 Candidate Controls:R101

SI-03 | Malicious Code Protection | Applicable | Scenario §§3–5: public API, file uploads, PII, logs and application services; malware scanning and retention undefined. | Flaw remediation, malicious-code protection, monitoring, input validation, error handling, retention and integrity apply to application operation and uploaded content. | F-04,F-05,F-11,F-15,F-16,F-22,F-24

## XLSX:53 Candidate Controls:R102

SI-04 | System Monitoring | Applicable | Scenario §§3–5: public API, file uploads, PII, logs and application services; malware scanning and retention undefined. | Flaw remediation, malicious-code protection, monitoring, input validation, error handling, retention and integrity apply to application operation and uploaded content. | F-04,F-05,F-11,F-15,F-16,F-22,F-24

## XLSX:53 Candidate Controls:R103

SI-05 | Security Alerts, Advisories, And Directives | Applicable | Scenario §§3–5: public API, file uploads, PII, logs and application services; malware scanning and retention undefined. | Flaw remediation, malicious-code protection, monitoring, input validation, error handling, retention and integrity apply to application operation and uploaded content. | F-04,F-05,F-11,F-15,F-16,F-22,F-24

## XLSX:53 Candidate Controls:R104

SI-07 | Software, Firmware, And Information Integrity | Applicable | Scenario §§3–5: public API, file uploads, PII, logs and application services; malware scanning and retention undefined. | Flaw remediation, malicious-code protection, monitoring, input validation, error handling, retention and integrity apply to application operation and uploaded content. | F-04,F-05,F-11,F-15,F-16,F-22,F-24

## XLSX:53 Candidate Controls:R105

SI-09 | Information Input Restrictions | Applicable | Scenario §§3–5: public API, file uploads, PII, logs and application services; malware scanning and retention undefined. | Flaw remediation, malicious-code protection, monitoring, input validation, error handling, retention and integrity apply to application operation and uploaded content. | F-04,F-05,F-11,F-15,F-16,F-22,F-24

## XLSX:53 Candidate Controls:R106

SI-10 | Information Input Validation | Applicable | Scenario §§3–5: public API, file uploads, PII, logs and application services; malware scanning and retention undefined. | Flaw remediation, malicious-code protection, monitoring, input validation, error handling, retention and integrity apply to application operation and uploaded content. | F-04,F-05,F-11,F-15,F-16,F-22,F-24

## XLSX:53 Candidate Controls:R107

SI-11 | Error Handling | Applicable | Scenario §§3–5: public API, file uploads, PII, logs and application services; malware scanning and retention undefined. | Flaw remediation, malicious-code protection, monitoring, input validation, error handling, retention and integrity apply to application operation and uploaded content. | F-04,F-05,F-11,F-15,F-16,F-22,F-24

## XLSX:53 Candidate Controls:R108

SI-12 | Information Management And Retention | Applicable | Scenario §§3–5: public API, file uploads, PII, logs and application services; malware scanning and retention undefined. | Flaw remediation, malicious-code protection, monitoring, input validation, error handling, retention and integrity apply to application operation and uploaded content. | F-04,F-05,F-11,F-15,F-16,F-22,F-24

## XLSX:53 Candidate Controls:R109

SI-13 | Predictable Failure Prevention | Applicable | Scenario §§3–5: public API, file uploads, PII, logs and application services; malware scanning and retention undefined. | Flaw remediation, malicious-code protection, monitoring, input validation, error handling, retention and integrity apply to application operation and uploaded content. | F-04,F-05,F-11,F-15,F-16,F-22,F-24

## XLSX:53 Candidate Controls:R110

SI-15 | Information Output Filtering | Applicable | Scenario §§3–5: public API, file uploads, PII, logs and application services; malware scanning and retention undefined. | Flaw remediation, malicious-code protection, monitoring, input validation, error handling, retention and integrity apply to application operation and uploaded content. | F-04,F-05,F-11,F-15,F-16,F-22,F-24

## XLSX:53 Candidate Controls:R111

SR-02 | Supply Chain Risk Management Plan | Applicable / conditional | Scenario §2: outsourced small vendor; §5 external IdP/CRM/email-SMS and backup dependencies. | Supplier assessment, provenance, operational security and notification agreements support vendor/dependency governance. Specific subcontrols depend on contract and supply-chain arrangements. | F-06,F-07,F-13,F-16

## XLSX:53 Candidate Controls:R112

SR-03 | Supply Chain Controls And Processes | Applicable / conditional | Scenario §2: outsourced small vendor; §5 external IdP/CRM/email-SMS and backup dependencies. | Supplier assessment, provenance, operational security and notification agreements support vendor/dependency governance. Specific subcontrols depend on contract and supply-chain arrangements. | F-06,F-07,F-13,F-16

## XLSX:53 Candidate Controls:R113

SR-04 | Provenance | Applicable / conditional | Scenario §2: outsourced small vendor; §5 external IdP/CRM/email-SMS and backup dependencies. | Supplier assessment, provenance, operational security and notification agreements support vendor/dependency governance. Specific subcontrols depend on contract and supply-chain arrangements. | F-06,F-07,F-13,F-16

## XLSX:53 Candidate Controls:R114

SR-06 | Supplier Assessments And Reviews | Applicable / conditional | Scenario §2: outsourced small vendor; §5 external IdP/CRM/email-SMS and backup dependencies. | Supplier assessment, provenance, operational security and notification agreements support vendor/dependency governance. Specific subcontrols depend on contract and supply-chain arrangements. | F-06,F-07,F-13,F-16

## XLSX:53 Candidate Controls:R115

SR-07 | Supply Chain Operations Security | Applicable / conditional | Scenario §2: outsourced small vendor; §5 external IdP/CRM/email-SMS and backup dependencies. | Supplier assessment, provenance, operational security and notification agreements support vendor/dependency governance. Specific subcontrols depend on contract and supply-chain arrangements. | F-06,F-07,F-13,F-16

## XLSX:53 Candidate Controls:R116

SR-08 | Notification Agreements | Conditional | Scenario §2: outsourced small vendor; §5 external IdP/CRM/email-SMS and backup dependencies. | Supplier assessment, provenance, operational security and notification agreements support vendor/dependency governance. Specific subcontrols depend on contract and supply-chain arrangements. | F-06,F-07,F-13,F-16

## XLSX:ASVS Candidate IDs:R1

Requirement ID | Chapter | Section | Requirement description | Applicability

## XLSX:ASVS Candidate IDs:R2

V1.1.1 | V1 | Encoding and Sanitization Architecture | Verify that input is decoded or unescaped into a canonical form only once, it is only decoded when encoded data in that form is expected, and that this is done before processing the input further, for example it is not performed after input validation or sanitization. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R3

V1.1.2 | V1 | Encoding and Sanitization Architecture | Verify that the application performs output encoding and escaping either as a final step before being used by the interpreter for which it is intended or by the interpreter itself. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R4

V1.2.1 | V1 | Injection Prevention | Verify that output encoding for an HTTP response, HTML document, or XML document is relevant for the context required, such as encoding the relevant characters for HTML elements, HTML attributes, HTML comments, CSS, or HTTP header fields, to avoid changing the message or document structure. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R5

V1.2.2 | V1 | Injection Prevention | Verify that when dynamically building URLs, untrusted data is encoded according to its context (e.g., URL encoding or base64url encoding for query or path parameters). Ensure that only safe URL protocols are permitted (e.g., disallow javascript: or data:). | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R6

V1.2.3 | V1 | Injection Prevention | Verify that output encoding or escaping is used when dynamically building JavaScript content (including JSON), to avoid changing the message or document structure (to avoid JavaScript and JSON injection). | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R7

V1.2.4 | V1 | Injection Prevention | Verify that data selection or database queries (e.g., SQL, HQL, NoSQL, Cypher) use parameterized queries, ORMs, entity frameworks, or are otherwise protected from SQL Injection and other database injection attacks. This is also relevant when writing stored procedures. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R8

V1.2.5 | V1 | Injection Prevention | Verify that the application protects against OS command injection and that operating system calls use parameterized OS queries or use contextual command line output encoding. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R9

V1.2.6 | V1 | Injection Prevention | Verify that the application protects against LDAP injection vulnerabilities, or that specific security controls to prevent LDAP injection have been implemented. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R10

V1.2.7 | V1 | Injection Prevention | Verify that the application is protected against XPath injection attacks by using query parameterization or precompiled queries. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R11

V1.2.8 | V1 | Injection Prevention | Verify that LaTeX processors are configured securely (such as not using the "--shell-escape" flag) and an allowlist of commands is used to prevent LaTeX injection attacks. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R12

V1.2.9 | V1 | Injection Prevention | Verify that the application escapes special characters in regular expressions (typically using a backslash) to prevent them from being misinterpreted as metacharacters. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R13

V1.2.10 | V1 | Injection Prevention | Verify that the application is protected against CSV and Formula Injection. The application must follow the escaping rules defined in RFC 4180 sections 2.6 and 2.7 when exporting CSV content. Additionally, when exporting to CSV or other spreadsheet formats (such as XLS, XLSX, or ODF), special characters (including '=', '+', '-', '@', '\t' (tab), and '\0' (null character)) must be escaped with a single quote if they appear as the first character in a field value. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R14

V1.3.1 | V1 | Sanitization | Verify that all untrusted HTML input from WYSIWYG editors or similar is sanitized using a well-known and secure HTML sanitization library or framework feature. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R15

V1.3.2 | V1 | Sanitization | Verify that the application avoids the use of eval() or other dynamic code execution features such as Spring Expression Language (SpEL). Where there is no alternative, any user input being included must be sanitized before being executed. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R16

V1.3.3 | V1 | Sanitization | Verify that data being passed to a potentially dangerous context is sanitized beforehand to enforce safety measures, such as only allowing characters which are safe for this context and trimming input which is too long. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R17

V1.3.4 | V1 | Sanitization | Verify that user-supplied Scalable Vector Graphics (SVG) scriptable content is validated or sanitized to contain only tags and attributes (such as draw graphics) that are safe for the application, e.g., do not contain scripts and foreignObject. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R18

V1.3.5 | V1 | Sanitization | Verify that the application sanitizes or disables user-supplied scriptable or expression template language content, such as Markdown, CSS or XSL stylesheets, BBCode, or similar. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R19

V1.3.6 | V1 | Sanitization | Verify that the application protects against Server-side Request Forgery (SSRF) attacks, by validating untrusted data against an allowlist of protocols, domains, paths and ports and sanitizing potentially dangerous characters before using the data to call another service. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R20

V1.3.7 | V1 | Sanitization | Verify that the application protects against template injection attacks by not allowing templates to be built based on untrusted input. Where there is no alternative, any untrusted input being included dynamically during template creation must be sanitized or strictly validated. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R21

V1.3.8 | V1 | Sanitization | Verify that the application appropriately sanitizes untrusted input before use in Java Naming and Directory Interface (JNDI) queries and that JNDI is configured securely to prevent JNDI injection attacks. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R22

V1.3.9 | V1 | Sanitization | Verify that the application sanitizes content before it is sent to memcache to prevent injection attacks. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R23

V1.3.10 | V1 | Sanitization | Verify that format strings which might resolve in an unexpected or malicious way when used are sanitized before being processed. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R24

V1.3.11 | V1 | Sanitization | Verify that the application sanitizes user input before passing to mail systems to protect against SMTP or IMAP injection. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R25

V1.3.12 | V1 | Sanitization | Verify that regular expressions are free from elements causing exponential backtracking, and ensure untrusted input is sanitized to mitigate ReDoS or Runaway Regex attacks. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R26

V1.4.1 | V1 | Memory, String, and Unmanaged Code | Verify that the application uses memory-safe string, safer memory copy and pointer arithmetic to detect or prevent stack, buffer, or heap overflows. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R27

V1.4.2 | V1 | Memory, String, and Unmanaged Code | Verify that sign, range, and input validation techniques are used to prevent integer overflows. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R28

V1.4.3 | V1 | Memory, String, and Unmanaged Code | Verify that dynamically allocated memory and resources are released, and that references or pointers to freed memory are removed or set to null to prevent dangling pointers and use-after-free vulnerabilities. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R29

V1.5.1 | V1 | Safe Deserialization | Verify that the application configures XML parsers to use a restrictive configuration and that unsafe features such as resolving external entities are disabled to prevent XML eXternal Entity (XXE) attacks. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R30

V1.5.2 | V1 | Safe Deserialization | Verify that deserialization of untrusted data enforces safe input handling, such as using an allowlist of object types or restricting client-defined object types, to prevent deserialization attacks. Deserialization mechanisms that are explicitly defined as insecure must not be used with untrusted input. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R31

V1.5.3 | V1 | Safe Deserialization | Verify that different parsers used in the application for the same data type (e.g., JSON parsers, XML parsers, URL parsers), perform parsing in a consistent way and use the same character encoding mechanism to avoid issues such as JSON Interoperability vulnerabilities or different URI or file parsing behavior being exploited in Remote File Inclusion (RFI) or Server-side Request Forgery (SSRF) attacks. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R32

V2.1.1 | V2 | Validation and Business Logic Documentation | Verify that the application's documentation defines input validation rules for how to check the validity of data items against an expected structure. This could be common data formats such as credit card numbers, email addresses, telephone numbers, or it could be an internal data format. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R33

V2.1.2 | V2 | Validation and Business Logic Documentation | Verify that the application's documentation defines how to validate the logical and contextual consistency of combined data items, such as checking that suburb and ZIP code match. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R34

V2.1.3 | V2 | Validation and Business Logic Documentation | Verify that expectations for business logic limits and validations are documented, including both per-user and globally across the application. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R35

V2.2.1 | V2 | Input Validation | Verify that input is validated to enforce business or functional expectations for that input. This should either use positive validation against an allow list of values, patterns, and ranges, or be based on comparing the input to an expected structure and logical limits according to predefined rules. For L1, this can focus on input which is used to make specific business or security decisions. For L2 and up, this should apply to all input. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R36

V2.2.2 | V2 | Input Validation | Verify that the application is designed to enforce input validation at a trusted service layer. While client-side validation improves usability and should be encouraged, it must not be relied upon as a security control. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R37

V2.2.3 | V2 | Input Validation | Verify that the application ensures that combinations of related data items are reasonable according to the pre-defined rules. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R38

V2.3.1 | V2 | Business Logic Security | Verify that the application will only process business logic flows for the same user in the expected sequential step order and without skipping steps. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R39

V2.3.2 | V2 | Business Logic Security | Verify that business logic limits are implemented per the application's documentation to avoid business logic flaws being exploited. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R40

V2.3.3 | V2 | Business Logic Security | Verify that transactions are being used at the business logic level such that either a business logic operation succeeds in its entirety or it is rolled back to the previous correct state. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R41

V2.3.4 | V2 | Business Logic Security | Verify that business logic level locking mechanisms are used to ensure that limited quantity resources (such as theater seats or delivery slots) cannot be double-booked by manipulating the application's logic. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R42

V2.3.5 | V2 | Business Logic Security | Verify that high-value business logic flows require multi-user approval to prevent unauthorized or accidental actions. This could include but is not limited to large monetary transfers, contract approvals, access to classified information, or safety overrides in manufacturing. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R43

V2.4.1 | V2 | Anti-automation | Verify that anti-automation controls are in place to protect against excessive calls to application functions that could lead to data exfiltration, garbage-data creation, quota exhaustion, rate-limit breaches, denial-of-service, or overuse of costly resources. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R44

V2.4.2 | V2 | Anti-automation | Verify that business logic flows require realistic human timing, preventing excessively rapid transaction submissions. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R45

V3.1.1 | V3 | Web Frontend Security Documentation | Verify that application documentation states the expected security features that browsers using the application must support (such as HTTPS, HTTP Strict Transport Security (HSTS), Content Security Policy (CSP), and other relevant HTTP security mechanisms). It must also define how the application must behave when some of these features are not available (such as warning the user or blocking access). | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R46

V3.2.1 | V3 | Unintended Content Interpretation | Verify that security controls are in place to prevent browsers from rendering content or functionality in HTTP responses in an incorrect context (e.g., when an API, a user-uploaded file or other resource is requested directly). Possible controls could include: not serving the content unless HTTP request header fields (such as Sec-Fetch-\*) indicate it is the correct context, using the sandbox directive of the Content-Security-Policy header field or using the attachment disposition type in the Content-Disposition header field. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R47

V3.2.2 | V3 | Unintended Content Interpretation | Verify that content intended to be displayed as text, rather than rendered as HTML, is handled using safe rendering functions (such as createTextNode or textContent) to prevent unintended execution of content such as HTML or JavaScript. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R48

V3.2.3 | V3 | Unintended Content Interpretation | Verify that the application avoids DOM clobbering when using client-side JavaScript by employing explicit variable declarations, performing strict type checking, avoiding storing global variables on the document object, and implementing namespace isolation. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R49

V3.3.1 | V3 | Cookie Setup | Verify that cookies have the 'Secure' attribute set, and if the '\__Host-' prefix is not used for the cookie name, the '__Secure-' prefix must be used for the cookie name. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R50

V3.3.2 | V3 | Cookie Setup | Verify that each cookie's 'SameSite' attribute value is set according to the purpose of the cookie, to limit exposure to user interface redress attacks and browser-based request forgery attacks, commonly known as cross-site request forgery (CSRF). | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R51

V3.3.3 | V3 | Cookie Setup | Verify that cookies have the '__Host-' prefix for the cookie name unless they are explicitly designed to be shared with other hosts. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R52

V3.3.4 | V3 | Cookie Setup | Verify that if the value of a cookie is not meant to be accessible to client-side scripts (such as a session token), the cookie must have the 'HttpOnly' attribute set and the same value (e. g. session token) must only be transferred to the client via the 'Set-Cookie' header field. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R53

V3.3.5 | V3 | Cookie Setup | Verify that when the application writes a cookie, the cookie name and value length combined are not over 4096 bytes. Overly large cookies will not be stored by the browser and therefore not sent with requests, preventing the user from using application functionality which relies on that cookie. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R54

V3.4.1 | V3 | Browser Security Mechanism Headers | Verify that a Strict-Transport-Security header field is included on all responses to enforce an HTTP Strict Transport Security (HSTS) policy. A maximum age of at least 1 year must be defined, and for L2 and up, the policy must apply to all subdomains as well. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R55

V3.4.2 | V3 | Browser Security Mechanism Headers | Verify that the Cross-Origin Resource Sharing (CORS) Access-Control-Allow-Origin header field is a fixed value by the application, or if the Origin HTTP request header field value is used, it is validated against an allowlist of trusted origins. When 'Access-Control-Allow-Origin: *' needs to be used, verify that the response does not include any sensitive information. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R56

V3.4.3 | V3 | Browser Security Mechanism Headers | Verify that HTTP responses include a Content-Security-Policy response header field which defines directives to ensure the browser only loads and executes trusted content or resources, in order to limit execution of malicious JavaScript. As a minimum, a global policy must be used which includes the directives object-src 'none' and base-uri 'none' and defines either an allowlist or uses nonces or hashes. For an L3 application, a per-response policy with nonces or hashes must be defined. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R57

V3.4.4 | V3 | Browser Security Mechanism Headers | Verify that all HTTP responses contain an 'X-Content-Type-Options: nosniff' header field. This instructs browsers not to use content sniffing and MIME type guessing for the given response, and to require the response's Content-Type header field value to match the destination resource. For example, the response to a request for a style is only accepted if the response's Content-Type is 'text/css'. This also enables the use of the Cross-Origin Read Blocking (CORB) functionality by the browser. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R58

V3.4.5 | V3 | Browser Security Mechanism Headers | Verify that the application sets a referrer policy to prevent leakage of technically sensitive data to third-party services via the 'Referer' HTTP request header field. This can be done using the Referrer-Policy HTTP response header field or via HTML element attributes. Sensitive data could include path and query data in the URL, and for internal non-public applications also the hostname. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R59

V3.4.6 | V3 | Browser Security Mechanism Headers | Verify that the web application uses the frame-ancestors directive of the Content-Security-Policy header field for every HTTP response to ensure that it cannot be embedded by default and that embedding of specific resources is allowed only when necessary. Note that the X-Frame-Options header field, although supported by browsers, is obsolete and may not be relied upon. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R60

V3.4.7 | V3 | Browser Security Mechanism Headers | Verify that the Content-Security-Policy header field specifies a location to report violations. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R61

V3.4.8 | V3 | Browser Security Mechanism Headers | Verify that all HTTP responses that initiate a document rendering (such as responses with Content-Type text/html), include the Cross‑Origin‑Opener‑Policy header field with the same-origin directive or the same-origin-allow-popups directive as required. This prevents attacks that abuse shared access to Window objects, such as tabnabbing and frame counting. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R62

V3.5.1 | V3 | Browser Origin Separation | Verify that, if the application does not rely on the CORS preflight mechanism to prevent disallowed cross-origin requests to use sensitive functionality, these requests are validated to ensure they originate from the application itself. This may be done by using and validating anti-forgery tokens or requiring extra HTTP header fields that are not CORS-safelisted request-header fields. This is to defend against browser-based request forgery attacks, commonly known as cross-site request forgery (CSRF). | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R63

V3.5.2 | V3 | Browser Origin Separation | Verify that, if the application relies on the CORS preflight mechanism to prevent disallowed cross-origin use of sensitive functionality, it is not possible to call the functionality with a request which does not trigger a CORS-preflight request. This may require checking the values of the 'Origin' and 'Content-Type' request header fields or using an extra header field that is not a CORS-safelisted header-field. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R64

V3.5.3 | V3 | Browser Origin Separation | Verify that HTTP requests to sensitive functionality use appropriate HTTP methods such as POST, PUT, PATCH, or DELETE, and not methods defined by the HTTP specification as "safe" such as HEAD, OPTIONS, or GET. Alternatively, strict validation of the Sec-Fetch-* request header fields can be used to ensure that the request did not originate from an inappropriate cross-origin call, a navigation request, or a resource load (such as an image source) where this is not expected. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R65

V3.5.4 | V3 | Browser Origin Separation | Verify that separate applications are hosted on different hostnames to leverage the restrictions provided by same-origin policy, including how documents or scripts loaded by one origin can interact with resources from another origin and hostname-based restrictions on cookies. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R66

V3.5.5 | V3 | Browser Origin Separation | Verify that messages received by the postMessage interface are discarded if the origin of the message is not trusted, or if the syntax of the message is invalid. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R67

V3.5.6 | V3 | Browser Origin Separation | Verify that JSONP functionality is not enabled anywhere across the application to avoid Cross-Site Script Inclusion (XSSI) attacks. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R68

V3.5.7 | V3 | Browser Origin Separation | Verify that data requiring authorization is not included in script resource responses, like JavaScript files, to prevent Cross-Site Script Inclusion (XSSI) attacks. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R69

V3.5.8 | V3 | Browser Origin Separation | Verify that authenticated resources (such as images, videos, scripts, and other documents) can be loaded or embedded on behalf of the user only when intended. This can be accomplished by strict validation of the Sec-Fetch-* HTTP request header fields to ensure that the request did not originate from an inappropriate cross-origin call, or by setting a restrictive Cross-Origin-Resource-Policy HTTP response header field to instruct the browser to block returned content. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R70

V3.6.1 | V3 | External Resource Integrity | Verify that client-side assets, such as JavaScript libraries, CSS, or web fonts, are only hosted externally (e.g., on a Content Delivery Network) if the resource is static and versioned and Subresource Integrity (SRI) is used to validate the integrity of the asset. If this is not possible, there should be a documented security decision to justify this for each resource. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R71

V3.7.1 | V3 | Other Browser Security Considerations | Verify that the application only uses client-side technologies which are still supported and considered secure. Examples of technologies which do not meet this requirement include NSAPI plugins, Flash, Shockwave, ActiveX, Silverlight, NACL, or client-side Java applets. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R72

V3.7.2 | V3 | Other Browser Security Considerations | Verify that the application will only automatically redirect the user to a different hostname or domain (which is not controlled by the application) where the destination appears on an allowlist. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R73

V3.7.3 | V3 | Other Browser Security Considerations | Verify that the application shows a notification when the user is being redirected to a URL outside of the application's control, with an option to cancel the navigation. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R74

V3.7.4 | V3 | Other Browser Security Considerations | Verify that the application's top-level domain (e.g., site.tld) is added to the public preload list for HTTP Strict Transport Security (HSTS). This ensures that the use of TLS for the application is built directly into the main browsers, rather than relying only on the Strict-Transport-Security response header field. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R75

V3.7.5 | V3 | Other Browser Security Considerations | Verify that the application behaves as documented (such as warning the user or blocking access) if the browser used to access the application does not support the expected security features. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R76

V4.1.1 | V4 | Generic Web Service Security | Verify that every HTTP response with a message body contains a Content-Type header field that matches the actual content of the response, including the charset parameter to specify safe character encoding (e.g., UTF-8, ISO-8859-1) according to IANA Media Types, such as "text/", "/+xml" and "/xml". | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R77

V4.1.2 | V4 | Generic Web Service Security | Verify that only user-facing endpoints (intended for manual web-browser access) automatically redirect from HTTP to HTTPS, while other services or endpoints do not implement transparent redirects. This is to avoid a situation where a client is erroneously sending unencrypted HTTP requests, but since the requests are being automatically redirected to HTTPS, the leakage of sensitive data goes undiscovered. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R78

V4.1.3 | V4 | Generic Web Service Security | Verify that any HTTP header field used by the application and set by an intermediary layer, such as a load balancer, a web proxy, or a backend-for-frontend service, cannot be overridden by the end-user. Example headers might include X-Real-IP, X-Forwarded-*, or X-User-ID. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R79

V4.1.4 | V4 | Generic Web Service Security | Verify that only HTTP methods that are explicitly supported by the application or its API (including OPTIONS during preflight requests) can be used and that unused methods are blocked. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R80

V4.1.5 | V4 | Generic Web Service Security | Verify that per-message digital signatures are used to provide additional assurance on top of transport protections for requests or transactions which are highly sensitive or which traverse a number of systems. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R81

V4.2.1 | V4 | HTTP Message Structure Validation | Verify that all application components (including load balancers, firewalls, and application servers) determine boundaries of incoming HTTP messages using the appropriate mechanism for the HTTP version to prevent HTTP request smuggling. In HTTP/1.x, if a Transfer-Encoding header field is present, the Content-Length header must be ignored per RFC 2616. When using HTTP/2 or HTTP/3, if a Content-Length header field is present, the receiver must ensure that it is consistent with the length of the DATA frames. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R82

V4.2.2 | V4 | HTTP Message Structure Validation | Verify that when generating HTTP messages, the Content-Length header field does not conflict with the length of the content as determined by the framing of the HTTP protocol, in order to prevent request smuggling attacks. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R83

V4.2.3 | V4 | HTTP Message Structure Validation | Verify that the application does not send nor accept HTTP/2 or HTTP/3 messages with connection-specific header fields such as Transfer-Encoding to prevent response splitting and header injection attacks. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R84

V4.2.4 | V4 | HTTP Message Structure Validation | Verify that the application only accepts HTTP/2 and HTTP/3 requests where the header fields and values do not contain any CR (\r), LF (\n), or CRLF (\r\n) sequences, to prevent header injection attacks. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R85

V4.2.5 | V4 | HTTP Message Structure Validation | Verify that, if the application (backend or frontend) builds and sends requests, it uses validation, sanitization, or other mechanisms to avoid creating URIs (such as for API calls) or HTTP request header fields (such as Authorization or Cookie), which are too long to be accepted by the receiving component. This could cause a denial of service, such as when sending an overly long request (e.g., a long cookie header field), which results in the server always responding with an error status. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R86

V4.3.1 | V4 | GraphQL | Verify that a query allowlist, depth limiting, amount limiting, or query cost analysis is used to prevent GraphQL or data layer expression Denial of Service (DoS) as a result of expensive, nested queries. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R87

V4.3.2 | V4 | GraphQL | Verify that GraphQL introspection queries are disabled in the production environment unless the GraphQL API is meant to be used by other parties. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R88

V4.4.1 | V4 | WebSocket | Verify that WebSocket over TLS (WSS) is used for all WebSocket connections. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R89

V4.4.2 | V4 | WebSocket | Verify that, during the initial HTTP WebSocket handshake, the Origin header field is checked against a list of origins allowed for the application. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R90

V4.4.3 | V4 | WebSocket | Verify that, if the application's standard session management cannot be used, dedicated tokens are being used for this, which comply with the relevant Session Management security requirements. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R91

V4.4.4 | V4 | WebSocket | Verify that dedicated WebSocket session management tokens are initially obtained or validated through the previously authenticated HTTPS session when transitioning an existing HTTPS session to a WebSocket channel. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R92

V5.1.1 | V5 | File Handling Documentation | Verify that the documentation defines the permitted file types, expected file extensions, and maximum size (including unpacked size) for each upload feature. Additionally, ensure that the documentation specifies how files are made safe for end-users to download and process, such as how the application behaves when a malicious file is detected. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R93

V5.2.1 | V5 | File Upload and Content | Verify that the application will only accept files of a size which it can process without causing a loss of performance or a denial of service attack. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R94

V5.2.2 | V5 | File Upload and Content | Verify that when the application accepts a file, either on its own or within an archive such as a zip file, it checks if the file extension matches an expected file extension and validates that the contents correspond to the type represented by the extension. This includes, but is not limited to, checking the initial 'magic bytes', performing image re-writing, and using specialized libraries for file content validation. For L1, this can focus just on files which are used to make specific business or security decisions. For L2 and up, this must apply to all files being accepted. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R95

V5.2.3 | V5 | File Upload and Content | Verify that the application checks compressed files (e.g., zip, gz, docx, odt) against maximum allowed uncompressed size and against maximum number of files before uncompressing the file. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R96

V5.2.4 | V5 | File Upload and Content | Verify that a file size quota and maximum number of files per user are enforced to ensure that a single user cannot fill up the storage with too many files, or excessively large files. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R97

V5.2.5 | V5 | File Upload and Content | Verify that the application does not allow uploading compressed files containing symlinks unless this is specifically required (in which case it will be necessary to enforce an allowlist of the files that can be symlinked to). | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R98

V5.2.6 | V5 | File Upload and Content | Verify that the application rejects uploaded images with a pixel size larger than the maximum allowed, to prevent pixel flood attacks. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R99

V5.3.1 | V5 | File Storage | Verify that files uploaded or generated by untrusted input and stored in a public folder, are not executed as server-side program code when accessed directly with an HTTP request. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R100

V5.3.2 | V5 | File Storage | Verify that when the application creates file paths for file operations, instead of user-submitted filenames, it uses internally generated or trusted data, or if user-submitted filenames or file metadata must be used, strict validation and sanitization must be applied. This is to protect against path traversal, local or remote file inclusion (LFI, RFI), and server-side request forgery (SSRF) attacks. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R101

V5.3.3 | V5 | File Storage | Verify that server-side file processing, such as file decompression, ignores user-provided path information to prevent vulnerabilities such as zip slip. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R102

V5.4.1 | V5 | File Download | Verify that the application validates or ignores user-submitted filenames, including in a JSON, JSONP, or URL parameter and specifies a filename in the Content-Disposition header field in the response. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R103

V5.4.2 | V5 | File Download | Verify that file names served (e.g., in HTTP response header fields or email attachments) are encoded or sanitized (e.g., following RFC 6266) to preserve document structure and prevent injection attacks. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R104

V5.4.3 | V5 | File Download | Verify that files obtained from untrusted sources are scanned by antivirus scanners to prevent serving of known malicious content. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R105

V6.1.1 | V6 | Authentication Documentation | Verify that application documentation defines how controls such as rate limiting, anti-automation, and adaptive response, are used to defend against attacks such as credential stuffing and password brute force. The documentation must make clear how these controls are configured and prevent malicious account lockout. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R106

V6.1.2 | V6 | Authentication Documentation | Verify that a list of context-specific words is documented in order to prevent their use in passwords. The list could include permutations of organization names, product names, system identifiers, project codenames, department or role names, and similar. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R107

V6.1.3 | V6 | Authentication Documentation | Verify that, if the application includes multiple authentication pathways, these are all documented together with the security controls and authentication strength which must be consistently enforced across them. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R108

V6.2.1 | V6 | Password Security | Verify that user set passwords are at least 8 characters in length although a minimum of 15 characters is strongly recommended. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R109

V6.2.2 | V6 | Password Security | Verify that users can change their password. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R110

V6.2.3 | V6 | Password Security | Verify that password change functionality requires the user's current and new password. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R111

V6.2.4 | V6 | Password Security | Verify that passwords submitted during account registration or password change are checked against an available set of, at least, the top 3000 passwords which match the application's password policy, e.g. minimum length. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R112

V6.2.5 | V6 | Password Security | Verify that passwords of any composition can be used, without rules limiting the type of characters permitted. There must be no requirement for a minimum number of upper or lower case characters, numbers, or special characters. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R113

V6.2.6 | V6 | Password Security | Verify that password input fields use type=password to mask the entry. Applications may allow the user to temporarily view the entire masked password, or the last typed character of the password. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R114

V6.2.7 | V6 | Password Security | Verify that "paste" functionality, browser password helpers, and external password managers are permitted. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R115

V6.2.8 | V6 | Password Security | Verify that the application verifies the user's password exactly as received from the user, without any modifications such as truncation or case transformation. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R116

V6.2.9 | V6 | Password Security | Verify that passwords of at least 64 characters are permitted. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R117

V6.2.10 | V6 | Password Security | Verify that a user's password stays valid until it is discovered to be compromised or the user rotates it. The application must not require periodic credential rotation. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R118

V6.2.11 | V6 | Password Security | Verify that the documented list of context specific words is used to prevent easy to guess passwords being created. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R119

V6.2.12 | V6 | Password Security | Verify that passwords submitted during account registration or password changes are checked against a set of breached passwords. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R120

V6.3.1 | V6 | General Authentication Security | Verify that controls to prevent attacks such as credential stuffing and password brute force are implemented according to the application's security documentation. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R121

V6.3.2 | V6 | General Authentication Security | Verify that default user accounts (e.g., "root", "admin", or "sa") are not present in the application or are disabled. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R122

V6.3.3 | V6 | General Authentication Security | Verify that either a multi-factor authentication mechanism or a combination of single-factor authentication mechanisms, must be used in order to access the application. For L3, one of the factors must be a hardware-based authentication mechanism which provides compromise and impersonation resistance against phishing attacks while verifying the intent to authenticate by requiring a user-initiated action (such as a button press on a FIDO hardware key or a mobile phone). Relaxing any of the considerations in this requirement requires a fully documented rationale and a comprehensive set of mitigating controls. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R123

V6.3.4 | V6 | General Authentication Security | Verify that, if the application includes multiple authentication pathways, there are no undocumented pathways and that security controls and authentication strength are enforced consistently. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R124

V6.3.5 | V6 | General Authentication Security | Verify that users are notified of suspicious authentication attempts (successful or unsuccessful). This may include authentication attempts from an unusual location or client, partially successful authentication (only one of multiple factors), an authentication attempt after a long period of inactivity or a successful authentication after several unsuccessful attempts. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R125

V6.3.6 | V6 | General Authentication Security | Verify that email is not used as either a single-factor or multi-factor authentication mechanism. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R126

V6.3.7 | V6 | General Authentication Security | Verify that users are notified after updates to authentication details, such as credential resets or modification of the username or email address. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R127

V6.3.8 | V6 | General Authentication Security | Verify that valid users cannot be deduced from failed authentication challenges, such as by basing on error messages, HTTP response codes, or different response times. Registration and forgot password functionality must also have this protection. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R128

V6.4.1 | V6 | Authentication Factor Lifecycle and Recovery | Verify that system generated initial passwords or activation codes are securely randomly generated, follow the existing password policy, and expire after a short period of time or after they are initially used. These initial secrets must not be permitted to become the long term password. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R129

V6.4.2 | V6 | Authentication Factor Lifecycle and Recovery | Verify that password hints or knowledge-based authentication (so-called "secret questions") are not present. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R130

V6.4.3 | V6 | Authentication Factor Lifecycle and Recovery | Verify that a secure process for resetting a forgotten password is implemented, that does not bypass any enabled multi-factor authentication mechanisms. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R131

V6.4.4 | V6 | Authentication Factor Lifecycle and Recovery | Verify that if a multi-factor authentication factor is lost, evidence of identity proofing is performed at the same level as during enrollment. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R132

V6.4.5 | V6 | Authentication Factor Lifecycle and Recovery | Verify that renewal instructions for authentication mechanisms which expire are sent with enough time to be carried out before the old authentication mechanism expires, configuring automated reminders if necessary. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R133

V6.4.6 | V6 | Authentication Factor Lifecycle and Recovery | Verify that administrative users can initiate the password reset process for the user, but that this does not allow them to change or choose the user's password. This prevents a situation where they know the user's password. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R134

V6.5.1 | V6 | General Multi-factor authentication requirements | Verify that lookup secrets, out-of-band authentication requests or codes, and time-based one-time passwords (TOTPs) are only successfully usable once. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R135

V6.5.2 | V6 | General Multi-factor authentication requirements | Verify that, when being stored in the application's backend, lookup secrets with less than 112 bits of entropy (19 random alphanumeric characters or 34 random digits) are hashed with an approved password storage hashing algorithm that incorporates a 32-bit random salt. A standard hash function can be used if the secret has 112 bits of entropy or more. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R136

V6.5.3 | V6 | General Multi-factor authentication requirements | Verify that lookup secrets, out-of-band authentication code, and time-based one-time password seeds, are generated using a Cryptographically Secure Pseudorandom Number Generator (CSPRNG) to avoid predictable values. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R137

V6.5.4 | V6 | General Multi-factor authentication requirements | Verify that lookup secrets and out-of-band authentication codes have a minimum of 20 bits of entropy (typically 4 random alphanumeric characters or 6 random digits is sufficient). | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R138

V6.5.5 | V6 | General Multi-factor authentication requirements | Verify that out-of-band authentication requests, codes, or tokens, as well as time-based one-time passwords (TOTPs) have a defined lifetime. Out of band requests must have a maximum lifetime of 10 minutes and for TOTP a maximum lifetime of 30 seconds. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R139

V6.5.6 | V6 | General Multi-factor authentication requirements | Verify that any authentication factor (including physical devices) can be revoked in case of theft or other loss. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R140

V6.5.7 | V6 | General Multi-factor authentication requirements | Verify that biometric authentication mechanisms are only used as secondary factors together with either something you have or something you know. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R141

V6.5.8 | V6 | General Multi-factor authentication requirements | Verify that time-based one-time passwords (TOTPs) are checked based on a time source from a trusted service and not from an untrusted or client provided time. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R142

V6.6.1 | V6 | Out-of-Band authentication mechanisms | Verify that authentication mechanisms using the Public Switched Telephone Network (PSTN) to deliver One-time Passwords (OTPs) via phone or SMS are offered only when the phone number has previously been validated, alternate stronger methods (such as Time based One-time Passwords) are also offered, and the service provides information on their security risks to users. For L3 applications, phone and SMS must not be available as options. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R143

V6.6.2 | V6 | Out-of-Band authentication mechanisms | Verify that out-of-band authentication requests, codes, or tokens are bound to the original authentication request for which they were generated and are not usable for a previous or subsequent one. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R144

V6.6.3 | V6 | Out-of-Band authentication mechanisms | Verify that a code based out-of-band authentication mechanism is protected against brute force attacks by using rate limiting. Consider also using a code with at least 64 bits of entropy. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R145

V6.6.4 | V6 | Out-of-Band authentication mechanisms | Verify that, where push notifications are used for multi-factor authentication, rate limiting is used to prevent push bombing attacks. Number matching may also mitigate this risk. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R146

V6.7.1 | V6 | Cryptographic authentication mechanism | Verify that the certificates used to verify cryptographic authentication assertions are stored in a way protects them from modification. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R147

V6.7.2 | V6 | Cryptographic authentication mechanism | Verify that the challenge nonce is at least 64 bits in length, and statistically unique or unique over the lifetime of the cryptographic device. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R148

V6.8.1 | V6 | Authentication with an Identity Provider | Verify that, if the application supports multiple identity providers (IdPs), the user's identity cannot be spoofed via another supported identity provider (eg. by using the same user identifier). The standard mitigation would be for the application to register and identify the user using a combination of the IdP ID (serving as a namespace) and the user's ID in the IdP. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R149

V6.8.2 | V6 | Authentication with an Identity Provider | Verify that the presence and integrity of digital signatures on authentication assertions (for example on JWTs or SAML assertions) are always validated, rejecting any assertions that are unsigned or have invalid signatures. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R150

V6.8.3 | V6 | Authentication with an Identity Provider | Verify that SAML assertions are uniquely processed and used only once within the validity period to prevent replay attacks. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R151

V6.8.4 | V6 | Authentication with an Identity Provider | Verify that, if an application uses a separate Identity Provider (IdP) and expects specific authentication strength, methods, or recentness for specific functions, the application verifies this using the information returned by the IdP. For example, if OIDC is used, this might be achieved by validating ID Token claims such as 'acr', 'amr', and 'auth_time' (if present). If the IdP does not provide this information, the application must have a documented fallback approach that assumes that the minimum strength authentication mechanism was used (for example, single-factor authentication using username and password). | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R152

V7.1.1 | V7 | Session Management Documentation | Verify that the user's session inactivity timeout and absolute maximum session lifetime are documented, are appropriate in combination with other controls, and that the documentation includes justification for any deviations from NIST SP 800-63B re-authentication requirements. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R153

V7.1.2 | V7 | Session Management Documentation | Verify that the documentation defines how many concurrent (parallel) sessions are allowed for one account as well as the intended behaviors and actions to be taken when the maximum number of active sessions is reached. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R154

V7.1.3 | V7 | Session Management Documentation | Verify that all systems that create and manage user sessions as part of a federated identity management ecosystem (such as SSO systems) are documented along with controls to coordinate session lifetimes, termination, and any other conditions that require re-authentication. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R155

V7.2.1 | V7 | Fundamental Session Management Security | Verify that the application performs all session token verification using a trusted, backend service. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R156

V7.2.2 | V7 | Fundamental Session Management Security | Verify that the application uses either self-contained or reference tokens that are dynamically generated for session management, i.e. not using static API secrets and keys. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R157

V7.2.3 | V7 | Fundamental Session Management Security | Verify that if reference tokens are used to represent user sessions, they are unique and generated using a cryptographically secure pseudo-random number generator (CSPRNG) and possess at least 128 bits of entropy. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R158

V7.2.4 | V7 | Fundamental Session Management Security | Verify that the application generates a new session token on user authentication, including re-authentication, and terminates the current session token. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R159

V7.3.1 | V7 | Session Timeout | Verify that there is an inactivity timeout such that re-authentication is enforced according to risk analysis and documented security decisions. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R160

V7.3.2 | V7 | Session Timeout | Verify that there is an absolute maximum session lifetime such that re-authentication is enforced according to risk analysis and documented security decisions. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R161

V7.4.1 | V7 | Session Termination | Verify that when session termination is triggered (such as logout or expiration), the application disallows any further use of the session. For reference tokens or stateful sessions, this means invalidating the session data at the application backend. Applications using self-contained tokens will need a solution such as maintaining a list of terminated tokens, disallowing tokens produced before a per-user date and time or rotating a per-user signing key. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R162

V7.4.2 | V7 | Session Termination | Verify that the application terminates all active sessions when a user account is disabled or deleted (such as an employee leaving the company). | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R163

V7.4.3 | V7 | Session Termination | Verify that the application gives the option to terminate all other active sessions after a successful change or removal of any authentication factor (including password change via reset or recovery and, if present, an MFA settings update). | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R164

V7.4.4 | V7 | Session Termination | Verify that all pages that require authentication have easy and visible access to logout functionality. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R165

V7.4.5 | V7 | Session Termination | Verify that application administrators are able to terminate active sessions for an individual user or for all users. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R166

V7.5.1 | V7 | Defenses Against Session Abuse | Verify that the application requires full re-authentication before allowing modifications to sensitive account attributes which may affect authentication such as email address, phone number, MFA configuration, or other information used in account recovery. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R167

V7.5.2 | V7 | Defenses Against Session Abuse | Verify that users are able to view and (having authenticated again with at least one factor) terminate any or all currently active sessions. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R168

V7.5.3 | V7 | Defenses Against Session Abuse | Verify that the application requires further authentication with at least one factor or secondary verification before performing highly sensitive transactions or operations. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R169

V7.6.1 | V7 | Federated Re-authentication | Verify that session lifetime and termination between Relying Parties (RPs) and Identity Providers (IdPs) behave as documented, requiring re-authentication as necessary such as when the maximum time between IdP authentication events is reached. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R170

V7.6.2 | V7 | Federated Re-authentication | Verify that creation of a session requires either the user's consent or an explicit action, preventing the creation of new application sessions without user interaction. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R171

V8.1.1 | V8 | Authorization Documentation | Verify that authorization documentation defines rules for restricting function-level and data-specific access based on consumer permissions and resource attributes. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R172

V8.1.2 | V8 | Authorization Documentation | Verify that authorization documentation defines rules for field-level access restrictions (both read and write) based on consumer permissions and resource attributes. Note that these rules might depend on other attribute values of the relevant data object, such as state or status. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R173

V8.1.3 | V8 | Authorization Documentation | Verify that the application's documentation defines the environmental and contextual attributes (including but not limited to, time of day, user location, IP address, or device) that are used in the application to make security decisions, including those pertaining to authentication and authorization. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R174

V8.1.4 | V8 | Authorization Documentation | Verify that authentication and authorization documentation defines how environmental and contextual factors are used in decision-making, in addition to function-level, data-specific, and field-level authorization. This should include the attributes evaluated, thresholds for risk, and actions taken (e.g., allow, challenge, deny, step-up authentication). | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R175

V8.2.1 | V8 | General Authorization Design | Verify that the application ensures that function-level access is restricted to consumers with explicit permissions. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R176

V8.2.2 | V8 | General Authorization Design | Verify that the application ensures that data-specific access is restricted to consumers with explicit permissions to specific data items to mitigate insecure direct object reference (IDOR) and broken object level authorization (BOLA). | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R177

V8.2.3 | V8 | General Authorization Design | Verify that the application ensures that field-level access is restricted to consumers with explicit permissions to specific fields to mitigate broken object property level authorization (BOPLA). | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R178

V8.2.4 | V8 | General Authorization Design | Verify that adaptive security controls based on a consumer's environmental and contextual attributes (such as time of day, location, IP address, or device) are implemented for authentication and authorization decisions, as defined in the application's documentation. These controls must be applied when the consumer tries to start a new session and also during an existing session. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R179

V8.3.1 | V8 | Operation Level Authorization | Verify that the application enforces authorization rules at a trusted service layer and doesn't rely on controls that an untrusted consumer could manipulate, such as client-side JavaScript. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R180

V8.3.2 | V8 | Operation Level Authorization | Verify that changes to values on which authorization decisions are made are applied immediately. Where changes cannot be applied immediately, (such as when relying on data in self-contained tokens), there must be mitigating controls to alert when a consumer performs an action when they are no longer authorized to do so and revert the change. Note that this alternative would not mitigate information leakage. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R181

V8.3.3 | V8 | Operation Level Authorization | Verify that access to an object is based on the originating subject's (e.g. consumer's) permissions, not on the permissions of any intermediary or service acting on their behalf. For example, if a consumer calls a web service using a self-contained token for authentication, and the service then requests data from a different service, the second service will use the consumer's token, rather than a machine-to-machine token from the first service, to make permission decisions. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R182

V8.4.1 | V8 | Other Authorization Considerations | Verify that multi-tenant applications use cross-tenant controls to ensure consumer operations will never affect tenants with which they do not have permissions to interact. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R183

V8.4.2 | V8 | Other Authorization Considerations | Verify that access to administrative interfaces incorporates multiple layers of security, including continuous consumer identity verification, device security posture assessment, and contextual risk analysis, ensuring that network location or trusted endpoints are not the sole factors for authorization even though they may reduce the likelihood of unauthorized access. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R184

V9.1.1 | V9 | Token source and integrity | Verify that self-contained tokens are validated using their digital signature or MAC to protect against tampering before accepting the token's contents. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R185

V9.1.2 | V9 | Token source and integrity | Verify that only algorithms on an allowlist can be used to create and verify self-contained tokens, for a given context. The allowlist must include the permitted algorithms, ideally only either symmetric or asymmetric algorithms, and must not include the 'None' algorithm. If both symmetric and asymmetric must be supported, additional controls will be needed to prevent key confusion. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R186

V9.1.3 | V9 | Token source and integrity | Verify that key material that is used to validate self-contained tokens is from trusted pre-configured sources for the token issuer, preventing attackers from specifying untrusted sources and keys. For JWTs and other JWS structures, headers such as 'jku', 'x5u', and 'jwk' must be validated against an allowlist of trusted sources. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R187

V9.2.1 | V9 | Token content | Verify that, if a validity time span is present in the token data, the token and its content are accepted only if the verification time is within this validity time span. For example, for JWTs, the claims 'nbf' and 'exp' must be verified. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R188

V9.2.2 | V9 | Token content | Verify that the service receiving a token validates the token to be the correct type and is meant for the intended purpose before accepting the token's contents. For example, only access tokens can be accepted for authorization decisions and only ID Tokens can be used for proving user authentication. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R189

V9.2.3 | V9 | Token content | Verify that the service only accepts tokens which are intended for use with that service (audience). For JWTs, this can be achieved by validating the 'aud' claim against an allowlist defined in the service. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R190

V9.2.4 | V9 | Token content | Verify that, if a token issuer uses the same private key for issuing tokens to different audiences, the issued tokens contain an audience restriction that uniquely identifies the intended audiences. This will prevent a token from being reused with an unintended audience. If the audience identifier is dynamically provisioned, the token issuer must validate these audiences in order to make sure that they do not result in audience impersonation. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R191

V10.1.1 | V10 | Generic OAuth and OIDC Security | Verify that tokens are only sent to components that strictly need them. For example, when using a backend-for-frontend pattern for browser-based JavaScript applications, access and refresh tokens shall only be accessible for the backend. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R192

V10.1.2 | V10 | Generic OAuth and OIDC Security | Verify that the client only accepts values from the authorization server (such as the authorization code or ID Token) if these values result from an authorization flow that was initiated by the same user agent session and transaction. This requires that client-generated secrets, such as the proof key for code exchange (PKCE) 'code_verifier', 'state' or OIDC 'nonce', are not guessable, are specific to the transaction, and are securely bound to both the client and the user agent session in which the transaction was started. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R193

V10.2.1 | V10 | OAuth Client | Verify that, if the code flow is used, the OAuth client has protection against browser-based request forgery attacks, commonly known as cross-site request forgery (CSRF), which trigger token requests, either by using proof key for code exchange (PKCE) functionality or checking the 'state' parameter that was sent in the authorization request. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R194

V10.2.2 | V10 | OAuth Client | Verify that, if the OAuth client can interact with more than one authorization server, it has a defense against mix-up attacks. For example, it could require that the authorization server return the 'iss' parameter value and validate it in the authorization response and the token response. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R195

V10.2.3 | V10 | OAuth Client | Verify that the OAuth client only requests the required scopes (or other authorization parameters) in requests to the authorization server. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R196

V10.3.1 | V10 | OAuth Resource Server | Verify that the resource server only accepts access tokens that are intended for use with that service (audience). The audience may be included in a structured access token (such as the 'aud' claim in JWT), or it can be checked using the token introspection endpoint. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R197

V10.3.2 | V10 | OAuth Resource Server | Verify that the resource server enforces authorization decisions based on claims from the access token that define delegated authorization. If claims such as 'sub', 'scope', and 'authorization_details' are present, they must be part of the decision. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R198

V10.3.3 | V10 | OAuth Resource Server | Verify that if an access control decision requires identifying a unique user from an access token (JWT or related token introspection response), the resource server identifies the user from claims that cannot be reassigned to other users. Typically, it means using a combination of 'iss' and 'sub' claims. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R199

V10.3.4 | V10 | OAuth Resource Server | Verify that, if the resource server requires specific authentication strength, methods, or recentness, it verifies that the presented access token satisfies these constraints. For example, if present, using the OIDC 'acr', 'amr' and 'auth_time' claims respectively. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R200

V10.3.5 | V10 | OAuth Resource Server | Verify that the resource server prevents the use of stolen access tokens or replay of access tokens (from unauthorized parties) by requiring sender-constrained access tokens, either Mutual TLS for OAuth 2 or OAuth 2 Demonstration of Proof of Possession (DPoP). | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R201

V10.4.1 | V10 | OAuth Authorization Server | Verify that the authorization server validates redirect URIs based on a client-specific allowlist of pre-registered URIs using exact string comparison. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R202

V10.4.2 | V10 | OAuth Authorization Server | Verify that, if the authorization server returns the authorization code in the authorization response, it can be used only once for a token request. For the second valid request with an authorization code that has already been used to issue an access token, the authorization server must reject a token request and revoke any issued tokens related to the authorization code. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R203

V10.4.3 | V10 | OAuth Authorization Server | Verify that the authorization code is short-lived. The maximum lifetime can be up to 10 minutes for L1 and L2 applications and up to 1 minute for L3 applications. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R204

V10.4.4 | V10 | OAuth Authorization Server | Verify that for a given client, the authorization server only allows the usage of grants that this client needs to use. Note that the grants 'token' (Implicit flow) and 'password' (Resource Owner Password Credentials flow) must no longer be used. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R205

V10.4.5 | V10 | OAuth Authorization Server | Verify that the authorization server mitigates refresh token replay attacks for public clients, preferably using sender-constrained refresh tokens, i.e., Demonstrating Proof of Possession (DPoP) or Certificate-Bound Access Tokens using mutual TLS (mTLS). For L1 and L2 applications, refresh token rotation may be used. If refresh token rotation is used, the authorization server must invalidate the refresh token after usage, and revoke all refresh tokens for that authorization if an already used and invalidated refresh token is provided. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R206

V10.4.6 | V10 | OAuth Authorization Server | Verify that, if the code grant is used, the authorization server mitigates authorization code interception attacks by requiring proof key for code exchange (PKCE). For authorization requests, the authorization server must require a valid 'code_challenge' value and must not accept a 'code_challenge_method' value of 'plain'. For a token request, it must require validation of the 'code_verifier' parameter. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R207

V10.4.7 | V10 | OAuth Authorization Server | Verify that if the authorization server supports unauthenticated dynamic client registration, it mitigates the risk of malicious client applications. It must validate client metadata such as any registered URIs, ensure the user's consent, and warn the user before processing an authorization request with an untrusted client application. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R208

V10.4.8 | V10 | OAuth Authorization Server | Verify that refresh tokens have an absolute expiration, including if sliding refresh token expiration is applied. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R209

V10.4.9 | V10 | OAuth Authorization Server | Verify that refresh tokens and reference access tokens can be revoked by an authorized user using the authorization server user interface, to mitigate the risk of malicious clients or stolen tokens. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R210

V10.4.10 | V10 | OAuth Authorization Server | Verify that confidential client is authenticated for client-to-authorized server backchannel requests such as token requests, pushed authorization requests (PAR), and token revocation requests. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R211

V10.4.11 | V10 | OAuth Authorization Server | Verify that the authorization server configuration only assigns the required scopes to the OAuth client. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R212

V10.4.12 | V10 | OAuth Authorization Server | Verify that for a given client, the authorization server only allows the 'response_mode' value that this client needs to use. For example, by having the authorization server validate this value against the expected values or by using pushed authorization request (PAR) or JWT-secured Authorization Request (JAR). | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R213

V10.4.13 | V10 | OAuth Authorization Server | Verify that grant type 'code' is always used together with pushed authorization requests (PAR). | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R214

V10.4.14 | V10 | OAuth Authorization Server | Verify that the authorization server issues only sender-constrained (Proof-of-Possession) access tokens, either with certificate-bound access tokens using mutual TLS (mTLS) or DPoP-bound access tokens (Demonstration of Proof of Possession). | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R215

V10.4.15 | V10 | OAuth Authorization Server | Verify that, for a server-side client (which is not executed on the end-user device), the authorization server ensures that the 'authorization_details' parameter value is from the client backend and that the user has not tampered with it. For example, by requiring the usage of pushed authorization request (PAR) or JWT-secured Authorization Request (JAR). | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R216

V10.4.16 | V10 | OAuth Authorization Server | Verify that the client is confidential and the authorization server requires the use of strong client authentication methods (based on public-key cryptography and resistant to replay attacks), such as mutual TLS ('tls_client_auth', 'self_signed_tls_client_auth') or private key JWT ('private_key_jwt'). | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R217

V10.5.1 | V10 | OIDC Client | Verify that the client (as the relying party) mitigates ID Token replay attacks. For example, by ensuring that the 'nonce' claim in the ID Token matches the 'nonce' value sent in the authentication request to the OpenID Provider (in OAuth2 refereed to as the authorization request sent to the authorization server). | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R218

V10.5.2 | V10 | OIDC Client | Verify that the client uniquely identifies the user from ID Token claims, usually the 'sub' claim, which cannot be reassigned to other users (for the scope of an identity provider). | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R219

V10.5.3 | V10 | OIDC Client | Verify that the client rejects attempts by a malicious authorization server to impersonate another authorization server through authorization server metadata. The client must reject authorization server metadata if the issuer URL in the authorization server metadata does not exactly match the pre-configured issuer URL expected by the client. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R220

V10.5.4 | V10 | OIDC Client | Verify that the client validates that the ID Token is intended to be used for that client (audience) by checking that the 'aud' claim from the token is equal to the 'client_id' value for the client. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R221

V10.5.5 | V10 | OIDC Client | Verify that, when using OIDC back-channel logout, the relying party mitigates denial of service through forced logout and cross-JWT confusion in the logout flow. The client must verify that the logout token is correctly typed with a value of 'logout+jwt', contains the 'event' claim with the correct member name, and does not contain a 'nonce' claim. Note that it is also recommended to have a short expiration (e.g., 2 minutes). | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R222

V10.6.1 | V10 | OpenID Provider | Verify that the OpenID Provider only allows values 'code', 'ciba', 'id_token', or 'id_token code' for response mode. Note that 'code' is preferred over 'id_token code' (the OIDC Hybrid flow), and 'token' (any Implicit flow) must not be used. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R223

V10.6.2 | V10 | OpenID Provider | Verify that the OpenID Provider mitigates denial of service through forced logout. By obtaining explicit confirmation from the end-user or, if present, validating parameters in the logout request (initiated by the relying party), such as the 'id_token_hint'. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R224

V10.7.1 | V10 | Consent Management | Verify that the authorization server ensures that the user consents to each authorization request. If the identity of the client cannot be assured, the authorization server must always explicitly prompt the user for consent. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R225

V10.7.2 | V10 | Consent Management | Verify that when the authorization server prompts for user consent, it presents sufficient and clear information about what is being consented to. When applicable, this should include the nature of the requested authorizations (typically based on scope, resource server, Rich Authorization Requests (RAR) authorization details), the identity of the authorized application, and the lifetime of these authorizations. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R226

V10.7.3 | V10 | Consent Management | Verify that the user can review, modify, and revoke consents which the user has granted through the authorization server. | Conditional — protocol-dependent

## XLSX:ASVS Candidate IDs:R227

V11.1.1 | V11 | Cryptographic Inventory and Documentation | Verify that there is a documented policy for management of cryptographic keys and a cryptographic key lifecycle that follows a key management standard such as NIST SP 800-57. This should include ensuring that keys are not overshared (for example, with more than two entities for shared secrets and more than one entity for private keys). | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R228

V11.1.2 | V11 | Cryptographic Inventory and Documentation | Verify that a cryptographic inventory is performed, maintained, regularly updated, and includes all cryptographic keys, algorithms, and certificates used by the application. It must also document where keys can and cannot be used in the system, and the types of data that can and cannot be protected using the keys. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R229

V11.1.3 | V11 | Cryptographic Inventory and Documentation | Verify that cryptographic discovery mechanisms are employed to identify all instances of cryptography in the system, including encryption, hashing, and signing operations. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R230

V11.1.4 | V11 | Cryptographic Inventory and Documentation | Verify that a cryptographic inventory is maintained. This must include a documented plan that outlines the migration path to new cryptographic standards, such as post-quantum cryptography, in order to react to future threats. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R231

V11.2.1 | V11 | Secure Cryptography Implementation | Verify that industry-validated implementations (including libraries and hardware-accelerated implementations) are used for cryptographic operations. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R232

V11.2.2 | V11 | Secure Cryptography Implementation | Verify that the application is designed with crypto agility such that random number, authenticated encryption, MAC, or hashing algorithms, key lengths, rounds, ciphers and modes can be reconfigured, upgraded, or swapped at any time, to protect against cryptographic breaks. Similarly, it must also be possible to replace keys and passwords and re-encrypt data. This will allow for seamless upgrades to post-quantum cryptography (PQC), once high-assurance implementations of approved PQC schemes or standards are widely available. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R233

V11.2.3 | V11 | Secure Cryptography Implementation | Verify that all cryptographic primitives utilize a minimum of 128-bits of security based on the algorithm, key size, and configuration. For example, a 256-bit ECC key provides roughly 128 bits of security where RSA requires a 3072-bit key to achieve 128 bits of security. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R234

V11.2.4 | V11 | Secure Cryptography Implementation | Verify that all cryptographic operations are constant-time, with no 'short-circuit' operations in comparisons, calculations, or returns, to avoid leaking information. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R235

V11.2.5 | V11 | Secure Cryptography Implementation | Verify that all cryptographic modules fail securely, and errors are handled in a way that does not enable vulnerabilities, such as Padding Oracle attacks. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R236

V11.3.1 | V11 | Encryption Algorithms | Verify that insecure block modes (e.g., ECB) and weak padding schemes (e.g., PKCS#1 v1.5) are not used. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R237

V11.3.2 | V11 | Encryption Algorithms | Verify that only approved ciphers and modes such as AES with GCM are used. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R238

V11.3.3 | V11 | Encryption Algorithms | Verify that encrypted data is protected against unauthorized modification preferably by using an approved authenticated encryption method or by combining an approved encryption method with an approved MAC algorithm. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R239

V11.3.4 | V11 | Encryption Algorithms | Verify that nonces, initialization vectors, and other single-use numbers are not used for more than one encryption key and data-element pair. The method of generation must be appropriate for the algorithm being used. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R240

V11.3.5 | V11 | Encryption Algorithms | Verify that any combination of an encryption algorithm and a MAC algorithm is operating in encrypt-then-MAC mode. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R241

V11.4.1 | V11 | Hashing and Hash-based Functions | Verify that only approved hash functions are used for general cryptographic use cases, including digital signatures, HMAC, KDF, and random bit generation. Disallowed hash functions, such as MD5, must not be used for any cryptographic purpose. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R242

V11.4.2 | V11 | Hashing and Hash-based Functions | Verify that passwords are stored using an approved, computationally intensive, key derivation function (also known as a "password hashing function"), with parameter settings configured based on current guidance. The settings should balance security and performance to make brute-force attacks sufficiently challenging for the required level of security. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R243

V11.4.3 | V11 | Hashing and Hash-based Functions | Verify that hash functions used in digital signatures, as part of data authentication or data integrity are collision resistant and have appropriate bit-lengths. If collision resistance is required, the output length must be at least 256 bits. If only resistance to second pre-image attacks is required, the output length must be at least 128 bits. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R244

V11.4.4 | V11 | Hashing and Hash-based Functions | Verify that the application uses approved key derivation functions with key stretching parameters when deriving secret keys from passwords. The parameters in use must balance security and performance to prevent brute-force attacks from compromising the resulting cryptographic key. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R245

V11.5.1 | V11 | Random Values | Verify that all random numbers and strings which are intended to be non-guessable must be generated using a cryptographically secure pseudo-random number generator (CSPRNG) and have at least 128 bits of entropy. Note that UUIDs do not respect this condition. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R246

V11.5.2 | V11 | Random Values | Verify that the random number generation mechanism in use is designed to work securely, even under heavy demand. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R247

V11.6.1 | V11 | Public Key Cryptography | Verify that only approved cryptographic algorithms and modes of operation are used for key generation and seeding, and digital signature generation and verification. Key generation algorithms must not generate insecure keys vulnerable to known attacks, for example, RSA keys which are vulnerable to Fermat factorization. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R248

V11.6.2 | V11 | Public Key Cryptography | Verify that approved cryptographic algorithms are used for key exchange (such as Diffie-Hellman) with a focus on ensuring that key exchange mechanisms use secure parameters. This will prevent attacks on the key establishment process which could lead to adversary-in-the-middle attacks or cryptographic breaks. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R249

V11.7.1 | V11 | In-Use Data Cryptography | Verify that full memory encryption is in use that protects sensitive data while it is in use, preventing access by unauthorized users or processes. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R250

V11.7.2 | V11 | In-Use Data Cryptography | Verify that data minimization ensures the minimal amount of data is exposed during processing, and ensure that data is encrypted immediately after use or as soon as feasible. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R251

V12.1.1 | V12 | General TLS Security Guidance | Verify that only the latest recommended versions of the TLS protocol are enabled, such as TLS 1.2 and TLS 1.3. The latest version of the TLS protocol must be the preferred option. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R252

V12.1.2 | V12 | General TLS Security Guidance | Verify that only recommended cipher suites are enabled, with the strongest cipher suites set as preferred. L3 applications must only support cipher suites which provide forward secrecy. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R253

V12.1.3 | V12 | General TLS Security Guidance | Verify that the application validates that mTLS client certificates are trusted before using the certificate identity for authentication or authorization. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R254

V12.1.4 | V12 | General TLS Security Guidance | Verify that proper certification revocation, such as Online Certificate Status Protocol (OCSP) Stapling, is enabled and configured. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R255

V12.1.5 | V12 | General TLS Security Guidance | Verify that Encrypted Client Hello (ECH) is enabled in the application's TLS settings to prevent exposure of sensitive metadata, such as the Server Name Indication (SNI), during TLS handshake processes. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R256

V12.2.1 | V12 | HTTPS Communication with External Facing Services | Verify that TLS is used for all connectivity between a client and external facing, HTTP-based services, and does not fall back to insecure or unencrypted communications. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R257

V12.2.2 | V12 | HTTPS Communication with External Facing Services | Verify that external facing services use publicly trusted TLS certificates. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R258

V12.3.1 | V12 | General Service to Service Communication Security | Verify that an encrypted protocol such as TLS is used for all inbound and outbound connections to and from the application, including monitoring systems, management tools, remote access and SSH, middleware, databases, mainframes, partner systems, or external APIs. The server must not fall back to insecure or unencrypted protocols. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R259

V12.3.2 | V12 | General Service to Service Communication Security | Verify that TLS clients validate certificates received before communicating with a TLS server. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R260

V12.3.3 | V12 | General Service to Service Communication Security | Verify that TLS or another appropriate transport encryption mechanism used for all connectivity between internal, HTTP-based services within the application, and does not fall back to insecure or unencrypted communications. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R261

V12.3.4 | V12 | General Service to Service Communication Security | Verify that TLS connections between internal services use trusted certificates. Where internally generated or self-signed certificates are used, the consuming service must be configured to only trust specific internal CAs and specific self-signed certificates. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R262

V12.3.5 | V12 | General Service to Service Communication Security | Verify that services communicating internally within a system (intra-service communications) use strong authentication to ensure that each endpoint is verified. Strong authentication methods, such as TLS client authentication, must be employed to ensure identity, using public-key infrastructure and mechanisms that are resistant to replay attacks. For microservice architectures, consider using a service mesh to simplify certificate management and enhance security. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R263

V13.1.1 | V13 | Configuration Documentation | Verify that all communication needs for the application are documented. This must include external services which the application relies upon and cases where an end user might be able to provide an external location to which the application will then connect. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R264

V13.1.2 | V13 | Configuration Documentation | Verify that for each service the application uses, the documentation defines the maximum number of concurrent connections (e.g., connection pool limits) and how the application behaves when that limit is reached, including any fallback or recovery mechanisms, to prevent denial of service conditions. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R265

V13.1.3 | V13 | Configuration Documentation | Verify that the application documentation defines resource‑management strategies for every external system or service it uses (e.g., databases, file handles, threads, HTTP connections). This should include resource‑release procedures, timeout settings, failure handling, and where retry logic is implemented, specifying retry limits, delays, and back‑off algorithms. For synchronous HTTP request–response operations it should mandate short timeouts and either disable retries or strictly limit retries to prevent cascading delays and resource exhaustion. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R266

V13.1.4 | V13 | Configuration Documentation | Verify that the application's documentation defines the secrets that are critical for the security of the application and a schedule for rotating them, based on the organization's threat model and business requirements. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R267

V13.2.1 | V13 | Backend Communication Configuration | Verify that communications between backend application components that don't support the application's standard user session mechanism, including APIs, middleware, and data layers, are authenticated. Authentication must use individual service accounts, short-term tokens, or certificate-based authentication and not unchanging credentials such as passwords, API keys, or shared accounts with privileged access. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R268

V13.2.2 | V13 | Backend Communication Configuration | Verify that communications between backend application components, including local or operating system services, APIs, middleware, and data layers, are performed with accounts assigned the least necessary privileges. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R269

V13.2.3 | V13 | Backend Communication Configuration | Verify that if a credential has to be used for service authentication, the credential being used by the consumer is not a default credential (e.g., root/root or admin/admin). | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R270

V13.2.4 | V13 | Backend Communication Configuration | Verify that an allowlist is used to define the external resources or systems with which the application is permitted to communicate (e.g., for outbound requests, data loads, or file access). This allowlist can be implemented at the application layer, web server, firewall, or a combination of different layers. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R271

V13.2.5 | V13 | Backend Communication Configuration | Verify that the web or application server is configured with an allowlist of resources or systems to which the server can send requests or load data or files from. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R272

V13.2.6 | V13 | Backend Communication Configuration | Verify that where the application connects to separate services, it follows the documented configuration for each connection, such as maximum parallel connections, behavior when maximum allowed connections is reached, connection timeouts, and retry strategies. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R273

V13.3.1 | V13 | Secret Management | Verify that a secrets management solution, such as a key vault, is used to securely create, store, control access to, and destroy backend secrets. These could include passwords, key material, integrations with databases and third-party systems, keys and seeds for time-based tokens, other internal secrets, and API keys. Secrets must not be included in application source code or included in build artifacts. For an L3 application, this must involve a hardware-backed solution such as an HSM. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R274

V13.3.2 | V13 | Secret Management | Verify that access to secret assets adheres to the principle of least privilege. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R275

V13.3.3 | V13 | Secret Management | Verify that all cryptographic operations are performed using an isolated security module (such as a vault or hardware security module) to securely manage and protect key material from exposure outside of the security module. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R276

V13.3.4 | V13 | Secret Management | Verify that secrets are configured to expire and be rotated based on the application's documentation. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R277

V13.4.1 | V13 | Unintended Information Leakage | Verify that the application is deployed either without any source control metadata, including the .git or .svn folders, or in a way that these folders are inaccessible both externally and to the application itself. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R278

V13.4.2 | V13 | Unintended Information Leakage | Verify that debug modes are disabled for all components in production environments to prevent exposure of debugging features and information leakage. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R279

V13.4.3 | V13 | Unintended Information Leakage | Verify that web servers do not expose directory listings to clients unless explicitly intended. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R280

V13.4.4 | V13 | Unintended Information Leakage | Verify that using the HTTP TRACE method is not supported in production environments, to avoid potential information leakage. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R281

V13.4.5 | V13 | Unintended Information Leakage | Verify that documentation (such as for internal APIs) and monitoring endpoints are not exposed unless explicitly intended. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R282

V13.4.6 | V13 | Unintended Information Leakage | Verify that the application does not expose detailed version information of backend components. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R283

V13.4.7 | V13 | Unintended Information Leakage | Verify that the web tier is configured to only serve files with specific file extensions to prevent unintentional information, configuration, and source code leakage. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R284

V14.1.1 | V14 | Data Protection Documentation | Verify that all sensitive data created and processed by the application has been identified and classified into protection levels. This includes data that is only encoded and therefore easily decoded, such as Base64 strings or the plaintext payload inside a JWT. Protection levels need to take into account any data protection and privacy regulations and standards which the application is required to comply with. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R285

V14.1.2 | V14 | Data Protection Documentation | Verify that all sensitive data protection levels have a documented set of protection requirements. This must include (but not be limited to) requirements related to general encryption, integrity verification, retention, how the data is to be logged, access controls around sensitive data in logs, database-level encryption, privacy and privacy-enhancing technologies to be used, and other confidentiality requirements. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R286

V14.2.1 | V14 | General Data Protection | Verify that sensitive data is only sent to the server in the HTTP message body or header fields, and that the URL and query string do not contain sensitive information, such as an API key or session token. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R287

V14.2.2 | V14 | General Data Protection | Verify that the application prevents sensitive data from being cached in server components, such as load balancers and application caches, or ensures that the data is securely purged after use. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R288

V14.2.3 | V14 | General Data Protection | Verify that defined sensitive data is not sent to untrusted parties (e.g., user trackers) to prevent unwanted collection of data outside of the application's control. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R289

V14.2.4 | V14 | General Data Protection | Verify that controls around sensitive data related to encryption, integrity verification, retention, how the data is to be logged, access controls around sensitive data in logs, privacy and privacy-enhancing technologies, are implemented as defined in the documentation for the specific data's protection level. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R290

V14.2.5 | V14 | General Data Protection | Verify that caching mechanisms are configured to only cache responses which have the expected content type for that resource and do not contain sensitive, dynamic content. The web server should return a 404 or 302 response when a non-existent file is accessed rather than returning a different, valid file. This should prevent Web Cache Deception attacks. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R291

V14.2.6 | V14 | General Data Protection | Verify that the application only returns the minimum required sensitive data for the application's functionality. For example, only returning some of the digits of a credit card number and not the full number. If the complete data is required, it should be masked in the user interface unless the user specifically views it. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R292

V14.2.7 | V14 | General Data Protection | Verify that sensitive information is subject to data retention classification, ensuring that outdated or unnecessary data is deleted automatically, on a defined schedule, or as the situation requires. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R293

V14.2.8 | V14 | General Data Protection | Verify that sensitive information is removed from the metadata of user-submitted files unless storage is consented to by the user. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R294

V14.3.1 | V14 | Client-side Data Protection | Verify that authenticated data is cleared from client storage, such as the browser DOM, after the client or session is terminated. The 'Clear-Site-Data' HTTP response header field may be able to help with this but the client-side should also be able to clear up if the server connection is not available when the session is terminated. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R295

V14.3.2 | V14 | Client-side Data Protection | Verify that the application sets sufficient anti-caching HTTP response header fields (i.e., Cache-Control: no-store) so that sensitive data is not cached in browsers. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R296

V14.3.3 | V14 | Client-side Data Protection | Verify that data stored in browser storage (such as localStorage, sessionStorage, IndexedDB, or cookies) does not contain sensitive data, with the exception of session tokens. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R297

V15.1.1 | V15 | Secure Coding and Architecture Documentation | Verify that application documentation defines risk based remediation time frames for 3rd party component versions with vulnerabilities and for updating libraries in general, to minimize the risk from these components. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R298

V15.1.2 | V15 | Secure Coding and Architecture Documentation | Verify that an inventory catalog, such as software bill of materials (SBOM), is maintained of all third-party libraries in use, including verifying that components come from pre-defined, trusted, and continually maintained repositories. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R299

V15.1.3 | V15 | Secure Coding and Architecture Documentation | Verify that the application documentation identifies functionality which is time-consuming or resource-demanding. This must include how to prevent a loss of availability due to overusing this functionality and how to avoid a situation where building a response takes longer than the consumer's timeout. Potential defenses may include asynchronous processing, using queues, and limiting parallel processes per user and per application. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R300

V15.1.4 | V15 | Secure Coding and Architecture Documentation | Verify that application documentation highlights third-party libraries which are considered to be "risky components". | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R301

V15.1.5 | V15 | Secure Coding and Architecture Documentation | Verify that application documentation highlights parts of the application where "dangerous functionality" is being used. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R302

V15.2.1 | V15 | Security Architecture and Dependencies | Verify that the application only contains components which have not breached the documented update and remediation time frames. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R303

V15.2.2 | V15 | Security Architecture and Dependencies | Verify that the application has implemented defenses against loss of availability due to functionality which is time-consuming or resource-demanding, based on the documented security decisions and strategies for this. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R304

V15.2.3 | V15 | Security Architecture and Dependencies | Verify that the production environment only includes functionality that is required for the application to function, and does not expose extraneous functionality such as test code, sample snippets, and development functionality. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R305

V15.2.4 | V15 | Security Architecture and Dependencies | Verify that third-party components and all of their transitive dependencies are included from the expected repository, whether internally owned or an external source, and that there is no risk of a dependency confusion attack. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R306

V15.2.5 | V15 | Security Architecture and Dependencies | Verify that the application implements additional protections around parts of the application which are documented as containing "dangerous functionality" or using third-party libraries considered to be "risky components". This could include techniques such as sandboxing, encapsulation, containerization or network level isolation to delay and deter attackers who compromise one part of an application from pivoting elsewhere in the application. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R307

V15.3.1 | V15 | Defensive Coding | Verify that the application only returns the required subset of fields from a data object. For example, it should not return an entire data object, as some individual fields should not be accessible to users. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R308

V15.3.2 | V15 | Defensive Coding | Verify that where the application backend makes calls to external URLs, it is configured to not follow redirects unless it is intended functionality. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R309

V15.3.3 | V15 | Defensive Coding | Verify that the application has countermeasures to protect against mass assignment attacks by limiting allowed fields per controller and action, e.g., it is not possible to insert or update a field value when it was not intended to be part of that action. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R310

V15.3.4 | V15 | Defensive Coding | Verify that all proxying and middleware components transfer the user's original IP address correctly using trusted data fields that cannot be manipulated by the end user, and the application and web server use this correct value for logging and security decisions such as rate limiting, taking into account that even the original IP address may not be reliable due to dynamic IPs, VPNs, or corporate firewalls. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R311

V15.3.5 | V15 | Defensive Coding | Verify that the application explicitly ensures that variables are of the correct type and performs strict equality and comparator operations. This is to avoid type juggling or type confusion vulnerabilities caused by the application code making an assumption about a variable type. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R312

V15.3.6 | V15 | Defensive Coding | Verify that JavaScript code is written in a way that prevents prototype pollution, for example, by using Set() or Map() instead of object literals. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R313

V15.3.7 | V15 | Defensive Coding | Verify that the application has defenses against HTTP parameter pollution attacks, particularly if the application framework makes no distinction about the source of request parameters (query string, body parameters, cookies, or header fields). | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R314

V15.4.1 | V15 | Safe Concurrency | Verify that shared objects in multi-threaded code (such as caches, files, or in-memory objects accessed by multiple threads) are accessed safely by using thread-safe types and synchronization mechanisms like locks or semaphores to avoid race conditions and data corruption. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R315

V15.4.2 | V15 | Safe Concurrency | Verify that checks on a resource's state, such as its existence or permissions, and the actions that depend on them are performed as a single atomic operation to prevent time-of-check to time-of-use (TOCTOU) race conditions. For example, checking if a file exists before opening it, or verifying a user’s access before granting it. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R316

V15.4.3 | V15 | Safe Concurrency | Verify that locks are used consistently to avoid threads getting stuck, whether by waiting on each other or retrying endlessly, and that locking logic stays within the code responsible for managing the resource to ensure locks cannot be inadvertently or maliciously modified by external classes or code. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R317

V15.4.4 | V15 | Safe Concurrency | Verify that resource allocation policies prevent thread starvation by ensuring fair access to resources, such as by leveraging thread pools, allowing lower-priority threads to proceed within a reasonable timeframe. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R318

V16.1.1 | V16 | Security Logging Documentation | Verify that an inventory exists documenting the logging performed at each layer of the application's technology stack, what events are being logged, log formats, where that logging is stored, how it is used, how access to it is controlled, and for how long logs are kept. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R319

V16.2.1 | V16 | General Logging | Verify that each log entry includes necessary metadata (such as when, where, who, what) that would allow for a detailed investigation of the timeline when an event happens. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R320

V16.2.2 | V16 | General Logging | Verify that time sources for all logging components are synchronized, and that timestamps in security event metadata use UTC or include an explicit time zone offset. UTC is recommended to ensure consistency across distributed systems and to prevent confusion during daylight saving time transitions. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R321

V16.2.3 | V16 | General Logging | Verify that the application only stores or broadcasts logs to the files and services that are documented in the log inventory. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R322

V16.2.4 | V16 | General Logging | Verify that logs can be read and correlated by the log processor that is in use, preferably by using a common logging format. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R323

V16.2.5 | V16 | General Logging | Verify that when logging sensitive data, the application enforces logging based on the data's protection level. For example, it may not be allowed to log certain data, such as credentials or payment details. Other data, such as session tokens, may only be logged by being hashed or masked, either in full or partially. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R324

V16.3.1 | V16 | Security Events | Verify that all authentication operations are logged, including successful and unsuccessful attempts. Additional metadata, such as the type of authentication or factors used, should also be collected. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R325

V16.3.2 | V16 | Security Events | Verify that failed authorization attempts are logged. For L3, this must include logging all authorization decisions, including logging when sensitive data is accessed (without logging the sensitive data itself). | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R326

V16.3.3 | V16 | Security Events | Verify that the application logs the security events that are defined in the documentation and also logs attempts to bypass the security controls, such as input validation, business logic, and anti-automation. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R327

V16.3.4 | V16 | Security Events | Verify that the application logs unexpected errors and security control failures such as backend TLS failures. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R328

V16.4.1 | V16 | Log Protection | Verify that all logging components appropriately encode data to prevent log injection. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R329

V16.4.2 | V16 | Log Protection | Verify that logs are protected from unauthorized access and cannot be modified. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R330

V16.4.3 | V16 | Log Protection | Verify that logs are securely transmitted to a logically separate system for analysis, detection, alerting, and escalation. The aim is to ensure that if the application is breached, the logs are not compromised. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R331

V16.5.1 | V16 | Error Handling | Verify that a generic message is returned to the consumer when an unexpected or security-sensitive error occurs, ensuring no exposure of sensitive internal system data such as stack traces, queries, secret keys, and tokens. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R332

V16.5.2 | V16 | Error Handling | Verify that the application continues to operate securely when external resource access fails, for example, by using patterns such as circuit breakers or graceful degradation. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R333

V16.5.3 | V16 | Error Handling | Verify that the application fails gracefully and securely, including when an exception occurs, preventing fail-open conditions such as processing a transaction despite errors resulting from validation logic. | Candidate — select by implemented feature

## XLSX:ASVS Candidate IDs:R334

V16.5.4 | V16 | Error Handling | Verify that a "last resort" error handler is defined which will catch all unhandled exceptions. This is both to avoid losing error details that must go to log files and to ensure that an error does not take down the entire application process, leading to a loss of availability. | Candidate — select by implemented feature

## XLSX:SSDF Practice Mapping:R1

Version status | Practice/task ID | Scenario relevance

## XLSX:SSDF Practice Mapping:R2

Final v1.1 baseline | PO.1.1 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R3

Final v1.1 baseline | PO.1.2 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R4

Final v1.1 baseline | PO.1.3 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R5

Final v1.1 baseline | PO.2.1 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R6

Final v1.1 baseline | PO.2.2 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R7

Final v1.1 baseline | PO.2.3 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R8

Final v1.1 baseline | PO.3.1 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R9

Final v1.1 baseline | PO.3.2 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R10

Final v1.1 baseline | PO.3.3 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R11

Final v1.1 baseline | PO.4.1 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R12

Final v1.1 baseline | PO.4.2 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R13

Final v1.1 baseline | PO.5.1 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R14

Final v1.1 baseline | PO.5.2 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R15

Final v1.1 baseline | PS.1.1 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R16

Final v1.1 baseline | PS.2.1 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R17

Final v1.1 baseline | PS.3.1 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R18

Final v1.1 baseline | PS.3.2 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R19

Final v1.1 baseline | PW.1.1 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R20

Final v1.1 baseline | PW.1.2 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R21

Final v1.1 baseline | PW.1.3 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R22

Final v1.1 baseline | PW.2.1 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R23

Final v1.1 baseline | PW.3.1 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R24

Final v1.1 baseline | PW.3.2 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R25

Final v1.1 baseline | PW.4.1 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R26

Final v1.1 baseline | PW.4.2 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R27

Final v1.1 baseline | PW.4.3 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R28

Final v1.1 baseline | PW.4.4 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R29

Final v1.1 baseline | PW.4.5 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R30

Final v1.1 baseline | PW.5.1 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R31

Final v1.1 baseline | PW.5.2 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R32

Final v1.1 baseline | PW.6.1 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R33

Final v1.1 baseline | PW.6.2 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R34

Final v1.1 baseline | PW.7.1 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R35

Final v1.1 baseline | PW.7.2 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R36

Final v1.1 baseline | PW.8.1 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R37

Final v1.1 baseline | PW.8.2 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R38

Final v1.1 baseline | PW.9.1 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R39

Final v1.1 baseline | PW.9.2 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R40

Final v1.1 baseline | RV.1.1 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R41

Final v1.1 baseline | RV.1.2 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R42

Final v1.1 baseline | RV.1.3 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R43

Final v1.1 baseline | RV.2.1 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R44

Final v1.1 baseline | RV.2.2 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R45

Final v1.1 baseline | RV.3.1 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R46

Final v1.1 baseline | RV.3.2 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R47

Final v1.1 baseline | RV.3.3 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R48

Final v1.1 baseline | RV.3.4 | Vendor governance, software protection, secure design/build/test/release, vulnerability response; tailor task to vendor SDLC.

## XLSX:SSDF Practice Mapping:R49

v1.2 Initial Public Draft addition | PO.6.1 | Draft-only addition; consider in planning, do not label as final baseline requirement.

## XLSX:SSDF Practice Mapping:R50

v1.2 Initial Public Draft addition | PO.6.2 | Draft-only addition; consider in planning, do not label as final baseline requirement.

## XLSX:SSDF Practice Mapping:R51

v1.2 Initial Public Draft addition | PO.6.3 | Draft-only addition; consider in planning, do not label as final baseline requirement.

## XLSX:SSDF Practice Mapping:R52

v1.2 Initial Public Draft addition | PS.4.1 | Draft-only addition; consider in planning, do not label as final baseline requirement.

## XLSX:SSDF Practice Mapping:R53

v1.2 Initial Public Draft addition | PS.4.2 | Draft-only addition; consider in planning, do not label as final baseline requirement.

## XLSX:SSDF Practice Mapping:R54

v1.2 Initial Public Draft addition | PS.4.3 | Draft-only addition; consider in planning, do not label as final baseline requirement.

## XLSX:SSDF Practice Mapping:R55

v1.2 Initial Public Draft addition | PS.4.4 | Draft-only addition; consider in planning, do not label as final baseline requirement.

## XLSX:Threat Register:R1

Threat ID | STRIDE category | Affected element/flow | Threat action/failure path | Scenario evidence and status | Potential effect | Safeguards/unknowns | Applicability/uncertainty

## XLSX:Threat Register:R2

T-01 | Information Disclosure | Customer-case DB / case-read API / customer boundary | A customer manipulates a case identifier or request context to read another customer's case or attachment. | §§3–5: customers view case history and DB contains PII; object-level enforcement not described. Stated facts + control unknown. | Cross-account disclosure of customer case data and attachments. | Constraint: customer data must not be exposed between accounts; authorization implementation unknown. | Applicable; exact object authorization model unknown.

## XLSX:Threat Register:R3

T-02 | Tampering | Case update API / customer and agent workflows | A user alters case fields or attachments outside their permitted ownership/assignment. | §3: customers create cases; agents update assigned cases. Stated facts; server-side enforcement unknown. | Unauthorized alteration of case records or support workflow. | Role and assignment model not supplied. | Applicable.

## XLSX:Threat Register:R4

T-03 | Spoofing | External IdP / federation trust boundary | An attacker or misconfigured relying party accepts forged, misbound or replayed identity assertions/tokens. | §5: external IdP provides SSO/MFA. Protocol, issuer/audience validation and assurance unknown. | Impersonation of customer or workforce identity. | SSO/MFA stated; effectiveness and configuration unknown. | Conditional on federation protocol/configuration.

## XLSX:Threat Register:R5

T-04 | Elevation of Privilege | Admin role/configuration functions | A customer, agent or manager obtains administrator privileges through role assignment or authorization flaws. | §3: admins manage roles; managers reassign cases; role model and approval controls unknown. | Unauthorized configuration changes, access grants or data access. | MFA desired for privileged access; enforcement not evidenced. | Applicable.

## XLSX:Threat Register:R6

T-05 | Spoofing | Web session / token boundary | A stolen or replayed session/token is used to impersonate a legitimate user. | §7: session timeout undecided; SSO present. Token/cookie handling unknown. | Unauthorized account and case access. | Session controls unspecified. | Applicable; exploit path depends on session design.

## XLSX:Threat Register:R7

T-06 | Tampering | Attachment upload and storage path | A customer uploads a crafted file or content that is processed or served in an unsafe form. | §§1,3,7: attachments supported; malware scanning undefined. | Malicious content execution, stored-content compromise or downstream user exposure. | Scanning and file validation undefined. | Applicable.

## XLSX:Threat Register:R8

T-07 | Information Disclosure | Attachment retrieval / file metadata | An attachment or its metadata is exposed across accounts or contains unintended sensitive metadata. | §§3–4: attachments and PII; access/metadata handling unknown. | Disclosure of customer documents or metadata. | Cross-account non-disclosure constraint; implementation unknown. | Applicable.

## XLSX:Threat Register:R9

T-08 | Denial of Service | Public web/API endpoints | Automated requests or expensive operations exhaust application/API resources. | §§3,6–7: public API, business-hours availability, rate limits undefined. | Portal degradation or outage for customers and staff. | Availability constraint; no rate-limit decision. | Applicable.

## XLSX:Threat Register:R10

T-09 | Denial of Service | WAF/reverse proxy and public tier | Traffic flood or abusive request patterns overwhelm the edge or application tier. | §5: internet-facing WAF/reverse proxy; capacity/DoS behavior unspecified. | Loss of portal availability. | WAF exists in architecture; protection configuration/capacity unknown. | Applicable; exact threat capability/mitigations unknown.

## XLSX:Threat Register:R11

T-10 | Spoofing | Application services↔CRM service account | An unauthorized party impersonates the application or CRM service identity. | §§4–5: API credentials and CRM service-account integration; auth method unknown. | Unauthorized CRM access or data exchange. | Service-account integration stated; credential scope/lifecycle unknown. | Applicable.

## XLSX:Threat Register:R12

T-11 | Tampering | CRM integration data flow | An attacker modifies requests/responses or exploits excessive integration permissions. | §3–5: internal CRM integration; data contract and integrity controls unknown. | Corrupted CRM/case data or unauthorized transactions. | No protocol, scope or validation details. | Conditional on exchanged operations and trust controls.

## XLSX:Threat Register:R13

T-12 | Spoofing | Application services↔email/SMS provider | An attacker uses stolen notification credentials or impersonates the integration. | §§3–5: external provider and API credentials; credential controls unknown. | Unauthorized notifications, provider abuse or account compromise. | Provider and credential handling unspecified. | Applicable.

## XLSX:Threat Register:R14

T-13 | Information Disclosure | Notification content / external provider | Sensitive case data is included in messages or exposed to an unintended recipient/provider. | §3: notifications; §4: PII/case data. Message content unknown. | Disclosure through email/SMS or external processing. | Payload minimization and recipient verification unknown. | Conditional; depends on content and provider processing.

## XLSX:Threat Register:R15

T-14 | Elevation of Privilege | Role and configuration management | A lower-privileged user changes roles or configuration to gain additional authority. | §3: administrators manage configuration and roles; authorization workflow unknown. | Privilege escalation and persistent access. | MFA desired for privileged access; not evidence of authorization safeguards. | Applicable.

## XLSX:Threat Register:R16

T-15 | Repudiation | Admin and support actions / audit trail | A privileged user disputes a role change, case reassignment or sensitive record modification because logs lack attributable evidence. | §4: audit logs; §6: administrative accountability required; event coverage/protection unknown. | Investigation and accountability failure. | Central logging exists; sufficiency and integrity unknown. | Applicable.

## XLSX:Threat Register:R17

T-16 | Spoofing | Vendor troubleshooting access | A person uses an unapproved, shared or compromised vendor identity to access operations. | §6–7: vendor requests access; method/duration unspecified. | Unauthorized operational access and potential compromise. | No approved access method specified. | Applicable; access route itself unknown.

## XLSX:Threat Register:R18

T-17 | Elevation of Privilege | Vendor operational access | Vendor access exceeds troubleshooting scope or persists beyond need. | §6–7: vendor requests operational access; scope/duration unknown. | Unauthorized configuration/data access or persistence. | Access method and duration unresolved. | Applicable.

## XLSX:Threat Register:R19

T-18 | Information Disclosure | PII database, attachments, backups, logs | Sensitive information is accessed by an unauthorized party or over-shared in logs/exports/backups. | §4: PII and attachments; §5: DB/log/backup; retention and protection decisions incomplete. | Customer privacy/confidentiality impact. | Separate backups and SIEM stated; encryption/access/retention unknown. | Applicable.

## XLSX:Threat Register:R20

T-19 | Tampering | Database, application configuration, backups | Unauthorized changes to case data, application configuration or backup contents go undetected. | §4–5: DB/config/backups; integrity controls not described. | Data corruption, malicious persistence or unreliable recovery. | Daily/separate backups stated; immutability undecided. | Applicable.

## XLSX:Threat Register:R21

T-20 | Repudiation | Application logs / SIEM | An actor denies an action because logs omit identity, timestamp, object, outcome or cannot be trusted. | §4–5: audit logs sent to SIEM; §6: accountability requirement. | Inability to reconstruct administrative/security events. | Central logging stated; event schema, time sync, access and retention unknown. | Applicable.

## XLSX:Threat Register:R22

T-21 | Information Disclosure | Logs and SIEM | Credentials, tokens or excessive PII are captured in logs or exposed to unauthorized log readers. | §4–5: logs and SIEM; logged fields/access unknown. | Secondary disclosure of sensitive information. | No logging data-minimization details. | Applicable.

## XLSX:Threat Register:R23

T-22 | Denial of Service | Backup/recovery path | Backup failure, deletion or inaccessible recovery copies prevents restoration after accidental deletion/ransomware. | §4–6: daily backups; recovery required; immutability undecided. | Extended outage or permanent loss of case data. | Backups stored separately; integrity/immutability/restore tests unknown. | Applicable.

## XLSX:Threat Register:R24

T-23 | Tampering | Backup storage | An attacker or compromised privileged identity alters/deletes backups, undermining recovery. | §4–7: daily separate backups; immutability undecided. | Recovery copies unusable or maliciously altered. | Separate storage stated; immutability/access controls unknown. | Applicable.

## XLSX:Threat Register:R25

T-24 | Tampering | Vendor source code/build/release | A vulnerable or malicious code/dependency change is introduced into the portal or release pipeline. | §2: small outsourced vendor; development controls not specified. | Compromise of application behavior, data or service availability. | Vendor development process and release evidence unknown. | Applicable; precise pipeline not supplied.

## XLSX:Threat Register:R26

T-25 | Elevation of Privilege | Build/release and deployment authority | An unauthorized developer/vendor account changes production code or configuration. | §2, §4–5: outsourced development and configuration assets; deployment separation unknown. | Unauthorized production changes or privileged execution. | No release/change-control details. | Applicable; access model unknown.

## XLSX:Threat Register:R27

T-26 | Information Disclosure | DMZ/public tier↔private services boundary | A misconfigured route or service exposes private application/database functions to the public tier or internet beyond intended paths. | §5 and diagram: public web/API separated from private services; allowed paths/rules not specified. | Exposure of internal services or PII. | Segmentation is stated; enforcement and rule set unknown. | Applicable; no specific misconfiguration established.

## XLSX:Threat Register:R28

T-27 | Tampering | Web/API inputs and business logic | Malformed or malicious input alters queries, commands, workflow state or server-side objects. | §3: registration, cases, uploads, reports and API; input-handling design unknown. | Data manipulation, unauthorized actions or application compromise. | Validation/encoding practices not described. | Applicable.

## XLSX:Threat Register:R29

T-28 | Tampering | Third-party libraries and runtime components | A vulnerable or unsupported dependency is exploited or modified. | §2: vendor-built application; component inventory/remediation not described. | Application compromise or service disruption. | Dependency governance unknown. | Applicable; component inventory absent.

## XLSX:Threat Register:R30

T-29 | Denial of Service | IdP/CRM/email-SMS external dependencies | Failure or resource exhaustion at a dependency blocks a critical portal workflow. | §3, §5–6: external IdP/CRM/notification dependencies; business-hours availability required. | Login, case handling or notification workflow disruption. | Failure modes/timeouts/retries and criticality unknown. | Conditional by dependency and workflow.

## XLSX:Threat Register:R31

T-30 | Information Disclosure | Retention and disposal across data stores | Data persists beyond approved need in cases, attachments, logs or backups. | §4, §7: data assets and retention period undefined. | Unnecessary exposure and expanded breach impact. | Retention decision absent. | Applicable; schedule/legal requirements unknown.

## XLSX:Threat Register:R32

T-31 | Spoofing | Customer/staff/vendor account lifecycle | An orphaned, weakly verified or improperly recovered account is used to impersonate a legitimate user. | §3, §5–7: multiple account classes; lifecycle/recovery unspecified. | Unauthorized access under a valid identity. | External IdP/SSO/MFA stated; lifecycle details unknown. | Applicable; specific weakness not established.

## XLSX:Threat Register:R33

T-32 | Denial of Service | Central logging/SIEM pipeline | Logging failure or overload removes visibility or degrades application operation if logging is synchronous/critical. | §2, §5: centralized logging exists; failure behavior unknown. | Loss of investigation evidence or application degradation. | SIEM destination stated; buffering/failure behavior unknown. | Conditional; architecture behavior unknown.

## XLSX:Threat Register:R34

T-33 | Information Disclosure | Manager reports / reassignment | Reports or manager access expose more customer data than necessary or outside managerial scope. | §3: managers view reports and reassign cases; report fields and authorization unknown. | Excessive disclosure of customer records. | Role boundaries unspecified. | Applicable; report content/export unknown.

## XLSX:Threat Register:R35

T-34 | Information Disclosure | Error responses and exception paths | Detailed errors expose stack traces, secrets, internal topology or sensitive data. | §5: application and integrations; error behavior not specified. | Information disclosure aiding further attacks. | No error-handling design stated. | Applicable; actual messages unknown.
