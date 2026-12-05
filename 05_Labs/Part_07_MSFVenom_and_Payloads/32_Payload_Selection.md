
# Lab 32 — Payload Selection

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Payload Architecture • Compatibility • Security Assessment
</p>

---

## 1. Lab Overview

Payload selection is the process of identifying an appropriate payload architecture for a specific authorized security assessment.

In Metasploit, payloads define the functionality associated with an exploit or other delivery mechanism.

Choosing a payload requires understanding several technical characteristics:

- Target platform.
- Processor architecture.
- Payload type.
- Staging architecture.
- Communication model.
- Handler compatibility.
- Assessment requirements.
- Operational constraints.

An incorrect selection may result in incompatibility, unexpected behavior, or an unsuccessful assessment.

This laboratory introduces payload architecture and selection criteria without generating or deploying executable payloads.

> **Safety boundary:** This laboratory focuses on payload identification, compatibility analysis, and defensive understanding. It does not provide reverse-shell generation, malware deployment, unauthorized execution, or payload delivery instructions.

---

## 2. Learning Objectives

By completing this laboratory, you will be able to:

- Explain what a Metasploit payload is.
- Understand payload architecture.
- Distinguish staged and stageless payloads.
- Understand singles, stagers, and stages.
- Identify platform and architecture requirements.
- Understand communication types.
- Recognize Meterpreter and command payload categories.
- Understand payload compatibility.
- Interpret Metasploit payload naming conventions.
- Prepare a payload selection assessment.

---

## 3. Requirements

### Software and Environment

- Kali Linux or another supported Linux distribution.
- Metasploit Framework.
- An isolated training environment.
- A text editor or documentation tool.

### Previous Knowledge

Recommended completed sections:

- Part 01 — Fundamentals.
- Part 03 — Auxiliary Modules.
- Part 04 — Exploitation.
- Part 05 — Sessions and Meterpreter.
- Part 06 — Post-Exploitation.

### Required Concepts

You should understand:

- Operating system platforms.
- Processor architectures.
- Exploit modules.
- Metasploit sessions.
- Network communication.
- Basic payload terminology.

---

## 4. What Is a Payload?

A payload is a component that defines the functionality executed or delivered through an exploitation mechanism.

In Metasploit, payloads are separate module components that can be associated with compatible exploit modules.

### Main Responsibilities

Depending on its type, a payload may:

- Establish a communication mechanism.
- Provide a command interface.
- Provide a Meterpreter session.
- Execute a defined task.
- Support a staged communication architecture.

### Payload vs. Exploit

| Component | Responsibility |
|---|---|
| Exploit | Targets a vulnerability or condition |
| Payload | Defines the resulting functionality |
| Handler | Manages the corresponding communication and session |
| Session | Represents an established interaction context |

### Conceptual Architecture

```text
Exploit Module
      |
      v
Payload Component
      |
      v
Compatible Handler
      |
      v
Session or Defined Result
```

An exploit and payload must be compatible with the target environment and the assessment configuration.

---

## 5. Payload Categories

Metasploit provides different payload categories for different purposes.

### Common Categories

| Category | Description |
|---|---|
| Singles | Self-contained payloads |
| Stagers | Small initial components used in staged architectures |
| Stages | Larger components delivered after a stager |
| Meterpreter | Advanced session-oriented payload family |
| Command Payloads | Payloads associated with command execution |
| Generic Payloads | Platform-independent or generalized payload options |

### Understanding the Categories

A payload category does not independently determine whether a payload is suitable.

Selection also depends on:

- Platform compatibility.
- Architecture compatibility.
- Exploit support.
- Handler requirements.
- Assessment scope.

---

## 6. Staged vs. Stageless Payloads

One of the most important distinctions in Metasploit is the difference between staged and stageless payloads.

### Staged Payload

A staged payload consists of two main components:

1. A small initial component called a stager.
2. A larger component called a stage.

The stager is responsible for establishing the required communication and obtaining the next component.

### Stageless Payload

