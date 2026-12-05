
# Lab 22 — Session Management

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Session Lifecycle • Session Identification • Session Monitoring
</p>

---

## 1. Lab Overview

Metasploit sessions represent active communication channels established between the Framework and a remote system during an authorized assessment.

Different session types provide different capabilities and interfaces. Understanding session management is essential for interpreting assessment state, monitoring active connections, and documenting session information.

This laboratory introduces the concepts and administrative commands used to inspect session information.

### In This Lab

You will learn how to:

- Understand Metasploit sessions.
- Identify common session types.
- Interpret session identifiers.
- List active sessions.
- Inspect detailed session information.
- Understand session lifecycle states.
- Distinguish sessions from background jobs.
- Document session information.
- Recognize session-management risks.

> **Safety boundary:** This laboratory uses session listings and documentation exercises. Do not create sessions, interact with remote systems, execute commands through sessions, or terminate sessions belonging to other activities.

---

## 2. Learning Objectives

By completing this laboratory, you will be able to:

- Explain what a Metasploit session represents.
- Identify common session types.
- Understand session identifiers.
- Use session-listing commands.
- Interpret session information.
- Distinguish active and inactive sessions.
- Understand session lifecycle concepts.
- Explain the difference between sessions and jobs.
- Prepare a session inventory.
- Follow safe session-management practices.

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
- Lab 05 — Configuring Modules.
- Lab 20 — Controlled Exploitation.
- Lab 21 — Exploit Troubleshooting.

### Important Concepts

You should understand:

- Metasploit modules.
- Exploit assessment workflows.
- Network connections.
- TCP/IP fundamentals.
- Basic operating system concepts.

---

## 4. What Is a Metasploit Session?

A session is a communication channel managed by Metasploit between the Framework and a remote endpoint.

Sessions can be created through different mechanisms and can provide different levels of functionality.

A session is not the same thing as an exploit module or a background job.

### Basic Session Concepts

| Term | Description |
|---|---|
| Session | An established communication channel managed by Metasploit |
| Session ID | Numeric identifier assigned to a session |
| Session Type | The interface or communication type |
| Session Host | Information identifying the remote endpoint |
| Connection | Information describing the communication path |
| Session State | Whether a session is currently active or inactive |
| Session Metadata | Additional information associated with a session |

### Example Session Listing

The following is fictional example output for documentation purposes:

```text
Active sessions
===============

  Id  Name  Type                     Information
  --  ----  ----                     -----------
  1         meterpreter x64/windows  LAB-CLIENT\student @ LAB-CLIENT
  2         shell linux              lab-user @ lab-server
```

This example illustrates how session information may be presented.

It does not represent a real connection.

---

## 5. Common Session Types

Metasploit supports several session types.

### Meterpreter Session

Meterpreter is an advanced Metasploit session interface.

It provides structured functionality through its own command environment.

Characteristics:

- Dedicated command interface.
- Platform-specific capabilities.
- Structured session communication.
- Support for different transport mechanisms.

Detailed Meterpreter concepts will be covered in Lab 23.

### Command Shell Session

A command shell session provides a command-line interface associated with the remote operating system.

Characteristics:

- Text-based interaction.
- Depends on the available operating system shell.
- Usually offers fewer framework-specific capabilities than Meterpreter.

### Other Session Types

Depending on the module and implementation, Metasploit can support additional session types and specialized communication interfaces.

Always inspect the session type rather than assuming every session is Meterpreter.

### Comparison

| Session Type | General Description |
|---|---|
| Meterpreter | Advanced Metasploit session interface |
| Shell | Remote command-line interface |
| Specialized sessions | Additional interfaces supported by specific modules |

---

## 6. Understanding Session IDs

Every session is associated with a numeric identifier.

For example:

```text
Id  Type
--  ----
1   meterpreter
2   shell
3   meterpreter
```

The identifier allows Metasploit to distinguish between multiple sessions.

### Important Characteristics

- Session IDs identify individual sessions.
- IDs are not operating system process IDs.
- IDs should not be assumed to remain permanent.
- A session's metadata may change during its lifecycle.
- A closed session is no longer an active communication channel.

### Session ID vs. Process ID

| Session ID | Process ID |
|---|---|
| Assigned by Metasploit | Assigned by the operating system |
| Identifies a Framework session | Identifies an operating system process |
| Used for session management | Used for process identification |
| Exists in Framework session context | Exists in operating system process context |

These identifiers serve different purposes.

---

## 7. Listing Active Sessions

The `sessions` command provides access to session-management functionality.

### Display Help

```text
sessions -h
```

This displays available session command options.

### List Active Sessions

```text
sessions -l
```

This lists active sessions.

### Verbose Session Listing

```text
sessions -v
```

Verbose mode displays additional session information.

### List Inactive Sessions

```text
sessions -d
```

This requests a listing of inactive sessions where supported by the current Framework version.

### Important Notes

