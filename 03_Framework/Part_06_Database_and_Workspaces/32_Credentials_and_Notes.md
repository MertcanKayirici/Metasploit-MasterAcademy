
# 32. Credentials and Notes

## 1. Introduction

Credentials and notes are important components of Metasploit's database.

During an authorized security assessment, analysts may need to document authentication-related findings, record observations, and maintain contextual information about systems and services.

Metasploit provides database-backed functionality for organizing this information within workspaces.

This lesson focuses on:

- Understanding credential records.
- Understanding credential types.
- Reviewing credential metadata.
- Managing credentials responsibly.
- Understanding notes.
- Recording assessment observations.
- Protecting sensitive information.

> **Learning Objective:** Understand how Metasploit organizes credential and note records and how to manage assessment information securely.

---

## 2. Understanding Credentials

A credential is authentication-related information associated with a user, system, or service.

Credentials can represent different types of authentication material.

Examples include:

- Usernames.
- Passwords.
- NTLM hashes.
- SSH private keys.
- Non-replayable password hashes.
- Other authentication-related records.

Credentials are sensitive assessment data.

Their collection, storage, and handling must always follow the authorization and data-handling requirements of the engagement.

### Credential Structure

Metasploit uses several concepts to describe credential records.

| Field | Description |
|---|---|
| Public | Public component, commonly a username |
| Private | Sensitive authentication material |
| Private Type | Type of private authentication material |
| Realm | Authentication context or grouping |
| Origin | How the credential was obtained or recorded |
| Service | Associated service, where applicable |
| Host | Associated host, where applicable |

### Example

```text
Public:       lab_user
Private Type: Password
Realm:        Training_Lab
Origin:       Manual
```

This is an illustrative record. No real password is included.

---

## 3. Credential Types

Metasploit supports different credential representations.

| Credential Type | Description |
|---|---|
| Password | Plaintext password |
| NTLM Hash | Windows NTLM authentication hash |
| SSH Key | SSH private key material |
| Hash | Non-replayable hash |
| Postgres | PostgreSQL-related authentication hash |
| JTR | John the Ripper hash representation |
| User | Username information |

Supported types and representations can differ between Framework and Metasploit Pro interfaces.

### Why Credential Types Matter

Different authentication systems use different credential formats.

Correctly identifying the type helps analysts:

- Understand what information was recorded.
- Interpret assessment findings.
- Avoid confusing plaintext passwords with hashes.
- Document authentication weaknesses accurately.
- Apply appropriate protection measures.

### Important Distinction

A hash is not necessarily a plaintext password.

A credential record should retain its correct type so that analysts do not misinterpret the underlying data.

---

## 4. Understanding Public and Private Components

Metasploit uses the terms `public` and `private` to describe credential components.

### Public Component

Usually represents the username or identity.

Example:

```text
Public: lab_user
```

### Private Component

Represents sensitive authentication material.

Examples include:

- Password.
- SSH private key.
- NTLM hash.
- Non-replayable hash.

### Conceptual Structure

```text
Credential
    |
    +-- Public
    |      |
    |      +-- Username
    |
    +-- Private
    |      |
    |      +-- Password
    |      +-- Hash
    |      +-- SSH Key
    |
    +-- Realm
    |
    +-- Origin
```

The private component should receive stronger protection because it may provide direct or indirect access to systems.

---

## 5. Understanding Realms

A realm describes the authentication context associated with a credential.

It can help distinguish otherwise similar usernames or credentials belonging to different environments.

Examples:

- Active Directory domain.
- PostgreSQL database.
- DB2 database.
- Oracle System Identifier (SID).

### Example

```text
Credential A
    Username: admin
    Realm: department-a.example

Credential B
    Username: admin
    Realm: department-b.example
```

Although the usernames are identical, the realm provides additional context.

### Why Realms Matter

- Distinguish authentication environments.
- Organize credentials.
- Reduce ambiguity.
- Improve assessment documentation.

---

## 6. Understanding Credential Origin

Origin describes how a credential entered the assessment database.

Examples include:

| Origin | Meaning |
|---|---|
| Manual | Added manually |
| Import | Imported from an external data source |
| Session | Associated with session-related collection |
| Service | Associated with a service observation |
| Cracked Password | Recorded as the result of an authorized password audit |

