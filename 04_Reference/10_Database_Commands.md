
# Database Commands Reference

> A practical reference to Metasploit database connectivity, workspace organization, host and service records, vulnerability data, imports, exports, and database troubleshooting.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Understanding the Metasploit Database](#2-understanding-the-metasploit-database)
3. [Database Architecture](#3-database-architecture)
4. [Database Connection](#4-database-connection)
5. [Database Status and Management](#5-database-status-and-management)
6. [Workspace Management](#6-workspace-management)
7. [Host Management](#7-host-management)
8. [Service Management](#8-service-management)
9. [Vulnerability Records](#9-vulnerability-records)
10. [Credential Records](#10-credential-records)
11. [Loot and Notes](#11-loot-and-notes)
12. [Database Import and Export](#12-database-import-and-export)
13. [Database-Integrated Scanning](#13-database-integrated-scanning)
14. [Database Analysis and Statistics](#14-database-analysis-and-statistics)
15. [Database Troubleshooting](#15-database-troubleshooting)
16. [Database Security and Data Hygiene](#16-database-security-and-data-hygiene)
17. [Quick Reference](#17-quick-reference)
18. [Knowledge Check](#18-knowledge-check)
19. [Official References](#19-official-references)

---

## 1. Introduction

Metasploit Framework provides database integration to store and organize information collected during authorized security assessments.

The database can retain information such as:

- Discovered hosts.
- Network services.
- Vulnerability records.
- Credential records.
- Notes.
- Loot.
- Assessment-related metadata.

Database integration makes it easier to manage information across multiple testing activities.

### Why Use a Database?

| Benefit | Description |
|---|---|
| Centralized storage | Keeps assessment data in one location |
| Workspace separation | Separates different projects and environments |
| Host inventory | Maintains discovered host records |
| Service inventory | Stores discovered network services |
| Vulnerability tracking | Organizes vulnerability records |
| Data import | Imports supported scan results |
| Data export | Exports stored assessment information |
| Historical organization | Preserves records between console sessions |

### Important Principle

A database is not mandatory for running Metasploit Framework.

However, several Framework capabilities depend on a connected data service.

---

## 2. Understanding the Metasploit Database

Metasploit Framework uses PostgreSQL as its traditional database backend.

The database stores information generated or imported during supported Framework activities.

### Common Database Records

| Record | Description |
|---|---|
| Hosts | Systems discovered during an assessment |
| Services | Network services associated with hosts |
| Vulnerabilities | Vulnerability-related records |
| Credentials | Credential records |
| Loot | Collected files and other assessment artifacts |
| Notes | Additional information associated with assessment data |

### Database Command Categories

Metasploit database commands can be grouped into several categories.

| Category | Examples |
|---|---|
| Connection | `db_connect`, `db_disconnect`, `db_status` |
| Workspace | `workspace` |
| Host inventory | `hosts` |
| Service inventory | `services` |
| Vulnerability records | `vulns` |
| Credential records | `creds` |
| Artifact records | `loot` |
| Notes | `notes` |
| Import/export | `db_import`, `db_export` |
| Scanning | `db_nmap` |
| Analysis | `analyze` |

---

## 3. Database Architecture

The database integration connects Metasploit Framework to a supported data service.

### Conceptual Architecture

```text
              Metasploit Framework
                       |
                       v
                  Msfconsole
                       |
                       v
                 Data Service
                       |
                       v
                  PostgreSQL
                       |
          +------------+------------+
          |            |            |
          v            v            v
        Hosts       Services      Vulns
          |            |            |
          +------------+------------+
                       |
             Additional Records
                       |
             +---------+---------+
             |         |         |
             v         v         v
           Creds      Loot     Notes
```

### Database Setup Utility

`msfdb` is a utility included with Metasploit installations.

It helps configure and manage the database and the associated Metasploit data service.

The exact supported operations depend on the installation method and Framework version.

### Database Independence

Metasploit can run without a connected database.

Without a database connection, however, database-backed inventory and storage functionality will be unavailable or limited.

### Important Distinction

| Component | Responsibility |
|---|---|
| Metasploit Framework | Security testing framework |
| Msfconsole | Interactive console |
| PostgreSQL | Database backend |
| Msfdb | Database setup and management utility |
| Data Service | Provides database access to Framework |

---

## 4. Database Connection

Metasploit provides commands to connect to and disconnect from a data service.

### Check Database Status

```text
db_status
```

This displays the current data service connection status.

Example:

```text
[*] postgresql connected to msf_database
```

The exact output depends on the configured data service.

### Connect to a Database

The general connection command is:

```text
db_connect <OPTIONS> <URL>
```

A traditional PostgreSQL connection URL can contain:

```text
db_connect <USERNAME>:<PASSWORD>@<HOST>:<PORT>/<DATABASE>
```

Use valid credentials from your own local laboratory configuration.

**Security note:** Avoid placing real passwords directly in terminal commands, screenshots, shared logs, or public repositories. Command-line arguments may be exposed through process information or shell history.

### Connect Using a YAML Configuration

```text
db_connect -y <DATABASE_CONFIG_PATH>
```

The `-y` option specifies a database configuration file.

### List Saved Data Services

```text
db_connect -l
```

This lists previously saved data service connections where supported.

### Connect with a Named Service

The `-n` option specifies a name for a saved connection.

General structure:

```text
db_connect -n <SERVICE_NAME> <URL>
```

### Connection Options

| Option | Description |
|---|---|
| `-l` | List saved data services |
| `-y` | Use a YAML configuration file |
| `-n` | Specify a saved connection name |

### Disconnect

```text
db_disconnect
```

This disconnects from the current data service.

### Important Limitation

Metasploit supports one active data service connection at a time.

Disconnect from the current service before switching to another.

---

## 5. Database Status and Management

### Core Database Commands

| Command | Description |
|---|---|
| `db_status` | Display current data service status |
| `db_connect` | Connect to a data service |
| `db_disconnect` | Disconnect from a data service |
| `db_save` | Save the current connection as the default |
| `db_remove` | Remove a saved data service entry |
| `db_stats` | Display database statistics |

### Save the Current Connection

```text
db_save
```

This saves the current data service connection as the default connection for later use.

### Remove a Saved Connection

```text
db_remove
```

Use the command's help output to review the supported arguments and select the intended saved entry.

### Display Database Statistics

```text
db_stats
```

This displays database statistics for the connected service.

Depending on the Framework version, statistics can include:

- Workspace information.
- Host counts.
- Service counts.
- Vulnerability counts.
- Notes.
- Credential records.

### Database Management Workflow

```text
Start Msfconsole
       |
       v
Check Database Status
       |
       v
Is Database Connected?
       |
    +--+--+
    |     |
   Yes    No
    |     |
    v     v
 Continue  Configure Connection
    |     |
    +--+--+
       |
       v
 Review Workspace
       |
       v
 Inspect Database Records
```

---

## 6. Workspace Management

A workspace is a logical container for separating assessment data.

Workspaces help prevent records from unrelated projects from being mixed together.

### List Workspaces

```text
workspace
```

### Create a Workspace

```text
workspace -a <WORKSPACE_NAME>
```

### Switch Workspace

```text
workspace <WORKSPACE_NAME>
```

### List Workspaces Explicitly

```text
workspace -l
```

### Verbose Workspace Listing

```text
workspace -v
```

### Rename a Workspace

```text
workspace -r <OLD_NAME> <NEW_NAME>
```

### Delete a Workspace

```text
workspace -d <WORKSPACE_NAME>
```

### Delete All Workspaces

```text
workspace -D
```

**Warning:** Deleting workspaces can remove associated assessment records. Do not use destructive workspace commands without verifying the target and preserving required data.

### Workspace Command Reference

| Command | Purpose |
|---|---|
| `workspace` | Display or switch workspaces |
| `workspace -a NAME` | Add a workspace |
| `workspace -l` | List workspaces |
| `workspace -v` | List workspaces with additional details |
| `workspace -r OLD NEW` | Rename a workspace |
| `workspace -d NAME` | Delete a workspace |
| `workspace -D` | Delete all workspaces |

### Example Workspace Structure

```text
Metasploit Database
       |
       +-- Internal_Lab
       |
       +-- Web_Assessment
       |
       +-- Network_Lab
       |
       +-- Training_Environment
```

These are logical examples, not automatic Framework workspace names.

### Workspace Best Practices

- Create a separate workspace for each assessment.
- Use descriptive workspace names.
- Avoid mixing production and laboratory data.
- Review the active workspace before importing records.
- Export important data before deleting a workspace.

---

## 7. Host Management

The `hosts` command displays and manages host records.

A host record represents a system associated with the current database workspace.

### List Hosts

```text
hosts
```

### Show Active Hosts

```text
hosts -u
```

This filters for hosts marked as up.

### Add a Host

```text
hosts -a <ADDRESS>
```

### Delete a Host

```text
hosts -d <ADDRESS>
```

**Warning:** Deleting a host can affect associated assessment records. Verify the target record and workspace before performing destructive operations.

### Select Specific Columns

```text
hosts -c <COLUMN>
```

This displays selected host information.

### Export Host Records

```text
hosts -o <OUTPUT_FILE>
```

This writes host information to a CSV-style output file in supported Framework versions.

### Common Host Fields

| Field | Description |
|---|---|
| `address` | Host address |
| `name` | Host name |
| `mac` | MAC address |
| `arch` | Architecture |
| `os_name` | Operating system |
| `os_flavor` | Operating system variant |
| `os_sp` | Service pack information |
| `state` | Host state |
| `purpose` | Host purpose |
| `info` | Additional information |
| `comments` | User comments |
| `service_count` | Associated service count |
| `vuln_count` | Associated vulnerability count |
| `workspace` | Associated workspace |

Available columns can vary by Framework version.

### Host Inventory Workflow

```text
Select Workspace
       |
       v
List Hosts
       |
       v
Review Host Information
       |
       v
Inspect Associated Services
       |
       v
Document Relevant Findings
```

---

## 8. Service Management

The `services` command lists service records associated with hosts.

A service record can contain information about a network service discovered during an authorized assessment.

### List Services

```text
services
```

### Filter by Host

```text
services -a <ADDRESS>
```

### Filter by Port

```text
services -p <PORT>
```

### Filter by Protocol

```text
services -r <PROTOCOL>
```

The exact filter combinations and supported options depend on the installed Framework version.

### Common Service Fields

| Field | Description |
|---|---|
| `host` | Associated host |
| `port` | Service port |
| `proto` | Transport protocol |
| `name` | Service name |
| `state` | Service state |
| `info` | Additional service information |
| `created_at` | Record creation time |
| `updated_at` | Last update time |

### Example Service Inventory

| Host | Port | Protocol | Service |
|---|---:|---|---|
| 192.0.2.10 | 80 | TCP | HTTP |
| 192.0.2.10 | 443 | TCP | HTTPS |
| 192.0.2.20 | 22 | TCP | SSH |

These addresses are documentation examples using the reserved TEST-NET address space.

### Why Service Records Matter

Service records help organize:

- Exposed network services.
- Service versions.
- Protocol information.
- Host-to-service relationships.
- Assessment observations.

---

## 9. Vulnerability Records

The `vulns` command displays vulnerability records stored in the database.

### List Vulnerabilities

```text
vulns
```

### Filter by Host

```text
vulns -a <ADDRESS>
```

### Filter by Port

```text
vulns -p <PORT>
```

### Filter by Service

```text
vulns -S <SERVICE>
```

The exact filter syntax should be checked using the local command help.

### Vulnerability Record Information

Depending on the source and record type, vulnerability records can contain:

| Field | Description |
|---|---|
| Host | Associated system |
| Port | Associated service port |
| Name | Vulnerability identifier or name |
| Service | Associated service |
| Info | Additional information |
| References | Supporting identifiers or references |
| Workspace | Associated workspace |

### Important Distinction

A database vulnerability record is not automatically proof that a system is exploitable.

Records may originate from different sources, including imported scan results or Framework modules.

Always validate findings using appropriate evidence and authorized testing procedures.

---

## 10. Credential Records

The `creds` command displays credential records stored in the database.

### List Credential Records

```text
creds
```

### Credential Data

Credential records may contain sensitive information such as:

- Usernames.
- Password-related data.
- Hashes.
- Authentication information.
- Associated hosts.
- Service relationships.

### Security Considerations

Credential records are highly sensitive.

- Do not expose credentials in screenshots.
- Never commit credential databases to public repositories.
- Restrict access to exported files.
- Encrypt sensitive backups.
- Avoid unnecessary collection.
- Follow the assessment's data-handling requirements.
- Remove sensitive records according to the agreed retention policy.

### Important Note

This reference covers credential record management and safe handling, not credential extraction or unauthorized account access.

---

## 11. Loot and Notes

Metasploit stores additional assessment artifacts and contextual information.

### Loot

Loot represents collected files or other data artifacts stored by supported Framework modules.

List stored loot:

```text
loot
```

Loot may include:

- Collected files.
- Configuration artifacts.
- Evidence files.
- Other module-generated data.

### Notes

Notes store additional information associated with assessment records.

List notes:

```text
notes
```

Notes can help document:

- Observations.
- Assessment context.
- Service information.
- Additional module results.
- Relevant evidence descriptions.

### Loot vs. Notes

| Property | Loot | Notes |
|---|---|---|
| Purpose | Store collected artifacts | Store contextual information |
| Typical content | Files and data artifacts | Text and metadata |
| Database command | `loot` | `notes` |
| Security sensitivity | Can be high | Depends on recorded content |

### Safe Handling

Treat loot and notes as potentially sensitive assessment data.

Do not publish collected artifacts or private environment details without authorization.

---

## 12. Database Import and Export

Metasploit supports importing and exporting database information.

### Import Scan Results

```text
db_import <FILE_PATH>
```

The Framework attempts to identify the supported file type automatically.

### Export Database

```text
db_export <OUTPUT_FILE>
```

The command exports database contents in a supported format.

### Common Import Sources

Supported import formats can include:

- Nmap XML.
- Nessus XML.
- Qualys XML.
- Other supported scanner output formats.

The exact list depends on the installed Framework version.

### Import Workflow

```text
Prepare Authorized Scan Result
            |
            v
Select Correct Workspace
            |
            v
Inspect Import File
            |
            v
Run db_import
            |
            v
Review Hosts and Services
            |
            v
Validate Imported Records
```

### Export Workflow

```text
Select Workspace
       |
       v
Review Database Contents
       |
       v
Run db_export
       |
       v
Verify Export File
       |
       v
Store Securely
```

### Import and Export Considerations

- Confirm the correct workspace before importing.
- Review the source file before importing it.
- Avoid importing untrusted or malformed data into important environments.
- Verify imported records.
- Protect exported files.
- Check whether the export contains sensitive information.
- Keep backups in access-controlled locations.

### Important Distinction

Importing a scan result does not necessarily mean that every finding has been independently verified.

Imported information should retain its original source and assessment context.

---

## 13. Database-Integrated Scanning

Metasploit provides `db_nmap` to execute Nmap and automatically record supported results in the connected database.

### General Syntax

```text
db_nmap <NMAP_OPTIONS>
```

### What It Does

Conceptually:

```text
          db_nmap
              |
              v
        Nmap Execution
              |
              v
        Scan Results
              |
              v
       Database Import
              |
       +------+------+
       |             |
       v             v
     Hosts        Services
```

### Example: Authorized Local Laboratory

```text
db_nmap -sV 127.0.0.1
```

This example is limited to the local machine.

### Inspect Recorded Results

```text
hosts
```

```text
services
```

### Why Use db_nmap?

| Capability | Benefit |
|---|---|
| Nmap integration | Runs Nmap from the Metasploit console |
| Automatic recording | Stores supported scan results |
| Host inventory | Updates host records |
| Service inventory | Updates service records |
| Workspace association | Organizes results by active workspace |

### Important Notes

- Nmap must be installed and available.
- A database connection is required for database-backed recording.
- Only scan systems covered by your authorization.
- Scan results should be validated and documented.

---

## 14. Database Analysis and Statistics

Metasploit provides commands for reviewing stored information.

### Analyze Database Records

```text
analyze
```

The `analyze` command can examine database information associated with a specific address or address range.

Consult local help for supported arguments and analysis behavior.

### Display Database Statistics

```text
db_stats
```

This provides a high-level overview of database contents.

### Useful Review Commands

| Command | Purpose |
|---|---|
| `hosts` | Review host records |
| `services` | Review service records |
| `vulns` | Review vulnerability records |
| `creds` | Review credential records |
| `loot` | Review stored artifacts |
| `notes` | Review notes |
| `workspace -l` | Review available workspaces |
| `db_stats` | Review database statistics |

### Suggested Review Process

1. Confirm the active data service.
2. Identify the current workspace.
3. Review host inventory.
4. Review associated services.
5. Review vulnerability records.
6. Review notes and artifacts.
7. Check database statistics.
8. Document important findings.

---

## 15. Database Troubleshooting

Database problems can affect inventory, imports, exports, and other Framework functionality.

### Common Problems

| Problem | Possible Cause | Recommended Investigation |
|---|---|---|
| Database disconnected | Data service is unavailable | Check `db_status` |
| Connection refused | Database service is not listening | Inspect database service status |
| Authentication failure | Incorrect database credentials | Review local configuration |
| Database not found | Incorrect database name | Verify the configured database |
| Connection timeout | Network or service issue | Check database connectivity |
| Import failure | Unsupported or malformed file | Inspect source file format |
| Empty host list | Wrong workspace or no imported records | Review workspace and import history |
| No service records | Scan results were not recorded | Check database connection and scan output |
| Workspace unavailable | Incorrect name or database issue | Run `workspace -l` |
| Export failure | File permissions or database issue | Check destination path and connection |

### Diagnostic Commands

Check database status:

```text
db_status
```

List workspaces:

```text
workspace -l
```

Review database statistics:

```text
db_stats
```

Display database command help:

```text
db_connect -h
```

Display workspace help:

```text
workspace -h
```

### Troubleshooting Workflow

```text
Identify Database Problem
          |
          v
Run db_status
          |
          v
Is Data Service Connected?
          |
      +---+---+
      |       |
     Yes      No
      |       |
      v       v
Check Data   Inspect Database
Records      Service and Config
      |       |
      +---+---+
          |
          v
Verify Workspace
          |
          v
Review Import / Export
          |
          v
Document Result
```

### Database Service Checks

On Linux systems, PostgreSQL service management depends on the distribution and installation method.

A common systemd status check is:

```bash
sudo systemctl status postgresql
```

This checks the PostgreSQL service state on systems using systemd.

Do not assume that every Metasploit installation uses the same service name or database configuration.

---

## 16. Database Security and Data Hygiene

Metasploit databases can contain sensitive assessment information.

Proper handling is essential.

### Security Checklist

- [ ] Restrict database access.
- [ ] Use strong database credentials.
- [ ] Avoid storing real passwords in public command history.
- [ ] Separate projects using workspaces.
- [ ] Protect exported database files.
- [ ] Encrypt backups containing sensitive information.
- [ ] Avoid committing database files to Git.
- [ ] Remove unnecessary sensitive records according to policy.
- [ ] Verify the destination before exporting data.
- [ ] Keep assessment data only for the approved retention period.

### Git Exclusion

A project repository should not contain local database files or sensitive assessment exports.

Example `.gitignore` entries:

```gitignore
# Local database and assessment data
*.dump
*.sql
*.sqlite
*.db

# Sensitive assessment exports
loot/
evidence/
exports/
```

Adjust these patterns to the actual repository structure.

### Data Classification

| Data Type | Suggested Handling |
|---|---|
| Host inventory | Internal assessment data |
| Service inventory | Internal assessment data |
| Vulnerability findings | Restricted assessment data |
| Credential records | Highly sensitive |
| Loot | Potentially highly sensitive |
| Database backups | Restricted and access-controlled |
| Public documentation | Sanitized, non-sensitive information only |

---

## 17. Quick Reference

### Connection Commands

| Command | Purpose |
|---|---|
| `db_status` | Check connection status |
| `db_connect` | Connect to a data service |
| `db_connect -l` | List saved services |
| `db_connect -y FILE` | Connect using YAML configuration |
| `db_disconnect` | Disconnect |
| `db_save` | Save the current connection |
| `db_remove` | Remove a saved connection |

### Workspace Commands

| Command | Purpose |
|---|---|
| `workspace` | Display or switch workspaces |
| `workspace -a NAME` | Create workspace |
| `workspace -l` | List workspaces |
| `workspace -v` | Verbose workspace list |
| `workspace -r OLD NEW` | Rename workspace |
| `workspace -d NAME` | Delete workspace |
| `workspace -D` | Delete all workspaces |

### Data Commands

| Command | Purpose |
|---|---|
| `hosts` | List hosts |
| `services` | List services |
| `vulns` | List vulnerabilities |
| `creds` | List credential records |
| `loot` | List stored artifacts |
| `notes` | List notes |
| `db_stats` | Show database statistics |
| `analyze` | Analyze database information |

### Import and Export

| Command | Purpose |
|---|---|
| `db_import FILE` | Import supported scan results |
| `db_export FILE` | Export database contents |
| `db_nmap OPTIONS` | Execute Nmap with database integration |

### Core Concepts

| Concept | Meaning |
|---|---|
| PostgreSQL | Traditional Metasploit database backend |
| msfdb | Database setup and management utility |
| Data Service | Database access layer |
| Workspace | Logical data separation |
| Host | Discovered system record |
| Service | Network service record |
| Vulnerability | Vulnerability-related database record |
| Credential | Authentication-related record |
| Loot | Stored assessment artifact |
| Note | Additional assessment information |

---

## 18. Knowledge Check

### Questions

**1. Is a database mandatory for running Metasploit Framework?**

A. Yes  
B. No  

**2. Which database backend does Metasploit traditionally use?**

A. MySQL  
B. SQLite  
C. PostgreSQL  
D. MongoDB  

**3. Which command checks the current database connection?**

A. `db_status`  
B. `workspace`  
C. `hosts`  
D. `services`  

**4. What is the purpose of a workspace?**

A. To change the operating system  
B. To separate assessment data  
C. To create payloads  
D. To manage network interfaces  

**5. Which command lists host records?**

A. `services`  
B. `loot`  
C. `hosts`  
D. `creds`  

**6. Which command lists service records?**

A. `services`  
B. `notes`  
C. `vulns`  
D. `jobs`  

**7. What does `db_import` do?**

A. Deletes a database  
B. Imports supported scan result files  
C. Starts PostgreSQL  
D. Creates a payload  

**8. What is the purpose of `db_nmap`?**

A. Run Nmap and record supported results in the database  
B. Export credential records  
C. Delete host records  
D. Create workspaces  

**9. Which command lists stored loot?**

A. `loot`  
B. `notes`  
C. `hosts`  
D. `workspace`  

**10. Why should database exports be protected?**

A. They may contain sensitive assessment information  
B. They cannot be opened  
C. They automatically delete workspaces  
D. They change the database password  

### Answer Key

| Question | Answer |
|---|---|
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | B |
| 5 | C |
| 6 | A |
| 7 | B |
| 8 | A |
| 9 | A |
| 10 | A |

---

## 19. Official References

- [Rapid7 — Managing the Metasploit Database](https://docs.rapid7.com/metasploit/managing-the-database/)
- [Rapid7 — Database Support](https://docs.metasploit.com/docs/using-metasploit/intermediate/metasploit-database-support.html)
- [Rapid7 — Managing Metasploit](https://docs.rapid7.com/metasploit/managing-metasploit/)
- [Rapid7 — Metasploit Web Service](https://docs.metasploit.com/docs/using-metasploit/advanced/metasploit-web-service.html)
- [Metasploit Framework — Database Command Dispatcher](https://github.com/rapid7/metasploit-framework/blob/master/lib/msf/ui/console/command_dispatcher/db.rb)
- [Metasploit Framework — Official GitHub Repository](https://github.com/rapid7/metasploit-framework)

**Documentation note:** Database command syntax and supported options can change between Framework versions. Use the installed version's command help and current official documentation when investigating version-specific behavior.

---

## Related Academy References

| Reference | Relationship |
|---|---|
| [01 - Msfconsole Commands](01_Msfconsole_Commands.md) | General console commands |
| [08 - Msfconsole Options](08_Msfconsole_Options.md) | Framework configuration |
| [09 - Session Management](09_Session_Management.md) | Session records and management |
| [11 - Resource Scripts](11_Resource_Scripts.md) | Automating console workflows |
| [12 - Metasploit File System](12_Metasploit_File_System.md) | Framework directory structure |
| [13 - Common Ports and Services](13_Common_Ports_and_Services.md) | Service inventory |
| [14 - Common Troubleshooting](14_Common_Troubleshooting.md) | Database troubleshooting |
| [15 - Metasploit Workflow](15_Metasploit_Workflow.md) | Assessment workflow |

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
