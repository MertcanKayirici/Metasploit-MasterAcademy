
# 27. Payload Validation

## 1. Introduction

Payload validation is the process of verifying that a generated artifact matches its expected properties and can be safely evaluated in its intended laboratory environment.

Generating an artifact successfully does not necessarily mean that the artifact is valid, compatible, complete, or suitable for testing.

A professional validation process examines multiple dimensions:

- Payload configuration.
- Platform and architecture.
- Output format.
- File integrity.
- Runtime dependencies.
- Static structure.
- Laboratory compatibility.
- Documentation and reproducibility.

This lesson brings together the concepts introduced in the previous MSFVenom lessons.

> **Learning Objective:** Develop a structured payload validation workflow using static inspection, metadata analysis, integrity checks, and controlled laboratory testing.

---

## 2. What Is Payload Validation?

Payload validation is a quality-assurance process applied to generated payload artifacts.

It answers questions such as:

1. Was the artifact generated successfully?
2. Does the file exist?
3. Does its actual format match the expected format?
4. Does its architecture match the intended environment?
5. Are required dependencies available?
6. Is the artifact complete and uncorrupted?
7. Can its properties be documented and reproduced?

### Generation vs. Validation

| Generation | Validation |
|---|---|
| Produces an artifact | Examines the artifact |
| Uses selected payload settings | Checks expected properties |
| Produces output | Verifies output integrity |
| Reports generation errors | Identifies compatibility problems |
| Creates a test artifact | Documents its suitability for testing |

**Important:** A successful generation message is not proof of successful validation.

---

## 3. The Validation Lifecycle

A structured validation lifecycle helps prevent assumptions and inconsistent results.

```text
Define Laboratory Requirements
             |
             v
Review Payload Configuration
             |
             v
Generate Laboratory Artifact
             |
             v
Confirm File Existence
             |
             v
Identify Actual File Format
             |
             v
Inspect Architecture
             |
             v
Calculate Integrity Hash
             |
             v
Review Dependencies
             |
             v
Perform Static Analysis
             |
             v
Controlled Laboratory Assessment
             |
             v
Document Findings
```

Each stage has a specific purpose.

A failed validation stage should be investigated before moving forward.

---

## 4. Configuration Validation

The first stage is reviewing the configuration used to generate the artifact.

### 4.1 Payload Identification

Confirm that the selected payload exists in the installed framework.

Metasploit provides informational commands:

```bash
msfvenom --list payloads
```

To inspect the options associated with a selected payload:

```bash
msfvenom --list-options
```

The exact available options depend on the selected payload and installed framework version.

### 4.2 Platform Validation

Review the intended operating system.

Examples include:

- Windows
- Linux
- Android
- macOS

A payload intended for one platform should not be assumed to be compatible with another.

### 4.3 Architecture Validation

Architecture describes the processor environment expected by the artifact.

Common identifiers include:

| Architecture | Description |
|---|---|
| x86 | 32-bit Intel-compatible architecture |
| x64 | 64-bit x86 architecture |
| ARM | ARM processor architecture |
| AARCH64 | 64-bit ARM architecture |

Check the available architecture identifiers:

```bash
msfvenom --list archs
```

### 4.4 Output Format Validation

The requested format must be supported by the selected payload.

Inspect the installed framework's format list:

```bash
msfvenom --list formats
```

Do not assume that every format is supported by every payload.

---

## 5. File Existence and Basic Integrity

After an artifact has been generated in an authorized laboratory, verify that the expected output exists.

### Linux

```bash
ls -lh sample.bin
```

This provides basic information about the file, including its size.

Check file metadata:

```bash
stat sample.bin
```

### Windows PowerShell

```powershell
Get-Item .\sample.bin
```

Inspect the file's metadata:

```powershell
Get-Item .\sample.bin | Format-List Name, Length, CreationTime, LastWriteTime
```

### What to Check

| Property | Purpose |
|---|---|
| File existence | Confirms that output was created |
| File size | Helps identify empty or unexpectedly small files |
| File permissions | Shows access characteristics |
| Timestamps | Supports investigation and record keeping |
| Filename | Identifies the artifact in documentation |

An existing file is not necessarily a valid artifact.

---

## 6. Actual File Format Validation

The next step is identifying the actual file format.

Do not rely exclusively on the extension.

### Linux File Identification

```bash
file sample.bin
```

Possible identification categories include:

- PE executable.
- ELF executable.
- ELF shared object.
- Text file.
- Binary data.
- Unknown file type.

### Why This Matters

Consider this example:

```text
sample.exe
```

The extension suggests a Windows executable.

However, the file might contain:

- Raw binary data.
- An incomplete executable.
- An unrelated file format.
- Corrupted content.

The actual file structure must be examined.

