
# Lab 41 — Database Server Assessment

## Overview

Database servers store and process critical business information, including customer records, financial transactions, application data, and operational records.

A Database Server Assessment evaluates the security posture of database infrastructure through configuration reviews, service identification, access-control analysis, encryption assessment, patch management, logging, and backup validation.

This laboratory introduces a structured methodology for reviewing database security in authorized environments.

**Safety boundary:** All activities must remain within explicitly authorized systems. This laboratory focuses on defensive configuration review, service identification, and security assessment. It does not include unauthorized database access, credential attacks, data extraction, destructive queries, or exploitation.

## Learning Objectives

By the end of this laboratory, you should be able to:

- Explain the purpose of a Database Server Assessment.
- Identify common database platforms and services.
- Understand database network exposure.
- Review authentication and authorization policies.
- Evaluate encryption and connection security.
- Understand database account and role management.
- Review database patch management.
- Assess database logging and monitoring.
- Understand database backup and recovery requirements.
- Identify relevant Metasploit auxiliary module categories.
- Prepare a structured database security assessment report.

## 1. Understanding Database Server Assessments

A database security assessment evaluates the configuration and security controls protecting a database environment.

Common assessment areas include:

- Database platform and version.
- Network exposure.
- Authentication configuration.
- Authorization and role management.
- Administrative account governance.
- Encryption in transit.
- Encryption at rest.
- Database auditing.
- Security updates.
- Backup and recovery.
- Application-to-database connectivity.
- Database service ownership.

### 1.1 Common Database Platforms

| Database | Common purpose |
|---|---|
| MySQL | Relational database management |
| MariaDB | Relational database management |
| PostgreSQL | Relational database management |
| Microsoft SQL Server | Enterprise relational database management |
| Oracle Database | Enterprise database infrastructure |
| MongoDB | Document-oriented database |
| Redis | In-memory data storage |
| SQLite | Embedded database storage |

Each platform has its own authentication model, access-control system, configuration files, security features, and update lifecycle.

### 1.2 Common Database Ports

| Database | Common port | Protocol |
|---|---:|---|
| MySQL | 3306 | TCP |
| MariaDB | 3306 | TCP |
| PostgreSQL | 5432 | TCP |
| Microsoft SQL Server | 1433 | TCP |
| Oracle Database | 1521 | TCP |
| MongoDB | 27017 | TCP |
| Redis | 6379 | TCP |

These are conventional assignments. Actual deployments may use different ports or network configurations.

### 1.3 Assessment Objectives

1. Identify database platforms.
2. Determine approved database exposure.
3. Review authentication policies.
4. Evaluate account privileges.
5. Review encryption requirements.
6. Identify outdated database software.
7. Evaluate database logging.
8. Review backup and recovery controls.
9. Assess application connectivity.
10. Document findings and remediation recommendations.

## 2. Scope and Authorization

Database systems frequently contain sensitive or business-critical information. Assessment planning must account for availability, confidentiality, and integrity.

### 2.1 Scope Definition

| Field | Description |
|---|---|
| Assessment ID | Unique assessment identifier |
| Organization | Organization requesting the assessment |
| Database hostname | Approved server hostname |
| IP address | Approved database address |
| Database platform | MySQL, PostgreSQL, MSSQL, etc. |
| Database version | Installed database version |
| Business role | Primary database function |
| System owner | Responsible team |
| Assessment window | Approved testing period |
| Permitted activities | Explicitly authorized activities |
| Excluded systems | Systems outside the assessment |
| Emergency contact | Responsible escalation contact |

### 2.2 Rules of Engagement

The Rules of Engagement should define:

- Written authorization.
- Approved database systems.
- Permitted information-gathering activities.
- Assessment schedule.
- Prohibited activities.
- Data-handling requirements.
- Evidence retention.
- Change-management restrictions.
- Incident escalation procedures.
- Stop conditions.