Origin information helps analysts understand the history of a credential record.

### Documentation Recommendation

Always record the source of sensitive assessment information when possible.

This improves traceability and makes later reviews more reliable.

---

## 7. Viewing Credential Records

Metasploit provides the `creds` command for reviewing credential records.

### List Credentials

```text
creds
```

Displays credential records available in the database context.

### Command Help

```text
creds -h
```

Displays available credential-related command options.

### Review Credential Types

The command supports filtering by credential type.

For example:

```text
creds -t ntlm
```

This requests records matching the NTLM credential type.

The exact filtering behavior and supported values should be verified using the installed Framework version.

### Security Warning

Credential listings can expose sensitive authentication material.

Do not share unredacted terminal output, screenshots, or exported credential records publicly.

---

## 8. Credential Validation Status

A credential record and a validated credential are not the same thing.

A credential may be recorded without having been independently confirmed.

### Common Conceptual States

| State | Meaning |
|---|---|
| Unknown | No validation result is recorded |
| Validated | Successful authentication has been confirmed |
| Invalid | Authentication was unsuccessful |
| Unverified | The information exists but has not been confirmed |

Actual status terminology and presentation depend on the Metasploit interface and database version.

### Why Validation Matters

Validation helps distinguish:

- Collected information.
- Assumed authentication material.
- Confirmed authentication results.

For reporting purposes, these categories should never be treated as interchangeable.

Only perform credential validation against explicitly authorized systems and services.

---

## 9. Credential Management Commands

Metasploit provides the `creds` command family for credential record management.

### List Credentials

```text
creds
```

### Display Help

```text
creds -h
```

### Filter by Credential Type

```text
creds -t ntlm
```

### Filter by Password Text

The command documentation also describes password filtering with:

```text
creds -p <filter>
```

Because this can expose sensitive information, avoid using plaintext values in shared terminals, screenshots, command histories, or recorded demonstrations.

### Important

Credential management syntax can vary between Framework versions and Metasploit Pro.

Use the local command help as the authoritative reference for your installed version.

This lesson intentionally avoids workflows for credential reuse, password guessing, or authentication attacks.

---

## 10. Credential Security and Data Protection

Credential records may contain information that provides access to sensitive systems.

Their protection is essential.

### Recommended Security Practices

1. Store credential records only in approved assessment environments.
2. Restrict database access.
3. Avoid storing unnecessary plaintext passwords.
4. Protect database backups.
5. Encrypt sensitive exports when supported by the organization's approved process.
6. Avoid placing credentials in Git repositories.
7. Redact secrets from screenshots and reports.
8. Apply retention and deletion policies.
9. Record the source and authorization for collected information.
10. Avoid transferring credential data through unapproved channels.

### Credential Exposure Risks

```text
Credential Exposure
        |
        v
Unauthorized Disclosure
        |
        v
Potential Account Compromise
        |
        v
Data Exposure or System Impact
```

The impact depends on the credential's privileges, validity, and associated environment.

---

## 11. Understanding Notes

Notes are records used to store contextual information about assessment findings.

Unlike credentials, notes are primarily intended to document observations and supporting context.

Examples include:

- Service observations.
- SSL certificate information.
- Protocol fingerprints.
- Configuration details.
- Analyst comments.
- Assessment-specific metadata.

### Why Notes Matter

Assessment records without context can be difficult to interpret.

Notes help explain:

- What was observed.
- Where the observation originated.
- Why it matters.
- What requires further validation.
- Which assessment activity produced the information.

---

## 12. Note Structure

A note record can include several attributes.

| Attribute | Description |
|---|---|
| Host | Associated system, when applicable |
| Type | Note category |
| Data | Stored information |
| Critical | Indicates a critical note where supported |
| Updated At | Last update timestamp |
| Created At | Record creation timestamp |

The exact fields depend on the note type and Framework implementation.

### Example

```text
Host: 192.0.2.10

Type: ssl.certificate

Data:
    Certificate observation
    Issuer information
    Validity information

Comment:
    Review certificate configuration.
```

This is an illustrative record, not a real certificate.

---

## 13. Viewing Notes

