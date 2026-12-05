
# 24. Payload Architecture

## 1. Overview

Payload architecture describes how Metasploit payload components are organized, delivered, and executed within a target environment.

Understanding payload architecture is essential when working with MSFVenom because payloads are not all structured in the same way.

Metasploit provides different payload designs to support different execution models, platform requirements, and communication mechanisms.

The primary payload architecture concepts include:

- Singles.
- Stagers.
- Stages.
- Staged payloads.
- Stageless payloads.
- Platform and architecture compatibility.

This lesson examines these concepts from an architectural perspective.

### Learning Objectives

By the end of this lesson, you will be able to:

- Explain what payload architecture means.
- Understand how Metasploit organizes payload components.
- Distinguish Singles, Stagers, and Stages.
- Compare staged and stageless payloads.
- Understand the conceptual staged execution flow.
- Recognize payload naming conventions.
- Identify compatibility requirements.
- Understand common architectural limitations.

---

## 2. What Is Payload Architecture?

Payload architecture describes the internal organization and execution model of a payload.

It explains how the payload is structured and how its components relate to each other.

Different architectures can provide different characteristics regarding:

- Payload size.
- Component organization.
- Communication requirements.
- Execution dependencies.
- Compatibility.
- Delivery behavior.

### 2.1 Main Architectural Elements

| Element | Description |
|---|---|
| Payload | Defines the functionality associated with the selected implementation |
| Single | Self-contained payload implementation |
| Stager | Initial component in a staged architecture |
| Stage | Additional component delivered after the stager |
| Platform | Intended operating system environment |
| Architecture | Processor instruction-set environment |
| Transport | Communication mechanism associated with a payload |

### 2.2 Why Architecture Matters

Understanding payload architecture helps security professionals:

- Interpret payload identifiers.
- Understand payload compatibility.
- Evaluate payload structure.
- Analyze communication requirements.
- Understand framework behavior.
- Document assessment configurations.

A payload should never be evaluated only by its name. Its architecture and compatibility requirements must also be considered.

---

## 3. Metasploit Payload Categories

Metasploit organizes payloads into different architectural categories.

The most important categories for this lesson are:

1. Singles.
2. Stagers.
3. Stages.

These categories describe different ways payload functionality can be organized.

### 3.1 Conceptual Classification

```text
+----------------------------------+
|       Metasploit Payloads        |
+----------------------------------+
                 |
        +--------+--------+
        |        |        |
        v        v        v
   +--------+ +--------+ +--------+
   | Singles| | Stagers| | Stages |
   +--------+ +--------+ +--------+
        |        |        |
        v        v        v
   Self-     Initial   Additional
   contained component functionality
```

This is a conceptual classification. Stagers and stages are related components of a staged payload architecture.

---

## 4. Single Payloads

A single payload is a self-contained payload implementation.

It contains the functionality required by its design without relying on a separately delivered stage.

### 4.1 Main Characteristics

- Self-contained architecture.
- No separate stage delivery.
- Functionality is integrated into the payload.
- Can have a larger initial representation than a small stager.
- Must satisfy the target environment's compatibility requirements.

### 4.2 Conceptual Structure

```text
+----------------------------------+
|          Single Payload          |
+----------------------------------+
|                                  |
|       Integrated Functionality  |
|                                  |
|       Configuration              |
|                                  |
|       Execution Logic            |
|                                  |
+----------------------------------+
```

### 4.3 Advantages

| Advantage | Explanation |
|---|---|
| Simplicity | No separate stage relationship |
| Self-contained | Functionality is integrated |
| Fewer delivery dependencies | No separate stage transfer is required |
| Easier architectural interpretation | One primary payload component |

### 4.4 Limitations

- The complete functionality must be represented in the initial payload.
- Artifact size may be larger.
- Platform and architecture compatibility still apply.
- Communication and execution requirements depend on the implementation.

### 4.5 Important Principle

A single payload is not necessarily small or universally compatible.

Self-contained describes its architecture, not its size or reliability.

---

## 5. Stagers

A stager is an initial component associated with a staged payload architecture.

