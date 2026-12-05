
# Lab 23 — Meterpreter Basics

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Architecture • Command Interface • Core Concepts
</p>

---

## 1. Lab Overview

Meterpreter is an advanced payload interface provided by the Metasploit Framework.

It provides a structured command environment that allows authorized security professionals to understand and assess a remote endpoint within an approved testing scope.

Unlike a conventional command shell, Meterpreter provides its own command interface and a collection of framework-specific capabilities.

This laboratory introduces the architecture, interface, command discovery process, and basic command categories.

### In This Lab

You will learn how to:

- Understand Meterpreter architecture.
- Distinguish Meterpreter from a conventional shell.
- Understand the Meterpreter command interface.
- Discover available commands through documentation.
- Identify common command categories.
- Interpret fictional command output.
- Understand platform-specific differences.
- Recognize operational and security risks.

> **Safety boundary:** This laboratory focuses on architecture, documentation, and command recognition. It does not require establishing a Meterpreter session or executing commands against a remote endpoint.

---

## 2. Learning Objectives

By completing this laboratory, you will be able to:

- Explain what Meterpreter is.
- Describe its relationship with Metasploit Framework.
- Distinguish Meterpreter from a system shell.
- Understand its command interface.
- Explain how command discovery works.
- Identify common command categories.
- Recognize platform-specific command differences.
- Interpret basic Meterpreter terminology.
- Document Meterpreter-related assessment information.

---

## 3. Requirements

### Software

- Kali Linux or another supported Linux distribution.
- Metasploit Framework.
- Access to `msfconsole`.
- An isolated laboratory environment.

### Previous Knowledge

Recommended completed laboratories:

- Lab 03 — Msfconsole Basics.
- Lab 22 — Session Management.

### Required Concepts

You should understand:

- Metasploit sessions.
- Session identifiers.
- Operating system fundamentals.
- Basic networking.
- Command-line interfaces.

---

## 4. What Is Meterpreter?

Meterpreter is a dynamically extensible, advanced payload interface associated with Metasploit Framework.

It provides a dedicated command environment rather than simply exposing a conventional operating system shell.

Its capabilities and behavior depend on factors such as:

- Platform.
- Architecture.
- Session implementation.
- Available extensions.
- Framework version.
- Endpoint environment.

### Key Characteristics

| Characteristic | Description |
|---|---|
| Dedicated interface | Uses its own command environment |
| Extensible | Supports additional functionality |
| Platform-aware | Capabilities vary by operating system |
| Session-based | Operates through a Metasploit session |
| Interactive | Provides a structured command interface |
| Framework integration | Managed through Metasploit |

### Important Distinction

Meterpreter is not an operating system.

It is not a replacement for Windows, Linux, or macOS.

It is a session interface that provides functionality through the Metasploit Framework.

---

## 5. Meterpreter Architecture

Meterpreter operates within the broader Metasploit session architecture.

A simplified conceptual representation:

```text
Metasploit Framework
        |
        v
   Msfconsole
        |
        v
 Session Management
        |
        v
 Meterpreter Interface
        |
        v
 Authorized Endpoint
```

### Architecture Components

| Component | Responsibility |
|---|---|
| Metasploit Framework | Provides the overall testing framework |
| Msfconsole | Main interactive console |
| Session Manager | Tracks and manages sessions |
| Meterpreter | Provides the dedicated session interface |
| Extensions | Add functionality to the interface |
| Endpoint | The system associated with the session |

This is a conceptual overview rather than a complete implementation diagram.

---

## 6. Meterpreter vs. Command Shell

Meterpreter and conventional command shells are different interfaces.

### Comparison

| Feature | Meterpreter | Command Shell |
|---|---|---|
| Interface | Framework-specific | Operating system shell |
| Command set | Meterpreter commands | Shell commands |
| Extensions | Supported | Depends on the shell |
| Platform awareness | Framework-aware | Depends on the shell |
| Output | Meterpreter-specific formatting | Shell-specific formatting |
| Session management | Integrated with Metasploit | Managed through the session framework |

### Example

A conventional Linux shell might provide commands such as:

```bash
pwd
whoami
uname -a
```

A Meterpreter interface has its own command vocabulary.

Examples of Meterpreter command names include:

```text
help
sysinfo
getuid
pwd
getwd
```

These examples are provided for command recognition and documentation.

They are not instructions to access an unauthorized system.

### Important Note

Commands that share a name with ordinary shell commands may have different implementations or behavior inside Meterpreter.

Always consult the relevant documentation.

---

## 7. Understanding the Meterpreter Prompt

A Meterpreter session uses a dedicated prompt.

A fictional example:

```text
meterpreter >
```

This prompt indicates that the interface is operating within a Meterpreter session.

