
# Lab 25 — File System Operations

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  File Systems • Directory Structure • Path Analysis
</p>

---

## 1. Lab Overview

File systems organize the data stored on a computer.

Understanding file system structures is important during authorized security assessments because file and directory information can reveal how an endpoint is organized.

Meterpreter provides file system-related commands through its session interface.

This laboratory introduces file system concepts, path interpretation, directory metadata, and the security considerations associated with file operations.

### In This Lab

You will learn how to:

- Understand file system fundamentals.
- Identify common directory structures.
- Distinguish absolute and relative paths.
- Understand working directories.
- Recognize common Meterpreter file system commands.
- Interpret file and directory metadata.
- Understand file operation risks.
- Document file system observations safely.

> **Safety boundary:** This laboratory focuses on command recognition, fictional examples, and documentation. Do not browse private directories, read sensitive files, transfer files, modify files, or delete data on remote systems.

---

## 2. Learning Objectives

By completing this laboratory, you will be able to:

- Explain file system fundamentals.
- Understand files and directories.
- Identify common operating system directory structures.
- Distinguish absolute and relative paths.
- Understand working directory terminology.
- Recognize common Meterpreter file system commands.
- Interpret fictional directory information.
- Identify risks associated with file operations.
- Prepare a file system assessment report.

---

## 3. Requirements

### Software

- Kali Linux or another supported Linux distribution.
- Metasploit Framework.
- Access to `msfconsole`.
- An isolated laboratory environment.

### Previous Knowledge

Recommended completed laboratories:

- Lab 22 — Session Management.
- Lab 23 — Meterpreter Basics.
- Lab 24 — System Information.

### Required Concepts

You should understand:

- Files and directories.
- Operating system fundamentals.
- Absolute and relative paths.
- File permissions.
- Meterpreter session concepts.

---

## 4. What Is a File System?

A file system is the method an operating system uses to organize, store, retrieve, and manage data.

It provides a structured way to access files and directories.

### Core Concepts

| Concept | Description |
|---|---|
| File | A named collection of stored data |
| Directory | A container used to organize files and other directories |
| Path | The location of a file or directory |
| Root Directory | The top-level directory of a file system hierarchy |
| Working Directory | The directory associated with the current context |
| File Metadata | Information describing a file |
| Permissions | Rules controlling access to files and directories |

### Why File Systems Matter

Understanding file systems helps analysts:

- Interpret endpoint organization.
- Understand operating system structures.
- Recognize sensitive directory locations.
- Document asset information.
- Evaluate file access risks.
- Preserve evidence accurately.

---

## 5. Common File System Structures

Different operating systems organize files differently.

### Windows

Windows commonly uses drive letters and directory hierarchies.

Example:

```text
C:\
├── Windows\
├── Program Files\
├── Program Files (x86)\
├── Users\
│   ├── Student\
│   └── Public\
└── ProgramData\
```

### Linux

Linux uses a unified directory hierarchy.

Example:

```text
/
├── bin/
├── boot/
├── dev/
├── etc/
├── home/
│   └── student/
├── opt/
├── tmp/
├── usr/
└── var/
```

### macOS

macOS uses a Unix-based directory structure.

Example:

```text
/
├── Applications/
├── Library/
├── System/
├── Users/
│   └── student/
└── Volumes/
```

These structures are illustrative. Actual systems may differ.

---

## 6. Absolute and Relative Paths

A path identifies the location of a file or directory.

There are two common path types.

### Absolute Path

An absolute path specifies a location from the root of the file system or a drive root.

Windows example:

```text
C:\Users\Student\Documents
```

Linux example:

```text
/home/student/documents
```

### Relative Path

A relative path describes a location in relation to the current working directory.

Example:

```text
documents/report.txt
```

The meaning of a relative path depends on the current working directory.

### Comparison

