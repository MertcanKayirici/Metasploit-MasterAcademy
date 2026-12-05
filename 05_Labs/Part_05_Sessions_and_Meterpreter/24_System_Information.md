
# Lab 24 — System Information

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  System Identification • Host Metadata • Evidence Analysis
</p>

---

## 1. Lab Overview

System information is an important component of security assessments.

Understanding an endpoint's operating system, architecture, hostname, and available identity information helps analysts interpret the environment and evaluate assessment evidence.

Meterpreter provides commands that can display system-related information through an established session.

This laboratory introduces the concepts behind system information collection and interpretation.

### In This Lab

You will learn how to:

- Understand endpoint system information.
- Identify operating system metadata.
- Interpret hostname information.
- Understand processor architecture.
- Distinguish user identity from system identity.
- Recognize the purpose of common Meterpreter information commands.
- Evaluate the accuracy and limitations of collected metadata.
- Prepare a system information report.

> **Safety boundary:** This laboratory focuses on command documentation, fictional output, and evidence analysis. Do not establish sessions or collect information from remote systems.

---

## 2. Learning Objectives

By completing this laboratory, you will be able to:

- Explain the importance of system identification.
- Identify common operating system attributes.
- Understand hostname and architecture information.
- Distinguish system information from user identity.
- Recognize the purpose of `sysinfo`.
- Understand the purpose of `getuid`.
- Interpret fictional system information output.
- Identify metadata limitations.
- Prepare a structured system information report.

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

### Required Concepts

You should understand:

- Meterpreter sessions.
- Operating system fundamentals.
- Hostnames.
- Processor architectures.
- User and system identities.
- Basic information security principles.

---

## 4. What Is System Information?

System information describes the characteristics and configuration of a computing environment.

It helps security analysts understand which operating system and hardware environment are involved in an assessment.

### Common System Attributes

| Attribute | Description |
|---|---|
| Hostname | Name assigned to the computer |
| Operating System | Installed operating system |
| OS Version | Operating system release information |
| Architecture | Processor architecture |
| System Language | Reported language configuration |
| User Identity | Identity associated with a session |
| Domain | Organizational domain information, when available |
| Environment | Additional system-related metadata |

Not every information source provides every attribute.

---

## 5. The `sysinfo` Command

The Meterpreter `sysinfo` command is used to display system information associated with the current session.

### Command Recognition

```text
meterpreter > sysinfo
```

The command may provide information such as:

- Computer name.
- Operating system.
- Architecture.
- System language.
- Domain information, where supported.

### Fictional Example Output

```text
Computer        : LAB-WINDOWS-01
OS              : Windows Example
Architecture    : x64
System Language : English
Domain          : LAB.LOCAL
```

This output is illustrative and does not represent a real system.

### Field Interpretation

| Field | Meaning |
|---|---|
| Computer | Hostname |
| OS | Operating system information |
| Architecture | Processor architecture |
| System Language | Reported system language |
| Domain | Associated domain information |

### Important Considerations

- Output varies by platform.
- Some fields may be unavailable.
- Reported values may depend on the session implementation.
- Metadata should be correlated with independent evidence.

---

## 6. Hostname Identification

A hostname is a name assigned to a computer within a network or operating environment.

Hostnames help distinguish systems during asset inventory and security assessments.

### Example Hostnames

```text
LAB-WINDOWS-01
LAB-LINUX-01
WEB-SERVER-01
DATABASE-SERVER-01
```

These are fictional laboratory examples.

### Why Hostnames Matter

Hostnames can help analysts:

- Identify assessment targets.
- Organize system inventories.
- Correlate network and endpoint observations.
- Distinguish servers from workstations.
- Document affected assets.

### Hostname Limitations

A hostname does not necessarily reveal:

- The exact operating system version.
- The system's security configuration.
- Its network location.
- Its ownership.
- Whether the system is vulnerable.

Do not treat a hostname as proof of system identity without supporting evidence.

---

## 7. Operating System Identification

Operating system identification helps determine the software environment associated with an endpoint.

### Common Operating System Families

| Operating System | General Description |
|---|---|
| Windows | Microsoft desktop and server operating systems |
| Linux | Unix-like operating system family |
| macOS | Apple's desktop operating system |
| BSD | Family of Unix-like operating systems |

### Information to Record

When documenting an operating system, distinguish between:

- Operating system family.
- Product name.
- Edition.
- Version.
- Build number.
- Architecture.

### Example Inventory

| Attribute | Fictional Value |
|---|---|
| OS Family | Windows |
| Product | Windows Server |
| Version | 20XX |
| Build | Example Build |
| Architecture | x64 |

