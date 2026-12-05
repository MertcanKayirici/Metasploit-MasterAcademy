
# 19. Meterpreter Commands

## 1. Overview

Meterpreter provides an interactive command environment integrated with the Metasploit Framework.

Its commands allow authorized security professionals to inspect session information, understand the remote environment, review available functionality, and manage the Meterpreter session.

Unlike a traditional operating system shell, Meterpreter has its own command interface and command-dispatching architecture.

Commands are organized around different responsibilities, including:

- Core session management.
- System information.
- File system operations.
- Process information.
- Network information.
- Session interaction.
- Extension functionality.

Command availability varies depending on the operating system, architecture, Meterpreter implementation, permissions, and loaded extensions.

This lesson introduces the command structure and important command categories. It emphasizes command discovery, documentation, and safe laboratory use.

### Learning Objectives

By the end of this lesson, you will be able to:

- Understand the Meterpreter command interface.
- Identify the main command categories.
- Use built-in command help.
- Understand commonly documented core commands.
- Distinguish Meterpreter commands from operating system commands.
- Understand platform-specific command availability.
- Recognize extension-dependent functionality.
- Troubleshoot command availability issues.

---

## 2. Understanding the Meterpreter Command Interface

Meterpreter provides its own interactive prompt.

A simplified example:

```text
meterpreter >
```

Commands entered at this prompt are interpreted by the Meterpreter command environment.

They are not automatically interpreted as Bash, PowerShell, or Windows Command Prompt commands.

### 2.1 Command Processing

A simplified command-processing model:

```text
+--------------------------+
|      User Input          |
+--------------------------+
             |
             v
+--------------------------+
|     Command Parser       |
+--------------------------+
             |
             v
+--------------------------+
|   Command Dispatcher     |
+--------------------------+
             |
             v
+--------------------------+
|     Command Handler      |
+--------------------------+
             |
             v
+--------------------------+
|     Command Response     |
+--------------------------+
```

### 2.2 Command Availability

Not all commands are available in every Meterpreter session.

Availability may depend on:

| Factor | Effect |
|---|---|
| Operating system | Determines platform-specific functionality |
| Architecture | Influences supported implementations |
| Meterpreter type | Determines available implementation features |
| Extensions | Adds additional command groups |
| Permissions | Can limit accessible operations |
| Framework version | May affect command support |

---

## 3. Discovering Available Commands

Before using a command, understand how to discover its functionality.

### 3.1 Help

```text
help
```

Displays available Meterpreter commands and their descriptions.

This is one of the most important commands for learning the interface.

### 3.2 Help for a Specific Command

```text
help <command>
```

Displays help information for a specific command when supported.

### 3.3 Command Documentation

Use the built-in help output and official documentation to identify:

- Command purpose.
- Required arguments.
- Optional arguments.
- Platform requirements.
- Expected output.
- Potential limitations.

### 3.4 Recommended Discovery Process

1. Open the built-in help.
2. Identify the command category.
3. Review the command description.
4. Check whether the command is platform-specific.
5. Review its documentation.
6. Use harmless informational commands in an authorized lab.

---

## 4. Core Commands

Core commands provide general Meterpreter functionality.

They are associated with session interaction, help, and basic environment inspection.

### 4.1 Common Core Commands

| Command | General Purpose |
|---|---|
| `help` | Displays available commands |
| `?` | Alternative help entry point |
| `background` | Backgrounds the current session |
| `sessions` | Framework-level session management command |
| `sysinfo` | Displays system information |
| `getuid` | Displays the identity associated with the session |
| `getpid` | Displays the current process identifier |
| `getlwd` | Displays the local working directory |
| `lpwd` | Displays the local working directory |
| `exit` | Ends the current Meterpreter interaction or session, depending on context |
| `quit` | Exits the current interface |

Command availability and behavior can vary by implementation.

### 4.2 Help Command

```text
help
```

The help command is the starting point for exploring available functionality.

Use it to understand which commands are supported by the current session.

### 4.3 System Information

```text
sysinfo
```

Displays general information about the remote system.

Depending on the implementation, output may include:

- Computer name.
- Operating system.
- Operating system version.
- Architecture.
- System language.
- Other environment details.

### 4.4 Identity Information

```text
getuid
```

Displays the identity associated with the current Meterpreter session.

This is useful for understanding the session context during an authorized assessment.

### 4.5 Process Identifier

```text
getpid
```

Displays the process identifier associated with the current Meterpreter component.

