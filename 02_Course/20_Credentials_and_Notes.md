
# 20 - Credentials and Notes

## 1. Introduction

The Metasploit Framework provides database-backed features for organizing information collected during authorized security assessments.

Two important information categories are:

- **Credentials:** Records associated with authentication information.
- **Notes:** Records used to preserve additional assessment observations and contextual information.

These records help security professionals maintain a structured view of an assessment.

However, credential information can be extremely sensitive. Poor handling may expose accounts, authentication material, and organizational resources.

This lesson focuses on:

- Credential concepts and terminology.
- Credential record types.
- Credential metadata.
- Credential storage and protection.
- Notes and assessment documentation.
- Evidence references.
- Data classification.
- Secure handling and retention.
- Defensive credential-management practices.
- Safe exercises using synthetic data.

> **Important:** All practical exercises in this lesson use fictional information. Do not collect, expose, test, or store real credentials without explicit authorization.

---

## 2. Understanding Credentials

A credential is information used to establish or verify an identity during authentication.

Credentials can take different forms depending on the authentication system.

### 2.1 Common Credential Categories

| Category | Description |
|---|---|
| Username and Password | Traditional account authentication |
| API Key | Token-like value used by an application or service |
| Access Token | Represents an authorization or authentication context |
| SSH Key | Cryptographic key material used for SSH authentication |
| Certificate | Digital identity material |
| Hash | A cryptographic representation that may be relevant to authentication systems |
| Service Account | An account associated with an application or service |

Not every credential type is stored or represented in the same way.

### 2.2 Authentication vs. Authorization

These concepts must be distinguished.

**Authentication** answers:

> Who are you?

**Authorization** answers:

> What are you allowed to access?

For example:

- A username and password may authenticate an account.
- An authorization policy determines which resources that account can access.

Successful authentication does not automatically imply unrestricted access.

### 2.3 Why Credential Records Matter

During an authorized assessment, credential-related observations may help identify:

- Weak authentication policies.
- Excessive account privileges.
- Shared accounts.
- Insecure credential storage.
- Inadequate credential rotation.
- Unnecessary service-account permissions.

The objective is to document security weaknesses without unnecessarily exposing authentication secrets.

---

## 3. Credential Concepts in Metasploit

Metasploit can maintain credential-related records in its database.

These records help organize authentication information associated with an assessment.

A credential record may contain different kinds of information, depending on the source and record type.

### 3.1 Credential Information Concepts

| Field or Concept | Description |
|---|---|
| Username | Account identifier |
| Password | Password-related value, where applicable |
| Hash | Password hash or other hash-related material |
| Realm | Authentication context or domain |
| Service | Service associated with the credential |
| Host | Related system |
| Port | Relevant service port |
| Source | Where the information originated |
| Status | Whether the information has been validated or remains unverified |

The exact fields and their representation depend on the framework version and credential record type.

### 3.2 Credential Records Are Not Always Plaintext

A credential record does not necessarily contain a readable password.

It may represent:

- A plaintext credential.
- A password hash.
- A token.
- Other authentication-related material.

The record type and source must be understood before interpreting the information.

### 3.3 Credential Record vs. Account

A credential record and an account are not identical.

An account exists within an authentication system.

A credential record is an assessment data object representing information associated with authentication.

One account may be associated with multiple authentication-related records.

---

## 4. Credential Types and Terminology

Understanding credential terminology helps prevent incorrect conclusions.

### 4.1 Plaintext Credentials

Plaintext credentials are authentication values represented in readable form.

They are particularly sensitive because exposure may immediately reveal authentication information.

### 4.2 Password Hashes

A password hash is produced by applying a hashing function to password data.

Modern password-storage systems should use dedicated password-hashing algorithms with appropriate salts and work factors.

A hash is not the same thing as an encrypted password.

### 4.3 Tokens

Tokens are values used in authentication or authorization workflows.

Examples include:

- API tokens.
- Session tokens.
- Access tokens.
- Refresh tokens.

A token may grant access without requiring the original username and password.

Therefore, tokens must be treated as sensitive authentication material.

### 4.4 SSH Keys

SSH authentication can use cryptographic key pairs.

A key pair typically consists of:

- A public key.
- A private key.

The private key must be protected.