A stageless payload contains its required functionality in a single payload component.

It does not require a separate stage to complete its payload architecture.

### Comparison

| Feature | Staged | Stageless |
|---|---|---|
| Architecture | Stager + Stage | Single combined component |
| Initial Component | Smaller | Contains complete functionality |
| Additional Stage | Required | Not required |
| Architecture Complexity | Multiple components | Single component |
| Size Considerations | Initial component can be smaller | Complete component may be larger |
| Compatibility | Requires compatible stage and stager | Requires compatible single payload |

### Conceptual Diagrams

**Staged architecture**

```text
Initial Component
       |
       v
Communication Setup
       |
       v
Stage Delivery
       |
       v
Final Functionality
```

**Stageless architecture**

```text
Combined Payload
       |
       v
Required Functionality
```

### Important Considerations

Neither architecture is universally better.

The appropriate architecture depends on:

- Exploit constraints.
- Payload compatibility.
- Available communication mechanisms.
- Environment requirements.
- Assessment objectives.

---

## 7. Singles, Stagers, and Stages

These concepts describe the internal organization of Metasploit payloads.

### Singles

A single payload is self-contained.

It does not require a separate stage component.

### Stagers

A stager is a small initial component in a staged payload architecture.

Its responsibility is to establish the required communication mechanism and support delivery of the next component.

### Stages

A stage is the larger component associated with the final payload functionality.

It is used after the stager has established the required communication.

### Comparison

| Component | Role | Architecture |
|---|---|---|
| Single | Self-contained functionality | Standalone |
| Stager | Initial communication component | Staged |
| Stage | Additional functionality component | Staged |

### Relationship

```text
Staged Payload
   |
   +---- Stager
   |
   +---- Stage

Single Payload
   |
   +---- Complete Component
```

### Key Point

A stager is not the same thing as the final stage.

Understanding this distinction is essential when interpreting Metasploit payload references.

---

## 8. Platform Compatibility

A payload must be compatible with the intended operating system or execution environment.

### Common Platforms

| Platform | Description |
|---|---|
| Windows | Microsoft Windows environments |
| Linux | Linux-based operating systems |
| Android | Android environments |
| macOS | Apple desktop operating systems |
| PHP | PHP execution environments |
| Java | Java runtime environments |
| Python | Python execution environments |
| Unix | Unix-like environments |

### Platform Assessment Questions

- What operating system is involved?
- Is the payload designed for that platform?
- Is the required runtime available?
- Does the selected exploit support the platform?
- Are the platform and architecture compatible?

### Important

A platform label alone does not guarantee compatibility.

Additional requirements may include runtime availability, operating system version, and exploit-specific constraints.

---

## 9. Processor Architecture

Processor architecture determines how executable code is structured and interpreted by the target environment.

### Common Architectures

| Architecture | Description |
|---|---|
| x86 | Commonly associated with 32-bit environments |
| x64 | Commonly associated with 64-bit environments |
| ARM | Used in many mobile and embedded systems |
| ARM64 | 64-bit ARM architecture |
| MIPS | Architecture found in some embedded environments |

### Why Architecture Matters

An architecture mismatch can prevent a component from functioning correctly.

For example, a component designed for one processor architecture may not be compatible with another.

### Assessment Checklist

- Identify the target architecture.
- Verify payload architecture compatibility.
- Check operating system compatibility.
- Review exploit requirements.
- Verify runtime dependencies.
- Document any uncertainty.

### Platform vs. Architecture

| Attribute | Example |
|---|---|
| Platform | Windows |
| Architecture | x64 |
| Runtime | .NET |
| Application Environment | Windows Server |

Platform and architecture are separate compatibility dimensions.

---

## 10. Communication Types

Metasploit payloads may use different communication models.

Understanding these models is important for interpreting payload architecture.

### Common Communication Models

| Model | Description |
|---|---|
| Reverse | The remote environment initiates communication toward the handler |
| Bind | A service listens for an incoming connection |
| None | No network session is required |
| TCP | Communication using Transmission Control Protocol |
| HTTP | Communication using Hypertext Transfer Protocol |
| HTTPS | HTTP communication protected by TLS |

