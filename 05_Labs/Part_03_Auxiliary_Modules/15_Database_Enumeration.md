
# Lab 15 — Database Enumeration

## Overview

Database systems are essential components of modern applications and enterprise infrastructure. They store, organize, and manage information used by websites, APIs, business applications, and internal services.

Database enumeration is the process of identifying database services and collecting information about their configuration and availability.

During an authorized security assessment, database enumeration can help identify:

- Exposed database services.
- Database management systems.
- Service versions.
- Listening ports.
- SQL Server instances.
- Network accessibility.
- Potential configuration weaknesses.

Metasploit Framework includes auxiliary modules for discovering and identifying different database services.

In this laboratory, you will examine common database technologies, identify their network services, use Metasploit for controlled service discovery, and document your findings.

All exercises must be performed against explicitly authorized laboratory systems.

---

## Learning Objectives

By completing this laboratory, you will be able to:

- Explain database enumeration.
- Identify common database management systems.
- Understand default database ports.
- Recognize database service banners.
- Identify MySQL and MariaDB services.
- Identify PostgreSQL services.
- Discover Microsoft SQL Server instances.
- Use Metasploit database-related auxiliary modules.
- Understand database service exposure.
- Compare Metasploit results with Nmap.
- Identify common database configuration risks.
- Document database enumeration results.

---

## 1. Laboratory Requirements

### Required Environment

| Component | Description |
|---|---|
| Attack Machine | Kali Linux |
| Target Machine | Dedicated database laboratory server |
| Metasploit | Installed and operational |
| Nmap | Installed |
| Database Services | MySQL, PostgreSQL, or MSSQL |
| Network | Isolated virtual network |
| Authorization | Explicitly authorized target |

### Example Network Configuration

The following values are illustrative.

| Machine | Example Address |
|---|---|
| Attack Machine | `192.168.56.10` |
| Database Server | `192.168.56.101` |

### Common Database Ports

| Database | Default Port | Protocol |
|---|---:|---|
| MySQL | 3306 | TCP |
| MariaDB | 3306 | TCP |
| PostgreSQL | 5432 | TCP |
| Microsoft SQL Server | 1433 | TCP |
| Microsoft SQL Server Browser | 1434 | UDP |
| Oracle Database | 1521 | TCP |
| MongoDB | 27017 | TCP |
| Redis | 6379 | TCP |

**Important:** These are common defaults, not guaranteed service ports. Administrators can configure alternative ports.

### Verify Connectivity

```bash
ping -c 4 192.168.56.101
```

Check the common database ports:

```bash
nc -vz 192.168.56.101 3306
nc -vz 192.168.56.101 5432
nc -vz 192.168.56.101 1433
```

A successful connection indicates that the TCP port is reachable. It does not establish that database authentication is possible.

---

## 2. Understanding Database Enumeration

Database enumeration is an information-gathering activity.

Its purpose is to identify database services and understand their network exposure.

### Database Enumeration Workflow

```text
Target Identification
        |
        v
Port Discovery
        |
        v
Service Identification
        |
        v
Version Detection
        |
        v
Configuration Review
        |
        v
Result Correlation
        |
        v
Security Reporting
```

### Database Management Systems

#### MySQL

MySQL is a relational database management system frequently used in web applications.

Common characteristics:

- Default port: TCP 3306.
- Relational database architecture.
- SQL-based queries.
- Widely used in web infrastructure.

#### MariaDB

MariaDB is a relational database management system with a high degree of compatibility with MySQL.

Common characteristics:

- Default port: TCP 3306.
- MySQL-compatible client ecosystem.
- Open-source database platform.

#### PostgreSQL

PostgreSQL is an open-source object-relational database management system.

Common characteristics:

- Default port: TCP 5432.
- Advanced SQL capabilities.
- Extensible architecture.
- Strong transactional support.

#### Microsoft SQL Server

Microsoft SQL Server is a relational database management system developed by Microsoft.

Common characteristics:

- Common TCP port: 1433.
- SQL Server Browser commonly uses UDP 1434.
- Can use dynamically assigned TCP ports.
- Frequently deployed in Windows environments.

#### Oracle Database

Oracle Database is an enterprise relational database management system.

Common characteristics:

- Common TCP port: 1521.
- Uses Oracle Net Services.
- Frequently deployed in enterprise infrastructure.

