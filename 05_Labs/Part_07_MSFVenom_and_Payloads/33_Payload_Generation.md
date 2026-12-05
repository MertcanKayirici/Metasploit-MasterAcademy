
# Lab 33 — Payload Generation with MSFVenom

## Overview

MSFVenom is a command-line utility included with the Metasploit Framework. It combines payload generation and encoding capabilities in a single interface.

This laboratory introduces the purpose, architecture, command-line structure, and safety considerations of MSFVenom.

**This is a metadata-only laboratory.** You will inspect available information and analyze a fictional artifact inventory. You will not generate, execute, deliver, or deploy payloads.

## Learning Objectives

By the end of this laboratory, you should be able to:

- Explain the purpose of MSFVenom.
- Describe its relationship with Metasploit payloads.
- Recognize important command-line options.
- Understand platform, architecture, and output-format concepts.
- Explain the risks associated with generated artifacts.
- Document payload-related assessment findings safely.

## 1. Understanding MSFVenom

MSFVenom is the combination of two previously separate Metasploit utilities:

| Previous utility | Original purpose |
|---|---|
| `msfpayload` | Payload generation |
| `msfencode` | Payload encoding |

MSFVenom replaced these utilities on June 8, 2015.

It provides a unified command-line interface for working with Metasploit payload definitions and output formats.

### 1.1 Where MSFVenom Fits

MSFVenom is part of the broader Metasploit payload architecture.

Conceptually, its workflow can be represented as:

```text
Payload Definition
       |
       v
Platform and Architecture
       |
       v
Payload Configuration
       |
       v
Output Format Selection
       |
       v
Artifact Generation
       |
       v
Artifact Analysis and Validation
```

This diagram represents the conceptual stages of payload production, not an executable procedure.

### 1.2 MSFVenom and Msfconsole

| Component | Primary purpose |
|---|---|
| Msfconsole | Interactive Metasploit Framework interface |
| MSFVenom | Payload metadata inspection and payload-generation interface |
| Metasploit modules | Framework components such as auxiliary, exploit, and post modules |
| Payloads | Components that define behavior delivered through a compatible execution context |

MSFVenom is not a replacement for Msfconsole. They serve different purposes within the same framework.

## 2. Understanding the Command-Line Interface

MSFVenom uses command-line options to describe the information and configuration associated with a payload.

The following options are important to recognize.

| Option | Purpose |
|---|---|
| `--help` | Displays command-line help |
| `--list` | Lists available module-related information |
| `--payload` | Selects a payload definition |
| `--list-options` | Displays options associated with a selected payload |
| `--format` | Identifies an output format |
| `--arch` | Identifies a processor architecture |
| `--platform` | Identifies a target platform |
| `--out` | Specifies an output path |
| `--encoder` | Selects an encoder |
| `--bad-chars` | Describes characters to exclude from encoded output |

**Important:** Recognizing an option does not mean it is appropriate to use it. Some options participate directly in producing executable artifacts.

This laboratory only uses read-only inspection.

## 3. Safe Metadata Inspection

You can inspect the installed MSFVenom interface without creating a payload.

### 3.1 Display Help

```bash
msfvenom --help
```

Review the available option names and their descriptions.

Record:

- The installed MSFVenom version, if displayed.
- The available command-line options.
- The supported metadata-listing categories.
- Any differences between your installed version and the official documentation.

### 3.2 List Payload Definitions

```bash
msfvenom --list payloads
```

This displays available payload definitions.

During this exercise, focus on understanding the catalog structure rather than selecting a payload for execution or generation.

### 3.3 List Output Formats

```bash
msfvenom --list formats
```

This displays the output formats recognized by the installed version.

Do not use these formats to create an artifact during this laboratory.

### 3.4 Inspect Payload Options

MSFVenom also supports metadata inspection for the options associated with a selected payload.

The relevant interface option is:

```text
--list-options
```

Its purpose is to display standard, advanced, and evasion-related option metadata.

No payload selection or generation is required for the practical exercises in this laboratory.

### 3.5 Inspection Checklist