### Reverse Communication

In a reverse communication model, the remote environment initiates a connection toward the designated communication endpoint.

### Bind Communication

In a bind model, the remote environment exposes a listening endpoint for an incoming connection.

### No-Connection Model

Some payloads do not require a network session.

Their functionality depends on their particular design.

### Defensive Perspective

Security teams should understand these communication patterns because they can help with:

- Network monitoring.
- Firewall policy review.
- Traffic analysis.
- Endpoint detection.
- Incident investigation.

The presence of a communication pattern alone does not prove malicious activity.

---

## 11. Meterpreter Payloads

Meterpreter is an advanced Metasploit payload family designed to provide an interactive session environment.

### Main Characteristics

- Session-oriented architecture.
- Extensible functionality.
- System information capabilities.
- File system interaction.
- Platform-dependent features.
- Integration with Metasploit session management.

### Meterpreter vs. Command Payload

| Feature | Meterpreter | Command Payload |
|---|---|---|
| Interface | Meterpreter session | Command-oriented interface |
| Architecture | Specialized session protocol | Command execution model |
| Functionality | Extensible | Depends on payload |
| Integration | Metasploit session management | Depends on implementation |

### Assessment Considerations

Before selecting a payload family, consider:

- Whether the assessment requires a session.
- Whether the target platform supports it.
- Whether the handler is compatible.
- Whether the functionality is within the authorized scope.

This laboratory does not execute Meterpreter payloads.

---

## 12. Payload Naming Convention

Metasploit payload names provide useful information about their architecture.

A payload reference may contain:

- Platform.
- Architecture.
- Stage.
- Stager or communication component.

### General Staged Naming Structure

```text
<platform>/<architecture>/<stage>/<stager>
```

### General Single Naming Structure

```text
<platform>/<architecture>/<single>
```

Architecture information may be omitted when it is unnecessary or implied by the execution environment.

### Conceptual Example

```text
platform/architecture/component/transport
```

This structure helps identify the characteristics of a payload without executing it.

### Naming Differences

Metasploit distinguishes certain staged and stageless payload references through their naming structure.

In common naming patterns:

- A forward slash can separate staged components.
- An underscore can appear in a single or stageless reference.

Always verify the actual module description and metadata rather than relying on naming alone.

---

## 13. Payload Compatibility Assessment

A payload should be evaluated against all relevant technical requirements.

### Compatibility Factors

| Factor | Question |
|---|---|
| Platform | Does it support the target environment? |
| Architecture | Is the processor architecture compatible? |
| Runtime | Are required dependencies available? |
| Exploit | Is the payload supported by the selected exploit? |
| Handler | Is the corresponding handler compatible? |
| Communication | Is the communication model supported? |
| Scope | Is the proposed functionality authorized? |

### Compatibility Review

A payload may be technically valid but unsuitable for a particular assessment.

For example:

- A Windows payload is not automatically suitable for a Linux target.
- An architecture mismatch can prevent execution.
- A payload may require a runtime that is unavailable.
- An exploit may support only a limited set of payload types.

### Recommended Process

1. Identify the target platform.
2. Determine the architecture.
3. Review the exploit's supported payloads.
4. Understand the payload architecture.
5. Identify handler requirements.
6. Review environmental constraints.
7. Confirm authorization.
8. Document the selection rationale.

---

## 14. Understanding Payload Compatibility in Msfconsole

Metasploit provides commands for inspecting payload information and compatibility.

The following commands are included for reference and inspection only.

### Show Payloads

```text
show payloads
```

Displays payloads associated with the currently selected module when supported.

### Show Options

```text
show options
```

Displays the current module configuration.

### Show Advanced

```text
show advanced
```

Displays additional module options.

### Module Information

```text
info
```

Displays information about the currently selected module.

### Search Payloads

```text
search type:payload
```

Searches for payload modules.