Its primary architectural responsibility is to establish the conditions required for an additional stage.

A stager is generally designed to be smaller than the complete staged functionality.

### 5.1 Main Characteristics

- Initial component.
- Associated with a staged payload.
- Establishes the stage-delivery process.
- Depends on a compatible stage.
- Has its own platform and architecture requirements.

### 5.2 Conceptual Structure

```text
+------------------------------+
|           Stager             |
+------------------------------+
|                              |
|   Initial Execution Logic    |
|                              |
|   Stage Preparation          |
|                              |
+------------------------------+
```

### 5.3 Stager Responsibilities

Depending on the implementation, a stager may be responsible for:

- Establishing the required communication mechanism.
- Preparing for additional payload functionality.
- Receiving or coordinating stage delivery.
- Transferring execution to the additional stage.

### 5.4 Architectural Limitations

A stager is not the complete staged functionality.

Its operation depends on the availability of a compatible stage and the requirements of the selected implementation.

---

## 6. Stages

A stage is an additional payload component associated with a stager.

It provides functionality beyond the initial component.

### 6.1 Main Characteristics

- Additional payload component.
- Associated with a staged architecture.
- Delivered after the initial stager.
- Must be compatible with the relevant stager.
- Provides functionality beyond the initial stage.

### 6.2 Conceptual Structure

```text
+----------------------------------+
|              Stage               |
+----------------------------------+
|                                  |
|       Additional Functionality   |
|                                  |
|       Runtime Components         |
|                                  |
|       Payload Features           |
|                                  |
+----------------------------------+
```

### 6.3 Stager and Stage Relationship

The stager and stage are separate components, but they form part of a coordinated payload architecture.

| Stager | Stage |
|---|---|
| Initial component | Additional component |
| Establishes stage delivery | Provides additional functionality |
| Usually smaller | May contain more functionality |
| Requires a compatible stage | Requires a compatible stager |

### 6.4 Important Principle

A stage is not a standalone synonym for a complete payload.

Its role must be understood in the context of the staged architecture.

---

## 7. Staged Payload Architecture

A staged payload uses separate components.

The initial stager establishes the conditions required for the additional stage to be delivered.

### 7.1 Conceptual Execution Flow

```text
+----------------------------+
|       Initial Stager       |
+----------------------------+
              |
              v
+----------------------------+
|   Stage Delivery Process   |
+----------------------------+
              |
              v
+----------------------------+
|       Stage Available      |
+----------------------------+
              |
              v
+----------------------------+
|   Additional Functionality |
+----------------------------+
```

This diagram illustrates the general architectural relationship. Actual implementation details vary by payload and transport.

### 7.2 Main Characteristics

- Functionality is divided into components.
- The initial component is associated with stage delivery.
- The additional stage provides further functionality.
- Both components must be compatible.
- Communication requirements depend on the selected implementation.

### 7.3 Advantages

| Advantage | Explanation |
|---|---|
| Component separation | Initial and additional functionality are separated |
| Smaller initial component | The stager may be smaller than the complete functionality |
| Modular organization | Additional functionality is represented separately |
| Flexible architecture | Different payload implementations can use different stage designs |

### 7.4 Limitations

| Limitation | Explanation |
|---|---|
| Stage dependency | The additional stage must be available |
| Communication dependency | Stage delivery requires an appropriate mechanism |
| Compatibility | Stager and stage must be compatible |
| Additional failure points | Problems may occur during stage delivery |
| Environmental restrictions | Network and runtime conditions can affect operation |

---

## 8. Stageless Payload Architecture

A stageless payload is a self-contained payload implementation.

It does not rely on a separate stage being delivered as part of the staged architecture.

### 8.1 Main Characteristics

- Self-contained payload.
- No separate stage-delivery relationship.
- Functionality is integrated.
- Initial artifact may be larger.
- Still depends on platform and architecture compatibility.

### 8.2 Conceptual Structure

```text
+----------------------------------+
|          Stageless Payload       |
+----------------------------------+
|                                  |
|       Integrated Functionality   |
|                                  |
|       Runtime Components         |
|                                  |
|       Configuration              |
|                                  |
+----------------------------------+
```