A public key is generally intended to be distributed, but its presence can still provide useful information about an account or system configuration.

### 4.5 Certificates

Certificates can associate a public key with an identity.

Depending on the environment, certificates may be involved in:

- User authentication.
- Service authentication.
- Device identity.
- Secure communication.

Private keys associated with certificates require strong protection.

---

## 5. Credential Metadata

Credential metadata provides context for interpreting an authentication-related record.

Without context, a credential record may be misleading.

### 5.1 Important Metadata

| Metadata | Purpose |
|---|---|
| Username | Identifies the associated account |
| Realm | Identifies the authentication context |
| Service | Identifies the related service |
| Host | Associates the record with an asset |
| Port | Provides service context |
| Source | Records where the observation originated |
| Timestamp | Establishes when the information was recorded |
| Validation status | Distinguishes verified from unverified information |

### 5.2 Why Source Information Matters

Consider two fictional observations:

- A credential value appears in an old configuration backup.
- A credential value is documented in a current approved test environment.

These observations have different reliability and security implications.

A useful assessment record should preserve the source and collection context.

### 5.3 Validation Status

Credential information should not be treated as valid merely because it appears in a database.

Possible documentation statuses include:

| Status | Meaning |
|---|---|
| Observed | Information was encountered |
| Unverified | Authenticity or validity has not been established |
| Validated | Confirmed through an approved process |
| Expired | No longer considered valid |
| Revoked | Access has been intentionally invalidated |
| Unknown | Insufficient information is available |

These are documentation concepts, not necessarily exact Metasploit database status values.

---

## 6. Credential Security Risks

Credentials are valuable security assets.

Exposure can create risks beyond the original system.

### 6.1 Common Credential Risks

| Risk | Description |
|---|---|
| Weak passwords | Easily guessed authentication secrets |
| Password reuse | One password used across multiple systems |
| Hardcoded secrets | Credentials embedded in application code |
| Excessive privileges | Accounts have more access than required |
| Shared accounts | Multiple people use the same identity |
| Long-lived tokens | Authentication material remains valid unnecessarily |
| Poor storage | Secrets are stored without adequate protection |
| Inadequate rotation | Compromised credentials remain active |

### 6.2 Credential Exposure Impact

Credential exposure may affect:

- Confidentiality.
- Integrity.
- Availability.
- Account security.
- Business continuity.
- Regulatory obligations.

The actual impact depends on the credential's scope and associated permissions.

### 6.3 Least Privilege

The principle of least privilege means that an account should receive only the permissions necessary for its intended function.

For example, an application account that only needs read access should not automatically receive administrative privileges.

### 6.4 Credential Rotation

Credential rotation replaces authentication material according to an approved security policy.

Rotation may be necessary after:

- Confirmed exposure.
- Suspected compromise.
- Employee departure.
- Service-account changes.
- Scheduled security reviews.

Rotation should be coordinated to avoid unexpected service disruption.

---

## 7. Protecting Credential Records

Credential-related assessment data must be handled carefully.

### 7.1 Data Protection Principles

1. Collect only information permitted by the assessment.
2. Avoid storing plaintext secrets when unnecessary.
3. Use synthetic credentials in training exercises.
4. Restrict database access.
5. Protect backups.
6. Avoid placing secrets in screenshots.
7. Do not include raw credentials in ordinary assessment reports.
8. Follow retention and deletion policies.
9. Record the source of each observation.
10. Escalate unexpected credential exposure.

### 7.2 Credential Classification

A simple classification model can help establish handling requirements.

| Classification | Example | Handling |
|---|---|---|
| Public | Public service documentation | Normal handling |
| Internal | Non-sensitive account metadata | Internal access controls |
| Confidential | Sensitive authentication metadata | Restricted access |
| Highly Restricted | Passwords, private keys, active tokens | Strong access restrictions and approved secure storage |

Organizations may use different classification names.

### 7.3 Reporting Without Revealing Secrets

A report should explain the finding without exposing the authentication material itself.

Instead of including a real password, use a redacted description:

```text
Account: lab-service-user
Credential Type: Password
Value: [REDACTED]
Source: Approved synthetic test
Status: Validated in isolated lab
```

This preserves useful context while avoiding unnecessary disclosure.

---

## 8. Credential Records and Metasploit Workspaces