- [ ] MSFVenom help information reviewed.
- [ ] Payload catalog structure reviewed.
- [ ] Output format catalog reviewed.
- [ ] Command-line option names identified.
- [ ] Installed version and documentation differences recorded.

## 4. Platform and Architecture Concepts

A payload definition is associated with compatibility requirements.

Two important concepts are platform and architecture.

### 4.1 Platform

The platform describes the operating-system environment associated with a payload.

Examples of platform categories include:

- Windows
- Linux
- macOS
- Android
- Unix

A platform mismatch can make an artifact incompatible with its intended environment.

### 4.2 Architecture

Architecture describes the processor environment for which software is designed.

Common architecture labels include:

| Architecture | General description |
|---|---|
| x86 | 32-bit Intel-compatible architecture |
| x64 | 64-bit Intel/AMD-compatible architecture |
| ARM | ARM processor architecture |
| MIPS | MIPS processor architecture |

Architecture compatibility must be evaluated independently from the operating-system platform.

### 4.3 Compatibility Review

A basic compatibility review should consider:

1. Operating-system family.
2. Processor architecture.
3. Required runtime or dependencies.
4. Output format.
5. Application-control restrictions.
6. Approved testing environment.

A matching platform and architecture do not guarantee that an artifact is compatible or safe.

## 5. Output Format Concepts

MSFVenom supports multiple output representations.

At a high level, these can include:

| Format category | General description |
|---|---|
| Executable formats | Application or executable representations |
| Library formats | Shared or dynamically loaded library representations |
| Script formats | Script-oriented representations |
| Raw formats | Unwrapped byte-oriented output |
| Application packages | Platform-specific application packaging |

The exact supported formats depend on the installed Metasploit version.

### Important Distinction

An output format describes how data is represented. It does not establish:

- Whether the artifact is trustworthy.
- Whether it is compatible with a particular system.
- Whether it is authorized for testing.
- Whether security controls will allow it.
- Whether it is safe to execute.

Output-format details are explored further in:

`34_Payload_Formats.md`

## 6. Understanding Encoding

Encoding transforms the representation of data according to a defined encoding method.

In Metasploit, encoders can be associated with payload-generation workflows.

It is important to distinguish encoding from encryption and security.

| Concept | Meaning |
|---|---|
| Encoding | Transforms data representation |
| Encryption | Protects information through cryptographic transformation |
| Hashing | Produces a fixed-length digest |
| Compression | Reduces data size through a compression algorithm |

Encoding does not automatically make an artifact harmless or undetectable.

It should not be treated as a substitute for security controls or malware analysis.

For this academy, encoder-related functionality is studied conceptually and defensively.

## 7. Artifact Lifecycle and Security

Payload-related artifacts must be handled as potentially dangerous files.

A responsible assessment process should include the following stages:

```text
Authorization
      |
      v
Assessment Scope
      |
      v
Artifact Identification
      |
      v
Static Analysis
      |
      v
Hash and Metadata Recording
      |
      v
Security Control Review
      |
      v
Evidence Preservation
      |
      v
Reporting
```

This workflow does not require executing an artifact.

### 7.1 Authorization

Before any security assessment:

- Confirm written authorization.
- Define approved systems and environments.
- Establish testing dates and restrictions.
- Identify prohibited activities.
- Define evidence-handling requirements.

### 7.2 Static Analysis

Static analysis examines an artifact without executing it.

Depending on the file type and available tools, analysts may review:

- File name and extension.
- File size.
- Cryptographic hash.
- File metadata.
- Digital signature information.
- Embedded strings.
- File structure.
- Known indicators of compromise.

Static analysis does not guarantee that an artifact is harmless.

### 7.3 Hash Recording

A cryptographic hash can help identify whether an artifact has changed.

For example, SHA-256 produces a 256-bit digest.

A hash record should include:

| Field | Description |
|---|---|
| Artifact ID | Internal evidence identifier |
| File name | Recorded file name |
| SHA-256 | Calculated file digest |
| File size | Size in bytes |
| Collection time | Time the artifact was collected |
| Analyst | Responsible reviewer |
| Source | Approved evidence source |

A matching hash provides evidence that two files have identical content with respect to that hash algorithm. It does not establish that either file is safe.

