
# Lab 34 — MSFVenom Payload Formats

## Overview

MSFVenom supports multiple output formats for representing payload data. These formats differ in structure, compatibility, and intended software environment.

Understanding these differences is important when reviewing Metasploit documentation, assessing suspicious artifacts, and documenting security findings.

This laboratory focuses on format identification, compatibility concepts, and defensive artifact analysis.

**Safety boundary:** No payloads will be generated, executed, uploaded, or deployed.

## Learning Objectives

By the end of this laboratory, you should be able to:

- Explain the purpose of MSFVenom output formats.
- Distinguish executable formats from transform formats.
- Recognize common Windows, Linux, macOS, and web-related formats.
- Understand format and platform compatibility.
- Identify risks associated with suspicious artifacts.
- Document artifact analysis findings.

## 1. Understanding Output Formats

An output format determines how MSFVenom represents payload data.

The `--format` option identifies the output representation.

The supported formats depend on the installed Metasploit version.

MSFVenom organizes its formats into two broad categories:

1. Executable formats
2. Transform formats

These categories describe the output representation, not whether an artifact is safe.

## 2. Executable Formats

Executable formats represent payload data in structures associated with executable files, applications, libraries, packages, or scripts.

Examples include:

| Format | General association |
|---|---|
| EXE | Windows executable |
| DLL | Windows dynamic-link library |
| ELF | Linux and Unix executable format |
| ELF-SO | ELF shared-object representation |
| Mach-O | macOS executable format |
| MSI | Windows installation package |
| APK | Android application package |
| WAR | Java web application archive |
| JAR | Java archive |
| ASPX | ASP.NET web application format |
| ASP | Classic ASP web environment |
| HTA | HTML Application format |
| VBS | VBScript representation |

**Important:** The table describes format associations. It does not provide instructions for creating or deploying these artifacts.

### 2.1 Windows-Related Formats

Windows environments commonly use several executable and application-related formats.

| Format | Description |
|---|---|
| EXE | Windows executable |
| DLL | Dynamic-link library |
| MSI | Windows Installer package |
| VBS | Visual Basic Script |
| HTA | HTML Application |
| PS1 | PowerShell script file |

When analyzing suspicious Windows artifacts, consider:

- Digital signatures.
- File metadata.
- PE file structure.
- Import information.
- File hashes.
- Endpoint security alerts.
- Execution history, where authorized.

### 2.2 Linux-Related Formats

Linux systems commonly use the ELF executable format.

ELF stands for Executable and Linkable Format.

It is used for:

- Executable programs.
- Shared libraries.
- Object files.
- Core dumps.

Useful defensive inspection areas include:

- ELF header information.
- Architecture metadata.
- Shared-library dependencies.
- File permissions.
- Embedded strings.
- Cryptographic hashes.

### 2.3 macOS-Related Formats

macOS uses the Mach-O executable format.

Mach-O files may represent:

- Executable applications.
- Dynamic libraries.
- Framework components.

During a defensive review, consider:

- Code-signing information.
- Bundle metadata.
- Architecture information.
- Gatekeeper-related assessment.
- File provenance.

### 2.4 Java and Web-Related Formats

Java and web environments use several archive and application formats.

| Format | General purpose |
|---|---|
| JAR | Java archive |
| WAR | Java web application archive |
| JSP | Java Server Pages |
| ASPX | ASP.NET web application |
| ASP | Classic ASP application |

These formats may contain application code, resources, configuration files, or other components.

A suspicious web-related artifact should be examined without deploying it to a production web server.

## 3. Transform Formats

Transform formats represent data in a language-oriented, textual, or raw form.

They do not necessarily represent standalone executable applications.

Examples include:

| Format | General representation |
|---|---|
| RAW | Raw byte-oriented data |
| C | C language representation |
| CSHARP | C# language representation |
| PYTHON | Python language representation |
| RUBY | Ruby language representation |
| PERL | Perl language representation |
| JAVA | Java language representation |
| POWERSHELL | PowerShell representation |
| HEX | Hexadecimal representation |
| NUM | Numeric representation |
| DW | Double-word representation |
| DWORD | Double-word representation |

### 3.1 Raw Representation

Raw output is a byte-oriented representation without an executable container supplied by the selected format.

It should not be confused with a complete operating-system executable.

### 3.2 Source-Code Representations

Some formats represent data using programming-language syntax.