A process identifier is an operating system value used to identify a running process.

---

## 5. File System Commands

Meterpreter includes commands for interacting with file-system information.

These commands should be studied in a controlled environment using approved test directories and harmless sample files.

### 5.1 Common File System Commands

| Command | General Purpose |
|---|---|
| `pwd` | Displays the remote working directory |
| `cd` | Changes the remote working directory |
| `ls` | Lists directory contents |
| `cat` | Displays file contents |
| `search` | Searches for files using supported criteria |
| `getlwd` | Displays the local working directory |
| `lpwd` | Displays the local working directory |

Additional file-related commands may be available depending on the implementation.

### 5.2 Remote and Local Context

It is important to distinguish the local assessment system from the remote environment.

| Context | Meaning |
|---|---|
| Local | The system running the Metasploit client |
| Remote | The environment associated with the Meterpreter session |

A command may operate on one context rather than the other.

### 5.3 Understanding Working Directories

The working directory identifies the current location used by file-system operations.

A change in one environment should not be assumed to change the working directory of the other environment.

### 5.4 Safe Laboratory Practice

For file-system exercises:

- Use an isolated virtual machine.
- Create a dedicated test directory.
- Use non-sensitive sample files.
- Avoid accessing personal or production data.
- Record the command output for learning purposes.

---

## 6. System Information Commands

System information commands provide context about the environment.

### 6.1 Important Commands

| Command | General Purpose |
|---|---|
| `sysinfo` | Displays system information |
| `getuid` | Displays session identity |
| `getpid` | Displays process identifier |
| `getlwd` | Displays local working directory |
| `lpwd` | Displays local working directory |

### 6.2 Why System Information Matters

System information helps analysts understand:

- Operating system compatibility.
- Architecture.
- Session context.
- Relevant environmental limitations.
- Differences between laboratory systems.

### 6.3 Example Documentation Record

```text
System Information Record
-------------------------
Operating System: To be documented
Architecture: To be documented
Computer Name: To be documented
Session Identity: To be documented
Process Identifier: To be documented
Assessment Date: To be documented
```

This record is a documentation template, not actual system output.

---

## 7. Process Information

Processes are running instances of programs.

Understanding process information is important when reviewing the environment associated with a Meterpreter session.

### 7.1 Process Concepts

A process generally has:

- Process identifier (PID).
- Process name.
- Execution context.
- Associated resources.
- Security permissions.

### 7.2 Process-Related Information

The `getpid` command provides the process identifier associated with the current Meterpreter component.

Other process-related functionality may depend on the platform and implementation.

### 7.3 Defensive Importance

Process telemetry is important to endpoint security.

Defensive monitoring may record:

- Process creation.
- Parent-child relationships.
- Executable paths.
- Process identities.
- Command-line metadata.
- Process termination.

Understanding these records helps security analysts investigate suspicious activity.

---

## 8. Network Information

Network information helps analysts understand the environment's connectivity.

Meterpreter functionality may expose network-related information depending on the implementation and available permissions.

### 8.1 Network Concepts

Important network concepts include:

| Concept | Description |
|---|---|
| IP Address | Identifies a network interface or endpoint |
| MAC Address | Hardware-level network interface identifier |
| Port | Identifies a communication endpoint |
| Protocol | Defines communication rules |
| Interface | Represents a network connection point |
| Route | Describes network path selection |
| DNS | Resolves domain names to network addresses |

### 8.2 Network Visibility

Network information can be useful when documenting:

- Network interface configuration.
- Addressing information.
- Communication context.
- Segmentation boundaries.
- Monitoring coverage.

### 8.3 Defensive Monitoring

Organizations can correlate endpoint and network information to understand suspicious communication.

Relevant telemetry may include:

- Firewall records.
- DNS logs.
- Network flow records.
- Endpoint connection events.
- Proxy logs.

---

## 9. Session Management Commands

Meterpreter sessions are managed through the Metasploit Framework.

Some session management commands belong to `msfconsole` rather than the Meterpreter prompt itself.

### 9.1 Backgrounding a Session

```text
background
```

Moves the current Meterpreter session into the background and returns control to the Metasploit console.

The session remains available for framework-level management when it is still active.

### 9.2 Session Listing

At the Metasploit console:

```text
sessions
```

Displays available sessions.

### 9.3 Session Information

Framework session information can help identify:

- Session identifier.
- Session type.
- Connection details.
- Session state.
- Relevant platform information.