#### MongoDB

MongoDB is a document-oriented NoSQL database.

Common characteristics:

- Common TCP port: 27017.
- Stores information as BSON documents.
- Supports flexible document structures.

---

## 3. Preparing Metasploit

Start Metasploit:

```bash
msfconsole
```

Check the framework version:

```msf
version
```

Check database connectivity:

```msf
db_status
```

Search for MySQL modules:

```msf
search type:auxiliary mysql
```

Search for PostgreSQL modules:

```msf
search type:auxiliary postgres
```

Search for Microsoft SQL Server modules:

```msf
search type:auxiliary mssql
```

Inspect the available module documentation before executing any module.

### Important Module Categories

| Module | Purpose |
|---|---|
| `auxiliary/scanner/mysql/mysql_version` | MySQL version identification |
| `auxiliary/scanner/mssql/mssql_ping` | Microsoft SQL Server discovery |
| `auxiliary/scanner/postgres/postgres_version` | PostgreSQL version fingerprinting |

**Safety note:** Not every database-related auxiliary module is a passive discovery tool. Some perform authentication attempts, query databases, retrieve information, or modify target state. This laboratory uses only the selected discovery activities described below.

---

## 4. Lab Exercise A — Database Port Discovery

### Objective

Identify database-related network services using Nmap.

### Step 1 — Define the Target

```bash
TARGET=192.168.56.101
```

Replace this address with your authorized laboratory server.

### Step 2 — Scan Common Database Ports

```bash
nmap -sV -p 1433,1521,27017,3306,5432,6379 $TARGET
```

This command:

- Checks selected TCP ports.
- Attempts service identification.
- Collects available version information.
- Does not attempt database authentication.

### Example Output

```text
PORT      STATE SERVICE     VERSION
3306/tcp  open  mysql       MySQL 8.0.x
5432/tcp  open  postgresql  PostgreSQL
1433/tcp  closed ms-sql-s
```

The output is illustrative.

### Step 3 — Interpret the Results

| Port | Service | Observation |
|---|---|---|
| 3306 | MySQL | Database service detected |
| 5432 | PostgreSQL | Database service detected |
| 1433 | MSSQL | Database service not reachable |

### Exercise Questions

1. Which database ports were open?
2. Which services were identified?
3. Did Nmap identify a version?
4. Why does an open database port deserve attention?
5. Does an open port prove that the database is vulnerable?

---

## 5. Lab Exercise B — MySQL Version Identification

### Objective

Identify a MySQL-compatible database service using Metasploit.

### Module

```text
auxiliary/scanner/mysql/mysql_version
```

The module is designed to identify the version of a MySQL server.

### Step 1 — Inspect the Module

```msf
info auxiliary/scanner/mysql/mysql_version
```

### Step 2 — Load the Module

```msf
use auxiliary/scanner/mysql/mysql_version
```

### Step 3 — Review Options

```msf
show options
```

Important options:

| Option | Description |
|---|---|
| `RHOSTS` | Authorized target address |
| `RPORT` | MySQL service port |
| `THREADS` | Number of concurrent scanner threads |

### Step 4 — Configure the Target

```msf
set RHOSTS 192.168.56.101
set RPORT 3306
set THREADS 1
```

Use one authorized laboratory target.

### Step 5 — Execute the Module

```msf
run
```

### Example Output

```text
[+] 192.168.56.101:3306 - Found remote MySQL version 8.0.x
[*] Auxiliary module execution completed
```

The output is illustrative.

### Step 6 — Interpret the Result

| Field | Description |
|---|---|
| Target | Database server address |
| Port | MySQL service port |
| Version | Reported server version |
| Result | Service identification outcome |

### Important Notes

- MySQL and MariaDB may expose similar protocol behavior.
- Version strings can be customized.
- A version string alone does not prove that a vulnerability exists.
- Authentication testing is outside this exercise.

### Exercise Questions

1. Which module was used?
2. What port was configured?
3. Was a server version identified?
4. Why should version information be verified?
5. Why is version identification different from vulnerability confirmation?

---

## 6. Lab Exercise C — PostgreSQL Service Identification

### Objective

Identify PostgreSQL service availability and collect version information through controlled inspection.

### Common Port

```text
5432/TCP
```

### Step 1 — Inspect the Port

```bash
nc -vz 192.168.56.101 5432
```