Examples include C, C#, Python, Ruby, and Java.

A source-code representation is not automatically a complete or independently executable application.

Its behavior depends on the content, surrounding code, runtime, and execution environment.

### 3.3 Hexadecimal Representation

Hexadecimal is a base-16 representation.

It uses the following symbols:

`0 1 2 3 4 5 6 7 8 9 A B C D E F`

Hexadecimal is commonly used when examining binary data in logs, forensic reports, and debugging tools.

It is a representation of bytes, not an encryption mechanism.

## 4. Executable vs. Transform Formats

The most important distinction is the structure of the resulting representation.

| Characteristic | Executable formats | Transform formats |
|---|---|---|
| Primary purpose | Represent data in an executable or application-related structure | Represent data in another data or language form |
| Common examples | EXE, ELF, DLL, Mach-O | RAW, C, Python, HEX |
| Requires an execution environment | Usually, depending on format | Depends on the resulting representation |
| May be a standalone application | Yes, depending on the format | Not necessarily |
| Security risk | Potentially high | Depends on content and use |

Neither category should be considered safe merely because of its format.

## 5. Format Compatibility

Selecting or identifying a format requires more than recognizing a file extension.

A compatibility review should consider the following dimensions.

### 5.1 Operating-System Compatibility

The target operating system must support the relevant file structure and execution environment.

For example:

- PE is associated with Windows.
- ELF is commonly associated with Linux and Unix.
- Mach-O is associated with macOS.

These associations do not establish that every file of a given format will work on every system in that family.

### 5.2 Architecture Compatibility

An artifact may be associated with a particular processor architecture.

Common examples include:

- x86
- x64
- ARM
- MIPS

An architecture mismatch can prevent an application from running correctly.

### 5.3 Runtime Dependencies

Some formats depend on additional software.

Examples include:

- Java Runtime Environment.
- .NET runtime components.
- Python interpreter.
- PowerShell environment.
- Web application server.

A file's format alone does not reveal all runtime requirements.

### 5.4 File Extension vs. Actual Format

A file extension is a naming convention.

It does not guarantee the actual content or structure of a file.

For example, a file named `document.txt` could contain binary data.

During an investigation, verify the file's actual structure rather than trusting its name.

## 6. Defensive Format Identification

Security analysts may use several techniques to identify suspicious artifacts.

### 6.1 File Metadata

Review:

- File name.
- File size.
- Creation and modification timestamps.
- File extension.
- Available metadata.
- Collection source.

### 6.2 File Signatures

A file signature, sometimes called magic bytes, can help identify a file's actual format.

Examples of common file signatures include:

| Format | Example signature |
|---|---|
| PE | `4D 5A` (`MZ`) |
| ELF | `7F 45 4C 46` |
| ZIP | `50 4B 03 04` |
| PDF | `25 50 44 46` |

These are identification clues, not proof that a file is legitimate or harmless.

### 6.3 Cryptographic Hashes

A hash can help identify an artifact and detect changes.

Common algorithms include:

- SHA-256
- SHA-1
- MD5

SHA-256 is generally preferred for modern integrity verification.

### 6.4 Digital Signatures

Digital signatures can provide information about the publisher and whether signed content has changed.

However:

- A signed file is not automatically safe.
- A missing signature does not automatically prove malicious intent.
- The certificate's validity and publisher identity must be reviewed.

## 7. Safe Inspection Tools

The following tools can support defensive artifact identification.

| Tool | Purpose |
|---|---|
| `file` | Identifies probable file types |
| `sha256sum` | Calculates SHA-256 hashes |
| `strings` | Extracts printable strings |
| `xxd` | Displays hexadecimal representations |
| `readelf` | Inspects ELF metadata |
| `objdump` | Examines supported binary structures |
| `sigcheck` | Inspects Windows file signatures and metadata |
| VirusTotal | Provides reputation and detection information |

**Operational caution:** Do not upload confidential, proprietary, or sensitive files to public malware-analysis services without explicit authorization.

Static inspection is not a guarantee of safety. Findings should be interpreted in context.

## 8. Practical Exercise — Format Classification

### Exercise A: Review Available Formats

Use the read-only format-listing operation:

```bash
msfvenom --list formats
```

Identify:

- Executable format examples.
- Transform format examples.
- Formats associated with Windows.
- Formats associated with Linux.
- Formats associated with macOS.
- Formats associated with Java or web applications.

