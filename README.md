# Sensitive Information – DSPM

## 1. Overview

The Sensitive Information module is responsible for discovering, identifying, classifying and monitoring sensitive data across an organization's connected data sources.

It helps organizations understand where sensitive information exists, who can access it, how it is exposed and which compliance requirements may apply.

### Supported Data Sources

- File Systems (NFS, SMB)
- Cloud Storage (AWS S3, Azure Blob, Google Drive)
- Databases (MySQL, PostgreSQL, MongoDB, Oracle)
- SaaS Applications (SharePoint, OneDrive, Dropbox)
- Email Systems (Gmail, Microsoft 365)
- Business Applications (Salesforce, Jira)

---

## 2. Sensitive Information Categories

### 2.1 Personal Identifiable Information (PII)

Information that can identify an individual directly or indirectly.

| Entity | Description | Example |
|---|---|---|
| Full Name | Individual's complete name | Rahul Kumar |
| Email Address | Personal or business email | user@example.com |
| Phone Number | Contact number | +91-9876543210 |
| Date of Birth | Individual birth date | 15-08-1995 |
| Residential Address | Home address | Kolkata, West Bengal |
| PAN Number | Indian tax identifier | ABCDE1234F |
| Aadhaar Number | Indian identity number | XXXX-XXXX-1234 |
| Passport Number | Passport identifier | P1234567 |
| Voter ID | Electoral identification | ABC1234567 |
| Driving Licence | Driving licence number | DL-0120110012345 |

### 2.2 Financial Information

| Entity | Description | Example |
|---|---|---|
| Bank Account Number | Bank account identifier | XXXX123456 |
| IFSC Code | Bank branch identifier | SBIN0001234 |
| Credit Card Number | Payment card number | XXXX-XXXX-XXXX-1234 |
| Debit Card Number | Debit card identifier | XXXX-XXXX-XXXX-1234 |
| UPI ID | UPI payment identifier | user@bank |
| GSTIN | GST registration identifier | 22AAAAA0000A1Z5 |
| Invoice Number | Invoice reference | INV-2026-001 |
| Salary Information | Employee compensation | Confidential |
| Transaction Details | Financial transaction data | Payment reference |
| Tax Information | Tax filing details | ITR records |

### 2.3 Healthcare Information (PHI)

| Entity | Description | Example |
|---|---|---|
| Patient Name | Patient identity | Rahul Kumar |
| Patient ID | Hospital identifier | PAT-10021 |
| Medical Record Number | Medical record identifier | MRN-2026-001 |
| Diagnosis | Medical condition | Diabetes |
| Prescription | Medication details | Prescription record |
| Blood Group | Blood classification | O+ |
| Lab Report | Laboratory results | CBC report |
| Insurance ID | Health insurance identifier | Policy reference |
| Treatment History | Medical treatment records | Clinical history |

### 2.4 Authentication and Security Information

| Entity | Description | Example |
|---|---|---|
| Password | Authentication secret | [REDACTED] |
| API Key | Application authentication key | [REDACTED] |
| Access Token | Authorization token | [REDACTED] |
| Refresh Token | Token renewal credential | [REDACTED] |
| Private Key | Cryptographic private key | [REDACTED] |
| SSH Private Key | SSH authentication credential | [REDACTED] |
| Database Credentials | Database login details | [REDACTED] |
| AWS Access Key | AWS programmatic credential | [REDACTED] |
| OAuth Client Secret | OAuth application secret | [REDACTED] |
| Connection String | Database connection details | [REDACTED] |

### 2.5 Human Resources Information

| Entity | Description | Example |
|---|---|---|
| Employee ID | Employee identifier | EMP-1001 |
| Employee Name | Employee identity | Amit Kumar |
| Salary | Compensation details | Confidential |
| Employment Contract | Employment agreement | Contract document |
| Performance Review | Employee evaluation | Annual review |
| Bank Details | Employee bank information | Account details |
| Attendance | Attendance records | Monthly attendance |
| Leave Records | Employee leave history | Leave application |
| Background Verification | Employee verification | BGV report |

### 2.6 Legal and Confidential Business Information

| Entity | Description | Example |
|---|---|---|
| Confidential Contract | Confidential agreement | Vendor contract |
| NDA | Non-disclosure agreement | NDA document |
| Intellectual Property | Proprietary business information | Patent document |
| Trade Secret | Confidential business knowledge | Business formula |
| Business Strategy | Strategic business information | Expansion plan |
| Merger Information | M&A information | Acquisition proposal |
| Legal Case Records | Litigation information | Legal notice |
| Customer Agreements | Customer contracts | Service agreement |