### Important Note

A generic operating system name may not provide enough information for vulnerability analysis.

When version precision matters, seek corroborating evidence from authorized asset inventory or system documentation.

---

## 8. Understanding Processor Architecture

Processor architecture describes the instruction set and execution environment supported by a processor.

Common architecture labels include:

| Architecture | Description |
|---|---|
| x86 | 32-bit Intel-compatible architecture |
| x64 | 64-bit x86 architecture |
| ARM | ARM instruction-set architecture |
| ARM64 | 64-bit ARM architecture |

### Why Architecture Matters

Architecture information can affect:

- Software compatibility.
- Application availability.
- Module compatibility.
- System requirements.
- Technical assessment assumptions.

### Example Comparison

| System | Architecture |
|---|---|
| LAB-WIN32 | x86 |
| LAB-WIN64 | x64 |
| LAB-ARM | ARM |
| LAB-ARM64 | ARM64 |

These are fictional inventory entries.

### Important Considerations

- Operating system family does not determine architecture.
- A 64-bit operating system may support some 32-bit applications.
- Application architecture and operating system architecture are not always identical.
- Architecture metadata should be interpreted in context.

---

## 9. Understanding User Identity

System information and user identity are related but different concepts.

A system may have several user accounts, while a session is associated with a particular security context.

The Meterpreter `getuid` command is commonly used to display the user identity associated with the current session.

### Command Recognition

```text
meterpreter > getuid
```

### Fictional Example Output

```text
Server username: LAB-WINDOWS-01\student
```

This example is illustrative only.

### Identity Concepts

| Concept | Description |
|---|---|
| Username | Name associated with a user account |
| User SID | Windows security identifier |
| Domain Account | Account associated with a domain |
| Local Account | Account managed by the local system |
| Security Context | Identity and permissions associated with an execution context |

### Important Distinction

A username alone does not establish the full permissions or privileges of an account.

Additional authorized evidence may be required to understand its security context.

Detailed privilege assessment is outside the scope of this laboratory.

---

## 10. System Identity vs. User Identity

These concepts should not be confused.

### System Identity

Describes the computer or endpoint.

Examples:

- Hostname.
- Operating system.
- Architecture.
- Domain membership.

### User Identity

Describes the account or identity associated with an execution context.

Examples:

- Username.
- Domain account.
- Local account.

### Comparison

| System Information | User Information |
|---|---|
| Identifies the endpoint | Identifies an account |
| Includes hostname | Includes username |
| Includes OS details | Includes identity information |
| Includes architecture | May include account context |
| Helps identify assets | Helps interpret access context |

Both categories are important for accurate assessment documentation.

---

## 11. Metadata Accuracy and Limitations

System information is useful, but it should not be treated as automatically complete or authoritative.

### Potential Limitations

- Missing fields.
- Outdated information.
- Inconsistent naming.
- Platform-specific reporting.
- Incorrect inventory records.
- Differences between application and operating system architecture.
- Incomplete session metadata.

### Evidence Correlation

Where appropriate, compare observations with:

- Authorized asset inventory.
- System administration records.
- Operating system documentation.
- Network inventory.
- Approved endpoint management data.

### Evidence Confidence

| Confidence | Meaning |
|---|---|
| High | Multiple consistent sources support the observation |
| Medium | One reliable source supports the observation |
| Low | Information is incomplete or indirect |
| Unknown | Evidence is insufficient |

Confidence should reflect evidence quality, not personal assumptions.

---

## 12. Practical Exercise — System Information Analysis

### Objective

Analyze fictional endpoint information and prepare a system inventory.

No remote session is required.

### Scenario A — Windows Endpoint

```text
Computer        : LAB-WIN01
OS              : Windows Server Example
Architecture    : x64
System Language : English
Domain          : LAB.LOCAL
User            : LAB\student
```

### Scenario B — Linux Endpoint

```text
Computer        : LAB-LINUX01
OS              : Linux Example
Architecture    : x64
System Language : English
User            : lab-user
```

All values are fictional.

### Task 1 — Identify System Attributes

For each endpoint, identify:

- Hostname.
- Operating system.
- Architecture.
- Language.
- User identity.
- Domain information, if available.

### Task 2 — Compare the Endpoints

Explain:

- Which operating system families are represented?
- Do both endpoints use the same architecture?
- Which identity information is available?
- Which attributes are missing?

### Task 3 — Evaluate Evidence

For each field:

- Mark whether it is directly observed.
- Identify whether independent confirmation is available.
- Assign a confidence level.
- Record uncertainty.