Credential records belong to an assessment context.

Workspace organization helps keep information associated with the correct project.

### 8.1 Why Workspace Separation Matters

Consider three fictional assessments:

- Internal network assessment.
- Web application assessment.
- Training environment.

Each may involve different accounts and authentication contexts.

Keeping the records separated reduces the risk of mixing unrelated information.

### 8.2 Example Organization

```text
Metasploit Database
|
+-- internal_assessment
|   |
|   +-- Host Records
|   +-- Service Records
|   +-- Credential Metadata
|   +-- Assessment Notes
|
+-- web_application
|   |
|   +-- Application Records
|   +-- Authentication Findings
|   +-- Evidence References
|
+-- training_lab
    |
    +-- Synthetic Accounts
    +-- Fictional Findings
    +-- Training Notes
```

### 8.3 Data Separation Checklist

Before recording credential-related information, verify:

- The active workspace is correct.
- The assessment is authorized.
- The record is relevant.
- Sensitive information is minimized.
- The source is documented.
- The record is stored in an approved location.

---

## 9. Understanding Notes in Metasploit

Notes provide a flexible way to store additional assessment information.

Not every observation belongs in a host, service, or vulnerability record.

Notes help preserve context that would otherwise be lost.

### 9.1 What Can Notes Represent?

Examples include:

- Assessment observations.
- Configuration information.
- Service-related context.
- Evidence references.
- Testing limitations.
- Application behavior.
- Environmental details.
- Administrative observations.

### 9.2 Why Notes Matter

A finding without context can be difficult to understand.

For example:

> "Authentication issue found."

This description is too vague.

A better note explains:

- Which asset was involved.
- What was expected.
- What was observed.
- When it was observed.
- Which evidence supports it.
- What limitations apply.

### 9.3 Example Assessment Note

```text
Assessment: Training Lab

Asset: LAB-AUTH-01

Observation:
The training application did not enforce
the expected authorization boundary.

Evidence Reference:
AUTH-2026-E01

Test Account:
synthetic-standard-user

Environment:
Isolated training environment

Status:
Documented for remediation.
```

This example contains fictional information.

---

## 10. Writing High-Quality Notes

Good notes should be clear, factual, and useful to another analyst.

### 10.1 Recommended Note Structure

| Section | Description |
|---|---|
| Title | Short description |
| Assessment | Associated assessment |
| Asset | Relevant system |
| Timestamp | Observation time |
| Observation | What happened |
| Expected Behavior | Intended behavior |
| Actual Behavior | Observed behavior |
| Evidence | Supporting reference |
| Impact | Potential security consequence |
| Status | Current assessment state |

### 10.2 Separate Facts from Assumptions

A professional note should distinguish:

**Verified Fact**

The application returned information outside the synthetic test account's assigned scope.

**Assumption**

A similar issue may affect other application resources.

The assumption should not be reported as a verified finding until validated.

### 10.3 Avoid Ambiguous Notes

Weak note:

```text
Server problem.
```

Better note:

```text
Asset: LAB-WEB-01

Observation:
The application returned an unexpected
authorization response for a controlled
synthetic test request.

Evidence:
WEB-2026-E02

Status:
Requires application-owner review.
```

---

## 11. Notes and Evidence References

Notes and evidence records serve complementary purposes.

A note explains an observation.

An evidence reference identifies the material supporting that observation.

### 11.1 Evidence Reference Example

```text
Finding ID: AUTH-2026-001

Evidence:
- AUTH-2026-001-E01
- AUTH-2026-001-E02

Description:
Controlled test using synthetic accounts.

Storage:
Approved assessment repository.
```

### 11.2 Evidence Naming Convention

A consistent naming convention makes evidence easier to manage.

Example:

```text
ASSESSMENT-FINDING-EVIDENCE
```

Example identifiers:

- `WEB-2026-001-E01`
- `AUTH-2026-002-E01`
- `NET-2026-003-E02`

### 11.3 Evidence Integrity

Evidence may need integrity verification.

A cryptographic hash can help identify whether a file has changed.

For example:

```bash
sha256sum evidence-file
```

On Windows PowerShell:

```powershell
Get-FileHash .\evidence-file -Algorithm SHA256
```

A matching hash indicates identical file content with extremely high confidence.

