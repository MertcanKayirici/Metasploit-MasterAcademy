
# Lab 26 — Session Interaction

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Session Control • Interaction • Lifecycle Management
</p>

---

## 1. Lab Overview

Metasploit sessions provide an interactive interface between the Framework and an established session endpoint.

When multiple sessions exist, analysts need to understand how to identify, select, switch between, and manage them.

Meterpreter supports interactive session management through commands available in its console.

This laboratory introduces session interaction concepts, session context, backgrounding, switching, and lifecycle considerations.

> **Safety boundary:** This laboratory focuses on session management concepts, command recognition, and fictional examples. It does not require establishing sessions, executing commands on remote endpoints, or interacting with systems outside an authorized laboratory.

---

## 2. Learning Objectives

By completing this laboratory, you will be able to:

- Explain session interaction.
- Understand the difference between an active and backgrounded session.
- Identify sessions using their session IDs.
- Understand the purpose of `sessions -i`.
- Recognize the `background` command.
- Distinguish backgrounding from terminating a session.
- Understand session lifecycle states.
- Recognize common session management problems.
- Document session activity responsibly.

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
- Lab 25 — File System Operations.

### Required Concepts

You should understand:

- Session IDs.
- Meterpreter sessions.
- Shell sessions.
- Active and inactive sessions.
- The Metasploit console.
- Basic session lifecycle concepts.

---

## 4. What Is Session Interaction?

Session interaction is the process of entering an established session's interactive interface.

Metasploit can maintain multiple sessions simultaneously.

Each session has an identifier that allows the operator to distinguish it from other sessions.

### Example Session Inventory

The following output is fictional:

```text
Active sessions
===============

Id  Name  Type                     Information
--  ----  ----                     -----------
1         meterpreter x64/windows  LAB-PC01\student
2         meterpreter x64/linux    lab-linux01
3         shell linux              lab-server01
```

### Understanding the Output

| Field | Meaning |
|---|---|
| Id | Unique session identifier within the current Framework instance |
| Name | Optional session name |
| Type | Session implementation or type |
| Information | Available endpoint or session information |

### Important

A session ID identifies a session in the current Metasploit context.

It should not be treated as a permanent identifier across different Framework instances or session lifecycles.

---

## 5. Session Context

A session context is the interactive environment associated with a selected session.

Different session types provide different interfaces and capabilities.

### Common Session Types

| Session Type | General Description |
|---|---|
| Meterpreter | Advanced Metasploit session interface |
| Shell | Command-line shell session |
| Other session types | Specialized session implementations |

### Meterpreter Context

A Meterpreter session typically displays a prompt similar to:

```text
meterpreter >
```

### Shell Context

A shell session may display a prompt resembling:

```text
$
```

or:

```text
C:\>
```

The exact prompt depends on the operating system and shell configuration.

### Why Context Matters

The same command name can have different meanings depending on the current interface.

For example:

| Context | Command Interface |
|---|---|
| `msfconsole` | Metasploit Framework commands |
| Meterpreter | Meterpreter commands |
| System shell | Operating system commands |

Always identify the current prompt before interpreting a command.

---

## 6. Identifying Available Sessions

The `sessions` command is used to manage and inspect sessions.

### Common Options

| Command | General Purpose |
|---|---|
| `sessions -h` | Displays session command help |
| `sessions -l` | Lists active sessions |
| `sessions -v` | Displays verbose session information |
| `sessions -d` | Lists inactive sessions |
| `sessions -i <ID>` | Selects a session for interaction |
| `sessions -k <ID>` | Terminates a specified session |
| `sessions -K` | Terminates all sessions |

> Session termination commands are documented for recognition only. Do not execute them against real assessment sessions without explicit authorization and an approved operational plan.

### Example

```text
msfconsole > sessions -l
```

Fictional output:

```text
Active sessions
===============

Id  Type                     Information
--  ----                     -----------
1   meterpreter x64/windows  LAB-PC01\student
2   meterpreter x64/linux    lab-linux01
```

