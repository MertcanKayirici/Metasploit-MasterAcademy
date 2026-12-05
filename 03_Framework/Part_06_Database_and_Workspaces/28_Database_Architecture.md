
# 28. Database Architecture

## 1. Introduction

The Metasploit Framework includes database integration to organize and manage information collected during authorized security assessments.

The database provides a structured way to store assessment-related information, including:

- Hosts.
- Services.
- Vulnerabilities.
- Credentials.
- Notes.
- Loot.
- Workspace information.
- Other assessment records.

Without database integration, security professionals may need to manage assessment information manually across multiple files and tools.

Metasploit's database integration provides a centralized information management layer that supports structured workflows and reporting.

> **Learning Objective:** Understand the role of the Metasploit database, its architectural components, the relationship between PostgreSQL and the Framework, and how structured assessment data is organized.

---

## 2. What Is the Metasploit Database?

The Metasploit database is a storage system used by the Framework to maintain assessment information.

It allows users to preserve information between console sessions and organize findings into separate workspaces.

The database is especially useful when working with:

- Multiple targets.
- Large assessment environments.
- Long-running security projects.
- Repeated testing activities.
- Structured reporting requirements.

### Without Database Integration

```text
Metasploit Console
       |
       v
Temporary Session Information
       |
       v
Session Ends
       |
       v
Manual Record Management
```

### With Database Integration

```text
Metasploit Console
       |
       v
Database Integration Layer
       |
       v
PostgreSQL Database
       |
       v
Persistent Assessment Records
```

The database makes it possible to retain structured information beyond an individual console session.

---

## 3. High-Level Database Architecture

Metasploit database integration involves several logical components.

### Main Components

| Component | Responsibility |
|---|---|
| Metasploit Framework | Provides assessment functionality |
| Msfconsole | User interface for interacting with the Framework |
| Database Manager | Coordinates database integration |
| ActiveRecord | Provides object-relational mapping |
| PostgreSQL | Stores persistent assessment information |
| Workspace | Organizes assessment records |
| Data Models | Represent stored information |

### Architecture Diagram

```text
+--------------------------------------+
|           Metasploit User            |
+-------------------+------------------+
                    |
                    v
+--------------------------------------+
|              msfconsole              |
+-------------------+------------------+
                    |
                    v
+--------------------------------------+
|        Metasploit Framework          |
+-------------------+------------------+
                    |
                    v
+--------------------------------------+
|          Database Manager            |
+-------------------+------------------+
                    |
                    v
+--------------------------------------+
|          ActiveRecord ORM             |
+-------------------+------------------+
                    |
                    v
+--------------------------------------+
|             PostgreSQL               |
+--------------------------------------+
```

This diagram represents the logical relationship between the major components rather than every internal implementation detail.

---

## 4. Why PostgreSQL?

PostgreSQL is a relational database management system used by Metasploit for persistent data storage.

It provides features suitable for structured assessment information.

### Important Characteristics

- Relational data storage.
- Structured queries.
- Transaction support.
- Data integrity mechanisms.
- Indexing.
- Persistent storage.
- Support for complex relationships.

### Why a Relational Database?

Assessment information has natural relationships.

For example:

- A host can expose multiple services.
- A service can be associated with a host.
- A host can have multiple vulnerability records.
- A workspace can contain multiple assessment records.

A relational database provides a structured way to represent these relationships.

### Conceptual Relationship

```text
Workspace
    |
    +------ Host
              |
              +------ Service
              |
              +------ Vulnerability
              |
              +------ Note
              |
              +------ Credential
```

This is a simplified conceptual representation, not a complete database schema.

---

## 5. Object-Relational Mapping (ORM)

Metasploit uses ActiveRecord as part of its database integration.

ActiveRecord is an Object-Relational Mapping (ORM) library associated with Ruby on Rails.

An ORM provides an abstraction between application objects and relational database records.

### Without an ORM

An application may need to work directly with SQL queries for many database operations.

### With an ORM

Application code can interact with objects representing database records.

Conceptually:

```text
Ruby Application Object
          |
          v
      ActiveRecord
          |
          v
       SQL Query
          |
          v
      PostgreSQL
```

### Why ORM Matters

An ORM can help with:

- Mapping objects to database records.
- Representing relationships.
- Managing database queries.
- Supporting data validation.
- Organizing persistence logic.

### Example Concept

A host record can be represented as an application object.

```ruby
host = Mdm::Host.find_by(address: "192.0.2.10")
```

This is an illustrative ActiveRecord-style lookup. Availability and model naming should be verified against the installed Framework version.

The application interacts with an object rather than manually constructing every SQL statement.

---

## 6. Important Database Entities

Metasploit organizes assessment information into different record categories.

### 6.1 Hosts

A host represents a discovered or assessed system.

Typical information may include:

- IP address.
- Hostname.
- Operating system information.
- Network information.
- First-seen timestamp.
- Last-seen timestamp.

A host record provides a central reference for related assessment findings.

### 6.2 Services

A service represents a network service associated with a host.

Typical information includes:

- Port number.
- Protocol.
- Service name.
- Service state.
- Service information.

A single host may have multiple service records.

### 6.3 Vulnerabilities

Vulnerability records represent findings associated with an assessment.

They may include:

- Vulnerability name.
- Description.
- References.
- Associated host.
- Associated service.
- Discovery information.

These records help organize findings for later review.

### 6.4 Credentials

Credential records represent authentication-related information collected during an authorized assessment.

Credential information is sensitive.

It should be protected through:

- Restricted access.
- Appropriate storage permissions.
- Secure handling procedures.
- Controlled retention.
- Responsible disposal.

Do not expose credentials in public reports or source-control repositories.

### 6.5 Notes

Notes provide additional context about assessment records.

They can help document:

- Observations.
- Configuration details.
- Analyst comments.
- Assessment-specific information.

### 6.6 Loot

Loot represents files or collected artifacts associated with assessment activity.

Loot should be treated as potentially sensitive information.

It requires appropriate storage, access control, and retention policies.

---

## 7. Database Persistence

Persistence means that information remains available after the application session ends.

### Temporary Information

Temporary information may exist only during a running process.

### Persistent Information

Persistent information is stored in a database and can be retrieved later.

### Example

Consider a hypothetical assessment:

```text
Assessment A
    |
    +-- Host: 192.0.2.10
    |
    +-- Service: TCP/443
    |
    +-- Note: HTTPS service identified
```

After the console is closed, these records can remain available in the database.

When the user returns and reconnects to the same database and workspace, the information can be retrieved.

### Important Distinction

Database persistence does not mean that every type of runtime state is automatically preserved.

For example, active process state and session information have different lifecycle requirements from persistent assessment records.

---

## 8. Database Connection Architecture

Metasploit needs a working database connection to use persistent storage.

The connection process can be understood conceptually:

```text
Metasploit Framework Starts
          |
          v
Database Configuration Loaded
          |
          v
Database Service Available?
          |
      +---+---+
      |       |
     Yes      No
      |       |
      v       v
 Connect   Connection Error
      |
      v
 Database Available
      |
      v
 Persistent Data Operations
```

### Connection Requirements

A functional database connection generally requires:

- PostgreSQL installed.
- PostgreSQL service available.
- Correct database configuration.
- Valid database credentials.
- Appropriate database permissions.
- Compatible Framework components.

The exact configuration depends on the installation method and Framework version.

---

## 9. Database Status in Msfconsole

Metasploit provides commands for checking database integration.

### Check Database Status

Inside `msfconsole`:

```text
db_status
```

This reports the current database connection status.

A successful connection indicates that the Framework can communicate with its configured database.

A disconnected status indicates that persistent database integration is unavailable.

### Why db_status Matters

It helps distinguish between:

- A working database connection.
- A disconnected database.
- A database configuration problem.
- A PostgreSQL service problem.

### Important

A disconnected database does not necessarily mean that every Framework feature is unavailable.

However, database-dependent functionality may be limited.

---

## 10. Database and Framework Responsibilities

The database does not replace Metasploit's core execution components.

Each architectural component has a different responsibility.

| Component | Main Responsibility |
|---|---|
| Metasploit Framework | Security assessment functionality |
| Msfconsole | Command-line interaction |
| Payload Modules | Define payload behavior |
| Auxiliary Modules | Provide supporting assessment functionality |
| Database Manager | Coordinates database access |
| PostgreSQL | Persistent data storage |
| ActiveRecord | Object-relational mapping |
| Workspaces | Logical organization of assessment records |

### Important Architectural Principle

The database stores and organizes assessment information.

It is not the component responsible for executing modules or controlling the operating system.

---

## 11. Database Security Considerations

Assessment databases may contain sensitive information.

Security controls are therefore essential.

### Access Control

Only authorized users should access assessment databases.

### Credential Protection

Database credentials must not be:

- Hardcoded into source code.
- Committed to public repositories.
- Shared through insecure channels.
- Included in public assessment reports.

### Network Exposure

PostgreSQL should not be unnecessarily exposed to untrusted networks.

### Backup Protection

Database backups may contain sensitive assessment information.

Protect them with:

- Appropriate access restrictions.
- Secure storage.
- Encryption where required.
- Retention policies.

### Data Retention

Assessment data should be retained only as long as permitted by the engagement scope and applicable policies.

### Environment Separation

Separate development, laboratory, and production environments whenever possible.

---

## 12. Common Database Problems