### 2.3 Database-Specific Safety Requirements

Before assessment:

- Confirm whether the database is production or non-production.
- Identify business-critical dependencies.
- Confirm the permitted level of interaction.
- Avoid queries that modify or delete data.
- Avoid bulk data retrieval.
- Do not collect credentials or secret material.
- Do not alter database configuration.
- Coordinate any approved active testing with the database owner.

### 2.4 Authorization Checklist

- [ ] Written authorization obtained.
- [ ] Approved database systems identified.
- [ ] Production dependencies documented.
- [ ] Excluded systems documented.
- [ ] Assessment window confirmed.
- [ ] Permitted activities documented.
- [ ] Prohibited activities documented.
- [ ] Database owner identified.
- [ ] Evidence-handling requirements reviewed.
- [ ] Emergency contact recorded.

## 3. Database Asset Inventory

An accurate database inventory helps establish the environment's architecture and security requirements.

### 3.1 Important Inventory Information

| Information | Assessment purpose |
|---|---|
| Database platform | Identifies database technology |
| Version | Supports lifecycle and patch assessment |
| Hostname | Identifies the asset |
| IP address | Documents network location |
| Listening port | Identifies network exposure |
| Database role | Establishes business function |
| Operating system | Supports infrastructure assessment |
| Data classification | Establishes information sensitivity |
| Application dependencies | Identifies connected systems |
| System owner | Establishes accountability |
| Backup policy | Supports recovery assessment |

### 3.2 Database Inventory Template

| Field | Recorded value |
|---|---|
| Asset ID | |
| Hostname | |
| IP address | |
| Database platform | |
| Database version | |
| Operating system | |
| Listening port | |
| Database role | |
| Data classification | |
| Application dependencies | |
| System owner | |
| Business criticality | |

Use `Not assessed` where information is unavailable.

## 4. Database Network Exposure

Database network exposure determines which systems can communicate with the database service.

A database generally should not be reachable from networks that have no legitimate business requirement.

### 4.1 Network Review Areas

Review:

- Listening interfaces.
- Firewall restrictions.
- Approved application servers.
- Administrative access networks.
- Public network exposure.
- Network segmentation.
- Encrypted communication requirements.
- Monitoring and alerting.

### 4.2 Network Architecture Example

A typical segmented database environment may contain:

```text
                  Internet
                     |
                Web Firewall
                     |
                Web Servers
                     |
              Application Network
                     |
              Database Firewall
                     |
              Database Network
                     |
              Database Servers
```

Administrative access should follow the organization's approved management architecture.

### 4.3 Exposure Assessment Table

| Database | Port | Listening interface | Approved source | Assessment |
|---|---:|---|---|---|
| MySQL | 3306 | | | |
| PostgreSQL | 5432 | | | |
| MSSQL | 1433 | | | |
| Oracle | 1521 | | | |
| MongoDB | 27017 | | | |
| Redis | 6379 | | | |

### 4.4 Review Questions

1. Is the database required to accept network connections?
2. Which application servers require access?
3. Is administrative access separated from application traffic?
4. Is the database reachable from untrusted networks?
5. Are firewall rules documented?
6. Is database communication encrypted?
7. Are network access events monitored?

## 5. Authentication Assessment

Authentication determines whether a user or application can establish a database identity.

### 5.1 Authentication Methods

Common authentication mechanisms include:

- Database-managed accounts.
- Operating-system authentication.
- Directory-integrated authentication.
- Certificate-based authentication.
- Managed identities.
- Application-managed database identities.

Available methods differ by database platform and deployment.

### 5.2 Authentication Review Areas

Review:

- Approved authentication mechanisms.
- Password policy.
- MFA requirements where supported by the architecture.
- Administrative account governance.
- Inactive account handling.
- Service account ownership.
- Authentication failure monitoring.
- Account lifecycle management.

### 5.3 Administrative Accounts

Administrative database identities can have extensive control over database resources.