### Interpretation

The output indicates that two active sessions are listed.

It does not establish that either endpoint is authorized for further interaction.

Authorization must be verified independently.

---

## 7. Selecting a Session

Metasploit provides a session selection mechanism.

The general syntax is:

```text
sessions -i <session_id>
```

### Conceptual Example

```text
sessions -i 1
```

This identifies session 1 as the intended interactive session.

A typical interaction message may resemble:

```text
[*] Starting interaction with 1...
meterpreter >
```

The example is illustrative and does not represent a real session.

### Important Considerations

- Verify the session ID before selecting it.
- Review session metadata first.
- Confirm that the endpoint is within the approved scope.
- Identify the session type.
- Record the selected session in the assessment log.

### Session Selection Checklist

- [ ] Session ID verified.
- [ ] Session type identified.
- [ ] Endpoint identified.
- [ ] Authorization confirmed.
- [ ] Scope reviewed.
- [ ] Activity documented.

---

## 8. Backgrounding a Session

Backgrounding stops the current interactive session and returns the operator to the parent Metasploit console.

It does not mean that the session has necessarily been terminated.

### Background Command

The Meterpreter command is:

```text
background
```

An alias is also available:

```text
bg
```

### Conceptual Workflow

```text
msfconsole
    |
    v
Interactive Session
    |
    v
Background Session
    |
    v
Return to msfconsole
```

### Fictional Example

```text
meterpreter > background
[*] Backgrounding session 1...
msfconsole >
```

### Backgrounding vs Terminating

These operations have different meanings.

| Operation | Result |
|---|---|
| Background | Stops interactive control and returns to the parent console |
| Terminate | Ends the session |
| Disconnect | Describes loss or closure of the session connection |
| Reconnect | Establishes a new or resumed connection, depending on implementation |

### Important

Backgrounding is a session interaction change, not a guarantee that the underlying endpoint connection will remain available indefinitely.

---

## 9. Switching Between Sessions

An operator may need to move between multiple established sessions.

Metasploit provides session selection mechanisms for this purpose.

### Conceptual Example

Fictional session inventory:

```text
Id  Type
--  -----------------------
1   meterpreter x64/windows
2   meterpreter x64/linux
3   shell linux
```

The intended selection can be represented as:

```text
sessions -i 2
```

This selects the session identified by ID 2.

### Switching Concepts

| Concept | Explanation |
|---|---|
| Current session | Session currently being interacted with |
| Target session ID | Identifier of the session to select |
| Backgrounding | Returns to the parent console |
| Session switching | Changes the interactive session context |
| Session termination | Ends a session |

### Common Mistake

Confusing session switching with session creation.

Selecting an existing session does not create a new session.

---

## 10. Session Lifecycle

A session has a lifecycle that may include several states.

### Simplified Lifecycle

```text
Session Established
        |
        v
Session Available
        |
        v
Interactive Session
        |
        +------------------+
        |                  |
        v                  v
   Backgrounded         Terminated
        |
        v
Available for
Further Management
```

This is a conceptual model. Actual session behavior depends on the session implementation and connection state.

### Lifecycle Concepts

| State | Description |
|---|---|
| Established | A session has been created |
| Active | The session is available |
| Interactive | The operator is interacting with the session |
| Backgrounded | The session is no longer in the foreground |
| Inactive | The session is not currently active according to Framework reporting |
| Terminated | The session has ended |

### Why Lifecycle Management Matters

Poor session management can result in:

- Confusion between session IDs.
- Incorrect endpoint identification.
- Unexpected session termination.
- Incomplete assessment records.
- Unnecessary resource consumption.
- Misinterpretation of session status.

---

## 11. Session Interaction and Operational Safety

Session interaction may expose an operator to a remote environment.

The presence of an interactive prompt does not automatically authorize every available operation.

### Safe Operational Principles