It is different from the main Metasploit console prompt:

```text
msf6 >
```

And it is different from a conventional Linux shell prompt:

```text
user@linux:~$
```

### Prompt Comparison

| Prompt | Interface |
|---|---|
| `msf6 >` | Metasploit console |
| `meterpreter >` | Meterpreter session |
| `$` | Common Linux shell prompt |
| `#` | Common privileged Linux shell prompt |

Prompt appearance can vary by environment and configuration.

---

## 8. Command Discovery

Meterpreter provides command discovery functionality through its help interface.

The `help` command is commonly used to display available commands.

### Conceptual Example

```text
meterpreter > help
```

The output may include command groups such as:

- Core commands.
- File system commands.
- Network commands.
- System information commands.
- User and identity information.
- Session-related commands.

The exact command list depends on the session type, platform, extensions, and Framework version.

### Why Command Discovery Matters

Command discovery helps analysts:

- Understand the available interface.
- Identify platform-specific differences.
- Avoid assuming every command is supported.
- Locate relevant documentation.
- Record the capabilities of a particular session type.

### Documentation-First Approach

Before evaluating a command, determine:

1. Its documented purpose.
2. Its supported platforms.
3. Its required permissions.
4. Its operational impact.
5. Its expected output.
6. Its potential security implications.

---

## 9. Common Meterpreter Command Categories

Meterpreter commands can be grouped by their general purpose.

The following categories provide an overview without requiring command execution.

### 9.1 Core Commands

Core commands relate to the basic Meterpreter interface.

Examples:

| Command | General Purpose |
|---|---|
| `help` | Displays available commands |
| `background` | Describes session backgrounding functionality |
| `exit` | Describes leaving the current interface |
| `getuid` | Reports the associated user identity |

Some commands change session state. Their behavior should be understood before use.

### 9.2 System Information

System information commands describe the endpoint environment.

Examples:

| Command | General Purpose |
|---|---|
| `sysinfo` | Displays system information |
| `getuid` | Displays the associated user identity |

Detailed system information concepts are covered in Lab 24.

### 9.3 File System

File system commands relate to filesystem information and operations.

Examples:

| Command | General Purpose |
|---|---|
| `pwd` | Displays the current directory |
| `getwd` | Reports the working directory |

Detailed file system concepts are covered in Lab 25.

### 9.4 Network Information

Network-related functionality can provide information about network interfaces and connections.

Its availability and behavior depend on the platform and session implementation.

### 9.5 Session Management

Session-related commands concern the current session interface and its lifecycle.

Session management concepts were introduced in Lab 22.

### Command Category Summary

| Category | Purpose |
|---|---|
| Core | Basic interface operations |
| System Information | Endpoint identification |
| File System | Filesystem information |
| Network | Network-related information |
| Session | Session state and management |
| Extensions | Additional interface functionality |

---

## 10. Meterpreter Extensions

Meterpreter supports extensions that add functionality to the session interface.

Extensions can provide additional command groups or platform-specific capabilities.

### Important Concepts

- Not every extension is available in every environment.
- Extension availability depends on the session implementation.
- Framework versions may affect functionality.
- Additional capabilities can increase operational risk.
- Extensions should be reviewed before use.

### Extension Review Checklist

| Question | Purpose |
|---|---|
| Is the extension documented? | Understand its functionality |
| Is the platform supported? | Identify compatibility |
| Is it required? | Avoid unnecessary capabilities |
| What permissions does it need? | Understand impact |
| Does it change session behavior? | Evaluate operational risk |

This laboratory does not require loading or executing extensions.

---

## 11. Platform and Architecture Differences

Meterpreter functionality can differ across platforms.

Examples include:

- Windows.
- Linux.
- macOS.

Architecture differences may also affect available functionality.

Common architecture labels include:

| Architecture | Description |
|---|---|
| x86 | 32-bit architecture |
| x64 | 64-bit architecture |
| ARM | ARM processor architecture |
| ARM64 | 64-bit ARM architecture |

### Compatibility Considerations

When reviewing Meterpreter documentation, consider:

1. Operating system.
2. Architecture.
3. Session implementation.
4. Available extensions.
5. Framework version.
6. Endpoint restrictions.

Do not assume that a command documented for Windows is available on Linux or macOS.

---

## 12. Understanding Meterpreter Output

Meterpreter output should be interpreted in context.

A fictional system-information example:

```text
Computer        : LAB-WINDOWS-01
OS              : Windows Example
Architecture    : x64
System Language : English
```

This example illustrates the type of information that may be associated with system identification.

It is not real assessment output.

### Output Interpretation

| Field | Meaning |
|---|---|
| Computer | Hostname |
| OS | Operating system information |
| Architecture | Processor architecture |
| System Language | Reported system language |