Review:

- Whether administrative accounts are individually assigned.
- Whether shared administrative accounts are avoided.
- Whether administrative access is restricted.
- Whether emergency access is documented.
- Whether administrative activity is audited.
- Whether access is periodically reviewed.

### 5.4 Authentication Assessment Table

| Review area | Evidence | Assessment |
|---|---|---|
| Authentication method | | |
| Administrative accounts | | |
| Password policy | | |
| MFA architecture | | |
| Inactive accounts | | |
| Service accounts | | |
| Authentication logging | | |

Do not perform password guessing, credential recovery, or authentication bypass testing.

## 6. Database Authorization and Privileges

Authentication establishes identity. Authorization determines what that identity is allowed to do.

### 6.1 Common Privilege Categories

| Privilege category | General purpose |
|---|---|
| Read | Access permitted data |
| Write | Modify permitted data |
| Execute | Execute approved routines |
| Create | Create database objects |
| Alter | Modify database objects |
| Drop | Remove database objects |
| Administrative | Manage database configuration and users |

Specific privilege names differ across platforms.

### 6.2 Role-Based Access Control

Role-Based Access Control (RBAC) assigns permissions through roles rather than managing every permission independently.

Example:

| Role | Intended access |
|---|---|
| Application Reader | Read approved application data |
| Application Writer | Modify approved application data |
| Reporting User | Access approved reporting views |
| Database Operator | Perform approved operational tasks |
| Database Administrator | Manage database infrastructure |

### 6.3 Least Privilege Review

Assess whether:

- Application accounts have only required permissions.
- Reporting accounts are read-only where appropriate.
- Administrative permissions are restricted.
- Unused accounts are reviewed.
- Role memberships have documented owners.
- Access is removed when no longer required.
- Privileged activity is monitored.

### 6.4 Privilege Assessment Table

| Identity or role | Business purpose | Assigned permissions | Owner | Assessment |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

Do not modify privileges or enumerate sensitive records beyond the authorized scope.

## 7. Database Encryption

Encryption helps protect database information against unauthorized disclosure.

Two important areas are encryption in transit and encryption at rest.

### 7.1 Encryption in Transit

Encryption in transit protects communication between:

- Applications and databases.
- Administrators and databases.
- Database clients and database servers.
- Replication endpoints.

Review:

- TLS requirements.
- Certificate validity.
- Certificate ownership.
- Supported protocol versions.
- Client-side certificate validation.
- Encryption policy for administrative connections.

### 7.2 Encryption at Rest

Encryption at rest protects stored database information and related storage components.

Possible controls include:

- Database-native encryption.
- Transparent Data Encryption.
- Encrypted storage volumes.
- Encrypted backup files.
- Key-management systems.
- Access restrictions for encryption keys.

### 7.3 Encryption Assessment Table

| Control | Enabled or required | Evidence | Assessment |
|---|---|---|---|
| Client-to-database TLS | | | |
| Certificate validation | | | |
| Encryption at rest | | | |
| Backup encryption | | | |
| Key management | | | |
| Key access restrictions | | | |

### 7.4 Encryption Review Questions

1. Is database communication encrypted?
2. Are certificates valid and managed?
3. Is encryption at rest required by data classification?
4. Are backups encrypted?
5. Are encryption keys separated from protected data?
6. Is key access restricted and audited?

## 8. Database Platform Security Reviews

Different database platforms have different security configuration models.

### 8.1 MySQL and MariaDB

Review:

- Database version and support status.
- Network binding configuration.
- Account and role governance.
- Authentication policy.
- TLS configuration.
- Administrative account restrictions.
- Audit logging availability.
- Backup encryption.
- Update management.

Common configuration locations may include:

```text
/etc/mysql/
/etc/my.cnf
/etc/my.cnf.d/
```

Actual paths depend on the distribution and installation method.

### 8.2 PostgreSQL

Review:

- PostgreSQL version.
- Client authentication configuration.
- Network listening configuration.
- Role membership.
- Database privileges.
- TLS configuration.
- Connection logging.
- Backup policy.

Common configuration files include:

```text
postgresql.conf
pg_hba.conf
```

Their locations vary by distribution and deployment.

### 8.3 Microsoft SQL Server

Review:

- SQL Server version and edition.
- Authentication mode.
- Administrative account governance.
- Database role membership.
- Network protocol configuration.
- TLS encryption.
- Auditing.
- Backup encryption.
- Patch management.

### 8.4 Oracle Database

Review:

- Database version and support status.
- Administrative account governance.
- Role and privilege assignment.
- Listener configuration.
- Network access restrictions.
- Encryption requirements.
- Audit configuration.
- Backup and recovery policy.

### 8.5 MongoDB

Review:

- Authentication configuration.
- Role-based access control.
- Network binding.
- TLS configuration.
- Administrative account governance.
- Audit logging availability.
- Backup security.
- Software support status.

### 8.6 Redis

Review:

- Network binding.
- Protected mode.
- Authentication and access-control configuration.
- TLS support and requirements.
- Administrative access.
- Dangerous or unnecessary exposed functionality.
- Monitoring.
- Backup requirements.

Redis should not be assumed to be safe simply because it is deployed on an internal network.

## 9. Database Patch Management

Outdated database software may contain known security vulnerabilities.

### 9.1 Patch Assessment Areas

Review:

- Database version.
- Vendor support lifecycle.
- Installed security updates.
- Critical security advisories.
- Patch deployment records.
- Maintenance windows.
- Restart requirements.
- Application compatibility.
- Rollback procedures.

### 9.2 Security Advisory Sources

| Source | Purpose |
|---|---|
| Microsoft Security Response Center | Microsoft security advisories |
| MySQL Security | MySQL security information |
| PostgreSQL Security | PostgreSQL security announcements |
| MariaDB Security | MariaDB security advisories |
| Oracle Critical Patch Updates | Oracle security updates |
| MongoDB Security | MongoDB security information |
| Redis Security | Redis security information |
| NVD | Vulnerability information |
| CISA KEV | Known exploited vulnerabilities |

### 9.3 Patch Assessment Table

| Field | Recorded value |
|---|---|
| Database platform | |
| Installed version | |
| Supported status | |
| Latest approved security update | |
| Known relevant advisories | |
| Patch deployment policy | |
| Last update date | |
| Assessment result | |

Do not classify a database as vulnerable solely because a version string appears old. Validate the vendor's support and patch information.

## 10. Database Logging and Monitoring

Database auditing helps organizations identify and investigate suspicious or unauthorized activity.

### 10.1 Important Monitoring Areas

Review whether the database environment records:

- Successful authentication.
- Failed authentication.
- Administrative activity.
- Account creation and removal.
- Role and privilege changes.
- Configuration changes.
- Database startup and shutdown.
- Backup operations.
- Database errors.
- Security policy violations.

### 10.2 Monitoring Architecture

A common monitoring architecture is:

```text
       Database Servers
              |
        Audit Records
              |
       Log Collection
              |
       Central SIEM
              |
       Security Alerts
              |
       Investigation Team
```

### 10.3 Logging Assessment

| Review area | Evidence | Assessment |
|---|---|---|
| Authentication events | | |
| Administrative events | | |
| Account changes | | |
| Privilege changes | | |
| Configuration changes | | |
| Backup events | | |
| Centralized logging | | |
| Retention policy | | |

### 10.4 Logging Quality

Assess:

- Whether important events are collected.
- Whether timestamps are synchronized.
- Whether logs are centrally forwarded.
- Whether log access is restricted.
- Whether retention requirements are met.
- Whether alerts are investigated.
- Whether sensitive data is excluded from unnecessary logging.

## 11. Database Backup and Recovery

