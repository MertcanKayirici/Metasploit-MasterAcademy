
# Part 05 — Sessions and Meterpreter

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Session Management • Meterpreter • Endpoint Awareness
</p>

---

## 1. Overview

This part introduces Metasploit session management and the Meterpreter interface.

Sessions represent interactive communication contexts established through the Metasploit Framework. Understanding their lifecycle, session types, available information, and management operations is essential for responsible security assessment.

The laboratories in this part progress from session identification to Meterpreter fundamentals, endpoint information, file system concepts, and session interaction.

### Part Information

| Attribute | Description |
|---|---|
| Part | 05 |
| Title | Sessions and Meterpreter |
| Labs | 5 |
| Lab Range | 22–26 |
| Difficulty | Intermediate |
| Focus | Session awareness and management |
| Environment | Isolated and authorized laboratory |

---

## 2. Learning Objectives

By completing this part, you should be able to:

- Explain the purpose of Metasploit sessions.
- Identify common session types.
- Interpret session identifiers and metadata.
- Understand Meterpreter architecture and capabilities.
- Recognize common Meterpreter commands.
- Interpret endpoint system information.
- Understand file system structures and paths.
- Recognize file metadata and permission concepts.
- Explain session interaction and backgrounding.
- Distinguish session availability from authorization.
- Document session-related observations.
- Apply safe assessment and evidence-handling principles.

---

## 3. Laboratory Structure

| Lab | Title | Main Topics |
|---:|---|---|
| 22 | Session Management | Session IDs, inventory, session lifecycle |
| 23 | Meterpreter Basics | Meterpreter architecture, interface, command categories |
| 24 | System Information | Hostname, operating system, architecture, user context |
| 25 | File System Operations | Paths, directories, metadata, permissions |
| 26 | Session Interaction | Session selection, backgrounding, switching, lifecycle |

---

## 4. Recommended Learning Sequence

Complete the laboratories in the following order:

```text
Lab 22 — Session Management
          |
          v
Lab 23 — Meterpreter Basics
          |
          v
Lab 24 — System Information
          |
          v
Lab 25 — File System Operations
          |
          v
Lab 26 — Session Interaction
          |
          v
Part 05 Assessment
```

Each laboratory builds on the concepts introduced in the previous one.

### Prerequisites

Before starting this part, you should have completed:

- Part 01 — Fundamentals.
- Part 02 — Information Gathering.
- Part 03 — Auxiliary Modules.
- Part 04 — Exploitation.

You should also understand the basic Metasploit console workflow.

---

## 5. Laboratory Details

### Lab 22 — Session Management

**File:** `22_Session_Management.md`

Topics:

- What is a Metasploit session?
- Session identifiers.
- Session types.
- Active and inactive sessions.
- Session inventory.
- Session metadata.
- Session lifecycle.

Expected outcome:

Understand how Metasploit represents and organizes established sessions.

### Lab 23 — Meterpreter Basics

**File:** `23_Meterpreter_Basics.md`

Topics:

- Meterpreter architecture.
- Meterpreter versus system shell.
- Meterpreter prompt.
- Command categories.
- Help and command discovery.
- Platform and architecture differences.
- Extension concepts.

Expected outcome:

Understand the Meterpreter interface and recognize its major command categories.

### Lab 24 — System Information

**File:** `24_System_Information.md`

Topics:

- Hostname identification.
- Operating system information.
- Architecture.
- User identity concepts.
- System information interpretation.
- Evidence accuracy.
- Endpoint reporting.

Expected outcome:

Understand how system metadata contributes to endpoint identification and assessment documentation.

### Lab 25 — File System Operations

**File:** `25_File_System_Operations.md`

Topics:

- File system fundamentals.
- Windows and Linux directory structures.
- Absolute and relative paths.
- Working directories.
- File and directory metadata.
- Permissions and ownership.
- File operation risks.
- Evidence handling.

Expected outcome:

Understand file system organization and identify the security implications of file operations.

### Lab 26 — Session Interaction

**File:** `26_Session_Interaction.md`

Topics:

- Session context.
- Session identification.
- Session selection.
- Backgrounding.
- Session switching.
- Session lifecycle.
- Troubleshooting.
- Session documentation.