### 9.4 Important Context Distinction

| Command Context | Example |
|---|---|
| Meterpreter prompt | `sysinfo` |
| Metasploit console | `sessions` |
| Operating system shell | `whoami` |

A command should be entered in the correct interface.

---

## 10. Meterpreter Commands vs. Operating System Commands

Meterpreter commands and operating system commands are different command interfaces.

### 10.1 Meterpreter Commands

These are interpreted by the Meterpreter command environment.

Examples:

```text
help
sysinfo
getuid
getpid
pwd
```

### 10.2 Operating System Commands

These belong to the operating system's command interpreter.

Examples:

| Operating System | Command Interpreter |
|---|---|
| Linux | Bash |
| macOS | Zsh |
| Windows | PowerShell |
| Windows | Command Prompt |

### 10.3 Comparison

| Feature | Meterpreter | OS Shell |
|---|---|---|
| Command interpreter | Meterpreter | Operating system shell |
| Command syntax | Meterpreter-specific | Shell-specific |
| Framework integration | Native Metasploit session | Depends on integration |
| Command availability | Implementation-dependent | Depends on installed tools |
| Extensions | Meterpreter extension system | Shell-specific mechanisms |

### 10.4 Common Mistake

A command that works in PowerShell or Bash should not automatically be expected to work at the Meterpreter prompt.

Always identify the current command environment before entering a command.

---

## 11. Platform-Specific Commands

Meterpreter supports different platform implementations.

Some commands are available only on particular operating systems.

### 11.1 Platform Differences

Platform-specific functionality can depend on:

- Operating system APIs.
- Available system services.
- Architecture.
- Permissions.
- Runtime capabilities.

### 11.2 Availability Comparison

| Factor | Possible Impact |
|---|---|
| Windows implementation | Windows-specific functionality |
| Linux implementation | Linux-specific functionality |
| macOS implementation | macOS-specific functionality |
| x86 implementation | 32-bit compatibility requirements |
| x64 implementation | 64-bit compatibility requirements |
| Extension availability | Additional command support |

### 11.3 Important Principle

A command documented for one platform may not exist on another.

Use the current session's help output as the primary reference for available commands.

---

## 12. Extension-Dependent Commands

Meterpreter extensions add functionality beyond the core command environment.

### 12.1 Extension Concept

An extension is a modular component that can provide additional commands and capabilities.

### 12.2 Why Extensions Matter

A command may be missing because:

- Its extension is not available.
- The implementation does not support it.
- The platform is incompatible.
- The framework version differs.
- Required dependencies are unavailable.

### 12.3 Command Discovery

When a documented command is missing:

1. Review `help`.
2. Identify the expected command category.
3. Check platform compatibility.
4. Review extension documentation.
5. Verify the installed framework version.
6. Record the result.

Do not assume that every command requires an extension; many core commands are available without additional components.

---

## 13. Common Command Errors

Command errors can provide useful diagnostic information.

### 13.1 Unknown Command

**Symptom:**

```text
Unknown command
```

**Possible explanations:**

- Typographical error.
- Incorrect command context.
- Unsupported command.
- Missing extension.

**Recommended review:**

Use:

```text
help
```

### 13.2 Invalid Arguments

**Symptom:**

The command rejects the supplied arguments.

**Possible explanations:**

- Incorrect syntax.
- Missing required argument.
- Unsupported argument.
- Incorrect value format.

**Recommended review:**

Use:

```text
help <command>
```

### 13.3 Unsupported Functionality

**Symptom:**

A documented command is unavailable.

**Possible explanations:**

- Platform mismatch.
- Architecture mismatch.
- Implementation limitations.
- Extension requirements.

**Recommended review:**

Inspect the current implementation and official documentation.

### 13.4 Unexpected Output

**Symptom:**

A command returns incomplete or unexpected information.

**Possible explanations:**

- Permission restrictions.
- Platform differences.
- Runtime limitations.
- Incomplete system information.
- Framework version differences.

**Recommended review:**

Record the environment and compare the result with the command documentation.

---

## 14. Practical Learning Exercise

This exercise focuses on safe command discovery and environment documentation.

Use only an authorized laboratory session.

### Exercise A: Command Discovery

At the Meterpreter prompt, review:

```text
help
```

Identify at least five commands and classify them by purpose.

| Command | Category | Description |
|---|---|---|
| `help` | Core | Command discovery |
| `sysinfo` | System information | System details |
| `getuid` | Identity | Session identity |
| `getpid` | Process information | Current process identifier |
| `pwd` | File system | Remote working directory |