### 2.7 Government and Regulatory Information

| Entity | Description | Example |
|---|---|---|
| Government ID | Government-issued identity | Identity document |
| GST Registration | Tax registration | GST certificate |
| TAN Number | Tax deduction account number | TAN identifier |
| CIN | Company identification number | Corporate registration |
| DIN | Director identification number | Director ID |
| EPF Number | Employee provident fund identifier | PF account |
| UAN | Universal Account Number | Employee UAN |

---

## 3. Sensitive Information Classification

The DSPM platform supports the following classification levels.

| Classification | Description | Example |
|---|---|---|
| Public | Approved for public distribution | Public brochure |
| Internal | Internal organizational information | Internal policies |
| Confidential | Restricted business information | Employee records |
| Restricted | Highly sensitive information | Financial and medical records |
| Critical | Extremely sensitive credentials or secrets | Private keys and production credentials |

Classification should be configurable according to organizational policies.

---

## 4. Entity Detection Attributes

Each sensitive entity should support the following attributes.

| Attribute | Description |
|---|---|
| Entity ID | Unique entity identifier |
| Entity Name | Name of sensitive entity |
| Entity Category | PII, Financial, PHI, HR, etc. |
| Description | Entity explanation |
| Regex Pattern | Pattern-based detection |
| Keywords | Contextual matching keywords |
| Validation Rule | Additional validation logic |
| Confidence Threshold | Minimum detection confidence |
| Classification | Sensitivity classification |
| Department | Associated department |
| Compliance Mapping | Applicable compliance frameworks |
| Status | Enabled / Disabled |

Detection should combine pattern matching, contextual analysis and validation wherever appropriate.

---

## 5. Compliance Framework Mapping

Sensitive entities can be mapped to applicable regulatory and security frameworks.

Supported frameworks:

- India Digital Personal Data Protection Act (DPDP)
- GDPR
- CCPA / CPRA
- HIPAA
- PCI DSS
- ISO 27001
- ISO 27701
- SOC 2
- NIST Privacy Framework
- PIPEDA
- Australian Privacy Act

Compliance mappings must be based on the actual requirements of each framework.

Detecting an entity does not automatically mean that a compliance violation has occurred.

---

## 6. Department Mapping

Sensitive information should be associated with relevant organizational departments.

| Department | Example Sensitive Entities |
|---|---|
| HR | Employee ID, Salary, PAN, Aadhaar |
| Finance | Bank Account, GSTIN, Invoice, Tax Records |
| Legal | NDA, Contracts, Legal Case Records |
| IT | API Keys, Passwords, SSH Keys |
| Sales | Customer Email, Phone, Contracts |
| Healthcare | Patient ID, Diagnosis, Medical Records |
| Administration | Employee Details, Identity Documents |

Organizations should be able to enable or disable departments and individual entities.

---

## 7. Sensitive Information Discovery Workflow

1. Connect a data source.
2. Discover files and resources.
3. Extract metadata and supported content.
4. Identify sensitive entities.
5. Validate entity matches.
6. Calculate detection confidence.
7. Apply classification.
8. Map entities to departments.
9. Map findings to compliance frameworks.
10. Calculate exposure and risk.
11. Generate findings and reports.

---

## 8. Security Requirements

- Mask sensitive information in the user interface.
- Never expose complete credentials in application logs.
- Encrypt sensitive information in transit and at rest.
- Implement role-based access control.
- Maintain audit logs.
- Support configurable data retention.
- Restrict access to sensitive findings.
- Apply organization-level data isolation.
- Avoid retaining raw sensitive content unnecessarily.
- Support secure deletion and remediation workflows.

---

## 9. DSPM Reporting Requirements

The Sensitive Information module should provide:

- Total sensitive entities detected.
- Sensitive files and resources.
- Classification distribution.
- Department-wise sensitive data.
- Compliance-wise exposure.
- High-risk data locations.
- Publicly accessible sensitive data.
- Over-permissioned files.
- Credential exposure findings.
- Historical detection trends.

---

## 10. Implementation Guidelines

This README serves as the functional reference for the DSPM Sensitive Information module.

Entity definitions, validation patterns, classification rules and regulatory mappings should be maintained as versioned and reviewable configurations.

Organizations should be able to customize their entity catalog according to their industry, geography and security requirements.

**Important:** Use synthetic or masked data in examples, development environments and documentation. Never include real customer credentials, personal records or confidential business information.