Database availability and integrity depend on reliable backup and recovery processes.

### 11.1 Backup Types

| Backup type | General purpose |
|---|---|
| Full backup | Captures a complete backup set |
| Incremental backup | Captures changes since a prior backup point |
| Differential backup | Captures changes since a full backup |
| Transaction log backup | Supports point-in-time recovery in applicable systems |
| Snapshot | Captures a point-in-time storage or database state |

Available backup methods differ across database platforms.

### 11.2 Backup Security Review

Review:

- Backup frequency.
- Backup scope.
- Backup encryption.
- Backup storage location.
- Access restrictions.
- Retention policy.
- Off-site or isolated copies.
- Restoration testing.
- Recovery objectives.
- Backup monitoring.

### 11.3 Recovery Objectives

| Term | Meaning |
|---|---|
| RPO | Recovery Point Objective — acceptable data-loss interval |
| RTO | Recovery Time Objective — acceptable restoration time |

### 11.4 Backup Assessment Table

| Control | Evidence | Assessment |
|---|---|---|
| Backup schedule | | |
| Backup encryption | | |
| Storage access restrictions | | |
| Retention policy | | |
| Isolated backup copies | | |
| Restoration tests | | |
| RPO documented | | |
| RTO documented | | |

The presence of a backup file does not prove recoverability. Restoration should be validated through approved tests.

## 12. Application-to-Database Security

Applications frequently connect to databases through dedicated service identities.

An insecure application-to-database connection can expose sensitive data or provide excessive database permissions.

### 12.1 Review Areas

- Dedicated application database identity.
- Least-privilege database permissions.
- Secure secret storage.
- Connection encryption.
- Connection-string management.
- Environment separation.
- Secret rotation procedures.
- Application logging.
- Database connection monitoring.

### 12.2 Connection Security Checklist

- [ ] Application uses a dedicated database identity.
- [ ] Database privileges match application requirements.
- [ ] Credentials are not stored in source code.
- [ ] Secret storage is appropriately protected.
- [ ] Connection encryption requirements are met.
- [ ] Development and production identities are separated.
- [ ] Credential rotation is documented.
- [ ] Database access is monitored.

Do not extract application secrets or retrieve database credentials during this laboratory.

## 13. Metasploit and Database Service Assessment

Metasploit includes auxiliary modules that can support authorized database service identification.

These modules may help an assessor understand service availability and metadata.

### 13.1 Example Auxiliary Modules

| Module | General purpose |
|---|---|
| `auxiliary/scanner/mysql/mysql_version` | MySQL service version identification |
| `auxiliary/scanner/mssql/mssql_ping` | Microsoft SQL Server service discovery |
| `auxiliary/scanner/postgres/postgres_version` | PostgreSQL service identification, where available |
| `auxiliary/scanner/mongodb/mongodb_login` | Authentication-related module; requires careful scope review |

Module names and availability may vary by Framework version.

Authentication-oriented modules should not be used for password guessing or unauthorized login attempts.

### 13.2 Safe Module Inspection

The following Msfconsole commands inspect module metadata:

```text
search type:auxiliary mysql
```

```text
info auxiliary/scanner/mysql/mysql_version
```

```text
show options
```

For another database platform, search for its relevant service-identification modules and inspect the available documentation.

No module needs to be executed for this laboratory.

### 13.3 Module Review Checklist

- [ ] Module purpose understood.
- [ ] Module category identified.
- [ ] Required options reviewed.
- [ ] Potential operational impact considered.
- [ ] Authentication-related behavior identified.
- [ ] Assessment scope verified.
- [ ] Authorization confirmed.

## 14. Common Database Security Weaknesses