### Inspect Payload Information

```text
info <payload-reference>
```

Displays metadata and descriptive information for a payload reference.

### Safety Note

This laboratory uses these commands for metadata inspection only. Do not configure or execute payloads as part of this exercise.

---

## 15. Payload Selection Decision Framework

Use the following framework when evaluating payload suitability.

```text
Assessment Requirements
        |
        v
Identify Target Platform
        |
        v
Determine Architecture
        |
        v
Review Runtime Dependencies
        |
        v
Identify Required Functionality
        |
        v
Evaluate Payload Architecture
        |
        v
Review Handler Compatibility
        |
        v
Confirm Authorization
        |
        v
Document Selection Decision
```

### Decision Checklist

- Is the platform known?
- Is the architecture verified?
- Are runtime dependencies understood?
- Is the payload type appropriate?
- Is the architecture staged or stageless?
- Is the handler compatible?
- Is the communication model documented?
- Is the proposed functionality within scope?

---

## 16. Practical Exercise — Payload Selection Assessment

### Objective

Evaluate payload compatibility using fictional target information.

No payload generation or execution is required.

### Scenario A — Windows Training System

```text
Target ID: LAB-WIN-01
Operating System: Windows Server
Architecture: x64
Runtime: Native Windows Environment
Assessment Scope: Payload Architecture Review
```

### Scenario B — Linux Training System

```text
Target ID: LAB-LINUX-01
Operating System: Linux
Architecture: x64
Runtime: Native Linux Environment
Assessment Scope: Payload Architecture Review
```

### Scenario C — Application Environment

```text
Target ID: LAB-APP-01
Operating System: Linux
Application Runtime: Java
Architecture: x64
Assessment Scope: Runtime Compatibility Review
```

### Task 1 — Identify Compatibility Requirements

For each scenario, document:

- Platform.
- Architecture.
- Runtime.
- Relevant compatibility requirements.
- Information that remains unknown.

### Task 2 — Compare Payload Architectures

Explain the differences between:

- Single payloads.
- Staged payloads.
- Stagers.
- Stages.

### Task 3 — Evaluate Communication Models

Describe the conceptual differences between:

- Reverse communication.
- Bind communication.
- No-connection payloads.

Do not create or configure any communication payload.

### Task 4 — Review Payload Metadata

Use Metasploit documentation or local module metadata to identify:

- Payload category.
- Platform.
- Architecture.
- Description.
- Compatibility requirements.

Do not generate or execute a payload.

### Task 5 — Prepare a Selection Report

Document which technical requirements must be satisfied before a payload could be considered compatible.

### Expected Deliverable

A payload selection assessment containing:

- Target environment inventory.
- Platform and architecture analysis.
- Payload architecture comparison.
- Communication model analysis.
- Compatibility limitations.
- Selection rationale.

---

## 17. Payload Selection Report Template

```markdown
# Payload Selection Assessment

## 1. Assessment Information

- Assessment ID:
- Date:
- Researcher:
- Authorization Reference:

## 2. Target Environment

| Target ID | Platform | Architecture | Runtime |
|---|---|---|---|
| | | | |

## 3. Payload Requirements

- Required Functionality:
- Platform Compatibility:
- Architecture Compatibility:
- Runtime Requirements:
- Handler Requirements:

## 4. Architecture Analysis

| Payload Category | Characteristics | Assessment Notes |
|---|---|---|
| Single | | |
| Staged | | |
| Stager | | |
| Stage | | |

## 5. Communication Model

- Communication Type:
- Network Requirements:
- Relevant Constraints:

## 6. Compatibility Review

| Requirement | Status | Evidence |
|---|---|---|
| Platform | | |
| Architecture | | |
| Runtime | | |
| Handler | | |
| Exploit Compatibility | | |

## 7. Selection Rationale

Explain the technical considerations behind the assessment.

## 8. Limitations

Document unavailable information and unverified assumptions.

## 9. Conclusion

Summarize compatibility observations and recommendations.
```

---