Metasploit provides the `notes` command.

### List Notes

```text
notes
```

Displays note records associated with the active workspace.

### Command Help

```text
notes -h
```

Displays available note command options.

### Example Conceptual Output

```text
Notes
=====

host         type              data
----         ----              ----
192.0.2.10   ssl.certificate   Certificate metadata
192.0.2.20   service.info      Service observation
```

Actual output depends on the database contents and Framework version.

### Reviewing Notes

When reviewing notes, ask:

1. Which host is associated with the observation?
2. What does the note type represent?
3. Is the data still relevant?
4. Is the observation independently verified?
5. Does the note contain sensitive information?

---

## 14. Note Types

Metasploit uses note types to categorize stored observations.

Examples include:

| Note Type | General Purpose |
|---|---|
| `ssl.certificate` | Certificate information |
| `smb.fingerprint` | SMB-related fingerprint information |
| `host.info` | Host-related observations |
| `service.info` | Service-related observations |

The actual set of note types depends on which modules and workflows have populated the database.

### Why Categorization Matters

Structured note types make it easier to:

- Search assessment records.
- Identify observation categories.
- Review technical evidence.
- Correlate information with hosts and services.

---

## 15. Credentials vs. Notes

Credentials and notes serve different purposes.

| Feature | Credentials | Notes |
|---|---|---|
| Primary purpose | Store authentication-related information | Store assessment observations |
| Sensitive data | Frequently contains secrets | May contain sensitive context |
| Typical content | Username, password, hash, SSH key | Fingerprints, metadata, comments |
| Main command | `creds` | `notes` |
| Workspace context | Yes | Yes |
| Security priority | Protect authentication material | Protect potentially sensitive observations |

### Example

A security analyst may record:

**Credential record:**

```text
Public: lab_user
Private Type: Password
```

**Note record:**

```text
Type: service.info
Host: 192.0.2.10
Observation: Application service identified.
```

The first stores authentication-related information. The second stores contextual assessment information.

---

## 16. Workspace Relationship

Credentials and notes are organized within the active workspace context.

Conceptually:

```text
Metasploit Database
        |
        v
    Workspace
        |
        +-------------------+
        |                   |
        v                   v
    Credentials           Notes
        |                   |
        v                   v
    Auth Records        Observations
        |                   |
        +---------+---------+
                  |
                  v
           Assessment Data
```

### Practical Implication

Before reviewing or recording data:

```text
workspace
```

Confirm that the correct workspace is active.

This helps prevent information from being associated with an unrelated assessment.

---

## 17. Importing and Exporting Credential Information

Metasploit Pro provides credential import and export functionality.

Its documentation describes credential management through the Credentials interface.

Depending on the workflow, supported formats include CSV, PWDump, and workspace ZIP exports.

### Important Distinction

Metasploit Framework console functionality and Metasploit Pro credential-management features are not identical.

Do not assume that every graphical credential-management feature is available through the Framework console.

### Security Considerations

Credential exports can contain:

- Usernames.
- Passwords.
- Hashes.
- Realm information.
- Host associations.
- Service associations.
- SSH key material.

Treat exported credential files as highly sensitive.

Before sharing an export:

1. Confirm authorization.
2. Verify the intended recipient.
3. Use an approved transfer method.
4. Apply appropriate encryption and access restrictions.
5. Follow retention requirements.

---

## 18. Common Problems and Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| `creds` returns no results | No credential records in the workspace | Verify workspace and database status |
| `notes` returns no results | No note records are available | Review available assessment data |
| Credential type filter returns nothing | Incorrect type or no matching records | Check `creds -h` |
| Credential information appears incomplete | Missing metadata | Review the source record |
| Notes are associated with the wrong project | Incorrect active workspace | Verify workspace context |
| Database commands unavailable | Database connection problem | Run `db_status` |
| Export contains sensitive data | Credentials included in the export | Restrict access and redact where appropriate |

### Troubleshooting Workflow

```text
Credential or Note Problem
           |
           v
       db_status
           |
           v
    Verify Workspace
           |
           v
      Run creds
           |
           v
      Run notes
           |
           v
     Review Metadata
           |
           v
  Check Command Help
           |
           v
   Document Findings
```

---