### Step 2 — Use Nmap Service Detection

```bash
nmap -sV -p 5432 192.168.56.101
```

### Example Output

```text
PORT     STATE SERVICE    VERSION
5432/tcp open  postgresql PostgreSQL
```

The output is illustrative.

### Step 3 — Inspect PostgreSQL Module Availability

```msf
search type:auxiliary postgres
```

Inspect the version fingerprinting module:

```msf
info auxiliary/scanner/postgres/postgres_version
```

The module can identify PostgreSQL version information, but its fingerprinting workflow may involve authentication-related protocol negotiation.

For this reason, do not execute it against systems where authentication behavior has not been explicitly approved.

### Step 4 — Review PostgreSQL Readiness Locally

If you administer the PostgreSQL laboratory server, run the following command on that server:

```bash
pg_isready
```

Example:

```text
/var/run/postgresql:5432 - accepting connections
```

This verifies local PostgreSQL readiness. It does not establish that remote clients are authorized to connect.

### Exercise Questions

1. What is the default PostgreSQL port?
2. Which tool identified the service?
3. What is the difference between service detection and database authentication?
4. Why should PostgreSQL authentication tests be separately authorized?

---

## 7. Lab Exercise D — Microsoft SQL Server Discovery

### Objective

Discover Microsoft SQL Server instances using the Metasploit MSSQL Ping Utility.

### Module

```text
auxiliary/scanner/mssql/mssql_ping
```

This module queries the SQL Server Browser service over UDP port 1434 to obtain available SQL Server instance information.

It can identify the TCP port used by a SQL Server instance.

### Step 1 — Inspect the Module

```msf
info auxiliary/scanner/mssql/mssql_ping
```

### Step 2 — Load the Module

```msf
use auxiliary/scanner/mssql/mssql_ping
```

### Step 3 — Review Options

```msf
show options
```

The module uses:

| Option | Description |
|---|---|
| `RHOSTS` | Authorized target address |
| `THREADS` | Number of concurrent scanner threads |

The module queries the SQL Server Browser service, so its discovery mechanism differs from a normal TCP port scan.

### Step 4 — Configure the Target

```msf
set RHOSTS 192.168.56.101
set THREADS 1
```

### Step 5 — Execute the Module

```msf
run
```

### Example Output

```text
[*] SQL Server information for 192.168.56.101:

[*] tcp             = 1433
[*] Version         = 16.x
[*] InstanceName    = MSSQLSERVER
[*] IsClustered     = No
[*] ServerName      = LAB-SQL
```

The output is illustrative.

### Step 6 — Interpret the Result

| Field | Meaning |
|---|---|
| `tcp` | SQL Server TCP listening port |
| `Version` | Reported SQL Server version |
| `InstanceName` | SQL Server instance name |
| `IsClustered` | Cluster status |
| `ServerName` | Server identification |

### Why This Module Is Useful

SQL Server instances may use dynamic TCP ports.

A scan limited to TCP port 1433 may not identify every SQL Server instance.

The SQL Server Browser service can provide information about available instances and their TCP ports.

### Exercise Questions

1. Which protocol does the SQL Server Browser use?
2. Which port is commonly used by SQL Server Browser?
3. What is the purpose of `mssql_ping`?
4. What does `InstanceName` represent?
5. Why might SQL Server use a non-default TCP port?

---

## 8. Lab Exercise E — Comparing Database Enumeration Results

### Objective

Compare service information collected through Nmap and Metasploit.

### Step 1 — Review Nmap Results

```bash
nmap -sV -p 1433,3306,5432 192.168.56.101
```

### Step 2 — Review Metasploit Results

MySQL:

```msf
use auxiliary/scanner/mysql/mysql_version
set RHOSTS 192.168.56.101
set RPORT 3306
run
```

MSSQL:

```msf
use auxiliary/scanner/mssql/mssql_ping
set RHOSTS 192.168.56.101
run
```

Use the PostgreSQL service identification results from the previous exercise.

### Step 3 — Build a Comparison Table

| Database | Port | Nmap Result | Metasploit Result |
|---|---:|---|---|
| MySQL | 3306 | | |
| PostgreSQL | 5432 | | |
| MSSQL | 1433 / dynamic | | |

### Step 4 — Analyze Differences

Possible reasons for differences include:

- Firewall restrictions.
- Service configuration.
- Different discovery protocols.
- Dynamic database ports.
- Version banner customization.
- Database service availability.
- Different protocol negotiation behavior.

### Exercise Questions

1. Did both tools identify the same services?
2. Were version details consistent?
3. Did SQL Server use a dynamic port?
4. Which tool provided more useful information for each database?
5. Why should multiple observations be correlated?

---

## 9. Lab Exercise F — Metasploit Database Integration

### Objective

Understand how Metasploit stores database service discovery results.

Check database connectivity:

```msf
db_status
```

Display discovered hosts:

```msf
hosts
```

Display discovered services:

```msf
services
```

Filter common database ports:

```msf
services -p 3306
services -p 5432
services -p 1433
```

Review notes:

```msf
notes
```

### Using db_nmap

Metasploit can also run Nmap and import its results into the workspace.

For one authorized laboratory target:

```msf
db_nmap -sV -p 1433,3306,5432 192.168.56.101
```

Then review:

```msf
hosts
services
```

### Why Database Integration Matters

A centralized assessment database helps organize:

- Target hosts.
- Open ports.
- Service names.
- Version information.
- Enumeration notes.
- Assessment observations.

This makes it easier to correlate database services with web servers, application services, and other infrastructure components.

### Exercise Questions

1. Is the Metasploit database connected?
2. Were database ports recorded?
3. Which services were imported?
4. What is the advantage of `db_nmap`?
5. Why should results be organized by workspace?

---

## 10. Understanding Database Security Risks

Database services often contain sensitive business information.

Their network exposure and configuration should be carefully reviewed.

### 1. Unnecessary Network Exposure

A database service exposed to networks that do not require access increases the attack surface.

### 2. Weak Authentication Configuration

Weak account policies can increase the risk of unauthorized access.

### 3. Excessive Privileges

Database accounts should only have the permissions required for their responsibilities.

### 4. Outdated Database Software

Older database versions may contain known security weaknesses.

### 5. Insecure Network Communication

Database traffic should be protected according to the organization's security requirements.

### 6. Excessive Information Disclosure

Database banners and instance discovery services may disclose infrastructure details.

### 7. Inadequate Logging

Insufficient database logging can make suspicious activity difficult to investigate.

### Defensive Recommendations

- Restrict database access to authorized application servers and administrators.
- Avoid exposing database services directly to the public internet.
- Keep database software updated.
- Apply least-privilege access controls.
- Enforce strong authentication policies.
- Use TLS where appropriate.
- Review SQL Server Browser exposure.
- Monitor database connection activity.
- Maintain reliable backups.
- Review database audit logs.
- Remove unnecessary database accounts and services.

---

## 11. Database Port and Service Reference

| Database | Default Port | Transport | Discovery Consideration |
|---|---:|---|---|
| MySQL | 3306 | TCP | Version handshake |
| MariaDB | 3306 | TCP | MySQL-compatible protocol |
| PostgreSQL | 5432 | TCP | PostgreSQL protocol |
| MSSQL | 1433 | TCP | SQL Server instance |
| MSSQL Browser | 1434 | UDP | Instance discovery |
| Oracle | 1521 | TCP | Oracle Net listener |
| MongoDB | 27017 | TCP | MongoDB service |
| Redis | 6379 | TCP | Redis service |

**Remember:** Port identification is only an initial observation. A port number alone cannot conclusively identify the application listening on it.

---

## 12. Result Interpretation

Consider the following illustrative assessment:

```text
Target: 192.168.56.101

Database Services:

3306/TCP
Service: MySQL
Version: 8.0.x

5432/TCP
Service: PostgreSQL
Version: Not confirmed

1433/TCP
Service: Microsoft SQL Server
State: Closed

1434/UDP
Service: SQL Server Browser
State: Responded

Additional Observation:
SQL Server instance reports TCP port 51432.
```

### Valid Observations

- A MySQL-compatible service was identified on TCP 3306.
- A PostgreSQL service was detected on TCP 5432.
- TCP 1433 was not reachable.
- The SQL Server Browser returned instance information.
- The discovered SQL Server instance reported an alternative TCP port.

### What Cannot Be Concluded

- That the databases are vulnerable.
- That database authentication is weak.
- That sensitive data is accessible.
- That all database instances have been discovered.
- That a closed port means the service does not exist.
- That a reported version string is necessarily the exact installed version.