### 7.4 Execution Restrictions

Never execute an unknown artifact on:

- A personal workstation.
- A production server.
- A shared development environment.
- A system outside the approved assessment scope.

If dynamic analysis is explicitly authorized, it must take place in a dedicated, isolated environment with documented controls.

No dynamic execution is part of this laboratory.

## 8. Practical Exercise — Metadata and Artifact Review

### Exercise A: Inspect the Interface

Use the read-only inspection commands from Section 3.

Complete the following table:

| Question | Your observation |
|---|---|
| Which command displays help? | |
| Which option lists payload definitions? | |
| Which option lists output formats? | |
| Which option identifies a platform? | |
| Which option identifies an architecture? | |
| Which option displays payload option metadata? | |

### Exercise B: Analyze a Fictional Artifact Inventory

The following inventory is fictional and intended only for documentation practice.

| Artifact ID | File name | Platform | Architecture | Format |
|---|---|---|---|---|
| ART-001 | sample-a.bin | Linux | x64 | Raw |
| ART-002 | sample-b.dat | Windows | x86 | Unknown |
| ART-003 | sample-c.txt | Unknown | Unknown | Text |
| ART-004 | sample-d.pkg | macOS | ARM | Package |

Answer the following questions:

1. Which artifacts have incomplete metadata?
2. Which artifact requires format identification?
3. Why is the file extension insufficient to establish file safety?
4. What additional information would you collect before classifying an artifact?
5. Why should an unknown artifact remain unexecuted?

### Exercise C: Write an Artifact Assessment Record

Use this template:

| Field | Value |
|---|---|
| Assessment ID | |
| Artifact ID | |
| File name | |
| Platform | |
| Architecture | |
| Format | |
| SHA-256 | |
| Static analysis status | |
| Authorization reference | |
| Analyst notes | |
| Final classification | |

Do not invent analysis results. Use `Not assessed` when information is unavailable.

## 9. Common Mistakes

| Mistake | Why it matters |
|---|---|
| Assuming a file extension proves its format | Extensions can be misleading |
| Assuming x64 means Windows | Architecture and platform are separate concepts |
| Treating encoding as encryption | They are different transformations |
| Treating encoded output as harmless | Encoding does not establish safety |
| Executing unknown artifacts | Can compromise the analysis environment |
| Ignoring authorization | Testing must remain within approved scope |
| Recording incomplete evidence | Makes findings difficult to verify |

## 10. Knowledge Check

Answer these questions before continuing.

1. What two older Metasploit utilities did MSFVenom replace?
2. What is the purpose of `--help`?
3. Which option lists available payload definitions?
4. What is the difference between platform and architecture?
5. What does an output format describe?
6. Does encoding guarantee that an artifact is undetectable?
7. What is static analysis?
8. Why should an unknown artifact not be executed on a production system?
9. What information should be included in an artifact assessment record?
10. Why is authorization required before conducting a security assessment?

## 11. Completion Checklist

- [ ] Understood the purpose of MSFVenom.
- [ ] Understood its relationship with Metasploit.
- [ ] Identified important command-line options.
- [ ] Inspected help information.
- [ ] Reviewed payload catalog metadata.
- [ ] Reviewed output format metadata.
- [ ] Understood platform and architecture.
- [ ] Distinguished encoding from encryption.
- [ ] Understood artifact-handling risks.
- [ ] Completed the fictional artifact inventory.
- [ ] Prepared an artifact assessment record.
- [ ] Answered the knowledge check.

## 12. References

- [Metasploit Documentation — How to Use MSFVenom](https://docs.metasploit.com/docs/using-metasploit/basics/how-to-use-msfvenom.html)
- [Metasploit Documentation — How Payloads Work](https://docs.metasploit.com/docs/using-metasploit/basics/how-payloads-work.html)
- [Rapid7 Documentation — The Payload Generator](https://docs.rapid7.com/metasploit/the-payload-generator/)

---

## Next Laboratory

**Lab 34 — Payload Formats**

The next laboratory explores payload output formats, their general characteristics, and the importance of file-format compatibility and safe artifact handling.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