Do not generate any artifacts.

### Exercise B: Classify a Fictional Inventory

The following inventory is fictional.

| Artifact ID | File name | Reported extension |
|---|---|---|
| FMT-001 | backup-a.exe | `.exe` |
| FMT-002 | library-b.so | `.so` |
| FMT-003 | archive-c.war | `.war` |
| FMT-004 | sample-d.bin | `.bin` |
| FMT-005 | application-e.msi | `.msi` |
| FMT-006 | report-f.txt | `.txt` |

Complete the table:

| Artifact ID | Probable format | Evidence required | Confidence |
|---|---|---|---|
| FMT-001 | | | |
| FMT-002 | | | |
| FMT-003 | | | |
| FMT-004 | | | |
| FMT-005 | | | |
| FMT-006 | | | |

Remember: file extensions alone are insufficient to establish actual format.

### Exercise C: Compatibility Review

Consider this fictional assessment scenario:

An analyst receives an artifact identified as an ELF file. Its metadata indicates an ARM architecture, while the intended analysis workstation uses x64 architecture.

Answer:

1. What compatibility issue should be documented?
2. Does the architecture mismatch prove the file is malicious?
3. What additional metadata should be collected?
4. Why should the artifact remain unexecuted during this exercise?

### Exercise D: Evidence Record

Complete the following template for one fictional artifact.

| Field | Value |
|---|---|
| Assessment ID | |
| Artifact ID | |
| File name | |
| Reported extension | |
| Identified format | |
| Platform association | |
| Architecture | |
| File size | |
| SHA-256 | |
| Signature status | |
| Analysis method | |
| Confidence level | |
| Analyst notes | |

Use `Not assessed` where evidence is unavailable.

## 9. Common Mistakes

| Mistake | Explanation |
|---|---|
| Trusting file extensions | Extensions can be changed |
| Confusing executable and transform formats | Their output structures differ |
| Assuming RAW means harmless | Raw data can still contain dangerous content |
| Treating HEX as encryption | Hexadecimal is a representation |
| Ignoring architecture | Architecture affects compatibility |
| Ignoring runtime dependencies | Some formats require additional software |
| Trusting digital signatures blindly | Signed software can still be malicious |
| Executing unknown files | Execution can compromise the environment |

## 10. Knowledge Check

1. What is the purpose of an MSFVenom output format?
2. What is the difference between executable and transform formats?
3. Which format is commonly associated with Linux executables?
4. Which format is associated with macOS executables?
5. What is the general purpose of a DLL?
6. What does RAW represent?
7. Why is a file extension insufficient for format identification?
8. What is a file signature?
9. Does a valid digital signature guarantee that a file is harmless?
10. Why must architecture compatibility be considered?
11. What is the purpose of a SHA-256 hash?
12. Why should suspicious artifacts not be deployed to production systems?

## 11. Completion Checklist

- [ ] Understood MSFVenom output formats.
- [ ] Distinguished executable and transform formats.
- [ ] Identified common Windows formats.
- [ ] Identified common Linux formats.
- [ ] Identified common macOS formats.
- [ ] Reviewed Java and web-related formats.
- [ ] Understood platform compatibility.
- [ ] Understood architecture compatibility.
- [ ] Reviewed file signatures.
- [ ] Understood hash-based identification.
- [ ] Reviewed digital signature limitations.
- [ ] Completed the fictional format inventory.
- [ ] Completed the compatibility review.
- [ ] Prepared an artifact evidence record.
- [ ] Answered the knowledge check.

## 12. References

- [Rapid7 — How to Use MSFVenom](https://docs.metasploit.com/docs/using-metasploit/basics/how-to-use-msfvenom.html)
- [Rapid7 — How Payloads Work](https://docs.metasploit.com/docs/using-metasploit/basics/how-payloads-work.html)
- [Microsoft — PE Format](https://learn.microsoft.com/en-us/windows/win32/debug/pe-format)
- [System V ABI — ELF Specification](https://refspecs.linuxfoundation.org/elf/elf.pdf)
- [Apple — Mach-O Programming Topics](https://developer.apple.com/library/archive/documentation/DeveloperTools/Conceptual/MachOTopics/)

---

## Next Laboratory

**Lab 35 — Handler Configuration**

The next laboratory introduces handler concepts, their relationship with payload architecture, and the importance of documenting communication expectations safely.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