| Feature | Absolute Path | Relative Path |
|---|---|---|
| Starting point | Root or drive root | Current directory |
| Context dependency | Generally independent of working directory | Depends on working directory |
| Example | `/home/student` | `documents` |
| Common use | Explicit location identification | Navigation relative to current location |

### Special Path Symbols

| Symbol | Meaning |
|---|---|
| `.` | Current directory |
| `..` | Parent directory |
| `/` | Linux directory separator and root |
| `\` | Windows directory separator |

---

## 7. Working Directory Concepts

The working directory represents the current directory associated with a command execution context.

Understanding it is important because relative paths are interpreted from this location.

### Meterpreter Commands

The following commands are associated with working directory information:

| Command | General Purpose |
|---|---|
| `pwd` | Displays the current working directory |
| `getwd` | Reports the working directory in Meterpreter |

Command recognition example:

```text
meterpreter > pwd
```

This example demonstrates command syntax only.

### Important Considerations

- Working directories are context-dependent.
- Different operating systems use different path conventions.
- Relative paths depend on the current directory.
- A working directory does not establish permission to access every item beneath it.

---

## 8. Meterpreter File System Commands

Meterpreter provides a number of commands related to file system information and operations.

The following table introduces common command names and their general purposes.

| Command | General Purpose |
|---|---|
| `pwd` | Displays the current working directory |
| `getwd` | Reports working directory information |
| `ls` | Lists directory contents |
| `cd` | Changes the current directory |
| `stat` | Displays file metadata |
| `cat` | Displays file content |
| `search` | Searches for matching files |
| `upload` | Transfers a file to the remote endpoint |
| `download` | Transfers a file from the remote endpoint |
| `mkdir` | Creates a directory |
| `rm` | Removes a file |
| `rmdir` | Removes a directory |

> **Important:** Command availability and behavior can vary by platform, session implementation, and Framework version.

### Command Categories

| Category | Commands | General Purpose |
|---|---|---|
| Directory information | `pwd`, `getwd`, `ls` | Understand directory context |
| Navigation | `cd` | Change working directory |
| Metadata | `stat` | Inspect file attributes |
| Content access | `cat` | Display file content |
| Search | `search` | Locate matching files |
| Transfer | `upload`, `download` | Move files between environments |
| Modification | `mkdir`, `rm`, `rmdir` | Change file system contents |

This laboratory does not require executing these commands against a remote system.

---

## 9. File and Directory Metadata

Metadata describes characteristics of files and directories.

Depending on the operating system, metadata can include:

- File name.
- File type.
- File size.
- Permissions.
- Ownership.
- Creation time.
- Modification time.
- Access time.

### Fictional Example

```text
Name: report.txt
Type: Regular File
Size: 2048 bytes
Owner: student
Permissions: 0644
Modified: 2026-01-15
```

This example is illustrative only.

### Metadata Interpretation

| Attribute | Meaning |
|---|---|
| Name | File identifier |
| Type | File or directory classification |
| Size | Stored data size |
| Owner | Associated account |
| Permissions | Access rules |
| Modified | Last modification timestamp |

### Why Metadata Matters

Metadata can help analysts:

- Identify file types.
- Understand ownership.
- Review access permissions.
- Establish timelines.
- Document filesystem observations.

Metadata alone does not prove that a file is malicious or harmless.

---

## 10. File Permissions

File permissions determine which users or groups can perform particular operations.

### Linux Permission Concepts

Common permission categories:

| Permission | Meaning |
|---|---|
| Read (`r`) | Read file content or list directory entries |
| Write (`w`) | Modify file content or directory entries |
| Execute (`x`) | Execute a file or traverse a directory |

### Example

```text
-rw-r--r--
```

This represents:

- Owner: read and write.
- Group: read.
- Others: read.

### Numeric Permissions

| Value | Permission |
|---:|---|
| 4 | Read |
| 2 | Write |
| 1 | Execute |
| 7 | Read, write, execute |
| 6 | Read, write |
| 5 | Read, execute |
| 4 | Read only |

For example:

```text
0644
```

Commonly represents owner read/write and group/other read permissions.

### Security Considerations

- Excessive permissions can expose sensitive information.
- Incorrect ownership can create operational problems.
- Directory permissions influence access to directory entries.
- Permission interpretation differs between operating systems.

---

## 11. File System Risks

File system operations can affect endpoint confidentiality, integrity, and availability.

### Confidentiality Risks

- Accessing private documents.
- Exposing configuration files.
- Disclosing internal information.
- Collecting personal information without authorization.

### Integrity Risks

- Modifying application files.
- Changing configuration.
- Altering system data.
- Overwriting existing content.

### Availability Risks

- Deleting required files.
- Removing application directories.
- Filling storage.
- Damaging system configuration.

### Risk Classification

| Operation | Potential Risk |
|---|---|
| Directory listing | May disclose internal structure |
| Reading a file | May expose sensitive information |
| File search | May reveal private data locations |
| File transfer | May move sensitive information |
| File modification | May affect system integrity |
| File deletion | May cause data loss |

---

## 12. Safe File System Assessment Principles

When documenting file system information, use a minimal and controlled approach.

### Recommended Principles

1. Confirm authorization before accessing an endpoint.
2. Define the exact assessment scope.
3. Avoid unnecessary file access.
4. Do not collect personal or confidential files.
5. Avoid modification and deletion.
6. Preserve relevant metadata.
7. Record timestamps accurately.
8. Protect collected assessment information.
9. Document the source of each observation.
10. Stop when access exceeds the approved scope.

### Evidence Handling

When evidence collection is explicitly authorized:

- Record the evidence identifier.
- Document the collection method.
- Record the timestamp.
- Preserve the original evidence.
- Restrict access to authorized personnel.
- Follow the organization's evidence-handling procedure.

---

## 13. Practical Exercise — File System Structure Analysis

### Objective

Analyze fictional file system structures and prepare an inventory.

No remote endpoint is required.

### Scenario A — Windows

```text
C:\
├── Windows\
├── Program Files\
├── Users\
│   ├── Administrator\
│   ├── Student\
│   └── Public\
└── ProgramData\
```

### Scenario B — Linux

```text
/
├── etc/
├── home/
│   └── student/
├── opt/
├── tmp/
├── usr/
└── var/
```

### Task 1 — Identify Directories

For each operating system:

- Identify the root directory.
- Identify user-related directories.
- Identify common application directories.
- Identify temporary-data locations.

### Task 2 — Path Classification

Classify the following paths:

| Path | Absolute or Relative? |
|---|---|
| `C:\Users\Student` | |
| `/home/student` | |
| `documents/report.txt` | |
| `../configuration` | |
| `./notes.txt` | |

### Task 3 — Metadata Analysis

Review this fictional record:

```text
Name: report.txt
Type: Regular File
Size: 2048 bytes
Permissions: 0644
Owner: student
```

Answer:

- What is the file type?
- What does the file size represent?
- What does permission `0644` indicate?
- Which information is not provided?

### Task 4 — Risk Assessment

Classify the following activities by their potential security impact:

- Listing a directory.
- Reading a confidential file.
- Uploading an unknown file.
- Modifying a configuration file.
- Deleting an application directory.

### Expected Deliverable

Prepare a short document containing:

- Operating system directory comparison.
- Path classification.
- Metadata interpretation.
- Risk assessment.
- Security recommendations.

---

## 14. File System Assessment Report Template

```markdown
# File System Assessment Report