| Observation | Potential risk | Recommended review |
|---|---|---|
| Public database exposure | Unnecessary external attack surface | Restrict network access |
| Excessive database privileges | Increased impact of account compromise | Apply least privilege |
| Unsupported database version | Missing security updates | Upgrade planning |
| Unencrypted database communication | Potential information disclosure | Require secure transport |
| Weak account governance | Unmanaged access | Review account lifecycle |
| Unprotected backups | Sensitive information exposure | Encrypt and restrict backups |
| Inadequate audit logging | Reduced investigation capability | Improve monitoring |
| Shared administrative identities | Reduced accountability | Use individually assigned accounts |
| Excessive application permissions | Increased application compromise impact | Review application roles |
| Unmanaged encryption keys | Increased data exposure risk | Improve key management |
| Unrestricted administrative access | Excessive operational exposure | Restrict management networks |

Each observation requires evidence and contextual validation before being classified as a vulnerability.

## 15. Practical Exercise — Database Server Assessment

This exercise uses a fictional database environment.

No exploitation, credential attacks, unauthorized authentication, or data extraction is required.

### Scenario

An organization has authorized a configuration review of a PostgreSQL database server.

The fictional inventory is:

| Field | Recorded value |
|---|---|
| Asset ID | DB-001 |
| Hostname | DB-LAB-01 |
| Database platform | PostgreSQL |
| Database version | Requires verification |
| Port | 5432 |
| Network exposure | Internal network |
| Authentication policy | Requires review |
| TLS configuration | Requires review |
| Database roles | Requires review |
| Audit logging | Requires review |
| Backup status | Requires verification |
| System owner | Not recorded |

These values are fictional.

### Exercise A: Asset Inventory

Identify:

1. Which inventory fields are incomplete?
2. Why is database version important?
3. Why should the database's business role be documented?
4. Which application systems depend on this database?
5. Who should confirm the system owner?

### Exercise B: Network Exposure

Document:

- Listening interface.
- Database port.
- Approved application sources.
- Administrative access networks.
- Firewall restrictions.
- Encryption requirements.

Explain why a database service should not automatically be accessible from every internal network.

### Exercise C: Authentication and Authorization

Prepare a review checklist for:

- Administrative accounts.
- Application accounts.
- Read-only roles.
- Service identities.
- Inactive accounts.
- Privilege assignments.
- Authentication logging.

Do not collect passwords or attempt authentication bypasses.

### Exercise D: Encryption and Backup

Evaluate:

- Client-to-database encryption.
- Certificate management.
- Encryption at rest.
- Backup encryption.
- Key management.
- Backup retention.
- Restoration testing.

Document missing evidence separately from confirmed security weaknesses.

### Exercise E: Findings

Create at least three findings based on the fictional scenario.

Possible topics:

- Missing system ownership.
- Unverified TLS configuration.
- Incomplete account review.
- Unverified backup restoration.
- Missing patch assessment.

Each finding must include evidence, impact, and a remediation recommendation.

## 16. Database Server Assessment Report

### 16.1 Executive Summary

Document:

- Assessment objective.
- Assessed database systems.
- Main security observations.
- Highest-priority findings.
- Recommended improvements.

### 16.2 Assessment Scope

| Field | Description |
|---|---|
| Assessment ID | |
| Organization | |
| Assessment owner | |
| Assessment period | |
| Authorized systems | |
| Excluded systems | |
| Permitted activities | |
| Assessment limitations | |

### 16.3 Database Inventory

| Hostname | Platform | Version | Port | Business role |
|---|---|---|---:|---|
| | | | | |

### 16.4 Access and Network Review

| Area | Observed state | Assessment |
|---|---|---|
| Network exposure | | |
| Firewall policy | | |
| Authentication | | |
| Administrative accounts | | |
| Application identities | | |
| Role assignments | | |
| TLS configuration | | |

### 16.5 Security Configuration Summary

| Control area | Assessment result | Evidence |
|---|---|---|
| Database support status | | |
| Patch management | | |
| Authentication policy | | |
| Authorization | | |
| Encryption in transit | | |
| Encryption at rest | | |
| Audit logging | | |
| Backup and recovery | | |
| Application connectivity | | |