- Listing sessions does not require interacting with the remote endpoint.
- Session information depends on the available metadata.
- An empty session list does not indicate a Framework installation problem.
- Commands and available options may vary between versions.

The official Metasploit documentation describes session-listing and filtering capabilities.

Reference: [Rapid7 — Managing Sessions](https://docs.metasploit.com/docs/using-metasploit/basics/managing-sessions.html)

---

## 8. Understanding Session Information

A session listing may contain several fields.

### Common Fields

| Field | Meaning |
|---|---|
| Id | Session identifier |
| Name | Optional session name |
| Type | Session interface type |
| Information | Available host or user information |
| Connection | Communication endpoint information |
| Via | Module associated with the session |
| Encrypted | Indicates whether the session transport is encrypted |
| UUID | Session-related unique identifier |
| CheckIn | Last reported session check-in information |

The exact fields depend on the Framework version and session type.

### Example

```text
Session ID: 1
Type: meterpreter windows
Info: LAB-CLIENT\student @ LAB-CLIENT
Tunnel: 192.0.2.10:4444 -> 192.0.2.20:50000
Via: example/module
```

This is fictional documentation output.

### Interpretation

- `Session ID` identifies the session within Metasploit.
- `Type` describes the session interface.
- `Info` contains available endpoint information.
- `Tunnel` describes the communication endpoints.
- `Via` identifies the associated module when available.

The IP addresses above belong to the documentation-only TEST-NET range.

---

## 9. Active and Inactive Sessions

Session state is important when reviewing an assessment.

### Active Session

An active session is currently registered as available within the Framework.

It may still be subject to communication interruptions or endpoint-side changes.

### Inactive Session

An inactive session is not currently considered active by the Framework.

Possible explanations include:

- Remote endpoint shutdown.
- Network interruption.
- Communication timeout.
- Session process termination.
- Transport failure.

### State Comparison

| State | General Meaning |
|---|---|
| Active | Session is registered as active |
| Inactive | Session is registered as inactive |
| Closed | Session has been terminated |
| Unknown | Available information is insufficient |

Do not confuse an inactive session with a confirmed security incident or a confirmed endpoint shutdown.

---

## 10. Session Lifecycle

A session can pass through several conceptual stages.

```text
Session Created
       |
       v
Session Registered
       |
       v
Session Active
       |
       v
Communication Monitoring
       |
       v
Session Inactive or Closed
```

### Lifecycle Stages

| Stage | Description |
|---|---|
| Creation | A session is established |
| Registration | Metasploit records the session |
| Active | The session is available |
| Monitoring | Session status is observed |
| Inactive | Communication is no longer active |
| Closure | The session is terminated |

This diagram represents a conceptual lifecycle. Actual behavior depends on the session implementation and Framework version.

### Why Lifecycle Awareness Matters

Understanding lifecycle states helps analysts:

- Maintain accurate assessment records.
- Distinguish active from stale information.
- Avoid confusing sessions with background jobs.
- Recognize unexpected communication loss.
- Document assessment timelines.

---

## 11. Session Management vs. Background Jobs

Sessions and jobs are different Framework concepts.

### Sessions

Sessions represent communication channels managed by Metasploit.

### Background Jobs

Jobs represent background tasks running within the Framework.

For example, a background scanner or handler may be represented as a job.

### Comparison

| Feature | Sessions | Jobs |
|---|---|---|
| Purpose | Manage communication channels | Manage background tasks |
| Identifier | Session ID | Job ID |
| Information | Session type and endpoint details | Task or module information |
| Inspection | `sessions -l` | `jobs -l` |
| Lifecycle | Session state | Job execution state |

### Inspection Commands

List sessions:

```text
sessions -l
```

List background jobs:

```text
jobs -l
```

These commands inspect different Framework resources.

---

## 12. Session Search and Filtering

Metasploit supports filtering session listings.

The official documentation describes session search fields such as:

- `session_id`
- `session_type`
- `last_checkin`

### Example Syntax

The following examples illustrate filtering syntax using fictional identifiers:

```text
sessions --search "session_id:1"
```

Filter by session type:

```text
sessions --search "session_type:meterpreter"
```

A verbose search can provide additional information:

```text
sessions --search "session_type:meterpreter" -v
```

### Important Notes

- Search results depend on currently available session information.
- Search filters are not vulnerability checks.
- A filtered listing does not establish whether a remote system is secure.
- Supported filtering fields should be verified against the installed Framework version.

Reference: [Rapid7 — Managing Sessions](https://docs.metasploit.com/docs/using-metasploit/basics/managing-sessions.html)

---

## 13. Session Naming and Inventory

In larger authorized assessments, session metadata can become difficult to interpret.

A documented naming convention can make session inventories easier to understand.

### Example Naming Convention

```text
LAB-ENVIRONMENT-HOST-TYPE
```

Fictional examples:

```text
LAB-WINDOWS-CLIENT-METERPRETER
LAB-LINUX-SERVER-SHELL
```

These are naming examples only.

### Inventory Table

| Session ID | Environment | Type | State | Notes |
|---|---|---|---|---|
| 1 | Windows Lab | Meterpreter | Active | Fictional example |
| 2 | Linux Lab | Shell | Inactive | Fictional example |
| 3 | Test Server | Meterpreter | Closed | Fictional example |

Never place passwords, tokens, private keys, or other secrets in session names or ordinary inventory files.

---

## 14. Practical Exercise — Session Inventory Analysis

### Objective

Analyze fictional session information and prepare a session inventory.

No real session creation or interaction is required.

### Scenario

An assessment report contains the following fictional information:

```text
Id  Type                     Information
--  ----                     -----------
1   meterpreter x64/windows  LAB-WIN01\student @ LAB-WIN01
2   shell linux              lab-user @ LAB-LINUX01
3   meterpreter x86/windows  LAB-WIN02\student @ LAB-WIN02
```

### Tasks

#### Task 1 — Identify Session Types

- Count the Meterpreter sessions.
- Identify the shell session.
- Explain the difference between the interfaces.

#### Task 2 — Interpret Identifiers

- Identify each session ID.
- Explain why a session ID is not a process ID.
- Describe how session IDs are used in Framework management.

#### Task 3 — Build an Inventory

Create a table containing:

- Session ID.
- Operating system.
- Session type.
- Available information.
- Assessment notes.

#### Task 4 — Analyze Session State

Assume session 2 is later reported as inactive.

Explain:

- What inactive means.
- Possible reasons for the state.
- Why the state alone does not prove the remote host is offline.

#### Task 5 — Compare Framework Resources

Explain the difference between:

- `sessions -l`
- `jobs -l`

### Expected Deliverable

A session inventory containing the observations and explanations from all five tasks.

---

## 15. Common Session Management Mistakes

| Mistake | Why It Is Incorrect |
|---|---|
| Confusing session IDs with process IDs | They identify different resources |
| Assuming every session is Meterpreter | Multiple session types exist |
| Treating inactive as closed | These states are not interchangeable |
| Confusing jobs with sessions | They represent different Framework resources |
| Ignoring session metadata | Important assessment context may be lost |
| Assuming session information is permanent | Session state can change |
| Sharing session identifiers publicly | Can expose assessment information |
| Interacting with an unknown session | May exceed the approved scope |

---

## 16. Knowledge Check

### Questions

1. What is a Metasploit session?
2. What is the purpose of a session ID?
3. How does a Meterpreter session differ from a shell session?
4. Which command lists active sessions?
5. What does verbose session listing provide?
6. What is the difference between active and inactive sessions?
7. Why is an inactive session not proof that a host is offline?
8. What is the difference between a session and a background job?
9. What kind of information may appear in session metadata?
10. Why should session inventories avoid storing secrets?

### Practical Challenge

Using the fictional scenario in Section 14:

- Build a complete session inventory.
- Classify the session types.
- Explain the session lifecycle.
- Describe the difference between sessions and jobs.
- Write a short assessment conclusion.

**Success Criteria:** Your analysis must distinguish documented observations from assumptions.

---

## 17. Security and Authorization

Session information can contain sensitive assessment details.

Follow these rules:

1. Use only explicitly authorized laboratory environments.
2. Do not create sessions as part of this exercise.
3. Do not interact with remote sessions.
4. Do not execute commands through a session.
5. Do not terminate sessions belonging to other activities.
6. Do not disclose session metadata publicly.
7. Protect assessment records.
8. Avoid storing authentication secrets in reports.
9. Follow the Rules of Engagement.
10. Document unexpected session states.

---

## 18. Official References

- [Rapid7 — Managing Sessions](https://docs.metasploit.com/docs/using-metasploit/basics/managing-sessions.html)
- [Rapid7 — Metasploit Framework Documentation](https://docs.metasploit.com/)
- [Rapid7 — Metasploit Framework Repository](https://github.com/rapid7/metasploit-framework)
- [Metasploit Core Command Dispatcher API](https://docs.metasploit.com/api/Msf/Ui/Console/CommandDispatcher/Core.html)
- [Metasploit Session Command Dispatcher API](https://docs.metasploit.com/api/Msf/Ui/Console/CommandDispatcher/Session.html)

---

## 19. Completion Checklist

- [ ] Understand Metasploit sessions.
- [ ] Identify common session types.
- [ ] Understand session identifiers.
- [ ] List active sessions conceptually.
- [ ] Understand verbose session information.
- [ ] Distinguish active and inactive states.
- [ ] Understand the session lifecycle.
- [ ] Distinguish sessions from jobs.
- [ ] Understand session filtering.
- [ ] Complete the session inventory exercise.
- [ ] Complete the knowledge check.
- [ ] Follow all authorization requirements.

---

## Next Lab

**Lab 23 — Meterpreter Basics**

Topics:

- Meterpreter architecture.
- Meterpreter command interface.
- Help and command discovery.
- Core command categories.
- Understanding Meterpreter output.
- Safe laboratory documentation.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