A hash does not prove that the original evidence was accurate or collected correctly.

---

## 12. Credential and Note Management Lifecycle

Credential and note records should follow a controlled lifecycle.

```text
+---------------------------+
|       Observation         |
|                           |
| Authorized Assessment     |
+-------------+-------------+
              |
              v
+---------------------------+
|      Classification       |
|                           |
| Determine Sensitivity     |
+-------------+-------------+
              |
              v
+---------------------------+
|       Documentation       |
|                           |
| Record Source and Context |
+-------------+-------------+
              |
              v
+---------------------------+
|       Secure Storage      |
|                           |
| Restrict Access           |
+-------------+-------------+
              |
              v
+---------------------------+
|       Review              |
|                           |
| Verify Relevance          |
+-------------+-------------+
              |
              v
+---------------------------+
|       Retention           |
|                           |
| Follow Approved Policy    |
+-------------+-------------+
              |
              v
+---------------------------+
|       Disposal            |
|                           |
| Approved Secure Process   |
+---------------------------+
```

### 12.1 Lifecycle Stages

**Observation**

Information is encountered during an authorized assessment.

**Classification**

Its sensitivity and handling requirements are determined.

**Documentation**

The source, timestamp, and context are recorded.

**Secure Storage**

Information is placed in an approved repository.

**Review**

Records are checked for accuracy and continued relevance.

**Retention**

Information is retained according to policy.

**Disposal**

Records are securely disposed of when retention requirements permit.

---

## 13. Defensive Credential Management

Understanding credential records also helps defenders improve authentication security.

### 13.1 Recommended Defensive Controls

| Control | Security Benefit |
|---|---|
| Multi-factor authentication | Adds an additional authentication factor |
| Password managers | Improve secret storage and password uniqueness |
| Least privilege | Limits account permissions |
| Secret management systems | Centralize application-secret handling |
| Credential rotation | Limits the lifetime of exposed secrets |
| Access reviews | Identify unnecessary permissions |
| Authentication monitoring | Detect unusual account activity |
| Account lifecycle management | Removes unnecessary accounts |

### 13.2 Service Account Security

Service accounts should receive particular attention.

Recommended controls include:

- Assigning only necessary permissions.
- Documenting the service owner.
- Avoiding interactive use where inappropriate.
- Protecting authentication material.
- Reviewing permissions periodically.
- Removing unused accounts.

### 13.3 Authentication Monitoring

Defensive teams should monitor:

- Unusual login times.
- Unexpected authentication locations.
- Repeated authentication failures.
- Unexpected account privilege changes.
- Abnormal service-account behavior.
- Unusual token usage.
- Unexpected account creation.

An alert should be investigated in context rather than treated as proof of compromise.

---

## 14. Safe Practical Lab: Credential and Notes Documentation

### Lab Objective

Practice organizing synthetic credential metadata and writing structured assessment notes.

### Lab Requirements

- Metasploit Framework.
- An isolated training workspace.
- Synthetic account information.
- A text editor for the assessment report.

No real credentials are required.

### Exercise 1: Create Synthetic Account Records

Use the following fictional information:

| Field | Value |
|---|---|
| Username | lab-service-user |
| Account Type | Service Account |
| Environment | Training |
| Credential Type | Synthetic Password |
| Source | Training Scenario |
| Validation Status | Unverified |
| Sensitivity | Confidential |

Do not invent or use a real password.

### Exercise 2: Classify the Record

Answer:

- Is this an account or a credential record?
- What information is sensitive?
- Why should the password value be omitted?
- What does the unverified status mean?

### Exercise 3: Write an Assessment Note

Use this template:

```text
Title:
Synthetic Service Account Observation

Assessment:
Training Lab

Asset:
LAB-SERVICE-01

Account:
lab-service-user

Observation:
A synthetic service account is included
in the training scenario.

Source:
Training Scenario

Validation:
Unverified

Security Consideration:
Review account permissions and ensure
that the account follows least privilege.

Evidence:
LAB-CRED-2026-E01
```

### Exercise 4: Add Evidence Metadata

Create a fictional evidence record:

| Field | Value |
|---|---|
| Evidence ID | LAB-CRED-2026-E01 |
| Finding ID | LAB-CRED-2026-001 |
| Source | Synthetic Training Scenario |
| Classification | Confidential |
| Storage | Approved Training Folder |
| Execution | None |