Enumeration provides evidence for further assessment, not proof of compromise or complete security.

---

## 13. Troubleshooting

| Problem | Possible Cause | Suggested Check |
|---|---|---|
| MySQL connection refused | Service unavailable | Verify MySQL service status |
| PostgreSQL timeout | Firewall or routing issue | Check port 5432 |
| MSSQL instance not found | Browser service unavailable | Verify UDP 1434 |
| MSSQL port differs | Dynamic port configuration | Review instance information |
| Version not identified | Protocol negotiation issue | Compare with Nmap |
| Nmap reports unknown service | Limited fingerprint information | Review service response |
| Metasploit module unavailable | Framework installation issue | Search module list |
| Database records missing | Database disconnected | Run `db_status` |
| Inconsistent results | Filtering or service changes | Repeat controlled verification |

### Useful Metasploit Commands

```msf
search type:auxiliary mysql
search type:auxiliary postgres
search type:auxiliary mssql

info auxiliary/scanner/mysql/mysql_version
info auxiliary/scanner/mssql/mssql_ping

show options
show advanced
back
```

---

## 14. Practical Challenge

### Scenario

You are performing an authorized database service assessment against an isolated laboratory network.

Your objective is to identify database services and document their network exposure.

### Requirements

**Task 1 — Port Discovery**

Identify common database ports on one authorized target.

**Task 2 — MySQL Identification**

Use the Metasploit MySQL version scanner.

**Task 3 — PostgreSQL Identification**

Identify the PostgreSQL service using Nmap and local server verification where available.

**Task 4 — MSSQL Discovery**

Use `mssql_ping` to inspect SQL Server Browser information.

**Task 5 — Service Comparison**

Compare Nmap and Metasploit observations.

**Task 6 — Database Integration**

Import Nmap results using `db_nmap`.

**Task 7 — Security Review**

Identify unnecessary database network exposure and configuration concerns.

**Task 8 — Reporting**

Create a database enumeration report.

### Completion Checklist

- [ ] Verified target authorization.
- [ ] Identified common database ports.
- [ ] Performed Nmap service detection.
- [ ] Identified MySQL or MariaDB.
- [ ] Reviewed PostgreSQL service availability.
- [ ] Inspected MSSQL instance information.
- [ ] Identified dynamic SQL Server ports where applicable.
- [ ] Compared Metasploit and Nmap results.
- [ ] Imported results into Metasploit.
- [ ] Reviewed database service exposure.
- [ ] Documented findings.
- [ ] Prepared the final report.

---

## 15. Database Enumeration Report Template

Create:

`database-enumeration-report.md`

```markdown
# Database Enumeration Report

## 1. Assessment Information

Assessment Name:
Assessment Date:
Analyst:
Authorization Reference:

## 2. Target Information

Target Host:
Target IP:
Operating System:
Network Segment:

## 3. Port Discovery

| Port | Protocol | State | Service |
|---|---|---|---|
| 1433 | TCP | | |
| 1434 | UDP | | |
| 3306 | TCP | | |
| 5432 | TCP | | |

## 4. MySQL / MariaDB

Service Detected:
Port:
Reported Version:
Metasploit Module:
Nmap Result:
Additional Observations:

## 5. PostgreSQL

Service Detected:
Port:
Reported Version:
Nmap Result:
Local Readiness:
Additional Observations:

## 6. Microsoft SQL Server

Service Detected:
SQL Server Browser:
Browser Response:
Instance Name:
Reported Version:
Reported TCP Port:
Cluster Status:
Additional Observations:

## 7. Additional Database Services

| Database | Port | State | Observation |
|---|---|---|---|
| Oracle | 1521 | | |
| MongoDB | 27017 | | |
| Redis | 6379 | | |

## 8. Tool Comparison

| Tool | Target Service | Result |
|---|---|---|
| Nmap | | |
| Metasploit | | |
| Manual Verification | | |

## 9. Database Integration

Database Status:
Workspace:
Recorded Hosts:
Recorded Services:
Recorded Notes:

## 10. Findings

Observation:
Evidence:
Potential Impact:
Recommended Review:

## 11. Recommendations

Restrict database network access.
Update database software.
Apply least-privilege permissions.
Review authentication policies.
Protect database traffic.
Monitor database connections.
Review exposed discovery services.

## 12. Limitations

Unavailable Information:
Unverified Services:
Authorization Restrictions:
Additional Validation Required:

## 13. Conclusion

Summarize the identified database services
and their network exposure.

## 14. Authorization Statement

All testing was restricted to explicitly
authorized laboratory systems.
```