1. Confirm the endpoint identity.
2. Verify authorization.
3. Review the assessment scope.
4. Use the minimum interaction necessary.
5. Avoid unrelated endpoint operations.
6. Avoid accessing private data.
7. Avoid file transfers.
8. Avoid configuration changes.
9. Document session transitions.
10. Terminate or close sessions according to the approved assessment procedure.

### Scope Verification

Before any interaction, confirm:

| Item | Verification |
|---|---|
| Endpoint | Is the endpoint identified? |
| Authorization | Is interaction explicitly permitted? |
| Scope | Is the endpoint included in the assessment? |
| Session type | Is the session type understood? |
| Purpose | Is the intended activity documented? |
| Restrictions | Are prohibited actions understood? |

---

## 12. Common Session Interaction Problems

| Problem | Possible Explanation | Recommended Review |
|---|---|---|
| Session ID not found | Session may have closed or the ID may be incorrect | Review the current session list |
| Session is inactive | Session may no longer be available | Review session status |
| Unexpected prompt | Different session or command context | Identify the current prompt |
| Session interaction fails | Connection or session issue | Review Framework output |
| Session closes unexpectedly | Endpoint or transport interruption | Review session lifecycle records |
| Multiple sessions are confusing | Session inventory is incomplete | Document IDs and endpoint metadata |
| Session type is misunderstood | Different session implementations | Review session type information |

### Troubleshooting Principles

- Do not assume an inactive session is recoverable.
- Do not repeatedly attempt interaction without understanding the failure.
- Do not confuse a backgrounded session with a terminated session.
- Preserve relevant error messages.
- Record timestamps.
- Verify the current Framework context.

---

## 13. Practical Exercise — Session Inventory Analysis

### Objective

Analyze a fictional session inventory and prepare a session management report.

No remote session is required.

### Scenario

An assessment team provides the following fictional inventory:

```text
Active sessions
===============

Id  Name  Type                     Information
--  ----  ----                     -----------
1         meterpreter x64/windows  LAB-PC01\student
2         meterpreter x64/linux    lab-linux01
3         shell linux              lab-server01
```

### Task 1 — Identify Sessions

For each entry, identify:

- Session ID.
- Session type.
- Operating system.
- Endpoint information.

### Task 2 — Classify Session Types

Answer:

- Which entries are Meterpreter sessions?
- Which entry is a shell session?
- Why should session types be documented?

### Task 3 — Interpret Session Actions

Classify each action:

| Action | Expected Meaning |
|---|---|
| List sessions | |
| Select session 1 | |
| Background current session | |
| Terminate session 2 | |

### Task 4 — Lifecycle Analysis

Consider this fictional sequence:

```text
Session 1 established
Session 1 selected
Session 1 backgrounded
Session 1 listed again
```

Answer:

- Was the session necessarily terminated?
- Why might the session still appear in the session inventory?
- What should be verified before selecting it again?

### Expected Deliverable

Create a session inventory containing:

- Session identifiers.
- Session types.
- Endpoint descriptions.
- Lifecycle observations.
- Authorization status.
- Relevant documentation notes.

---

## 14. Session Management Report Template

```markdown
# Session Management Report

## 1. Assessment Information

- Assessment ID:
- Date:
- Researcher:
- Authorized Environment:

## 2. Session Inventory

| ID | Type | Endpoint | Status | Notes |
|---|---|---|---|---|
| | | | | |

## 3. Interaction Summary

- Selected Session:
- Session Type:
- Interaction Context:
- Backgrounding Events:

## 4. Lifecycle Observations

- Session Establishment:
- Active State:
- Background State:
- Inactive State:
- Termination Events:

## 5. Authorization and Scope

- Authorization Verified:
- Endpoint Within Scope:
- Approved Interaction:
- Restrictions:

## 6. Troubleshooting

- Observed Errors:
- Relevant Timestamps:
- Investigation Notes:

## 7. Conclusion

Summarize the session management observations.
Clearly distinguish verified information from assumptions.
```