### Exercise 5: Review Workspace Separation

Answer:

- Why should synthetic credentials remain in the training workspace?
- What could happen if real assessment records were mixed with training records?
- Why should the active workspace be verified?
- Why should unnecessary credential values be omitted?

### Exercise 6: Prepare a Short Report

Create a report containing:

1. Account metadata.
2. Credential classification.
3. Validation status.
4. Assessment note.
5. Evidence reference.
6. Security recommendations.
7. Data-handling requirements.

---

## 15. Common Misconceptions

### Misconception 1: Every Credential Record Contains a Plaintext Password

**Reality:** A credential record may represent different types of authentication material.

### Misconception 2: A Password Hash Is the Same as Encryption

**Reality:** Hashing and encryption are different cryptographic concepts.

### Misconception 3: A Credential Record Proves That an Account Is Active

**Reality:** The record must be interpreted using its source and validation status.

### Misconception 4: Notes Are Only Informal Comments

**Reality:** Notes can preserve important assessment context and evidence references.

### Misconception 5: More Credential Data Improves the Assessment

**Reality:** Unnecessary credential collection increases risk without necessarily improving assessment quality.

### Misconception 6: A Valid Credential Means Full System Access

**Reality:** Authentication and authorization are separate.

### Misconception 7: A Hash Proves Evidence Authenticity

**Reality:** A hash helps verify file integrity but does not establish the truth of the underlying observation.

### Misconception 8: Credentials Can Be Stored Anywhere if the Database Is Protected

**Reality:** Credential information requires explicit access controls, secure handling, and appropriate retention policies.

---

## 16. Troubleshooting

### Problem 1: Credential Information Has No Clear Source

**Possible Causes:**

- Incomplete assessment notes.
- Missing collection context.
- Imported records without metadata.

**Recommended Approach:**

- Mark the source as unknown.
- Do not assume the credential is valid.
- Review the original evidence.
- Document any limitations.

### Problem 2: A Credential Record Is Misclassified

**Possible Causes:**

- Confusion between plaintext and hash material.
- Incorrect service association.
- Missing realm information.
- Unclear authentication context.

**Recommended Approach:**

- Review the source.
- Identify the actual record type.
- Separate verified information from assumptions.
- Update documentation according to approved procedures.

### Problem 3: Sensitive Information Appears in a Note

**Recommended Approach:**

- Restrict access.
- Avoid further unnecessary copying.
- Follow approved redaction procedures.
- Review evidence storage.
- Escalate unexpected exposure.

### Problem 4: Evidence References Are Inconsistent

**Possible Causes:**

- Different naming conventions.
- Duplicate identifiers.
- Missing finding associations.

**Recommended Approach:**

- Establish one naming convention.
- Assign unique evidence identifiers.
- Maintain a central evidence index.
- Review report references before delivery.

### Problem 5: Credential Records Are Mixed Across Workspaces

**Recommended Approach:**

- Stop unnecessary modifications.
- Identify the correct assessment context.
- Review the affected records.
- Follow approved data-correction procedures.
- Document any transfer or correction.

### Problem 6: A Credential Is Suspected to Be Exposed

**Recommended Approach:**

- Notify the responsible security contact.
- Follow the organization's incident procedure.
- Assess the affected account and services.
- Rotate or revoke credentials when authorized.
- Review relevant authentication logs.
- Document the response.

---

## 17. Knowledge Check

### Question 1

What is a credential?

A. A network cable  
B. Information used to establish or verify an identity  
C. A database table  
D. A Metasploit workspace

### Question 2

What is the difference between authentication and authorization?

A. They are identical  
B. Authentication verifies identity; authorization determines permitted access  
C. Authorization verifies identity only  
D. Authentication determines network routing

### Question 3

What is a password hash?

A. A database backup  
B. A cryptographic representation of password data  
C. A plaintext password  
D. A network protocol

### Question 4

Why should access tokens be protected?

A. They may provide access to resources  
B. They are always public  
C. They contain no sensitive information  
D. They cannot expire

### Question 5

What does credential metadata provide?

A. Context about the credential record  
B. Automatic administrative privileges  
C. A replacement operating system  
D. A network route

### Question 6