## 18. Common Mistakes

| Mistake | Why It Is Incorrect |
|---|---|
| Confusing staged and stageless payloads | They use different architectures |
| Confusing a stager with a stage | They have different responsibilities |
| Ignoring processor architecture | Can create compatibility problems |
| Selecting by operating system alone | Runtime and architecture also matter |
| Ignoring handler compatibility | Communication may not work as expected |
| Assuming Meterpreter is always appropriate | Requirements vary by assessment |
| Assuming a payload name proves compatibility | Metadata must be reviewed |
| Ignoring authorization | Technical compatibility does not establish permission |
| Treating every network connection as malicious | Context is required |
| Generating artifacts without a documented purpose | Creates unnecessary security risk |

---

## 19. Knowledge Check

### Questions

1. What is a payload in Metasploit?
2. What is the difference between an exploit and a payload?
3. What is a staged payload?
4. What is a stageless payload?
5. What is the responsibility of a stager?
6. What is the responsibility of a stage?
7. Why does processor architecture matter?
8. What is the difference between reverse and bind communication?
9. What is Meterpreter?
10. Why should payload compatibility be verified before an assessment?
11. What does the payload naming structure communicate?
12. Why is authorization required even when a payload is technically compatible?

### Practical Challenge

Using the scenarios in Section 16:

- Identify platform requirements.
- Identify architecture requirements.
- Compare payload architectures.
- Evaluate communication models.
- Review payload metadata.
- Prepare a compatibility assessment.

**Success Criteria:** Demonstrate that you can evaluate payload architecture and compatibility without generating or deploying executable payloads.

---

## 20. Security and Authorization

All activities in this laboratory must follow these requirements:

1. Use only explicitly authorized environments.
2. Respect the defined assessment scope.
3. Review payload metadata without executing payloads.
4. Do not generate malware.
5. Do not create unauthorized reverse shells.
6. Do not deploy executable payloads.
7. Do not bypass endpoint security controls.
8. Do not attempt unauthorized access.
9. Document compatibility limitations.
10. Follow organizational security procedures.

---

## 21. Official References

- [Rapid7 — Working with Payloads](https://docs.rapid7.com/metasploit/working-with-payloads/)
- [Rapid7 — How Payloads Work](https://github.com/rapid7/metasploit-framework/blob/master/docs/metasploit-framework.wiki/How-payloads-work.md)
- [Rapid7 — Stageless Meterpreter](https://docs.metasploit.com/docs/using-metasploit/advanced/meterpreter/meterpreter-stageless-mode.html)
- [Rapid7 — The Payload Generator](https://docs.rapid7.com/metasploit/the-payload-generator/)
- [Rapid7 — Getting Started](https://docs.rapid7.com/metasploit/getting-started/)
- [Rapid7 — Metasploit Framework Source Code](https://github.com/rapid7/metasploit-framework)

---

## 22. Completion Checklist

- [ ] Understand payload fundamentals.
- [ ] Distinguish exploits and payloads.
- [ ] Understand payload categories.
- [ ] Understand staged architecture.
- [ ] Understand stageless architecture.
- [ ] Distinguish singles, stagers, and stages.
- [ ] Understand platform compatibility.
- [ ] Understand processor architecture.
- [ ] Understand communication models.
- [ ] Understand Meterpreter payloads.
- [ ] Interpret payload naming conventions.
- [ ] Evaluate payload compatibility.
- [ ] Complete the practical exercise.
- [ ] Prepare a payload selection assessment.
- [ ] Complete the knowledge check.
- [ ] Follow all authorization requirements.

---

## Next Lab

**Lab 33 — Payload Generation**

Topics:

- MSFVenom architecture.
- Payload generation concepts.
- Command-line option identification.
- Platform and architecture metadata.
- Output format concepts.
- Safe artifact analysis.
- Payload generation risk assessment.

The next laboratory will examine MSFVenom as a payload-generation tool through documentation, metadata, and defensive analysis. It will not include executable payload generation or deployment.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
