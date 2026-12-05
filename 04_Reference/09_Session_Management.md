
# Session Management Reference

> A practical reference for understanding, inspecting, interacting with, and safely managing Metasploit sessions.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Understanding Sessions](#2-understanding-sessions)
3. [Session Types](#3-session-types)
4. [Session Lifecycle](#4-session-lifecycle)
5. [Listing Sessions](#5-listing-sessions)
6. [Inspecting Session Information](#6-inspecting-session-information)
7. [Interacting with Sessions](#7-interacting-with-sessions)
8. [Backgrounding Sessions](#8-backgrounding-sessions)
9. [Closing Sessions](#9-closing-sessions)
10. [Session Search and Filtering](#10-session-search-and-filtering)
11. [Session and Job Differences](#11-session-and-job-differences)
12. [Session Troubleshooting](#12-session-troubleshooting)
13. [Session Security and Documentation](#13-session-security-and-documentation)
14. [Quick Reference](#14-quick-reference)
15. [Knowledge Check](#15-knowledge-check)
16. [Official References](#16-official-references)

---

## 1. Introduction

A **session** is an active communication context established between Metasploit Framework and a remote system or service.

Sessions are commonly created when a module establishes a connection that can be managed interactively.

Metasploit provides commands for:

- Listing active sessions.
- Inspecting session information.
- Interacting with a session.
- Switching between sessions.
- Returning a session to the background.
- Terminating sessions.
- Searching and filtering sessions.

### Why Session Management Matters

A well-managed session workflow helps operators:

- Maintain visibility over laboratory activity.
- Identify which systems have active connections.
- Avoid confusing one session with another.
- Close unnecessary connections.
- Document test results accurately.
- Maintain a controlled testing environment.

**Important:** Session management should only be performed within an authorized testing scope.

---

## 2. Understanding Sessions

A session represents an established interaction managed by the Framework.

A session may provide a command interface, a Meterpreter interface, or another supported interaction type.

### Basic Session Architecture

```text id="n7q8mx"
              Metasploit Framework
                       |
                       v
                Active Handler
                       |
                       v
              Established Connection
                       |
                       v
                 Registered Session
                       |
              +--------+--------+
              |                 |
              v                 v
         Interactive        Background
           Session           Session
```

### Session Properties

A session can contain information such as:

| Property | Description |
|---|---|
| Session ID | Unique identifier within the current Framework session registry |
| Type | Session type, such as Meterpreter or shell |
| Information | Available information about the remote context |
| Connection | Connection endpoints |
| Via | Module or payload associated with the session |
| UUID | Session identifier used internally by Framework components |
| Platform | Associated operating system |
| Architecture | Associated CPU architecture |
| Last check-in | Most recent recorded communication, where supported |

The available information depends on the session type and Framework version.

### Session IDs

Metasploit assigns session IDs to distinguish active sessions.

For example:

```text id="g3c7mn"
Active sessions
===============

Id  Name  Type                     Information
--  ----  ----                     -----------
1         meterpreter x64/windows  LAB-WIN01
2         shell linux              LAB-LINUX01
```

This is illustrative output.

A session ID is not necessarily permanent. It identifies a session in the current Framework runtime.

---

## 3. Session Types

Metasploit supports multiple session types.

### Common Session Types

| Session Type | Description |
|---|---|
| Meterpreter | Advanced interactive session interface |
| Shell | Basic command-shell session |
| SSH | Session established through SSH-related modules |
| WinRM | Windows Remote Management session |
| Other specialized sessions | Additional session implementations supported by Framework |

### Meterpreter

Meterpreter is an advanced session interface with commands and extensions beyond a basic operating-system shell.

Common characteristics include:

- Dedicated command interface.
- System information commands.
- Filesystem-related commands.
- Session management commands.
- Extension support.
- Platform-specific functionality.

Related reference:

[06_Meterpreter_Commands.md](06_Meterpreter_Commands.md)

### Shell Session

A shell session provides a command interface associated with the remote operating system.

Its available commands depend on the underlying shell and environment.

A shell session does not automatically provide all Meterpreter features.

### Session Type Comparison

| Feature | Meterpreter | Basic Shell |
|---|---|---|
| Dedicated command interface | Yes | Depends on shell |
| Framework-specific commands | Extensive | Limited |
| Extension architecture | Supported | Not equivalent |
| Operating-system commands | Depends on platform | Depends on shell |
| Session management | Supported | Supported |
| Command availability | Session implementation-dependent | Shell-dependent |

### Important Distinction

The session type determines which commands are available.

A command supported by Meterpreter may not work in a basic shell session.

---

## 4. Session Lifecycle

A session follows a general lifecycle.

```text id="k4p8va"
Module Execution
       |
       v
Connection Established
       |
       v
Session Registered
       |
       v
Session Becomes Available
       |
       +----------------------+
       |                      |
       v                      v
Interactive              Background
       |                      |
       v                      v
Session Work             Session Preserved
       |                      |
       +----------+-----------+
                  |
                  v
            Session Closed
```

### Lifecycle Stages

| Stage | Description |
|---|---|
| Creation | A module establishes a supported interaction |
| Registration | Framework registers the session |
| Availability | Session appears in the session registry |
| Interaction | Operator enters the session interface |
| Backgrounding | Interaction ends while the session remains active |
| Termination | Session is closed and removed from active management |

### Important Principle

Backgrounding and terminating a session are different operations.

Backgrounding does not mean that the session has been closed.

---

## 5. Listing Sessions

The `sessions` command is the primary interface for inspecting and managing active sessions.

### List Sessions

```text id="4v6kds"
sessions
```

### Explicit List Option

```text id="6mv9qx"
sessions -l
```

### Verbose Session List

```text id="c8y4hw"
sessions -v
```

The verbose option provides additional session information.

### List Inactive Sessions

```text id="w7m2az"
sessions -d
```

This displays inactive sessions where supported by the installed Framework version.

### Example Output

```text id="x4r6tp"
Active sessions
===============

Id  Name  Type                     Information
--  ----  ----                     -----------
1         meterpreter x64/windows  LAB-WIN01
2         shell linux              LAB-LINUX01
3         meterpreter x86/windows  LAB-WIN02
```

### When to Use Each Command

| Command | Purpose |
|---|---|
| `sessions` | Display session information or help, depending on context |
| `sessions -l` | List active sessions |
| `sessions -v` | List sessions with additional information |
| `sessions -d` | List inactive sessions |

---

## 6. Inspecting Session Information

Session information helps identify the context of an established connection.

### Verbose Listing

```text id="w9a7cu"
sessions -v
```

### Information Worth Reviewing

| Field | Why It Matters |
|---|---|
| Session ID | Identifies the session |
| Type | Determines available commands |
| Platform | Identifies operating-system context |
| Architecture | Helps identify compatibility |
| Connection | Shows communication endpoints |
| Via | Identifies the associated module |
| UUID | Helps correlate Framework records |
| Information | Provides available session details |

### Session Identification Checklist

Before interacting with a session:

- [ ] Confirm the session ID.
- [ ] Verify the session type.
- [ ] Review the available host information.
- [ ] Confirm the expected laboratory target.
- [ ] Check whether the session is active.
- [ ] Confirm that the session belongs to the current authorized exercise.

### Avoid Assumptions

Do not identify a session only by its ID.

Review the available information before performing session-management operations.

---

## 7. Interacting with Sessions

Metasploit allows operators to interact with a registered session.

### General Syntax

```text id="g9w3df"
sessions -i <SESSION_ID>
```

### Example

```text id="r7t5ym"
sessions -i 1
```

This enters session 1 if it exists and is available.

### Session Interaction

The command prompt changes according to the session type.

Examples:

```text id="x2z9nv"
meterpreter >
```

```text id="h8k5rp"
$
```

The exact prompt depends on the session implementation.

### Switching Sessions

To switch to another session, use its session ID:

```text id="p3q8km"
sessions -i 2
```

The Framework changes the active interaction context.

### Important Notes

- Confirm the session ID before interacting.
- Commands differ between session types.
- A disconnected session cannot be interacted with.
- Session availability can change during operation.
- Session-specific help should be consulted when command behavior is unclear.

---

## 8. Backgrounding Sessions

Backgrounding stops the current interactive session and returns to the parent Metasploit console.

It does not necessarily terminate the session.

### Background Command

Inside a supported session:

```text id="m2k7az"
background
```

The following alias is also available:

```text id="n4v6cy"
bg
```

### Result

The operator returns to the parent console.

The session remains available for later interaction if it is still active.

### Backgrounding vs. Closing

| Operation | Effect |
|---|---|
| Background | Leaves the session active but stops interacting with it |
| Exit | Terminates the current session |
| Quit | Alias for session termination in supported session contexts |

### Example Lifecycle

```text id="z7q3wm"
meterpreter >
       |
       | background
       v
msf >
       |
       | sessions -l
       v
Session remains listed
```

### When Backgrounding Is Useful

- Switching between multiple laboratory sessions.
- Returning to the Framework console.
- Reviewing another session.
- Managing session inventory.
- Continuing a controlled exercise without closing the connection.

---

## 9. Closing Sessions

A session can be terminated when it is no longer needed.

### Close the Current Session

Inside a supported session:

```text id="c4j8mv"
exit
```

The `quit` command is also available in supported session contexts.

### Close a Session by ID

From the parent Metasploit console:

```text id="w6k3np"
sessions -k <SESSION_ID>
```

### Close All Sessions

```text id="x9m5rq"
sessions -K
```

**Warning:** This terminates all active sessions managed by the current Framework instance. Review the session list before using it.

### Close Multiple Sessions

The `sessions` command supports session IDs and ranges in supported command forms.

Always inspect the installed version's help before using bulk session-management options.

### Verify Closure

After closing a session:

```text id="j5c8mv"
sessions -l
```

Confirm that the intended session is no longer listed as active.

### Session Cleanup Checklist

- [ ] Identify the intended session.
- [ ] Confirm the session belongs to the authorized test.
- [ ] Close only the intended session.
- [ ] Verify that it is no longer active.
- [ ] Record the cleanup result.

---

## 10. Session Search and Filtering

When many sessions exist, filtering can make session management easier.

Metasploit supports session searches using the `--search` option.

### General Structure

```text id="u8d2ka"
sessions --search "<SEARCH_FILTER>"
```

### Supported Search Keywords

Current official documentation describes these search keywords:

| Keyword | Description |
|---|---|
| `session_id` | Filters by session identifier |
| `session_type` | Filters by session type |
| `last_checkin` | Filters by last recorded check-in time |

### Example: Search by Session ID

```text id="v6m9zp"
sessions --search "session_id:1"
```

### Example: Search by Session Type

```text id="f3k7mw"
sessions --search "session_type:meterpreter"
```

### Example: Verbose Search

```text id="b8r4nx"
sessions --search "session_type:meterpreter" -v
```

### Search by Last Check-In

The `last_checkin` filter supports comparison operators and time values.

The documented comparison forms include:

- `greater_than`
- `less_than`

Time values can use:

| Unit | Meaning |
|---|---|
| `d` | Days |
| `h` | Hours |
| `m` | Minutes |
| `s` | Seconds |

Example time expressions:

- `5m`
- `10d`
- `1d5m`
- `5m2s`

### Important Notes

- Search keywords are version-dependent.
- Filter syntax must follow the documented format.
- An empty search result does not necessarily mean that the Framework has no historical session records.
- Search results describe the current session inventory.

---

## 11. Session and Job Differences

Sessions and jobs are related but represent different Framework concepts.

### Sessions

A session represents an established interaction managed by Metasploit.

Examples include:

- Meterpreter sessions.
- Command-shell sessions.
- Other supported session types.

### Jobs

A job represents a background task managed by the Framework.

Examples include:

- Background handlers.
- Long-running module tasks.
- Other background Framework operations.

### Comparison

| Property | Session | Job |
|---|---|---|
| Main purpose | Manage an established interaction | Manage background Framework work |
| Identifier | Session ID | Job ID |
| Listing command | `sessions -l` | `jobs -l` |
| Interaction | `sessions -i ID` | Job-specific management |
| Termination | `sessions -k ID` | `jobs -k ID` |
| Example | Meterpreter connection | Background handler |

### Inspect Jobs

```text id="q8m4vn"
jobs -l
```

### Inspect Sessions

```text id="j6r2wp"
sessions -l
```

### Important Principle

Closing a job and closing a session are not interchangeable operations.

A background handler may continue running even when no session is currently connected.

Related reference:

[01_Msfconsole_Commands.md](01_Msfconsole_Commands.md)

---

## 12. Session Troubleshooting

Session problems can occur during creation, interaction, backgrounding, or termination.

### Common Problems

| Problem | Possible Explanation | Investigation |
|---|---|---|
| No session appears | No session was established | Review module output and authorized lab connectivity |
| Session closes unexpectedly | Remote process or connection ended | Inspect Framework output and environment logs |
| Cannot interact with session | Invalid ID or inactive session | Recheck `sessions -l` |
| Wrong session type | Different module or payload created the session | Inspect session information |
| Command unavailable | Command is unsupported by that session type | Consult session-specific help |
| Session appears inactive | Communication has stopped or timed out | Review check-in information |
| Session cannot be closed | Session state changed or ID is invalid | Refresh the session list |
| Background command fails | Session implementation handles interaction differently | Consult session-specific documentation |
| Session list is confusing | Multiple sessions have similar information | Use verbose output and search filters |

### Troubleshooting Workflow

```text id="b5k2mv"
Identify the Problem
        |
        v
List Current Sessions
        |
        v
Inspect Session Details
        |
        v
Confirm Session Type
        |
        v
Review Framework Output
        |
        v
Check Laboratory Connectivity
        |
        v
Document the Result
```

### Useful Diagnostic Commands

```text id="k3m8wp"
sessions -l
```

```text id="p9v4cx"
sessions -v
```

```text id="n6w2az"
sessions -h
```

```text id="c5j7mq"
jobs -l
```

---

## 13. Session Security and Documentation

Session management is an important part of responsible security testing.

### Operational Safety

- Use sessions only in authorized environments.
- Maintain an inventory of active sessions.
- Do not leave unnecessary sessions open.
- Avoid bulk termination without reviewing the session list.
- Do not expose session identifiers or sensitive session information publicly.
- Keep laboratory and production environments separate.
- Document unexpected connections or session behavior.
- Close test sessions when the exercise is complete.

### Suggested Session Log

| Field | Description |
|---|---|
| Session ID | Framework session identifier |
| Session Type | Meterpreter, shell, or other type |
| Laboratory Target | Authorized test-system identifier |
| Creation Time | When the session was established |
| Module | Associated Framework module |
| Status | Active, backgrounded, inactive, or closed |
| Cleanup Time | When the session was terminated |
| Notes | Relevant observations |

### Example Record

| Field | Example |
|---|---|
| Session ID | 1 |
| Session Type | Meterpreter |
| Laboratory Target | LAB-WIN01 |
| Creation Time | 10:15 |
| Module | Authorized lab module |
| Status | Closed |
| Cleanup Time | 10:42 |
| Notes | Session closed after validation |

### End-of-Exercise Checklist

- [ ] Review all active sessions.
- [ ] Identify sessions associated with the exercise.
- [ ] Close unnecessary sessions.
- [ ] Verify session cleanup.
- [ ] Review remaining background jobs.
- [ ] Record relevant observations.
- [ ] Preserve only authorized test evidence.
- [ ] Confirm that no unintended laboratory process remains active.

---

## 14. Quick Reference

### Listing

| Command | Purpose |
|---|---|
| `sessions -l` | List active sessions |
| `sessions -v` | List sessions with additional details |
| `sessions -d` | List inactive sessions |
| `sessions -h` | Display session command help |

### Interaction

| Command | Purpose |
|---|---|
| `sessions -i ID` | Interact with a session |
| `background` | Background the current session |
| `bg` | Alias for background |

### Termination

| Command | Purpose |
|---|---|
| `exit` | Terminate current session |
| `quit` | Terminate current session |
| `sessions -k ID` | Terminate a selected session |
| `sessions -K` | Terminate all sessions |

### Search

| Command | Purpose |
|---|---|
| `sessions --search "session_id:1"` | Search by session ID |
| `sessions --search "session_type:meterpreter"` | Search by session type |
| `sessions --search "session_type:meterpreter" -v` | Display matching sessions in verbose mode |

### Related Job Commands

| Command | Purpose |
|---|---|
| `jobs -l` | List jobs |
| `jobs -i ID` | Inspect a job |
| `jobs -k ID` | Terminate a job |

### Core Concepts

| Concept | Meaning |
|---|---|
| Session | Established interaction |
| Session ID | Identifier for a registered session |
| Meterpreter | Advanced session interface |
| Shell | Basic command-shell interface |
| Background | Stop interacting without necessarily closing the session |
| Exit | Terminate the current session |
| Job | Background Framework task |
| Check-in | Recorded session communication activity |

---

## 15. Knowledge Check

### Questions

**1. What is a Metasploit session?**

A. A database table  
B. An established interaction managed by Framework  
C. A module category  
D. A payload encoder  

**2. Which command lists active sessions?**

A. `jobs -l`  
B. `sessions -l`  
C. `show options`  
D. `search sessions`  

**3. Which command interacts with session ID 2?**

A. `sessions -i 2`  
B. `sessions -k 2`  
C. `jobs -i 2`  
D. `set SESSION 2`  

**4. What does `background` do?**

A. Deletes the session  
B. Stops interacting and returns to the parent console  
C. Shuts down Metasploit  
D. Deletes the session log  

**5. Which command terminates the current session?**

A. `background`  
B. `sessions -l`  
C. `exit`  
D. `show options`  

**6. What is the main difference between a session and a job?**

A. They are identical  
B. A session is an established interaction; a job is a background Framework task  
C. Jobs are only used by Meterpreter  
D. Sessions cannot be managed  

**7. Which option displays verbose session information?**

A. `sessions -v`  
B. `sessions -k`  
C. `jobs -K`  
D. `show advanced`  

**8. Does backgrounding necessarily terminate a session?**

A. Yes  
B. No  

**9. Which command searches sessions by type?**

A. `sessions --search "session_type:meterpreter"`  
B. `jobs --search meterpreter`  
C. `show sessions meterpreter`  
D. `search --type meterpreter`  

**10. Why should session cleanup be verified?**

A. To confirm that unnecessary sessions are no longer active  
B. To change the payload format  
C. To modify the target architecture  
D. To create a new module  

### Answer Key

| Question | Answer |
|---|---|
| 1 | B |
| 2 | B |
| 3 | A |
| 4 | B |
| 5 | C |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | A |
| 10 | A |

---

## 16. Official References

- [Rapid7 — Managing Sessions](https://docs.metasploit.com/docs/using-metasploit/basics/managing-sessions.html)
- [Metasploit Session Command Dispatcher API](https://docs.metasploit.com/api/Msf/Ui/Console/CommandDispatcher/Session.html)
- [Metasploit Core Command Dispatcher API](https://docs.metasploit.com/api/Msf/Ui/Console/CommandDispatcher/Core.html)
- [Rapid7 — Managing Meterpreter and Shell Sessions](https://docs.metasploit.com/docs/using-metasploit/basics/managing-sessions.html)
- [Rapid7 — Metasploit Database Support](https://docs.metasploit.com/docs/using-metasploit/intermediate/metasploit-database-support.html)
- [Metasploit Framework — Official GitHub Repository](https://github.com/rapid7/metasploit-framework)

**Documentation note:** Session commands and supported filters can change between Framework versions. Use `sessions -h` and the official documentation for version-specific behavior.

---

## Related Academy References

| Reference | Relationship |
|---|---|
| [01 - Msfconsole Commands](01_Msfconsole_Commands.md) | General console commands |
| [04 - Exploit Modules](04_Exploit_Modules.md) | Session creation context |
| [05 - Payload Types](05_Payload_Types.md) | Payload and session relationship |
| [06 - Meterpreter Commands](06_Meterpreter_Commands.md) | Meterpreter session interface |
| [07 - MSFVenom Reference](07_MSFVenom_Reference.md) | Payload generation concepts |
| [08 - Msfconsole Options](08_Msfconsole_Options.md) | Module and payload configuration |
| [10 - Database Commands](10_Database_Commands.md) | Session-related Framework records |
| [14 - Common Troubleshooting](14_Common_Troubleshooting.md) | Troubleshooting workflows |
| [15 - Metasploit Workflow](15_Metasploit_Workflow.md) | End-to-end methodology |

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