---

## 16. Knowledge Check

Answer these questions before moving to the next laboratory.

1. What is database enumeration?
2. Which TCP port is commonly used by MySQL?
3. Which TCP port is commonly used by PostgreSQL?
4. Which TCP port is commonly used by Microsoft SQL Server?
5. What is the purpose of SQL Server Browser?
6. Which protocol and port does SQL Server Browser commonly use?
7. Which Metasploit module identifies MySQL versions?
8. Which Metasploit module discovers SQL Server instances?
9. Why can SQL Server use dynamic TCP ports?
10. What is the difference between port discovery and version identification?
11. Does an open database port prove that authentication is weak?
12. Why should database services be restricted to authorized networks?
13. What is the purpose of `db_nmap`?
14. Why should database software be updated?
15. Why is least-privilege access important?

### Suggested Answers

1. Identifying database services and collecting information about their configuration and availability.
2. TCP 3306.
3. TCP 5432.
4. TCP 1433.
5. It provides SQL Server instance discovery information.
6. UDP 1434.
7. `auxiliary/scanner/mysql/mysql_version`.
8. `auxiliary/scanner/mssql/mssql_ping`.
9. SQL Server instances may be configured to use dynamically assigned ports.
10. Port discovery identifies reachable services; version identification attempts to determine the software implementation or version.
11. No.
12. To reduce unnecessary network exposure and attack surface.
13. It runs Nmap from Metasploit and imports results into the workspace.
14. Updates address bugs and known security weaknesses.
15. It limits the impact of compromised or misused accounts.

---

## 17. Completion Criteria

This laboratory is complete when you can:

- Explain database enumeration.
- Identify common database ports.
- Recognize MySQL, PostgreSQL, and MSSQL services.
- Use the MySQL version scanner.
- Understand PostgreSQL service fingerprinting.
- Use the MSSQL Ping Utility.
- Identify SQL Server instance information.
- Compare Nmap and Metasploit results.
- Import service information into Metasploit.
- Recognize common database exposure risks.
- Produce a structured database enumeration report.

**Recommended passing score:** 80% on the knowledge check.

---

## 18. Official References

- [Rapid7 — MySQL Workflows](https://github.com/rapid7/metasploit-framework/blob/master/docs/metasploit-framework.wiki/Metasploit-Guide-MySQL.md)
- [Rapid7 — PostgreSQL Workflows](https://github.com/rapid7/metasploit-framework/wiki/Metasploit-Guide-PostgreSQL)
- [Rapid7 — Microsoft SQL Server Workflows](https://github.com/rapid7/metasploit-framework/blob/master/docs/metasploit-framework.wiki/Metasploit-Guide-MSSQL.md)
- [Rapid7 — MySQL Version Scanner](https://github.com/rapid7/metasploit-framework/blob/master/modules/auxiliary/scanner/mysql/mysql_version.rb)
- [Rapid7 — MSSQL Ping Utility](https://github.com/rapid7/metasploit-framework/blob/master/documentation/modules/auxiliary/scanner/mssql/mssql_ping.md)
- [Rapid7 — MSSQL Ping Source](https://github.com/rapid7/metasploit-framework/blob/master/modules/auxiliary/scanner/mssql/mssql_ping.rb)
- [Rapid7 — PostgreSQL Version Scanner](https://github.com/rapid7/metasploit-framework/blob/master/modules/auxiliary/scanner/postgres/postgres_version.rb)
- [MySQL Documentation](https://dev.mysql.com/doc/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Microsoft SQL Server Documentation](https://learn.microsoft.com/en-us/sql/sql-server/)
- [Nmap Service and Version Detection](https://nmap.org/book/man-version-detection.html)

---

## Next Lab

**Lab 16 — Vulnerability Scanning**

In the next laboratory, you will explore vulnerability scanning concepts, understand the difference between service discovery and vulnerability assessment, inspect Metasploit auxiliary scanner modules, and learn how to interpret findings without confusing potential exposure with confirmed vulnerabilities.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