### Exercise B: Command Context

Classify each command by its expected interface.

| Command | Expected Context |
|---|---|
| `sysinfo` | Meterpreter |
| `getuid` | Meterpreter |
| `sessions` | Metasploit console |
| `version` | Metasploit console |
| `help` | Depends on the current interface |

Explain why command context matters.

### Exercise C: Troubleshooting

Consider this hypothetical situation:

```text
A user enters a documented command.

Meterpreter returns:
Unknown command.
```

Answer:

1. What should be checked first?
2. Could the command belong to a different interface?
3. Could platform compatibility affect availability?
4. Could an extension requirement be relevant?
5. What information should be recorded?

### Exercise D: Environment Documentation

Create a record using the following template:

```text
Meterpreter Command Review
--------------------------
Framework Version:
Meterpreter Implementation:
Operating System:
Architecture:
Available Commands:
Missing Commands:
Relevant Extensions:
Observed Errors:
Assessment Notes:
```

---

## 15. Best Practices

Follow these principles when studying Meterpreter commands:

1. Begin with built-in help.
2. Understand the current command interface.
3. Classify commands by purpose.
4. Check command-specific documentation.
5. Verify platform compatibility.
6. Understand extension dependencies.
7. Distinguish local and remote context.
8. Record framework and implementation versions.
9. Use harmless informational commands for initial learning.
10. Use isolated and authorized laboratory systems.
11. Document errors and unexpected behavior.
12. Avoid assuming that every documented command is universally available.

---

## 16. Key Takeaways

- Meterpreter provides its own interactive command environment.
- The `help` command is the primary starting point for command discovery.
- Commands are organized into different functional categories.
- Core commands provide general session and environment information.
- File-system commands operate within specific local or remote contexts.
- Process and network information are important for environment analysis.
- Session management commands may belong to `msfconsole` rather than Meterpreter.
- Meterpreter commands are different from operating system shell commands.
- Command availability depends on platform, architecture, permissions, and extensions.
- Unknown-command errors can indicate context or compatibility problems.
- Safe command discovery should begin in an authorized laboratory.
- Documentation improves reproducibility and troubleshooting.

---

## 17. Knowledge Check

### Questions

**1. What is the primary purpose of the Meterpreter `help` command?**

A. Display available commands  
B. Change the operating system  
C. Configure a database  
D. Modify network routes  

**2. Which command displays general remote system information?**

A. `sysinfo`  
B. `sessions`  
C. `version`  
D. `search`  

**3. What does `getuid` display?**

A. The session identity  
B. The system architecture  
C. The network interface  
D. The framework version  

**4. Which command displays the current process identifier?**

A. `getpid`  
B. `getuid`  
C. `pwd`  
D. `help`  

**5. What does `background` generally do?**

A. Backgrounds the current session  
B. Deletes the session database  
C. Changes the remote operating system  
D. Disables network monitoring  

**6. Which command is normally used at the Metasploit console to list sessions?**

A. `sessions`  
B. `sysinfo`  
C. `getuid`  
D. `pwd`  

**7. Why might a documented Meterpreter command be unavailable?**

A. Platform incompatibility  
B. Missing extension  
C. Different implementation  
D. All of the above  

**8. What is the main difference between Meterpreter and an operating system shell?**

A. They use different command interfaces  
B. They are always identical  
C. Meterpreter is a database  
D. An operating system shell cannot interpret commands  

**9. What should be checked when a command returns Unknown command?**

A. Command spelling  
B. Current interface  
C. Command availability  
D. All of the above  

**10. What is the recommended starting point when learning unfamiliar Meterpreter commands?**

A. Built-in help and official documentation  
B. Random command execution  
C. Disabling system monitoring  
D. Changing framework files  

---

## 18. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | A |
| 2 | A |
| 3 | A |
| 4 | A |
| 5 | A |
| 6 | A |
| 7 | D |
| 8 | A |
| 9 | D |
| 10 | A |

---

## 19. References

- [Metasploit Documentation](https://docs.metasploit.com/)
- [Meterpreter Documentation](https://docs.metasploit.com/docs/using-metasploit/advanced/meterpreter/)
- [Metasploit Framework GitHub Repository](https://github.com/rapid7/metasploit-framework)
- [Metasploit Framework Documentation](https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html)
- [MITRE ATT&CK](https://attack.mitre.org/)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