### 8.3 Advantages

- No separate stage-delivery dependency.
- Integrated architecture.
- Simpler component relationship.
- Easier conceptual distinction from staged payloads.

### 8.4 Limitations

- Larger initial payload representation may be required.
- Compatibility requirements still apply.
- Communication behavior still depends on the implementation.
- Artifact size may influence handling and analysis.

---

## 9. Staged vs. Stageless Comparison

This is one of the most important distinctions in Metasploit payload architecture.

### 9.1 Comparison Table

| Characteristic | Staged | Stageless |
|---|---|---|
| Architecture | Multiple components | Self-contained |
| Initial component | Stager | Complete payload |
| Separate stage | Yes | No |
| Stage delivery | Required | Not required |
| Initial component size | Usually smaller | May be larger |
| Component dependency | Stager and stage | Integrated payload |
| Communication requirements | Implementation-dependent | Implementation-dependent |
| Compatibility | Both components must be compatible | Complete payload must be compatible |

### 9.2 Visual Comparison

<grid columns={2} gap={3}>
  <grid-item>
    **Staged**

    ```text
    +----------+
    | Stager   |
    +----------+
         |
         v
    +----------+
    | Stage    |
    +----------+
         |
         v
    +----------+
    | Features |
    +----------+
    ```
  </grid-item>
  <grid-item>
    **Stageless**

    ```text
    +------------------+
    |                  |
    | Complete Payload |
    |                  |
    |    Features      |
    |                  |
    +------------------+
    ```
  </grid-item>
</grid>

### 9.3 Choosing Between Architectures

The appropriate architecture depends on the requirements of an authorized assessment.

Consider:

- Target platform.
- Processor architecture.
- Payload compatibility.
- Communication requirements.
- Artifact constraints.
- Laboratory configuration.
- Validation requirements.

There is no universally superior architecture.

---

## 10. Payload Naming Conventions

Metasploit payload identifiers often communicate architectural and compatibility information.

Understanding naming conventions makes payload discovery easier.

### 10.1 General Structure

A simplified conceptual payload identifier may contain:

```text
<platform>/<architecture>/<category>/<functionality>
```

The exact structure varies between payload families.

### 10.2 Naming Elements

| Element | Meaning |
|---|---|
| Platform | Intended operating system |
| Architecture | Intended processor architecture |
| Category | Payload organization |
| Functionality | General payload behavior |
| Transport | May identify communication-related behavior |

### 10.3 Example Interpretation

Consider a hypothetical identifier:

```text
example/platform/architecture/stage
```

It can be analyzed by identifying:

1. The payload family.
2. The intended platform.
3. The architecture requirement.
4. The staged or self-contained design.
5. Any implementation-specific behavior.

This is an illustrative identifier, not a real Metasploit payload.

### 10.4 Naming Caution

Do not infer every technical characteristic from a payload name alone.

Always consult the installed framework's payload documentation.

---

## 11. Platform and Architecture Compatibility

Payload architecture must be evaluated together with platform and processor requirements.

### 11.1 Platform Compatibility

Different operating systems expose different interfaces and runtime environments.

Examples include:

- Windows.
- Linux.
- macOS.
- Android.

A payload implementation designed for one operating system may not be compatible with another.

### 11.2 Architecture Compatibility

Common processor architectures include:

| Architecture | Description |
|---|---|
| x86 | 32-bit x86 |
| x64 | 64-bit x86 |
| ARM | ARM instruction set |
| ARM64 | 64-bit ARM instruction set |

### 11.3 Compatibility Matrix

The following matrix is a documentation template, not a statement of universal Metasploit support.

| Requirement | Status |
|---|---|
| Operating system | Verify |
| Processor architecture | Verify |
| Payload implementation | Verify |
| Stager compatibility | Verify when staged |
| Stage compatibility | Verify when staged |
| Runtime dependencies | Verify |
| Framework version | Verify |

### 11.4 Compatibility Principle

For staged payloads, compatibility must be considered across the related components.

Checking only the initial component is insufficient.

---

## 12. Payload Communication Architecture