### 16.6 Findings

For each finding, use this structure:

**Finding ID:**

**Title:**

**Severity:**

**Affected database:**

**Observation:**

Describe the observed condition.

**Evidence:**

List supporting configuration records and observations.

**Impact:**

Explain the potential technical or business consequences.

**Recommendation:**

Provide an actionable remediation recommendation.

**Limitations:**

Document missing information or assessment restrictions.

### 16.7 Remediation Plan

| Finding ID | Recommendation | Responsible team | Priority | Target date | Status |
|---|---|---|---|---|---|
| | | | | | |

## 17. Common Mistakes

| Mistake | Why it matters |
|---|---|
| Assessing a production database without coordination | Can affect critical business operations |
| Treating every database port as a vulnerability | Business purpose and exposure determine risk |
| Ignoring database roles | Excessive privileges may remain undetected |
| Collecting credentials or database secrets | Creates unnecessary sensitive-data exposure |
| Retrieving large amounts of production data | Increases confidentiality and operational risk |
| Ignoring TLS configuration | Communication may lack appropriate protection |
| Assuming backups are recoverable | Restoration must be tested |
| Ignoring application database identities | Application permissions may be excessive |
| Treating a version string as conclusive vulnerability evidence | Vendor advisories and patch history must be validated |
| Ignoring database logs | Reduces investigation capability |
| Failing to document assessment limitations | Can produce misleading conclusions |

## 18. Knowledge Check

1. What is the purpose of a Database Server Assessment?
2. Name four common database platforms.
3. What is the conventional port for PostgreSQL?
4. What is the difference between authentication and authorization?
5. What is Role-Based Access Control?
6. Why should application database accounts follow least privilege?
7. What is the difference between encryption in transit and encryption at rest?
8. Why should administrative database access be restricted?
9. Why is a database version alone insufficient to establish vulnerability status?
10. What is the purpose of database auditing?
11. What is the difference between RPO and RTO?
12. Why should database backups be encrypted?
13. Why should application credentials not be stored in source code?
14. What is the purpose of a database service-identification module?
15. Why should authentication-oriented modules receive careful scope review?
16. Why must production database assessments be coordinated with system owners?

## 19. Completion Checklist

- [ ] Understood Database Server Assessment objectives.
- [ ] Identified common database platforms.
- [ ] Reviewed common database ports.
- [ ] Defined assessment scope and authorization.
- [ ] Created a database asset inventory.
- [ ] Reviewed network exposure.
- [ ] Understood authentication and authorization.
- [ ] Reviewed role-based access control.
- [ ] Reviewed encryption requirements.
- [ ] Reviewed database-specific security areas.
- [ ] Reviewed patch management.
- [ ] Reviewed database logging and monitoring.
- [ ] Reviewed backup and recovery.
- [ ] Reviewed application-to-database security.
- [ ] Inspected Metasploit auxiliary module metadata.
- [ ] Completed the fictional database assessment.
- [ ] Prepared an assessment report.
- [ ] Answered the knowledge check.

## 20. References

- [MySQL Documentation](https://dev.mysql.com/doc/)
- [MariaDB Documentation](https://mariadb.com/kb/en/documentation/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Microsoft SQL Server Documentation](https://learn.microsoft.com/en-us/sql/sql-server/)
- [Oracle Database Documentation](https://docs.oracle.com/en/database/)
- [MongoDB Security Documentation](https://www.mongodb.com/docs/manual/security/)
- [Redis Security Documentation](https://redis.io/docs/latest/operate/oss_and_stack/management/security/)
- [Rapid7 — Metasploit Documentation](https://docs.metasploit.com/)
- [NIST — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final)
- [CISA — Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

---

## Next Laboratory

**Lab 42 — Full Assessment**

The next laboratory combines the assessment methodologies from previous real-world labs into one structured, end-to-end security assessment exercise.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