## 1. Assessment Information

- Assessment ID:
- Date:
- Researcher:
- Authorized Environment:

## 2. Endpoint Information

- Hostname:
- Operating System:
- Architecture:
- Environment:

## 3. File System Information

- File System Type:
- Root Directory:
- Relevant Directory Structure:
- Working Directory Context:

## 4. Observed Metadata

| Item | Type | Size | Permissions | Notes |
|---|---|---|---|---|
| | | | | |

## 5. Security Observations

- Confidentiality Risks:
- Integrity Risks:
- Availability Risks:

## 6. Evidence Information

- Evidence Identifier:
- Observation Timestamp:
- Source:
- Collection Method:
- Storage Location:

## 7. Limitations

- Missing Information:
- Unverified Attributes:
- Scope Restrictions:

## 8. Conclusion

Summarize the observations and document any identified risks.
```

---

## 15. Common Mistakes

| Mistake | Why It Is Incorrect |
|---|---|
| Confusing absolute and relative paths | They use different reference points |
| Assuming Windows and Linux use identical path conventions | Their filesystem structures differ |
| Treating a directory as a regular file | They have different purposes |
| Ignoring file permissions | Access control is an important security factor |
| Assuming metadata proves file integrity | Metadata alone is insufficient |
| Accessing files outside the approved scope | This violates authorization boundaries |
| Modifying files during observation | It may affect evidence integrity |
| Deleting files without approval | It can cause data loss |
| Treating fictional examples as real evidence | It creates inaccurate reports |

---

## 16. Knowledge Check

### Questions

1. What is a file system?
2. What is the difference between a file and a directory?
3. What is an absolute path?
4. What is a relative path?
5. What does `..` represent?
6. What is a working directory?
7. What is the general purpose of Meterpreter's `ls` command?
8. What information can file metadata contain?
9. What do Linux read, write, and execute permissions represent?
10. Why can file operations affect confidentiality, integrity, and availability?

### Practical Challenge

Prepare a file system assessment report using the fictional structures in Section 13.

Your report must contain:

- Directory structure analysis.
- Path classification.
- Metadata interpretation.
- Permission analysis.
- Risk classification.
- Evidence-handling recommendations.

**Success Criteria:** Your report must distinguish observed information from assumptions and must not contain invented endpoint data.

---

## 17. Security and Authorization

File system access can expose sensitive information and affect system integrity.

Follow these requirements:

1. Work only within explicitly authorized environments.
2. Do not access private files.
3. Do not collect credentials or secrets.
4. Do not transfer files from remote systems.
5. Do not upload unknown files.
6. Do not modify endpoint files.
7. Do not delete files or directories.
8. Protect assessment evidence.
9. Document all approved observations.
10. Follow the Rules of Engagement.

---

## 18. Official References

- [Rapid7 — Meterpreter Documentation](https://docs.metasploit.com/docs/using-metasploit/advanced/meterpreter/)
- [Rapid7 — Metasploit Framework Documentation](https://docs.metasploit.com/)
- [Rapid7 — Metasploit Framework Repository](https://github.com/rapid7/metasploit-framework)
- [Linux Filesystem Hierarchy Standard](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html)
- [Linux File Permissions](https://man7.org/linux/man-pages/man7/path_resolution.7.html)
- [Microsoft — Windows File Systems](https://learn.microsoft.com/en-us/windows/win32/fileio/file-systems)
- [NIST — Digital Evidence](https://csrc.nist.gov/pubs/sp/800/86/final)

---

## 19. Completion Checklist

- [ ] Understand file system fundamentals.
- [ ] Identify common Windows directories.
- [ ] Identify common Linux directories.
- [ ] Understand absolute paths.
- [ ] Understand relative paths.
- [ ] Understand working directory terminology.
- [ ] Recognize common Meterpreter file system commands.
- [ ] Understand file metadata.
- [ ] Understand file permissions.
- [ ] Identify confidentiality risks.
- [ ] Identify integrity risks.
- [ ] Identify availability risks.
- [ ] Complete the practical exercise.
- [ ] Prepare a file system assessment report.
- [ ] Complete the knowledge check.
- [ ] Follow all authorization requirements.

---

## Next Lab

**Lab 26 — Session Interaction**

Topics:

- Session interaction concepts.
- Session context.
- Session backgrounding.
- Session switching.
- Session lifecycle considerations.
- Safe session documentation.
- Operational risk management.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
