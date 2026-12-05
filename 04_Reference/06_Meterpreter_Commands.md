
# Meterpreter Commands

> A practical reference to Meterpreter commands, session interaction, system information, filesystem inspection, networking, and session management.

## Table of Contents

- [1. Introduction](#1-introduction)
- [2. What Is Meterpreter?](#2-what-is-meterpreter)
- [3. Understanding the Meterpreter Prompt](#3-understanding-the-meterpreter-prompt)
- [4. Core Commands](#4-core-commands)
- [5. System Information Commands](#5-system-information-commands)
- [6. Filesystem Commands](#6-filesystem-commands)
- [7. File Transfer and Integrity](#7-file-transfer-and-integrity)
- [8. Process Information](#8-process-information)
- [9. Network Information](#9-network-information)
- [10. User and Privilege Information](#10-user-and-privilege-information)
- [11. Session Management](#11-session-management)
- [12. Channels and Shell Interaction](#12-channels-and-shell-interaction)
- [13. Meterpreter Extensions](#13-meterpreter-extensions)
- [14. Command Availability](#14-command-availability)
- [15. Security and Operational Considerations](#15-security-and-operational-considerations)
- [16. Common Troubleshooting](#16-common-troubleshooting)
- [17. Quick Reference](#17-quick-reference)
- [18. Knowledge Check](#18-knowledge-check)
- [19. Related References](#19-related-references)
- [20. Official Resources](#20-official-resources)

---

## 1. Introduction

Meterpreter is an advanced and extensible payload environment included in Metasploit Framework.

It provides an interactive interface for managing an established Meterpreter session.

Its capabilities include:

- System information inspection.
- Filesystem navigation.
- Process information.
- Network configuration inspection.
- Session management.
- Extension-based functionality.
- Communication and channel management.

This reference focuses on understanding the commands and their purposes.

**Authorization requirement:** Meterpreter commands interact with a remote environment. Use them only within systems you own or have explicit permission to assess.

---

## 2. What Is Meterpreter?

Meterpreter is an advanced payload that provides a structured session interface.

It is different from a conventional operating-system shell.

### Main characteristics

| Characteristic | Description |
|---|---|
| Architecture | Extensible payload environment |
| Interface | Interactive command prompt |
| Communication | Metasploit-supported transport |
| Functionality | Core commands and extensions |
| Platform support | Multiple platform implementations |
| Session management | Integrated with MSFconsole |

### Meterpreter architecture

Meterpreter functionality is organized into components.

A simplified conceptual structure:

```text
Meterpreter
    |
    +-- Core Functionality
    |
    +-- Stdapi Extension
    |      |
    |      +-- Filesystem
    |      +-- System Information
    |      +-- Process Information
    |      +-- Network Information
    |
    +-- Additional Extensions
           |
           +-- Platform-specific functionality
           +-- Specialized functionality
```

The exact available functionality depends on the Meterpreter implementation and loaded extensions.

---

## 3. Understanding the Meterpreter Prompt

A Meterpreter session has its own command prompt.

Example:

```text
meterpreter >
```

This prompt indicates that commands are being entered into a Meterpreter session.

It is not the same as the MSFconsole prompt.

### MSFconsole vs. Meterpreter

| MSFconsole | Meterpreter |
|---|---|
| `msf6 >` | `meterpreter >` |
| Manages modules and sessions | Interacts with an established Meterpreter session |
| Searches and selects modules | Provides session-level commands |
| Manages jobs and handlers | Manages session functionality and channels |

### Important distinction

A command that works in MSFconsole may not work directly at the Meterpreter prompt.

Always identify the current prompt before entering a command.

---

## 4. Core Commands

Core commands provide basic interaction and session management functionality.

| Command | Description |
|---|---|
| `help` | Displays available commands |
| `?` | Help shortcut |
| `background` | Backgrounds the current session |
| `bg` | Alias for `background` |
| `exit` | Terminates the current session |
| `quit` | Exits the current session |
| `guid` | Displays the session GUID |
| `uuid` | Displays the session UUID |
| `get_timeouts` | Displays session timeout information |
| `load` | Loads a supported extension |
| `channel` | Displays or manages channel information |

### Help

```text
meterpreter > help
```

Displays available commands and descriptions.

The output may differ between platforms and loaded extensions.

### Background

```text
meterpreter > background
```

Returns the session to the MSFconsole prompt without intentionally terminating it.

### Exit

```text
meterpreter > exit
```

Terminates the current Meterpreter session.

**Important:** Backgrounding and terminating a session are different operations.

---

## 5. System Information Commands

System information commands help document the environment associated with a session.

| Command | Description |
|---|---|
| `sysinfo` | Displays basic system information |
| `getuid` | Displays the current user context |
| `getpid` | Displays the current process identifier |
| `localtime` | Displays the target system's local time |
| `getenv` | Displays environment variable information |
| `getsid` | Displays the security identifier where supported |

### sysinfo

```text
meterpreter > sysinfo
```

Common information includes:

- Computer name.
- Operating system.
- Architecture.
- Meterpreter implementation.

### getuid

```text
meterpreter > getuid
```

Displays the user context associated with the session.

### getpid

```text
meterpreter > getpid
```

Displays the process identifier associated with Meterpreter.

### getenv

```text
meterpreter > getenv
```

The command can inspect environment variable information.

**Security note:** Environment variables may contain sensitive configuration values. Do not disclose collected values in public reports.

---

## 6. Filesystem Commands

Meterpreter provides filesystem commands through its supported filesystem functionality.

These commands allow users to inspect and navigate an authorized environment.

| Command | Description |
|---|---|
| `pwd` | Displays the current working directory |
| `getwd` | Alias for `pwd` |
| `cd` | Changes the current directory |
| `ls` | Lists directory contents |
| `dir` | Alias for `ls` |
| `cat` | Displays file contents |
| `mkdir` | Creates a directory |
| `rmdir` | Removes a directory |
| `cp` | Copies a file |
| `mv` | Moves or renames a file |
| `checksum` | Calculates or retrieves a file checksum |
| `search` | Searches for files |
| `rm` | Removes a file |
| `edit` | Edits a file using supported functionality |

### pwd

```text
meterpreter > pwd
```

Displays the current working directory.

### ls

```text
meterpreter > ls
```

Lists the contents of the current directory.

### cd

```text
meterpreter > cd <directory>
```

Changes the working directory.

### cat

```text
meterpreter > cat <file>
```

Displays the contents of a file.

Only inspect files within the approved assessment scope.

### mkdir

```text
meterpreter > mkdir <directory>
```

Creates a directory.

This modifies the filesystem and should only be used when explicitly authorized.

### Filesystem considerations

- Paths differ between operating systems.
- Permissions can restrict access.
- Unicode support can vary by implementation.
- Filesystem commands may have different options across versions.
- Modifying or deleting files can affect system integrity.

---

## 7. File Transfer and Integrity

Meterpreter supports file transfer functionality.

These commands are especially important from an operational and data-handling perspective.

| Command | Description |
|---|---|
| `download` | Transfers a file from the remote system to the local environment |
| `upload` | Transfers a local file to the remote system |
| `checksum` | Supports file integrity verification |

### Transfer direction

```text
Remote System
      |
      | download
      v
Local Assessment Environment
```

```text
Local Assessment Environment
      |
      | upload
      v
Remote System
```

### Example syntax

```text
download <remote_source> <local_destination>
```

```text
upload <local_source> <remote_destination>
```

These commands are documented for understanding transfer direction and syntax.

### Integrity verification

A checksum can help determine whether a file has changed.

Common hash algorithms include:

- MD5.
- SHA-1.
- SHA-256.

For security-sensitive evidence, prefer modern cryptographic hashes such as SHA-256.

### Data-handling checklist

Before transferring a file:

1. Confirm the file is within the authorized scope.
2. Confirm that transfer is necessary.
3. Check whether the file contains sensitive information.
4. Record its original location.
5. Preserve integrity information.
6. Store the collected file securely.
7. Follow the assessment's retention requirements.

---

## 8. Process Information

Meterpreter supports process-information functionality on compatible platforms.

| Command | Description |
|---|---|
| `ps` | Lists running processes |
| `getpid` | Displays the current process identifier |
| `pgrep` | Searches processes by name where supported |

### ps

```text
meterpreter > ps
```

Displays information about running processes.

Information may include:

- Process ID.
- Process name.
- Parent process information.
- User context.
- Architecture.
- Other platform-specific details.

### Process inspection

Process information can support:

- Application inventory.
- Incident investigation.
- System troubleshooting.
- Runtime environment documentation.

### Important distinction

Process inspection is different from process manipulation.

Commands that terminate, suspend, migrate, or otherwise alter processes can affect system stability and should not be treated as ordinary inventory operations.

---

## 9. Network Information

Network-related commands help document the network configuration visible to the session.

| Command | Description |
|---|---|
| `ipconfig` | Displays network interface information on supported platforms |
| `ifconfig` | Network interface information alias or platform-specific equivalent |
| `route` | Displays routing information where supported |
| `arp` | Displays ARP-related information where supported |

Availability and output vary by platform and implementation.

### Network inspection objectives

- Identify network interfaces.
- Document IP configuration.
- Review routing information.
- Understand the host's network context.
- Support authorized network troubleshooting.

### Important considerations

Network information can reveal:

- Internal IP addresses.
- Network topology.
- Interface names.
- Routing configuration.
- Internal infrastructure details.

Treat this information as sensitive assessment evidence.

---

## 10. User and Privilege Information

Meterpreter exposes commands related to the current session's user context.

| Command | General Purpose |
|---|---|
| `getuid` | Identify the current user context |
| `getprivs` | Inspect available privilege information |
| `getsid` | Inspect the current security identifier where supported |

### Security context

A process executes under a particular security context.

That context affects:

- Accessible resources.
- Filesystem permissions.
- Available system operations.
- Application access.
- Administrative capabilities.

### Defensive assessment

When reviewing privilege information, document:

- Current account context.
- Relevant security boundaries.
- Unexpected privileges.
- Differences between expected and observed permissions.

Commands designed to escalate privileges or impersonate other users require separate security controls and are not covered as operational procedures in this reference.

---

## 11. Session Management

Meterpreter sessions are managed through both Meterpreter and MSFconsole commands.

### Background a session

At the Meterpreter prompt:

```text
meterpreter > background
```

Returns to MSFconsole while preserving the session.

### List sessions

At the MSFconsole prompt:

```text
msf6 > sessions
```

Displays available sessions.

### Interact with a session

```text
msf6 > sessions -i <session_id>
```

Opens the selected session.

### Terminate a session

At the Meterpreter prompt:

```text
meterpreter > exit
```

Closes the current session.

### Session lifecycle

```text
Session Established
       |
       v
Meterpreter Prompt
       |
       +----> Background
       |          |
       |          v
       |       MSFconsole
       |
       +----> Exit
                  |
                  v
             Session Closed
```

### Important distinction

| Action | Result |
|---|---|
| `background` | Preserves the session while returning to MSFconsole |
| `exit` | Terminates the current session |
| `sessions -i` | Interacts with an existing session |

Related document: `09_Session_Management.md`

---

## 12. Channels and Shell Interaction

Meterpreter uses channels to manage certain communication streams.

A channel is not the same thing as a session.

### Session

A session represents an established interactive connection managed by Metasploit.

### Channel

A channel represents a communication stream associated with a session.

### Conceptual relationship

```text
Metasploit Session
       |
       +-- Channel 1
       |
       +-- Channel 2
       |
       +-- Other Channels
```

### Common channel commands

| Command | Description |
|---|---|
| `channel` | Displays channel information |
| `close` | Closes a channel |
| `write` | Writes data to a channel |

### Shell distinction

Meterpreter can provide access to a command-shell channel in supported environments.

However, a Meterpreter prompt and a standard operating-system shell are different interfaces.

| Meterpreter | Standard Shell |
|---|---|
| Framework-specific command interface | Operating-system command interpreter |
| Supports Meterpreter commands | Supports shell commands |
| Uses session and extension functionality | Uses the host shell environment |

---

## 13. Meterpreter Extensions

Meterpreter uses an extensible architecture.

Extensions provide additional functionality beyond the core interface.

### Extension concepts

| Component | Purpose |
|---|---|
| Core | Basic Meterpreter functionality |
| Stdapi | Common filesystem and system operations |
| Platform-specific extensions | Additional platform capabilities |
| Specialized extensions | Additional supported functionality |

### Stdapi

Stdapi provides many familiar commands, including:

- Filesystem operations.
- Process information.
- System information.
- Network information.

### Extension availability

Available extensions depend on:

- Platform.
- Meterpreter implementation.
- Framework version.
- Session configuration.

### Inspecting available commands

```text
meterpreter > help
```

The help output is the most useful starting point for identifying commands supported by the current session.

---

## 14. Command Availability

Not every Meterpreter command is available on every platform.

Availability can depend on:

- Windows, Linux, macOS, or another supported platform.
- x86 or x64 architecture.
- Meterpreter implementation.
- Loaded extensions.
- Framework version.
- Current permissions.

### Platform comparison

| Command Category | Windows | Linux | macOS |
|---|---|---|---|
| Core commands | Supported | Supported | Supported |
| System information | Supported | Supported | Supported |
| Filesystem | Supported | Supported | Supported |
| Process information | Platform-dependent | Platform-dependent | Platform-dependent |
| Network information | Platform-dependent | Platform-dependent | Platform-dependent |
| Extensions | Implementation-dependent | Implementation-dependent | Implementation-dependent |

This table is conceptual. Individual commands and options must be checked against the active implementation.

### Best practice

Use:

```text
meterpreter > help
```

Do not assume a command is available simply because it appears in a general reference.

---

## 15. Security and Operational Considerations

Meterpreter provides powerful access to an established session.

Some commands can expose sensitive information or modify system state.

### Risk categories

| Category | Risk |
|---|---|
| System inspection | May reveal sensitive infrastructure information |
| Filesystem inspection | May expose confidential data |
| File transfer | May move sensitive information |
| Process inspection | May reveal application and runtime details |
| Network inspection | May expose internal network topology |
| Process modification | May interrupt applications |
| User-context manipulation | May cross security boundaries |
| Interactive monitoring | May expose private user activity |

### Commands requiring special controls

Certain capabilities, including credential extraction, token impersonation, keylogging, screenshots, and remote user-interface monitoring, can expose highly sensitive information.

This reference intentionally does not provide operational procedures for those activities.

### Recommended practices

1. Use isolated and authorized lab environments.
2. Minimize access to sensitive data.
3. Avoid unnecessary file transfers.
4. Preserve assessment logs.
5. Record actions that modify system state.
6. Close sessions when no longer needed.
7. Protect collected evidence.
8. Follow the agreed assessment scope.

---

## 16. Common Troubleshooting

| Problem | Possible Explanation |
|---|---|
| Command not recognized | Command unavailable in the current implementation |
| Extension command missing | Required extension is not available or loaded |
| Permission denied | Current security context lacks access |
| Filesystem path error | Incorrect path or platform-specific syntax |
| File transfer fails | Path, permission, or communication problem |
| Session becomes unresponsive | Communication or target-side issue |
| System information incomplete | Platform or implementation limitation |
| Shell command behaves differently | Different operating-system shell |
| Session closes unexpectedly | Transport or session stability issue |

### Diagnostic checklist

1. Confirm the current prompt.
2. Run `help`.
3. Verify the session type.
4. Check platform and architecture.
5. Review extension availability.
6. Verify filesystem paths.
7. Check permissions.
8. Review relevant Metasploit logs.
9. Consult official Meterpreter documentation.

---

## 17. Quick Reference

### Core

| Command | Purpose |
|---|---|
| `help` | Display help |
| `?` | Help shortcut |
| `background` | Background the session |
| `exit` | Terminate the session |
| `guid` | Display session GUID |
| `uuid` | Display session UUID |
| `load` | Load a supported extension |

### System Information

| Command | Purpose |
|---|---|
| `sysinfo` | System information |
| `getuid` | Current user context |
| `getpid` | Current process ID |
| `getenv` | Environment variables |
| `localtime` | Local system time |

### Filesystem

| Command | Purpose |
|---|---|
| `pwd` | Current directory |
| `ls` | List directory contents |
| `cd` | Change directory |
| `cat` | Display file contents |
| `mkdir` | Create directory |
| `rmdir` | Remove directory |
| `checksum` | File integrity information |
| `search` | Search for files |

### Process and Network Information

| Command | Purpose |
|---|---|
| `ps` | List processes |
| `pgrep` | Search processes |
| `ipconfig` | Network interface information |
| `ifconfig` | Network interface information |
| `route` | Routing information |
| `arp` | ARP information |

### Session Management

| Command | Purpose |
|---|---|
| `background` | Return to MSFconsole |
| `sessions` | List sessions in MSFconsole |
| `sessions -i <ID>` | Interact with a session |
| `exit` | Close current Meterpreter session |

---

## 18. Knowledge Check

### Question 1

Which command displays basic information about the remote system?

A. `getpid`  
B. `sysinfo`  
C. `background`  
D. `channel`

### Question 2

Which command displays the current user context?

A. `getuid`  
B. `pwd`  
C. `ls`  
D. `guid`

### Question 3

What does `background` do?

A. Deletes the session  
B. Restarts the remote system  
C. Returns to MSFconsole while preserving the session  
D. Removes the Meterpreter extension

### Question 4

Which command displays the current working directory?

A. `ls`  
B. `pwd`  
C. `ps`  
D. `sysinfo`

### Question 5

Which command displays running processes?

A. `ps`  
B. `cd`  
C. `cat`  
D. `getenv`

### Question 6

What is the difference between a session and a channel?

A. They are identical.  
B. A session is an established connection; a channel is a communication stream associated with it.  
C. A channel always creates a new session.  
D. A session only stores files.

### Question 7

Which command is the best starting point for discovering commands available in the current Meterpreter implementation?

A. `sessions`  
B. `show exploits`  
C. `help`  
D. `jobs`

### Question 8

Is every Meterpreter command available on every operating system?

A. Yes  
B. No

### Answer Key

| Question | Answer |
|---|---|
| 1 | B |
| 2 | A |
| 3 | C |
| 4 | B |
| 5 | A |
| 6 | B |
| 7 | C |
| 8 | B |

---

## 19. Related References

- [MSFconsole Commands](01_Msfconsole_Commands.md)
- [Module Categories](02_Module_Categories.md)
- [Payload Types](05_Payload_Types.md)
- [MSFVenom Reference](07_MSFVenom_Reference.md)
- [Session Management](09_Session_Management.md)
- [Common Troubleshooting](14_Common_Troubleshooting.md)
- [Metasploit Workflow](15_Metasploit_Workflow.md)

---

## 20. Official Resources

- [Meterpreter Overview](https://docs.metasploit.com/docs/using-metasploit/advanced/meterpreter/meterpreter.html)
- [Meterpreter Documentation](https://docs.metasploit.com/docs/using-metasploit/advanced/meterpreter/)
- [Managing Meterpreter and Shell Sessions](https://docs.rapid7.com/metasploit/manage-meterpreter-and-shell-sessions/)
- [Managing Metasploit Sessions](https://docs.metasploit.com/docs/using-metasploit/basics/managing-sessions.html)
- [Meterpreter Stageless Mode](https://docs.metasploit.com/docs/using-metasploit/advanced/meterpreter/meterpreter-stageless-mode.html)
- [Meterpreter Unicode Support](https://docs.metasploit.com/docs/using-metasploit/advanced/meterpreter/meterpreter-unicode-support.html)
- [Metasploit Payload Source Code](https://github.com/rapid7/metasploit-payloads)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