## 19. Practical Exercises

All exercises must use an authorized local laboratory and synthetic information.

### Exercise 1: Inspect Credential Records

Run:

```text
creds
```

Then:

```text
creds -h
```

Identify:

- Available credential information.
- Credential types.
- Available filtering options.
- Which fields may contain sensitive information.

Do not display or publish actual secrets.

### Exercise 2: Inspect Notes

Run:

```text
notes
```

Then:

```text
notes -h
```

Identify:

- Available note records.
- Note types.
- Associated hosts.
- Available metadata.

### Exercise 3: Compare Credential Types

Create a conceptual comparison table:

| Type | Example Representation | Sensitive? |
|---|---|---|
| Password | Redacted | Yes |
| NTLM Hash | Redacted | Yes |
| SSH Key | Redacted | Yes |
| Non-replayable Hash | Redacted | Yes |

Explain why these representations should not be treated as interchangeable.

### Exercise 4: Review Assessment Notes

Select three non-sensitive notes from your laboratory.

For each note, document:

- Host association.
- Note type.
- Observation.
- Relevance.
- Verification status.

### Exercise 5: Security Review

Prepare a short credential-handling policy covering:

- Database access.
- Export protection.
- Secret redaction.
- Retention.
- Authorized sharing.

### Exercise 6: Workspace Context

Switch between two laboratory workspaces.

Run:

```text
creds
notes
```

Observe how the displayed records relate to the active workspace.

Explain why workspace verification is important.

---

## 20. Knowledge Check

### Question 1

What is the primary purpose of credential records?

A. Store authentication-related information  
B. Store network routes  
C. Configure PostgreSQL  
D. Create workspaces  

### Question 2

Which command lists credential records?

A. `hosts`  
B. `creds`  
C. `services`  
D. `workspace`  

### Question 3

Which command displays note records?

A. `notes`  
B. `loot`  
C. `db_status`  
D. `sessions`  

### Question 4

What does the public credential component commonly represent?

A. Username  
B. Password  
C. Private SSH key  
D. Database backup  

### Question 5

What does the private credential component represent?

A. Authentication-related secret material  
B. Hostname  
C. Service port  
D. Workspace name  

### Question 6

What is a realm?

A. An authentication context or grouping  
B. A network interface  
C. A payload type  
D. A database backup  

### Question 7

What does credential origin describe?

A. How the credential was obtained or recorded  
B. The operating system architecture  
C. The database server address  
D. The network protocol  

### Question 8

What is the primary purpose of notes?

A. Record assessment observations and context  
B. Store executable payloads  
C. Configure network interfaces  
D. Replace the database  

### Question 9

Which command displays available credential command options?

A. `creds -h`  
B. `hosts -u`  
C. `workspace -d`  
D. `services -p`  

### Question 10

Why should credential exports be protected?

A. They may contain highly sensitive authentication information  
B. They always contain public information  
C. They cannot contain passwords  
D. They are automatically encrypted in every workflow  

---

## 21. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | A |
| 2 | B |
| 3 | A |
| 4 | A |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | A |

---

## 22. Key Takeaways

- Credentials represent authentication-related information.
- Metasploit distinguishes public and private credential components.
- Credential types include passwords, hashes, and SSH keys.
- Realms provide authentication context.
- Origin describes how a credential was obtained or recorded.
- `creds` displays credential records.
- `notes` displays assessment observations.
- Credential and note records are associated with workspace context.
- Credential exports require strict protection.
- Framework console and Pro interface capabilities may differ.
- Sensitive information should never be published in unredacted reports or repositories.

---

## 23. References

- [Rapid7 — Managing Credentials (Console)](https://docs.rapid7.com/metasploit/managing-credentials-console/)
- [Rapid7 — Managing Credentials](https://docs.rapid7.com/metasploit/managing-credentials/)
- [Rapid7 — The Credentials Page](https://docs.rapid7.com/metasploit/the-credentials-page/)
- [Rapid7 — Managing Metasploit](https://docs.rapid7.com/metasploit/managing-metasploit/)
- [Metasploit Framework — Database Command Implementation](https://github.com/rapid7/metasploit-framework/blob/master/lib/msf/ui/console/command_dispatcher/db.rb)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