Does a credential record automatically prove that a credential is valid?

A. Yes  
B. No  
C. Only for service accounts  
D. Only for SSH

### Question 7

What is the purpose of a Metasploit note?

A. Preserve additional assessment context  
B. Replace the database  
C. Disable logging  
D. Change operating system permissions

### Question 8

Why should sensitive credentials be redacted from ordinary reports?

A. To make reports longer  
B. To reduce unnecessary exposure  
C. To remove all evidence  
D. To hide assessment results

### Question 9

What does a cryptographic hash help verify?

A. File content integrity  
B. Whether a user is an administrator  
C. Whether a vulnerability is exploitable  
D. Whether a password is currently valid

### Question 10

Which control helps limit the impact of compromised accounts?

A. Least privilege  
B. Shared passwords  
C. Unrestricted access  
D. Permanent credentials

---

## 18. Answer Key

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | Credentials are used to establish or verify identity. |
| 2 | B | Authentication verifies identity; authorization controls access. |
| 3 | B | A password hash is a cryptographic representation of password data. |
| 4 | A | Tokens can provide access to protected resources. |
| 5 | A | Metadata explains the context of a credential record. |
| 6 | B | Validity must be established through an approved process. |
| 7 | A | Notes preserve additional assessment information. |
| 8 | B | Redaction reduces unnecessary exposure. |
| 9 | A | A hash helps identify changes to file content. |
| 10 | A | Least privilege limits unnecessary account permissions. |

### Score Guide

| Score | Assessment |
|---|---|
| 9–10 | Excellent understanding |
| 7–8 | Good understanding |
| 5–6 | Review important concepts |
| 0–4 | Revisit the lesson |

---

## 19. Best Practices

1. Treat credential information as sensitive.
2. Understand the difference between accounts and credential records.
3. Distinguish authentication from authorization.
4. Understand the difference between hashing and encryption.
5. Record the source of every credential-related observation.
6. Mark unverified information clearly.
7. Use synthetic data for training.
8. Avoid storing plaintext secrets unnecessarily.
9. Restrict access to credential-related records.
10. Keep unrelated assessments separated.
11. Write clear and structured notes.
12. Use consistent evidence identifiers.
13. Verify evidence references before report delivery.
14. Follow approved retention and disposal policies.
15. Escalate unexpected credential exposure.
16. Apply least privilege to service accounts.
17. Review authentication activity through approved monitoring systems.

---

## 20. Key Takeaways

- Credentials represent information used for authentication.
- Authentication and authorization are separate concepts.
- Metasploit can organize credential-related assessment records.
- Credential records may represent plaintext values, hashes, tokens, or other authentication material.
- Metadata provides context about credential records.
- A credential record does not automatically prove validity.
- Notes preserve additional assessment information.
- Evidence references improve traceability.
- Cryptographic hashes can help verify file integrity.
- Credential information must be classified and protected.
- Synthetic data is sufficient for training exercises.
- Least privilege reduces the potential impact of account compromise.
- Secure documentation is an essential part of professional security assessments.

---

## 21. What's Next?

In the next lesson, we will study **Pivoting and Routing** from a networking and defensive security perspective.

We will cover:

- What pivoting means.
- Routing concepts.
- Network segmentation.
- Trust boundaries.
- Multi-network assessment environments.
- Why routing matters in security testing.
- Defensive detection opportunities.
- Scope and authorization considerations.
- Safe network diagrams and synthetic lab exercises.

**Next Lesson:** `21 - Pivoting and Routing`

---

## 22. References

### Official Metasploit Documentation

- Metasploit Documentation: https://docs.metasploit.com/
- Metasploit Framework GitHub: https://github.com/rapid7/metasploit-framework

### Credential Security

- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- OWASP Password Storage Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
- NIST Digital Identity Guidelines: https://pages.nist.gov/800-63-3/

### Defensive Security

- MITRE ATT&CK: https://attack.mitre.org/
- NIST Cybersecurity Framework: https://www.nist.gov/cyberframework

### Learning Recommendations

When studying credentials and notes:

1. Learn authentication terminology.
2. Understand password hashing and token security.
3. Practice with synthetic account records.
4. Keep source and validation information separate.
5. Use structured notes.
6. Protect evidence and sensitive records.
7. Follow organizational access and retention policies.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