### Format-Specific Inspection

| Format | Example Tool | Inspection Focus |
|---|---|---|
| PE | Detect It Easy | Headers and sections |
| ELF | readelf | ELF headers and sections |
| Mach-O | otool | Load commands and architecture |
| APK | APKTool | Package structure |
| Scripts | Text editor | Source content and dependencies |
| Raw | Hex editor | Byte structure |

Static inspection helps establish whether an artifact resembles its expected format.

---

## 7. Architecture Validation

An artifact can have a valid file format but still be incompatible with the intended processor architecture.

For example:

- A valid x86 executable may not be suitable for an x64-only environment without appropriate compatibility support.
- A valid ARM artifact is not automatically compatible with an x86 processor.
- A script may not have a native CPU architecture requirement but can still depend on a specific runtime.

### ELF Architecture Inspection

For ELF files, use:

```bash
readelf -h sample.elf
```

Relevant information includes:

- Class.
- Data encoding.
- Machine.
- Type.
- Entry point.

### Architecture Validation Table

| Property | Expected | Observed | Result |
|---|---|---|---|
| Platform | Linux | Linux | Match |
| Architecture | x86-64 | x86-64 | Match |
| Format | ELF | ELF | Match |
| Runtime | Required dependencies | Pending inspection | Pending |

A complete validation should distinguish confirmed matches from properties that have not yet been checked.

---

## 8. File Integrity and Hash Validation

Cryptographic hashes provide a way to identify artifacts and detect changes.

Common algorithms include:

- SHA-256.
- SHA-512.
- SHA-1.
- MD5.

For security documentation, SHA-256 is a suitable default for recording artifact identity.

### Linux

```bash
sha256sum sample.bin
```

### Windows PowerShell

```powershell
Get-FileHash .\sample.bin -Algorithm SHA256
```

### Example Record

```text
Artifact: sample.bin
Algorithm: SHA-256
Hash: [recorded digest]
Status: Recorded
```

### Why Hashes Matter

Hashes can help with:

1. Identifying an artifact.
2. Detecting accidental modifications.
3. Comparing copies.
4. Maintaining evidence records.
5. Supporting reproducibility.

### Important Limitation

A matching hash proves that two files have matching content with extremely high confidence.

It does not prove that the artifact is safe, functional, or compatible.

---

## 9. Dependency Validation

Some artifacts depend on additional software components.

These may include:

- Runtime libraries.
- Interpreters.
- Framework components.
- Operating system services.
- Application dependencies.

### Dependency Categories

| Category | Example |
|---|---|
| Runtime | Python runtime |
| Native library | Shared library |
| Framework | .NET runtime |
| Operating system | Required system component |
| Application | Compatible host application |

### ELF Dependency Inspection

For trusted, non-executed ELF samples, dependency information can be inspected using:

```bash
readelf -d sample.elf
```

This can reveal dynamic section information, including references to shared libraries.

### Dependency Questions

- Are the required libraries available?
- Are their versions compatible?
- Is the runtime installed?
- Does the artifact require additional configuration?
- Are there architecture differences between the artifact and its dependencies?

Do not execute unknown artifacts simply to discover their dependencies.

---

## 10. Static Analysis

Static analysis examines an artifact without executing it.

It is an important first step when evaluating potentially dangerous files.

### Static Analysis Areas

| Area | What to Examine |
|---|---|
| File headers | Expected file signature |
| Sections | Structure and metadata |
| Imports | Referenced libraries and functions |
| Strings | Readable embedded content |
| Architecture | Processor compatibility |
| Dependencies | Required external components |
| Hashes | Artifact identity |
| Metadata | Compiler and build information, when available |

### Example: ELF Inspection

```bash
readelf -h sample.elf
```

```bash
readelf -S sample.elf
```

These commands inspect ELF headers and section information.

### Example: Strings Inspection

```bash
strings sample.bin
```

This can reveal readable strings embedded in a file.

However, strings output is incomplete evidence. Binary content, encoding, compression, and other transformations can limit what is visible.

### Static Analysis Limitations

Static analysis cannot prove that an artifact is harmless.

It may not reveal:

- Runtime-only behavior.
- Dynamically generated content.
- Environment-dependent behavior.
- Every dependency.
- Every execution path.

Static analysis should be treated as one component of a broader validation process.

---

## 11. Controlled Laboratory Assessment

Dynamic assessment involves observing an artifact in a controlled environment.

It should only be performed when the test is explicitly authorized.

### Laboratory Requirements

A suitable environment should provide:

- An isolated virtual machine or emulator.
- No unnecessary access to production systems.
- Controlled networking.
- Snapshots or recovery points.
- Monitoring and logging.
- A documented test scope.
- A cleanup procedure.

### Recommended Monitoring Areas

