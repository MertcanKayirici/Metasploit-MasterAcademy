
# 30. Workspaces

## 1. Introduction

Metasploit Workspaces provide a logical way to organize assessment information inside the Framework database.

During security assessments, information can come from multiple environments, networks, systems, and testing activities.

Without proper organization, assessment records can become difficult to manage and interpret.

Workspaces help separate assessment data into manageable logical groups.

They allow security professionals to organize information such as:

- Hosts.
- Services.
- Vulnerabilities.
- Credentials.
- Notes.
- Loot.
- Other assessment-related records.

> **Learning Objective:** Understand Metasploit Workspaces, their relationship with the database, workspace management commands, and practical data organization principles.

---

## 2. What Is a Workspace?

A workspace is a logical container used to organize assessment records.

It does not represent a separate operating system, virtual machine, or physical network.

Instead, it provides a way to group information within the Metasploit database.

### Example

Imagine working on three authorized security assessments:

```text
Metasploit Database
        |
        +-- Assessment_A
        |      |
        |      +-- Hosts
        |      +-- Services
        |      +-- Vulnerabilities
        |      +-- Notes
        |
        +-- Assessment_B
        |      |
        |      +-- Hosts
        |      +-- Services
        |      +-- Vulnerabilities
        |
        +-- Internal_Lab
               |
               +-- Hosts
               +-- Services
               +-- Notes
```

Each workspace maintains its own logical assessment context.

This helps prevent unrelated assessment records from being mixed together.

---

## 3. Why Workspaces Matter

Workspaces provide several organizational benefits.

### 3.1 Assessment Separation

Different projects can maintain separate records.

For example:

- Internal network assessment.
- Web application assessment.
- Training laboratory.
- Infrastructure review.

### 3.2 Data Organization

Workspaces help group related information.

Instead of manually separating every record, users can work within a selected workspace.

### 3.3 Assessment Continuity

Database records can remain available between Metasploit sessions.

Users can return to a workspace and continue reviewing previously stored information.

### 3.4 Reduced Data Confusion

Separating assessment records makes it easier to identify which findings belong to which project.

### 3.5 Better Reporting

A clearly organized workspace can make it easier to review findings and prepare assessment documentation.

---

## 4. Workspace Architecture

Workspaces are part of Metasploit's database organization model.

Conceptually:

```text
+--------------------------------------+
|           PostgreSQL                 |
+--------------------------------------+
                    |
                    v
+--------------------------------------+
|        Metasploit Database           |
+--------------------------------------+
                    |
          +---------+---------+
          |         |         |
          v         v         v
      Workspace A Workspace B Workspace C
          |         |         |
          v         v         v
        Hosts     Hosts     Hosts
        Services  Services  Services
        Notes     Notes     Notes
        Findings  Findings  Findings
```

The database stores persistent information, while workspaces provide logical organization.

### Important Distinction

A workspace is not a separate PostgreSQL server.

Multiple workspaces can exist within the same configured Metasploit database.

---

## 5. Default Workspace

Metasploit commonly provides a default workspace.

The default workspace is used when no other workspace has been selected.

It provides an initial context for database-backed operations.

### Why the Default Workspace Matters

- It provides an initial location for assessment records.
- It allows users to start working without creating a project-specific workspace.
- It can be used for basic database integration tests.

For professional assessments, creating dedicated workspaces is generally a better organizational practice.

---

## 6. Workspace Management Commands

Metasploit provides workspace-related commands inside `msfconsole`.

### 6.1 List Workspaces

```text
workspace
```

Displays available workspaces and identifies the active workspace.

### 6.2 Create a Workspace

```text
workspace -a Assessment_A
```

Creates a workspace named `Assessment_A`.

### 6.3 Switch Workspaces

```text
workspace Assessment_A
```

Changes the active workspace.

### 6.4 Delete a Workspace

```text
workspace -d Assessment_A
```

Deletes the specified workspace.

**Warning:** Deleting a workspace can remove its associated assessment records. Confirm the target and preserve required data before performing destructive operations.

### 6.5 Rename a Workspace

```text
workspace -r Old_Name New_Name
```

Renames an existing workspace.

Check the installed Framework's help output for exact command support and syntax.

---

## 7. Understanding the Active Workspace

At any moment, Metasploit operates within a selected workspace context when database integration is available.

The active workspace determines where relevant database-backed records are organized.

### Example

```text
workspace Assessment_A
```