### Documentation Principles

- Preserve relevant output.
- Record the assessment timestamp.
- Identify the source of the information.
- Distinguish observed values from assumptions.
- Protect sensitive endpoint information.

---

## 13. Practical Exercise — Meterpreter Command Classification

### Objective

Classify common Meterpreter command names by their general purpose.

No session is required.

### Task 1 — Identify the Interface

Explain the difference between:

```text
msf6 >
meterpreter >
```

### Task 2 — Classify Commands

Complete the following table:

| Command | Category | General Purpose |
|---|---|---|
| `help` | | |
| `sysinfo` | | |
| `getuid` | | |
| `pwd` | | |
| `getwd` | | |
| `background` | | |
| `exit` | | |

### Task 3 — Compare Interfaces

Explain three differences between Meterpreter and a conventional command shell.

### Task 4 — Platform Compatibility

A fictional assessment record identifies a 64-bit Linux endpoint.

Explain why a Windows-specific Meterpreter capability should not automatically be considered compatible.

### Task 5 — Documentation Review

For three commands in the table:

- Identify their documented purpose.
- Record platform limitations.
- Identify potential operational risks.
- Prepare a short reference entry.

### Expected Deliverable

A command classification document containing:

- Interface comparison.
- Command categories.
- Platform considerations.
- Documentation references.
- Security observations.

---

## 14. Common Mistakes

| Mistake | Why It Is Incorrect |
|---|---|
| Treating Meterpreter as an operating system | It is a session interface |
| Confusing Meterpreter with msfconsole | They are different interfaces |
| Assuming every command is supported | Availability varies |
| Assuming all platforms behave identically | Platform implementations differ |
| Ignoring extensions | Extensions may change available capabilities |
| Assuming command names imply identical behavior | Meterpreter commands may differ from shell commands |
| Treating example output as real evidence | Fictional examples are illustrative only |
| Ignoring operational risk | Some commands can affect remote systems |

---

## 15. Knowledge Check

### Questions

1. What is Meterpreter?
2. How does Meterpreter relate to Metasploit Framework?
3. What is the difference between Meterpreter and a conventional shell?
4. What does the `meterpreter >` prompt indicate?
5. What is the purpose of the `help` command?
6. What are Meterpreter extensions?
7. Why can command availability differ across platforms?
8. What does architecture compatibility mean?
9. Why should command documentation be reviewed before use?
10. Why must fictional output be distinguished from real evidence?

### Practical Challenge

Prepare a short Meterpreter reference sheet that includes:

- A definition of Meterpreter.
- A simplified architecture diagram.
- A comparison with conventional shells.
- Seven command classifications.
- Three platform compatibility considerations.
- Five security precautions.

**Success Criteria:** Your reference sheet must demonstrate that you understand the interface without requiring a live session.

---

## 16. Security and Authorization

Meterpreter can expose powerful functionality.

All activities involving this interface must follow strict authorization boundaries.

1. Use only approved laboratory environments.
2. Do not establish unauthorized Meterpreter sessions.
3. Do not execute commands against systems outside the approved scope.
4. Do not collect credentials or authentication secrets.
5. Do not access private files.
6. Do not establish persistence.
7. Do not attempt privilege escalation.
8. Do not bypass endpoint protections.
9. Protect session metadata.
10. Follow documented Rules of Engagement.

---

## 17. Official References

- [Rapid7 — Metasploit Documentation](https://docs.metasploit.com/)
- [Rapid7 — Metasploit Framework Repository](https://github.com/rapid7/metasploit-framework)
- [Rapid7 — Meterpreter Documentation](https://docs.metasploit.com/docs/using-metasploit/advanced/meterpreter/)
- [Rapid7 — Managing Sessions](https://docs.metasploit.com/docs/using-metasploit/basics/managing-sessions.html)
- [Metasploit Meterpreter API](https://docs.metasploit.com/api/Rex/Post/Meterpreter.html)

---

## 18. Completion Checklist

- [ ] Understand Meterpreter architecture.
- [ ] Explain the relationship between Meterpreter and Metasploit.
- [ ] Distinguish Meterpreter from a command shell.
- [ ] Recognize the Meterpreter prompt.
- [ ] Understand command discovery.
- [ ] Identify common command categories.
- [ ] Understand extensions.
- [ ] Review platform differences.
- [ ] Interpret fictional Meterpreter output.
- [ ] Complete the command classification exercise.
- [ ] Complete the knowledge check.
- [ ] Follow all authorization requirements.

---

## Next Lab

**Lab 24 — System Information**

Topics:

- Operating system identification.
- Hostname and architecture concepts.
- User identity information.
- System metadata.
- Information accuracy and limitations.
- Assessment documentation.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