---

## 15. Common Mistakes

| Mistake | Why It Is Incorrect |
|---|---|
| Confusing backgrounding with termination | They represent different operations |
| Selecting the wrong session ID | It can result in interacting with an unintended endpoint |
| Ignoring session type | Different session types provide different interfaces |
| Assuming a session remains active indefinitely | Connections can close or become unavailable |
| Confusing Meterpreter and system shell prompts | They represent different command contexts |
| Failing to document session transitions | It weakens assessment traceability |
| Assuming session availability means authorization | Technical access does not establish permission |
| Ignoring scope restrictions | It can result in unauthorized activity |

---

## 16. Knowledge Check

### Questions

1. What is session interaction?
2. What is the purpose of a session ID?
3. What does `sessions -l` display?
4. What is the purpose of `sessions -i`?
5. What does the `background` command do?
6. Does backgrounding necessarily terminate a session?
7. What is the difference between a Meterpreter session and a shell session?
8. Why should session metadata be documented?
9. What can cause a session to become unavailable?
10. Why does technical access not automatically establish authorization?

### Practical Challenge

Using the fictional inventory in Section 13:

- Prepare a session inventory.
- Identify each session type.
- Explain backgrounding.
- Describe the session lifecycle.
- Document the authorization requirements.
- Produce a concise session management report.

**Success Criteria:** Your report must distinguish session state from session interaction context and must not claim that a session is active or terminated without supporting information.

---

## 17. Security and Authorization

Session management is an important part of an authorized security assessment.

Follow these requirements:

1. Interact only with explicitly authorized sessions.
2. Verify endpoint identity before interaction.
3. Respect the Rules of Engagement.
4. Avoid unrelated endpoint operations.
5. Do not collect private information.
6. Do not transfer files.
7. Do not modify endpoint configurations.
8. Document session transitions.
9. Preserve relevant assessment records.
10. Follow the approved session closure procedure.

---

## 18. Official References

- [Rapid7 — Managing Sessions](https://docs.metasploit.com/docs/using-metasploit/basics/managing-sessions.html)
- [Rapid7 — Meterpreter Documentation](https://docs.metasploit.com/docs/using-metasploit/advanced/meterpreter/)
- [Rapid7 — Meterpreter Overview](https://docs.metasploit.com/docs/using-metasploit/advanced/meterpreter/meterpreter.html)
- [Metasploit Framework — Session API](https://docs.metasploit.com/api/Msf/Session.html)
- [Metasploit Framework — Meterpreter Session API](https://docs.metasploit.com/api/Msf/Sessions/Meterpreter.html)

---

## 19. Completion Checklist

- [ ] Understand session interaction.
- [ ] Identify session IDs.
- [ ] Understand session context.
- [ ] Distinguish Meterpreter and shell sessions.
- [ ] Understand `sessions -l`.
- [ ] Understand `sessions -i`.
- [ ] Understand backgrounding.
- [ ] Distinguish backgrounding from termination.
- [ ] Understand session lifecycle states.
- [ ] Identify common session management problems.
- [ ] Complete the practical exercise.
- [ ] Prepare a session management report.
- [ ] Complete the knowledge check.
- [ ] Follow all authorization requirements.

---

## Part Completion

**Part 05 — Sessions and Meterpreter**

The following laboratories are now covered:

| Lab | Topic |
|---|---|
| 22 | Session Management |
| 23 | Meterpreter Basics |
| 24 | System Information |
| 25 | File System Operations |
| 26 | Session Interaction |

The next step is to review the entire part and consolidate its learning objectives, exercises, and completion requirements.

---

## Next Part

**Part 06 — Post-Exploitation**

Topics:

- Post-exploitation fundamentals.
- System enumeration.
- Defensive credential exposure assessment.
- Privilege and permission assessment.
- Post-exploitation reporting.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