After switching, the active workspace becomes `Assessment_A`.

Subsequent database-backed assessment operations are associated with the selected workspace according to the relevant command's behavior.

### Why This Is Important

Working in the wrong workspace can lead to:

- Findings appearing in the wrong project.
- Confusing assessment records.
- Incorrect reporting.
- Accidental mixing of unrelated data.

Always verify the active workspace before beginning an assessment activity.

---

## 8. Workspace Naming Conventions

Consistent naming helps maintain an organized database.

### Recommended Naming Style

Use names that identify the assessment purpose without exposing unnecessary sensitive information.

Examples:

```text
Internal_Lab
WebApp_Assessment
Network_Audit
Training_Environment
Project_2026
```

### Naming Best Practices

- Use descriptive names.
- Avoid unnecessarily long names.
- Use consistent separators.
- Avoid including passwords or secrets.
- Avoid embedding confidential customer details.
- Keep naming consistent across projects.

### Example Naming Structure

```text
<Project>_<Environment>_<Year>
```

Example:

```text
WebApp_Lab_2026
```

This makes it easier to identify the purpose and context of a workspace.

---

## 9. Workspace Data Organization

Workspaces organize multiple categories of assessment information.

| Data Category | Example |
|---|---|
| Hosts | Discovered laboratory systems |
| Services | Service information associated with hosts |
| Vulnerabilities | Recorded security findings |
| Credentials | Authorized assessment credential records |
| Notes | Analyst observations |
| Loot | Collected assessment artifacts |

### Example Structure

```text
Workspace: Internal_Lab
    |
    +-- Host: 192.0.2.10
    |      |
    |      +-- Service: TCP/443
    |      +-- Service: TCP/22
    |      +-- Note: Lab observation
    |
    +-- Host: 192.0.2.20
           |
           +-- Service: TCP/80
           +-- Vulnerability Records
```

The example uses documentation-only IP addresses.

---

## 10. Workspace Isolation: What It Means and What It Does Not Mean

Workspace separation is a logical organization mechanism.

It should not be mistaken for complete security isolation.

### What Workspaces Provide

- Logical separation of assessment records.
- Project-oriented organization.
- A selected database context.
- Easier data management.

### What Workspaces Do Not Automatically Provide

- Separate operating system permissions.
- Separate PostgreSQL servers.
- Independent network environments.
- Complete access-control boundaries.
- Encryption between workspaces.

### Security Implication

A user with sufficient database access may be able to access information across multiple workspaces.

Sensitive assessment data still requires proper database permissions and organizational controls.

---

## 11. Workspace and Database Commands

Several database-related commands help users work with workspace information.

| Command | Purpose |
|---|---|
| `db_status` | Checks database connectivity |
| `workspace` | Lists or changes workspaces |
| `hosts` | Displays host records |
| `services` | Displays service records |
| `vulns` | Displays vulnerability records |
| `notes` | Displays note records |
| `creds` | Displays credential records |
| `loot` | Displays loot records |

Command availability and supported options may vary across Framework versions.

These commands should be used only within an authorized assessment or laboratory environment.

---

## 12. Workspace Lifecycle

A workspace usually follows a simple lifecycle.

```text
Create Workspace
       |
       v
Select Workspace
       |
       v
Collect Assessment Information
       |
       v
Organize Records
       |
       v
Review Findings
       |
       v
Prepare Documentation
       |
       v
Archive or Retain Records
```

### Lifecycle Considerations

Before creating a workspace:

- Confirm that the database is connected.
- Select a suitable naming convention.
- Identify the assessment scope.

During assessment:

- Confirm the active workspace.
- Keep records relevant to the project.
- Document important observations.

After assessment:

- Review stored information.
- Prepare reports.
- Apply retention requirements.
- Preserve or delete records according to authorization and policy.

---

## 13. Common Workspace Problems

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Workspace not found | Incorrect name or workspace does not exist | List available workspaces |
| Workspace creation fails | Database disconnected | Check `db_status` |
| Wrong records displayed | Incorrect active workspace | Verify current workspace |
| Records appear mixed | Activities were recorded in the wrong workspace | Review workspace context |
| Workspace deletion causes data loss | Destructive operation executed | Restore from an appropriate backup if available |
| Workspace rename fails | Invalid name or unsupported syntax | Review command help |
| Workspace list unavailable | Database integration problem | Check database status |

### Troubleshooting Workflow