Expected outcome:

Understand how sessions are organized and managed within Metasploit.

---

## 6. Core Concepts Reference

### Session Management

A session is an interactive communication context maintained by Metasploit.

Important concepts:

| Concept | Description |
|---|---|
| Session ID | Identifier assigned to a session |
| Session Type | Type of interactive session |
| Session Metadata | Information describing the session |
| Active Session | Session currently available |
| Backgrounded Session | Session no longer in the foreground |
| Terminated Session | Session that has ended |

### Meterpreter

Meterpreter is an advanced Metasploit session interface.

Its capabilities depend on the operating system, session implementation, and available extensions.

### System Information

System information helps describe an endpoint.

Common attributes include:

- Hostname.
- Operating system.
- Architecture.
- User identity.
- Platform information.

### File System

File systems organize endpoint data.

Important attributes include:

- Paths.
- Directories.
- File types.
- Permissions.
- Ownership.
- Timestamps.

### Session Interaction

Session interaction describes how an operator enters and manages an existing session.

Backgrounding and termination are different operations and must not be confused.

---

## 7. Important Command Recognition

The following commands were introduced across this part.

This table is a recognition reference, not an instruction to execute every command against a remote endpoint.

| Command | General Purpose |
|---|---|
| `sessions -h` | Displays session command help |
| `sessions -l` | Lists sessions |
| `sessions -v` | Displays verbose session information |
| `sessions -i <ID>` | Selects a session for interaction |
| `background` | Backgrounds the current Meterpreter session |
| `bg` | Backgrounding alias |
| `help` | Displays available help |
| `sysinfo` | Displays system information |
| `getuid` | Reports user identity information |
| `pwd` | Displays working directory information |
| `getwd` | Reports working directory information |
| `ls` | Lists directory contents |
| `stat` | Displays file metadata |

### Important Distinction

Commands are interpreted according to the current interface.

| Interface | Context |
|---|---|
| `msfconsole` | Metasploit Framework commands |
| `meterpreter >` | Meterpreter commands |
| System shell | Operating system commands |

Always identify the current prompt before interpreting command behavior.

---

## 8. Practical Assessment

### Assessment Title

**Session and Meterpreter Environment Analysis**

### Objective

Demonstrate an understanding of session organization, Meterpreter concepts, endpoint metadata, file systems, and session lifecycle management.

### Scenario

You are preparing documentation for an isolated training environment.

The assessment team provides fictional endpoint and session information.

Your task is to interpret the supplied information and prepare a structured report.

### Assessment Tasks

#### Task 1 — Session Inventory

Using the fictional inventory from Lab 22:

- Identify session IDs.
- Classify session types.
- Interpret endpoint information.
- Explain the difference between active and inactive sessions.

#### Task 2 — Meterpreter Concepts

Using Lab 23:

- Explain Meterpreter.
- Compare Meterpreter with a system shell.
- Identify major command categories.
- Explain why command context matters.

#### Task 3 — Endpoint Information

Using Lab 24:

- Identify system information fields.
- Explain hostname and architecture.
- Distinguish observed data from assumptions.
- Prepare an endpoint information summary.

#### Task 4 — File System Analysis

Using Lab 25:

- Compare Windows and Linux directory structures.
- Classify absolute and relative paths.
- Interpret fictional file metadata.
- Explain basic permission concepts.
- Identify potential file operation risks.

#### Task 5 — Session Interaction

Using Lab 26:

- Explain session selection.
- Explain backgrounding.
- Distinguish backgrounding from termination.
- Describe session lifecycle states.
- Identify session documentation requirements.

---

## 9. Final Deliverable

Prepare one consolidated report.

Recommended filename:

```text
Part_05_Assessment_Report.md
```

Suggested structure:

```markdown
# Part 05 Assessment Report

## 1. Assessment Information

- Assessment ID:
- Date:
- Researcher:
- Environment:

## 2. Session Inventory

| ID | Type | Endpoint | Status |
|---|---|---|---|
| | | | |

## 3. Meterpreter Concepts

- Architecture:
- Session Interface:
- Command Categories:

## 4. Endpoint Information

- Hostname:
- Operating System:
- Architecture:
- User Context:

## 5. File System Analysis

- Directory Structure:
- Path Classification:
- Metadata:
- Permissions:

## 6. Session Lifecycle

- Session Identification:
- Interaction Context:
- Backgrounding:
- Termination Concepts:

## 7. Security Observations

- Confidentiality:
- Integrity:
- Availability:
- Authorization:

## 8. Evidence and Limitations

- Evidence Identifiers:
- Timestamps:
- Data Sources:
- Unverified Information:

## 9. Conclusion

Summarize the findings and recommendations.
```

---

## 10. Completion Checklist

### Session Management

- [ ] Understand session concepts.
- [ ] Identify session IDs.
- [ ] Understand session metadata.
- [ ] Distinguish session types.

### Meterpreter

- [ ] Understand Meterpreter architecture.
- [ ] Recognize the Meterpreter prompt.
- [ ] Understand command categories.
- [ ] Distinguish Meterpreter and shell contexts.

### System Information

- [ ] Understand hostname information.
- [ ] Understand operating system information.
- [ ] Understand architecture information.
- [ ] Interpret user identity metadata.

### File System

- [ ] Understand file system structures.
- [ ] Identify common directories.
- [ ] Distinguish absolute and relative paths.
- [ ] Understand file metadata.
- [ ] Understand permission concepts.
- [ ] Recognize file operation risks.

### Session Interaction

- [ ] Understand session selection.
- [ ] Understand backgrounding.
- [ ] Distinguish backgrounding from termination.
- [ ] Understand session lifecycle.
- [ ] Identify common session problems.

### Final Assessment

- [ ] Complete all five laboratories.
- [ ] Prepare the consolidated assessment report.
- [ ] Complete the knowledge checks.
- [ ] Review authorization requirements.
- [ ] Document limitations and assumptions.

---

## 11. Safety and Authorization

All activities in this part must follow the academy's authorization requirements.

### Mandatory Rules

1. Use only explicitly authorized laboratory environments.
2. Do not interact with endpoints outside the approved scope.
3. Do not access private or confidential files.
4. Do not collect credentials or secrets.
5. Do not transfer files from remote endpoints.
6. Do not modify or delete endpoint data.
7. Do not perform unauthorized system operations.
8. Preserve assessment evidence responsibly.
9. Record relevant session metadata.
10. Follow the Rules of Engagement.

### Assessment Philosophy

The objective is to understand Metasploit session architecture and document endpoint observations responsibly.

Technical access must never be confused with authorization.

---

## 12. Official References

- [Rapid7 — Managing Sessions](https://docs.metasploit.com/docs/using-metasploit/basics/managing-sessions.html)
- [Rapid7 — Meterpreter Documentation](https://docs.metasploit.com/docs/using-metasploit/advanced/meterpreter/)
- [Rapid7 — Metasploit Documentation](https://docs.metasploit.com/)
- [Metasploit Framework Repository](https://github.com/rapid7/metasploit-framework)
- [Linux Filesystem Hierarchy Standard](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html)
- [Microsoft — Windows File Systems](https://learn.microsoft.com/en-us/windows/win32/fileio/file-systems)
- [NIST SP 800-86 — Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final)

---

## 13. Part Completion

<details>
  <summary>Part 05 — Completed Laboratories</summary>

  - [x] Lab 22 — Session Management
  - [x] Lab 23 — Meterpreter Basics
  - [x] Lab 24 — System Information
  - [x] Lab 25 — File System Operations
  - [x] Lab 26 — Session Interaction

</details>

**Part 05 is complete.**

You have covered the fundamental concepts required to understand Metasploit sessions and Meterpreter.

The next part focuses on post-exploitation assessment concepts, system enumeration, defensive credential exposure assessment, privilege assessment, and reporting.

---

## Next Part

**Part 06 — Post-Exploitation**

| Lab | Title |
|---:|---|
| 27 | Post-Exploitation Fundamentals |
| 28 | System Enumeration |
| 29 | Credential Assessment |
| 30 | Privilege Assessment |
| 31 | Post-Exploitation Reporting |

The next part will emphasize defensive assessment, authorization, evidence minimization, and professional reporting.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
