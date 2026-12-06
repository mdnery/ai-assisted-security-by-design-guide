# IT Scenario Input

Insert only the scenario text below into the `<scenario>` placeholder in `00_Paste_Ready_Scenario_Evaluation_Prompt.md`. Supply the applicable source files and the STRIDE method input separately, as directed by the prompt template.

## Case: Customer Support and Service Portal

### 1. Purpose

A mid-sized organization is introducing a customer-support portal that allows customers to create and track support cases, upload documents, and communicate with support staff. Support employees use the same platform to manage cases.

### 2. Organizational and security-capacity assumptions

- 150–300 employees.
- No dedicated application-security team.
- One IT administrator and one part-time security responsibility shared with IT.
- Existing security review is mainly checklist-driven. This describes the modeled organization only; the study does not evaluate or compare a checklist baseline.
- Development is outsourced to a small vendor.
- The organization has basic backups and centralized logging but no mature threat-modeling process.

### 3. Functional requirements

- Customers can register/login, create cases, view case history, and upload attachments.
- Support agents can view and update assigned cases.
- Managers can view reports and reassign cases.
- The application sends email/SMS notifications.
- The application integrates with an internal CRM.
- Administrators manage configuration and user roles.

### 4. Data and assets

- Customer names, contact information, case details, attachments, and limited account information.
- Support-agent identities and role assignments.
- API credentials for CRM and notification services.
- Application configuration and audit logs.
- Daily backups of application data.

### 5. Architecture

- Internet-facing traffic enters a web application firewall/reverse proxy.
- Public web/API tier is separated from private application services.
- Application services access a customer-case database containing personally identifiable information (PII).
- Single sign-on/multifactor authentication (SSO/MFA) is provided through an external identity provider.
- The application integrates with an internal CRM and an external email/SMS provider.
- Logs are sent to a central logging/SIEM platform.
- Database/application backups are stored separately.
- Support/admin users access the administrative functions from the corporate network.

### 6. Important security constraints

- The portal must remain available during business hours.
- Customer data must not be exposed between customer accounts.
- Administrative actions need accountability.
- The organization wants MFA for privileged access but has limited security administration capacity.
- The vendor requests operational access for troubleshooting.
- The system should support recovery after accidental deletion or ransomware.

### 7. Known design uncertainties (intentionally included)

- Exact session timeout has not been decided.
- Attachment malware scanning is not yet defined.
- API rate limiting is not yet defined.
- Retention period for case data and logs is not yet defined.
- Vendor access method and duration are not fully specified.
- Backup immutability has not been decided.