```text
Workspace Problem
       |
       v
Check db_status
       |
       v
Run workspace
       |
       v
Verify Workspace Name
       |
       v
Confirm Active Workspace
       |
       v
Review Relevant Records
       |
       v
Document the Result
```

---

## 14. Practical Exercises

### Exercise 1: Create a Laboratory Workspace

In an authorized local Metasploit laboratory:

```text
workspace -a Training_Lab
```

Then list available workspaces:

```text
workspace
```

Record:

- Whether creation succeeded.
- Whether the workspace appears in the list.
- Which workspace is active.

### Exercise 2: Switch Workspaces

Switch to the newly created workspace:

```text
workspace Training_Lab
```

Verify the active workspace.

Explain why verifying the active workspace is important before assessment activities.

### Exercise 3: Compare Workspaces

Create another workspace:

```text
workspace -a WebApp_Lab
```

Switch between the two workspaces and observe the active workspace indicator.

Explain the organizational benefit of maintaining separate workspaces.

### Exercise 4: Identify Commands

Match each command with its purpose.

| Command | Purpose |
|---|---|
| `workspace` | ? |
| `db_status` | ? |
| `hosts` | ? |
| `services` | ? |
| `notes` | ? |

### Exercise 5: Workspace Security Review

Write five recommendations for managing sensitive assessment data across multiple workspaces.

Do not delete existing workspaces or assessment records during these exercises.

---

## 15. Knowledge Check

### Question 1

What is a Metasploit workspace?

A. A separate operating system  
B. A logical container for assessment records  
C. A payload encoder  
D. A PostgreSQL replacement  

### Question 2

Which command lists available workspaces?

A. `hosts`  
B. `services`  
C. `workspace`  
D. `db_status`  

### Question 3

Which command creates a workspace?

A. `workspace -a Training_Lab`  
B. `workspace -d Training_Lab`  
C. `workspace -r Training_Lab`  
D. `db_status Training_Lab`  

### Question 4

Which command switches to an existing workspace?

A. `workspace Training_Lab`  
B. `hosts Training_Lab`  
C. `services Training_Lab`  
D. `db_connect Training_Lab`  

### Question 5

Do workspaces automatically create separate PostgreSQL servers?

A. Yes  
B. No  

### Question 6

Why should users verify the active workspace?

A. To avoid organizing records under the wrong project  
B. To increase network bandwidth  
C. To change the operating system  
D. To install database software  

### Question 7

Which command displays stored host records?

A. `hosts`  
B. `workspace`  
C. `db_status`  
D. `search`  

### Question 8

Does workspace separation automatically provide complete security isolation?

A. Yes  
B. No  

### Question 9

Which operation can cause data loss?

A. Listing workspaces  
B. Switching workspaces  
C. Deleting a workspace  
D. Checking database status  

### Question 10

What should be done before an assessment begins?

A. Verify the active workspace  
B. Delete every workspace  
C. Disable PostgreSQL  
D. Remove all database records  

---

## 16. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | A |
| 5 | B |
| 6 | A |
| 7 | A |
| 8 | B |
| 9 | C |
| 10 | A |

### Exercise Answers

**Exercise 4**

| Command | Purpose |
|---|---|
| `workspace` | Lists or manages workspaces |
| `db_status` | Checks database connectivity |
| `hosts` | Displays host records |
| `services` | Displays service records |
| `notes` | Displays notes |

---

## 17. Key Takeaways

- Workspaces organize assessment records inside the Metasploit database.
- Multiple workspaces can exist within one database.
- Each workspace provides a logical assessment context.
- `workspace` lists available workspaces.
- `workspace -a` creates a workspace.
- `workspace -d` deletes a workspace.
- The active workspace determines the context for relevant database-backed operations.
- Workspace separation is organizational, not complete security isolation.
- Destructive workspace operations can cause data loss.
- Verifying the active workspace is an important professional habit.

---

## 18. References

- [Metasploit Documentation](https://docs.metasploit.com/)
- [Rapid7 — Metasploit Framework](https://github.com/rapid7/metasploit-framework)
- [Metasploit Framework Wiki](https://github.com/rapid7/metasploit-framework/wiki)
- [Rapid7 — Metasploit Database Support](https://docs.metasploit.com/docs/using-metasploit/intermediate/metasploit-database-support.html)
- [PostgreSQL Official Documentation](https://www.postgresql.org/docs/)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