| Problem | Possible Cause | Investigation |
|---|---|---|
| Database disconnected | PostgreSQL unavailable | Check service status |
| Authentication failure | Incorrect credentials | Review database configuration |
| Connection refused | Service not listening | Check service and connection settings |
| Database missing | Incomplete initialization | Review installation setup |
| Permission denied | Insufficient database privileges | Review database roles |
| Migration error | Schema or version mismatch | Review migration status |
| Data unavailable | Wrong workspace selected | Check active workspace |

### Troubleshooting Strategy

```text
Database Problem
       |
       v
Run db_status
       |
       v
Check PostgreSQL Service
       |
       v
Review Configuration
       |
       v
Check Authentication
       |
       v
Review Database Permissions
       |
       v
Document the Result
```

Avoid modifying database files manually unless the procedure is documented and understood.

---

## 13. Practical Exercises

### Exercise 1: Architecture Explanation

Explain the responsibilities of:

1. Msfconsole.
2. Metasploit Framework.
3. Database Manager.
4. ActiveRecord.
5. PostgreSQL.

### Exercise 2: Identify Database Entities

Classify each example.

| Example | Entity |
|---|---|
| A discovered server | ? |
| TCP port 443 | ? |
| An assessment observation | ? |
| A recorded vulnerability | ? |
| A collected assessment file | ? |

### Exercise 3: Database Status

Open an authorized local Metasploit laboratory and execute:

```text
db_status
```

Record:

- Whether the database is connected.
- The reported database type, if available.
- Any relevant error message.

Do not expose database credentials in your report.

### Exercise 4: Persistence

Explain the difference between:

- Temporary runtime information.
- Persistent assessment records.

Give one example of each.

### Exercise 5: Security Review

Write five security controls that should be applied to a Metasploit assessment database.

---

## 14. Knowledge Check

### Question 1

What is the primary purpose of the Metasploit database?

A. Execute payloads  
B. Store and organize assessment information  
C. Replace the operating system  
D. Compile Ruby applications  

### Question 2

Which database system is commonly used by Metasploit?

A. MongoDB  
B. SQLite only  
C. PostgreSQL  
D. Redis  

### Question 3

What is ActiveRecord?

A. A network scanner  
B. An Object-Relational Mapping library  
C. A payload format  
D. A firewall  

### Question 4

Which entity represents a discovered system?

A. Host  
B. Loot  
C. Encoder  
D. Payload  

### Question 5

Which command checks database connection status in msfconsole?

A. `show options`  
B. `db_status`  
C. `search`  
D. `sessions`  

### Question 6

What does database persistence mean?

A. Data remains stored beyond an individual application session  
B. Every runtime process remains active forever  
C. The operating system cannot restart  
D. Payloads execute automatically  

### Question 7

Which component is responsible for persistent relational storage?

A. Msfconsole  
B. PostgreSQL  
C. Meterpreter  
D. Nmap  

### Question 8

Why should assessment database backups be protected?

A. They may contain sensitive information  
B. They cannot be copied  
C. They automatically delete themselves  
D. They are always public  

### Question 9

What does a database workspace provide?

A. A way to organize assessment records  
B. A new operating system  
C. A payload encoder  
D. A network interface  

### Question 10

Does a database connection control the execution of every Metasploit module?

A. Yes  
B. No  

---

## 15. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | A |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | A |
| 9 | A |
| 10 | B |

### Exercise Answers

**Exercise 2**

| Example | Entity |
|---|---|
| A discovered server | Host |
| TCP port 443 | Service |
| An assessment observation | Note |
| A recorded vulnerability | Vulnerability |
| A collected assessment file | Loot |

**Exercise 4**

- Temporary runtime information exists during a running process and may disappear when that process ends.
- Persistent assessment records are stored in the database and can be retrieved in later sessions.

---

## 16. Key Takeaways

- Metasploit uses database integration to organize assessment information.
- PostgreSQL provides persistent relational storage.
- ActiveRecord provides an object-relational mapping layer.
- Hosts, services, vulnerabilities, credentials, notes, and loot represent important data categories.
- Workspaces organize assessment records.
- The `db_status` command checks database connectivity.
- Database persistence differs from runtime session persistence.
- Assessment databases may contain sensitive information.
- Database access, backups, and retention require appropriate security controls.

---

## 17. References

- [Metasploit Documentation](https://docs.metasploit.com/)
- [Rapid7 Metasploit Framework](https://github.com/rapid7/metasploit-framework)
- [Metasploit Framework Wiki](https://github.com/rapid7/metasploit-framework/wiki)
- [PostgreSQL Official Documentation](https://www.postgresql.org/docs/)
- [Ruby on Rails — Active Record](https://guides.rubyonrails.org/active_record_basics.html)
- [Rapid7 — Metasploit Database](https://docs.metasploit.com/docs/using-metasploit/intermediate/metasploit-database.html)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