### Task 4 — Prepare an Inventory

Create a table with the following columns:

| Hostname | OS | Version | Architecture | User | Confidence |
|---|---|---|---|---|---|
| LAB-WIN01 | | | | | |
| LAB-LINUX01 | | | | | |

Do not invent missing values.

---

## 13. System Information Report Template

```markdown
# System Information Report

## 1. Assessment Information

- Assessment ID:
- Date:
- Researcher:
- Authorized Environment:

## 2. Endpoint Identification

- Hostname:
- Asset Identifier:
- Environment:
- Domain:

## 3. Operating System

- OS Family:
- Product:
- Edition:
- Version:
- Build:
- Architecture:

## 4. Identity Information

- Reported User:
- Identity Type:
- Domain Context:
- Additional Notes:

## 5. Evidence Sources

| Attribute | Source | Observation | Confidence |
|---|---|---|---|
| Hostname | | | |
| Operating System | | | |
| Architecture | | | |
| User Identity | | | |

## 6. Limitations

- Missing Information:
- Unverified Attributes:
- Potential Inconsistencies:

## 7. Conclusion

Summarize the endpoint information and explain any remaining uncertainty.
```

---

## 14. Common Mistakes

| Mistake | Why It Is Incorrect |
|---|---|
| Treating hostname as proof of identity | Hostnames can be changed or duplicated |
| Assuming OS family reveals exact version | Additional version information is required |
| Confusing x86 with x64 | They represent different architectures |
| Assuming username indicates administrator privileges | Identity does not establish full permissions |
| Confusing system identity with user identity | They describe different entities |
| Treating missing metadata as a negative result | Information may simply be unavailable |
| Ignoring evidence confidence | Conclusions may become unreliable |
| Reporting fictional values as real observations | This creates inaccurate assessment records |

---

## 15. Knowledge Check

### Questions

1. What is system information?
2. What is the purpose of the `sysinfo` command?
3. What information does a hostname provide?
4. Why is hostname information not sufficient to prove system identity?
5. What is the difference between an operating system family and a product version?
6. What is processor architecture?
7. What is the difference between x86 and x64?
8. What is the purpose of the `getuid` command?
9. Why does a username not automatically establish administrator privileges?
10. Why should system metadata be correlated with independent evidence?

### Practical Challenge

Prepare a system information report using the fictional endpoints in Section 12.

Your report must contain:

- Endpoint identification.
- Operating system information.
- Architecture.
- User identity.
- Evidence sources.
- Confidence levels.
- Known limitations.

**Success Criteria:** Every conclusion must be supported by the supplied fictional evidence or clearly marked as unknown.

---

## 16. Security and Authorization

System information can reveal sensitive details about an organization's infrastructure.

Follow these rules:

1. Collect information only within approved assessment scope.
2. Do not establish remote sessions for this exercise.
3. Do not collect personal information unnecessarily.
4. Do not expose internal hostnames publicly.
5. Do not disclose domain information without authorization.
6. Protect system inventory documents.
7. Do not infer privileges from usernames.
8. Document missing information.
9. Preserve evidence integrity.
10. Follow the Rules of Engagement.

---

## 17. Official References

- [Rapid7 — Metasploit Documentation](https://docs.metasploit.com/)
- [Rapid7 — Meterpreter Documentation](https://docs.metasploit.com/docs/using-metasploit/advanced/meterpreter/)
- [Rapid7 — Managing Sessions](https://docs.metasploit.com/docs/using-metasploit/basics/managing-sessions.html)
- [Microsoft — Windows Architecture Documentation](https://learn.microsoft.com/en-us/windows/)
- [Linux Kernel Documentation](https://docs.kernel.org/)
- [NIST — Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)

---

## 18. Completion Checklist

- [ ] Understand system information concepts.
- [ ] Identify common endpoint attributes.
- [ ] Understand the purpose of `sysinfo`.
- [ ] Interpret hostname information.
- [ ] Understand operating system identification.
- [ ] Distinguish x86, x64, ARM, and ARM64.
- [ ] Understand the purpose of `getuid`.
- [ ] Distinguish system identity from user identity.
- [ ] Evaluate metadata limitations.
- [ ] Complete the endpoint comparison exercise.
- [ ] Prepare a system information report.
- [ ] Complete the knowledge check.
- [ ] Follow all authorization requirements.

---

## Next Lab

**Lab 25 — File System Operations**

Topics:

- File system concepts.
- Working directory terminology.
- File and directory metadata.
- Path interpretation.
- File operation risks.
- Evidence handling.
- Safe documentation.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