Some payload implementations rely on communication mechanisms.

Communication behavior is an architectural property and should be evaluated independently from whether a payload is staged or stageless.

### 12.1 Communication Concepts

Relevant concepts include:

- Communication endpoints.
- Transport mechanisms.
- Connection lifecycle.
- Network availability.
- Timeout behavior.
- Communication reliability.

### 12.2 Staged Communication

In a staged architecture, communication may be involved in making the additional stage available.

The exact process depends on the payload implementation.

### 12.3 Stageless Communication

A stageless payload does not require separate stage delivery.

However, it may still use a communication mechanism for its intended functionality.

### 12.4 Important Distinction

Staged versus stageless describes payload component organization.

It does not automatically describe whether communication is required.

---

## 13. Common Architectural Problems

Understanding the architecture helps explain why some payload configurations fail.

### 13.1 Incompatible Stager and Stage

**Problem:**

The selected components are not compatible.

**Possible causes:**

- Different architectures.
- Different platform requirements.
- Incompatible implementations.
- Framework version differences.

**Investigation:**

Review the documented compatibility requirements.

### 13.2 Stage Delivery Failure

**Problem:**

The additional stage does not become available.

**Possible causes:**

- Communication interruption.
- Incompatible stage.
- Runtime limitations.
- Environmental restrictions.

**Investigation:**

Separate the initial component's behavior from the stage-delivery process.

### 13.3 Architecture Mismatch

**Problem:**

The payload does not match the target architecture.

**Possible causes:**

- Incorrect architecture selection.
- Unsupported implementation.
- Incompatible binary representation.

**Investigation:**

Verify the target architecture and payload requirements.

### 13.4 Platform Mismatch

**Problem:**

The selected payload is not compatible with the target operating system.

**Investigation:**

Review the platform support information for the exact payload implementation.

### 13.5 Unexpected Artifact Size

**Problem:**

The generated artifact is larger or smaller than expected.

**Possible explanations:**

- Staged versus stageless architecture.
- Integrated functionality.
- Output format differences.
- Implementation-specific overhead.

**Investigation:**

Review the payload architecture and output format.

---

## 14. Defensive Analysis of Payload Architecture

Payload architecture is relevant to both penetration testing and defensive security research.

Security analysts may investigate suspicious artifacts to understand their structure and behavior.

### 14.1 Static Analysis

Static analysis examines an artifact without executing it.

Potential areas include:

- File metadata.
- Binary format.
- Architecture information.
- Imported functions.
- Embedded strings.
- File hashes.

### 14.2 Dynamic Analysis

Dynamic analysis examines behavior in a controlled environment.

Potential observations include:

- Process behavior.
- Memory activity.
- File operations.
- Network communication.
- Runtime errors.

### 14.3 Safe Analysis Environment

Use:

- Isolated virtual machines.
- Disposable snapshots.
- Controlled network access.
- Monitoring tools.
- Test-only systems.
- Documented authorization.

### 14.4 Analysis Objective

The objective is to understand the artifact's architecture and behavior, not to deploy it against unauthorized systems.

---

## 15. Practical Learning Exercises

### Exercise A: Identify Payload Categories

Classify each description:

| Description | Category |
|---|---|
| Self-contained payload implementation | |
| Initial component in a staged architecture | |
| Additional component delivered after a stager | |
| Architecture containing a separate stage | |
| Complete payload without separate stage delivery | |

### Exercise B: Staged or Stageless?

Scenario A:

```text
Initial Component
        |
        v
Additional Component
        |
        v
Complete Functionality
```

Questions:

1. Which architecture does this represent?
2. What is the role of the initial component?
3. What is the role of the additional component?

Scenario B:

```text
+---------------------------+
| Complete Payload          |
|                           |
| Integrated Functionality  |
+---------------------------+
```

Questions:

1. Which architecture does this represent?
2. Does it require a separate stage?
3. What compatibility requirements still apply?

### Exercise C: Compatibility Analysis

Consider this hypothetical environment:

```text
Target Platform: Linux
Target Architecture: ARM64
Payload Architecture: x86
Payload Model: Staged
```

Answer:

1. What is the main compatibility concern?
2. Why must both stager and stage be evaluated?
3. Which additional information should be collected?
4. Why is the payload model not enough to establish compatibility?

### Exercise D: Architecture Comparison

Complete the table:

| Characteristic | Single | Staged | Stageless |
|---|---|---|---|
| Self-contained | | | |
| Separate stage | | | |
| Initial component | | | |
| Additional delivery dependency | | | |
| Compatibility verification | | | |

### Exercise E: Analysis Report

Complete the following template:

```text
Payload Architecture Report
===========================

Payload Identifier:
Payload Category:
Platform:
Architecture:

Staged or Stageless:
Stager:
Stage:

Communication Requirements:
Output Format:
Dependencies:

Compatibility Findings:
Observed Limitations:
Analysis Notes:
```

---

## 16. Best Practices

1. Understand payload architecture before selecting a payload.
2. Distinguish Singles, Stagers, and Stages.
3. Understand staged and stageless designs.
4. Verify platform compatibility.
5. Verify architecture compatibility.
6. Evaluate both components of a staged architecture.
7. Review communication requirements.
8. Do not assume staged payloads are always smaller overall.
9. Do not assume stageless payloads are universally more reliable.
10. Consider output format separately from payload architecture.
11. Validate artifacts in isolated environments.
12. Document compatibility and limitations.
13. Use only authorized laboratory environments.

---

## 17. Key Takeaways

- Payload architecture describes how payload functionality is organized.
- Metasploit includes Singles, Stagers, and Stages.
- A Single is a self-contained payload implementation.
- A Stager is the initial component of a staged architecture.
- A Stage provides additional functionality.
- Staged payloads use separate components.
- Stageless payloads integrate functionality into one payload.
- Staged and stageless designs have different architectural trade-offs.
- Platform and architecture compatibility remain essential.
- Staged components must be compatible with each other.
- Communication requirements depend on the implementation.
- Payload architecture can be investigated through static and dynamic analysis.

---

## 18. Knowledge Check

### Questions

**1. What does payload architecture describe?**

A. Database configuration  
B. How payload components are organized  
C. Firewall rules  
D. User account management  

**2. What is a Single payload?**

A. A self-contained payload implementation  
B. A database service  
C. A network protocol  
D. An operating system driver  

**3. What is a Stager?**

A. The additional component of a staged architecture  
B. The initial component of a staged architecture  
C. A file format  
D. A database record  

**4. What is a Stage?**

A. An additional component associated with a stager  
B. A firewall configuration  
C. An operating system  
D. A network interface  

**5. What distinguishes staged payloads?**

A. They contain no functionality  
B. They use separate payload components  
C. They never communicate  
D. They only support x64  

**6. What distinguishes stageless payloads?**

A. They require separate stage delivery  
B. They are always smaller  
C. Their functionality is integrated into a self-contained payload  
D. They do not require compatibility checks  

**7. Does stageless mean that a payload never uses network communication?**

A. Yes  
B. No  
C. Only on Windows  
D. Only on Linux  

**8. What must be verified in a staged architecture?**

A. Stager compatibility  
B. Stage compatibility  
C. Platform and architecture requirements  
D. All of the above  

**9. Does a payload name alone guarantee compatibility?**

A. Yes  
B. No  
C. Only for Singles  
D. Only for stageless payloads  

**10. Where should suspicious payload artifacts be analyzed?**

A. Uncontrolled production environments  
B. Unauthorized external systems  
C. Isolated and monitored environments  
D. Public networks without permission  

---

## 19. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | A |
| 5 | B |
| 6 | C |
| 7 | B |
| 8 | D |
| 9 | B |
| 10 | C |

---

## 20. References

- [Metasploit Documentation](https://docs.metasploit.com/)
- [MSFVenom Documentation](https://docs.metasploit.com/docs/using-metasploit/basics/how-to-use-msfvenom.html)
- [Metasploit Framework GitHub Repository](https://github.com/rapid7/metasploit-framework)
- [Metasploit Payload Source Code](https://github.com/rapid7/metasploit-framework/tree/master/modules/payloads)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