| Area | Observation |
|---|---|
| Process activity | Unexpected process creation |
| Network activity | Unexpected outbound or inbound connections |
| File activity | Unexpected file changes |
| System logs | Errors and relevant events |
| Resource usage | Unusual CPU or memory consumption |

### Safe Testing Principles

1. Never test unknown artifacts on a primary workstation.
2. Use isolated environments.
3. Keep test data separate from personal or production data.
4. Monitor the environment.
5. Stop testing when unexpected behavior occurs.
6. Preserve relevant evidence.
7. Restore the laboratory environment after testing.

This academy does not require executing payloads on third-party systems or demonstrating unauthorized access.

---

## 12. Validation Results and Status

A useful validation report should distinguish successful checks from incomplete checks.

### Suggested Status Values

| Status | Meaning |
|---|---|
| PASS | The property was verified |
| FAIL | The property did not meet requirements |
| PENDING | The property has not been checked |
| NOT APPLICABLE | The property does not apply |
| INCONCLUSIVE | Available evidence is insufficient |

### Example Validation Matrix

| Validation Item | Status | Notes |
|---|---|---|
| Payload identification | PASS | Confirmed |
| Platform | PASS | Expected platform |
| Architecture | PASS | Matches expected architecture |
| File existence | PASS | Artifact present |
| File format | PASS | Identified through static inspection |
| SHA-256 | PASS | Recorded |
| Dependencies | PENDING | Further inspection required |
| Static analysis | PASS | Initial inspection completed |
| Dynamic assessment | NOT APPLICABLE | Not required for this exercise |

A report should never mark a property as PASS without supporting evidence.

---

## 13. Common Validation Failures

| Failure | Possible Cause | Recommended Action |
|---|---|---|
| File does not exist | Incorrect output location or generation failure | Review output records |
| File is empty | Incomplete output or unexpected input | Inspect generation results |
| Wrong file format | Incorrect format selection | Compare actual and expected formats |
| Architecture mismatch | Incompatible target architecture | Inspect binary metadata |
| Missing dependency | Required library or runtime unavailable | Review dependency information |
| Corrupted artifact | Incomplete transfer or modification | Compare hashes and original copies |
| Unexpected file size | Packaging or generation differences | Review artifact metadata |
| Inconclusive static analysis | Insufficient inspection evidence | Use additional safe analysis methods |

### Troubleshooting Principle

Investigate the earliest failed validation stage first.

For example, there is little value in investigating runtime dependencies before confirming that the artifact is a valid file of the expected type.

---

## 14. Payload Validation Report Template

Use this template to document a laboratory artifact.

```markdown
# Payload Validation Report

## 1. General Information

- Artifact Name:
- Validation Date:
- Analyst:
- Laboratory:
- Framework Version:

## 2. Expected Configuration

- Payload Identifier:
- Target Platform:
- Target Architecture:
- Expected Output Format:

## 3. File Information

- Actual Filename:
- File Size:
- Detected Format:
- SHA-256:

## 4. Compatibility Assessment

- Platform Compatibility:
- Architecture Compatibility:
- Format Compatibility:
- Runtime Dependencies:

## 5. Static Analysis

- Inspection Tools:
- Header Inspection:
- Section Inspection:
- Embedded Strings:
- Additional Findings:

## 6. Validation Results

| Validation Item | Status | Evidence |
|---|---|---|
| File existence | | |
| File format | | |
| Architecture | | |
| Integrity hash | | |
| Dependencies | | |
| Static analysis | | |

## 7. Limitations

- Unverified Properties:
- Missing Evidence:
- Environmental Constraints:

## 8. Final Assessment

- Overall Result:
- Findings:
- Recommendations:
```

---

## 15. Best Practices

Follow these practices when working with MSFVenom in an authorized laboratory.

### Configuration

- Verify payload identifiers against the installed framework.
- Review payload options before testing.
- Confirm platform and architecture requirements.
- Check output format support.
- Record the framework version.

### Artifact Handling

- Use dedicated laboratory directories.
- Keep original artifacts unchanged.
- Calculate SHA-256 hashes.
- Record file metadata.
- Avoid executing unknown artifacts.

### Analysis

- Begin with static inspection.
- Verify the actual file format.
- Inspect architecture and dependencies.
- Distinguish confirmed findings from assumptions.
- Use isolated environments for any authorized dynamic assessment.

### Documentation

- Record the expected configuration.
- Preserve relevant evidence.
- Document failed checks.
- Include tool versions.
- Make validation results reproducible.

---

## 16. Practical Exercises

### Exercise 1: Validation Planning

Create a validation checklist for a hypothetical Linux ELF artifact.

Include:

- File identification.
- Architecture inspection.
- Integrity verification.
- Dependency inspection.
- Static analysis.

Do not execute the artifact.

### Exercise 2: Identify the Problem

A laboratory report contains these results:

```text
Expected Format: ELF
Detected Format: PE32
Expected Architecture: x86-64
Detected Architecture: x86
SHA-256: Recorded
```

Answer:

1. Which validation checks failed?
2. Does the recorded hash establish compatibility?
3. What additional evidence should be collected?
4. Should the artifact be marked PASS?

### Exercise 3: Hash Comparison

Using a harmless sample file:

```bash
sha256sum sample.bin
```

Copy the file to another location and calculate its hash again.

Explain what matching and different hashes indicate.

### Exercise 4: Static Inspection

For a trusted sample ELF file, inspect:

```bash
file sample.elf
```

```bash
readelf -h sample.elf
```

```bash
readelf -S sample.elf
```

Document:

- Detected format.
- Architecture.
- ELF class.
- Number and names of sections, where available.
- Any unexpected findings.

### Exercise 5: Write a Validation Report

Complete the report template in Section 14.

Your report must distinguish:

- Verified properties.
- Failed checks.
- Pending checks.
- Inconclusive findings.

---

## 17. Knowledge Check

### Question 1

What is the main purpose of payload validation?

A. To increase payload size  
B. To verify artifact properties and compatibility  
C. To change the target operating system  
D. To replace the framework  

### Question 2

Does successful payload generation guarantee that the artifact is valid?

A. Yes  
B. No  

### Question 3

Which command calculates a SHA-256 hash on Linux?

A. `file`  
B. `stat`  
C. `sha256sum`  
D. `readelf`  

### Question 4

Which tool can inspect ELF headers?

A. `readelf`  
B. `mkdir`  
C. `whoami`  
D. `ping`  

### Question 5

What does static analysis mean?

A. Executing an artifact  
B. Examining an artifact without executing it  
C. Installing an artifact  
D. Connecting to a remote system  

### Question 6

Does a matching SHA-256 hash prove that an artifact is harmless?

A. Yes  
B. No  

### Question 7

What should be checked when an artifact has an unexpected architecture?

A. Only the filename  
B. Binary architecture metadata  
C. The desktop wallpaper  
D. The file's directory name  

### Question 8

Where should potentially dangerous artifacts be assessed?

A. Production systems  
B. Personal workstations  
C. Isolated and authorized laboratory environments  
D. Public computers  

### Question 9

What does PENDING mean in a validation report?

A. The check passed  
B. The check failed  
C. The check has not yet been completed  
D. The property is irrelevant  

### Question 10

What should a professional validation report include?

A. Only the artifact name  
B. Only the generation date  
C. Configuration, evidence, validation results, and limitations  
D. Only the file extension  

---

## 18. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | B |
| 3 | C |
| 4 | A |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | C |
| 9 | C |
| 10 | C |

### Exercise Answers

**Exercise 2**

1. The detected format and architecture do not match the expected values.
2. No. A hash identifies file contents; it does not establish compatibility.
3. File headers, platform metadata, architecture information, and generation records.
4. No. The artifact should be marked FAIL for the specified format and architecture checks.

**Exercise 3**

- Matching hashes indicate that the files have matching contents with extremely high confidence.
- Different hashes indicate that the contents differ, although the reason must be investigated.

**Exercise 4**

The report should contain the actual values returned by the inspection tools. Do not invent values or mark uninspected properties as verified.

---

## 19. Key Takeaways

- Payload generation and payload validation are separate processes.
- A successful generation message does not guarantee a valid artifact.
- Configuration, platform, architecture, and output format must be checked.
- File extensions do not prove actual file formats.
- SHA-256 supports artifact identification and integrity verification.
- Dependencies should be inspected without executing unknown files.
- Static analysis is an essential first validation stage.
- Dynamic assessment requires an authorized, isolated environment.
- Validation reports must distinguish confirmed evidence from assumptions.
- Reproducibility and documentation are part of professional security testing.

---

## 20. References

- [Rapid7 — How to Use MSFVenom](https://docs.metasploit.com/docs/using-metasploit/basics/how-to-use-msfvenom.html)
- [Rapid7 — Metasploit Framework](https://github.com/rapid7/metasploit-framework)
- [Rapid7 — How Payloads Work](https://github.com/rapid7/metasploit-framework/blob/master/docs/metasploit-framework.wiki/How-payloads-work.md)
- [Rapid7 — The Payload Generator](https://docs.rapid7.com/metasploit/the-payload-generator/)
- [Microsoft — PE Format](https://learn.microsoft.com/en-us/windows/win32/debug/pe-format)
- [ELF Specification](https://refspecs.linuxfoundation.org/elf/elf.pdf)
- [NIST — Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
