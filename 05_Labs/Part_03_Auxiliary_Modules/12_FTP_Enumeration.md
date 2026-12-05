
# Lab 12 — FTP Enumeration

## Overview

File Transfer Protocol (FTP) is a network protocol designed to transfer files between clients and servers.

FTP enumeration is the process of collecting information about an FTP service, including its banner, software identification, connection behavior, and anonymous access configuration.

During an authorized security assessment, FTP enumeration helps identify exposed file transfer services and potentially insecure configurations.

Metasploit Framework provides auxiliary modules that can identify FTP services and inspect selected service characteristics.

In this laboratory, you will examine FTP service information, understand anonymous access, and document the server's configuration.

All exercises must be performed against explicitly authorized laboratory systems.

**Lab:** 12  
**Part:** 03 — Auxiliary Modules  
**Difficulty:** Beginner–Intermediate  
**Primary Tool:** Metasploit Framework  
**Focus:** FTP Enumeration

---

## Learning Objectives

By completing this laboratory, you will be able to:

- Explain the purpose of FTP.
- Understand active and passive FTP modes.
- Identify common FTP ports.
- Understand FTP control and data connections.
- Identify FTP server banners.
- Use Metasploit FTP auxiliary modules.
- Understand anonymous FTP access.
- Interpret FTP response codes.
- Inspect FTP service capabilities.
- Understand FTP security limitations.
- Compare Metasploit results with manual observations.
- Document FTP enumeration findings.

---

## 1. Laboratory Requirements

### Required Environment

| Component | Description |
|---|---|
| Attack Machine | Kali Linux |
| Target Machine | Linux or Windows FTP laboratory server |
| Metasploit | Installed and operational |
| Network | Isolated virtual network |
| Target Service | FTP |
| Authorization | Explicitly authorized target |

### Example Network Configuration

The following addresses are illustrative. Replace them with your actual laboratory configuration.

| Machine | Example Address |
|---|---|
| Attack Machine | `192.168.56.10` |
| FTP Server | `192.168.56.101` |
| FTP Port | `21/TCP` |

### Verify Connectivity

```bash
ping -c 4 192.168.56.101
```

Check FTP port availability:

```bash
nc -vz 192.168.56.101 21
```

A successful TCP connection indicates that the port is reachable. It does not establish that authentication or file transfer is permitted.

---

## 2. Understanding FTP

FTP stands for File Transfer Protocol.

It is used to transfer files between a client and a server.

FTP traditionally uses two separate connections:

1. Control connection.
2. Data connection.

### Control Connection

The control connection carries commands and server responses.

The standard FTP control port is TCP 21.

### Data Connection

The data connection carries directory listings and file transfer data.

Its behavior depends on whether active or passive FTP is being used.

### Common FTP Ports

| Port | Protocol | Description |
|---|---|---|
| 20 | TCP | Traditionally associated with active FTP data |
| 21 | TCP | FTP control connection |
| 990 | TCP | Common implicit FTPS port |
| 989 | TCP | Common implicit FTPS data port |

FTP data connections may use dynamically negotiated ports, particularly in passive mode.

### FTP vs FTPS vs SFTP

These protocols should not be confused.

| Protocol | Description |
|---|---|
| FTP | Traditional file transfer protocol |
| FTPS | FTP protected using TLS |
| SFTP | SSH File Transfer Protocol |

Important distinctions:

- FTPS is based on FTP with TLS protection.
- SFTP is a separate protocol that operates over SSH.
- SFTP does not use the FTP protocol or its normal control connection.

---

## 3. Understanding FTP Modes

FTP supports two common data connection modes.

### Active Mode

In active mode, the client informs the server where to establish the data connection.

The server initiates the data connection toward the client.

### Passive Mode

In passive mode, the server provides a data endpoint and the client initiates the data connection.

Passive mode is commonly used in modern network environments because it works more naturally with many client-side firewall configurations.

### Comparison

| Feature | Active FTP | Passive FTP |
|---|---|---|
| Data connection initiator | Server | Client |
| Client firewall considerations | Can be restrictive | Often easier |
| Server-side port configuration | Active data handling | Passive port range |
| Common usage | Legacy environments | Modern client environments |

---

## 4. Understanding FTP Response Codes

FTP servers respond to client commands using numeric status codes.

| Code | Meaning |
|---|---|
| 120 | Service ready in a specified time |
| 125 | Data connection already open |
| 150 | File status okay; opening data connection |
| 200 | Command successful |
| 220 | Service ready for a new user |
| 221 | Service closing control connection |
| 226 | Requested action completed |
| 230 | User logged in |
| 331 | Username accepted; password required |
| 425 | Cannot open data connection |
| 426 | Connection closed; transfer aborted |
| 530 | Not logged in |
| 550 | Requested action unavailable |

### Important Examples

A server greeting:

```text
220 FTP Server Ready
```

A request for authentication:

```text
331 Password required
```

A successful login:

```text
230 Login successful
```

An authentication failure:

```text
530 Login incorrect
```

These responses describe the FTP interaction. They do not independently establish whether the server is secure.

---

## 5. Preparing Metasploit

Start Metasploit:

```bash
msfconsole
```

Check the version:

```msf
version
```

Check database connectivity:

```msf
db_status
```

Search for FTP auxiliary modules:

```msf
search type:auxiliary scanner ftp
```

Search for the FTP version scanner:

```msf
search ftp_version
```

Inspect the module:

```msf
info auxiliary/scanner/ftp/ftp_version
```

Metasploit auxiliary modules can collect information and perform administrative tasks without necessarily exploiting a target.

---

## 6. Lab Exercise A — FTP Service Identification

### Objective

Identify the FTP service and collect its banner information.

### Module

```text
auxiliary/scanner/ftp/ftp_version
```

This module attempts to identify the FTP service by reading its banner.

### Step 1 — Select the Module

```msf
use auxiliary/scanner/ftp/ftp_version
```

### Step 2 — Inspect Options

```msf
show options
```

Review the target and port configuration.

### Step 3 — Configure the Target

```msf
set RHOSTS 192.168.56.101
set RPORT 21
```

Use the actual address of your authorized laboratory server.

### Step 4 — Execute the Scanner

```msf
run
```

### Example Output

```text
[+] 192.168.56.101:21 - FTP Banner: 220 ProFTPD Server Ready
[*] Auxiliary module execution completed
```

The output is illustrative. Your result depends on the server configuration.

### Step 5 — Interpret the Result

| Field | Example |
|---|---|
| Target | 192.168.56.101 |
| Port | 21/TCP |
| Service | FTP |
| Banner | ProFTPD Server Ready |
| Status | FTP response received |

### Exercise Questions

1. Was the FTP service reachable?
2. What banner did the server return?
3. Did the banner identify a software product?
4. Why might an FTP server hide its version?
5. Does a server banner prove the installed software version is accurate?

---

## 7. Lab Exercise B — Manual FTP Banner Inspection

### Objective

Compare Metasploit's FTP banner result with a direct connection.

### Step 1 — Connect Using Netcat

```bash
nc 192.168.56.101 21
```

A successful connection may display an FTP greeting.

Example:

```text
220 FTP Server Ready
```

### Step 2 — Send a Basic FTP Command

```text
FEAT
```

The server may return a list of supported features.

Example:

```text
211-Features:
 AUTH TLS
 UTF8
211 End
```

Feature availability depends on the FTP server.

### Step 3 — Close the Connection

```text
QUIT
```

### Step 4 — Compare Results

| Observation | Metasploit | Netcat |
|---|---|---|
| FTP service reachable | | |
| Server greeting | | |
| Software information | | |
| Additional features | | |

### Important Note

The `ftp_version` module primarily reads the service banner. The manual `FEAT` request provides additional information about advertised capabilities.

A server may require authentication for certain FTP commands.

---

## 8. Lab Exercise C — Anonymous FTP Access Assessment

### Objective

Understand whether the FTP server permits anonymous authentication.

Anonymous FTP allows access without a conventional personal account.

Some servers use an account named `anonymous` and accept an email-like password.

### Security Considerations

Anonymous access may be appropriate for intentionally public download repositories.

However, unrestricted anonymous access can create security risks if sensitive files or write permissions are exposed.

### Metasploit Module

The Metasploit FTP authentication scanner is:

```text
auxiliary/scanner/ftp/ftp_login
```

This module supports anonymous login testing through its `ANONYMOUS_LOGIN` option.

Because this is an authentication-testing module, use it only against a dedicated laboratory server configured specifically for this exercise.

Do not use credential lists, password guessing, or repeated authentication attempts.

### Step 1 — Inspect the Module

```msf
info auxiliary/scanner/ftp/ftp_login
```

### Step 2 — Select the Module

```msf
use auxiliary/scanner/ftp/ftp_login
```

### Step 3 — Inspect Options

```msf
show options
```

Review the available options and their default values.

### Step 4 — Configure the Laboratory Target

```msf
set RHOSTS 192.168.56.101
set RPORT 21
set ANONYMOUS_LOGIN true
```

Do not configure username or password wordlists.

### Step 5 — Execute the Controlled Check

```msf
run
```

### Example Output

A laboratory server that permits anonymous authentication may return an indication similar to:

```text
[+] 192.168.56.101:21 - Login Successful: anonymous
```

A server that does not permit it may reject the authentication attempt.

Actual output depends on the server and Metasploit version.

### Interpretation

| Result | Interpretation |
|---|---|
| Anonymous login successful | Anonymous authentication is permitted |
| Login rejected | The tested anonymous authentication was not accepted |
| Connection failed | The service could not be reached |
| No conclusive result | Additional configuration review is required |

### Important Restrictions

This exercise does not include:

- Password guessing.
- Credential list testing.
- Directory listing.
- File downloading.
- File uploading.
- Permission modification.
- Recursive share inspection.

The objective is to document the anonymous authentication configuration only.

### Exercise Questions

1. What is anonymous FTP?
2. Did the laboratory server permit anonymous authentication?
3. Why might an administrator intentionally enable anonymous access?
4. What risks arise when anonymous users receive write permissions?
5. Why should anonymous authentication be reviewed separately from file permissions?

---

## 9. Lab Exercise D — FTP Capability Assessment

### Objective

Understand the additional information that an FTP service may disclose.

FTP servers can advertise capabilities through commands such as:

- `FEAT`
- `SYST`
- `STAT`

### FEAT

The FEAT command requests a list of supported features.

Example:

```text
FEAT
```

Possible response:

```text
211-Features:
 AUTH TLS
 UTF8
 EPSV
211 End
```

### SYST

The SYST command requests system type information.

Example:

```text
SYST
```

Possible response:

```text
215 UNIX Type: L8
```

### STAT

The STAT command requests status information.

Example:

```text
STAT
```

The server may provide a status response, depending on its implementation and authentication state.

### Manual Inspection

Connect to the authorized FTP server:

```bash
nc 192.168.56.101 21
```

Then inspect the supported commands individually:

```text
FEAT
SYST
STAT
QUIT
```

Record the responses.

### Important Note

Not all FTP servers support every command or disclose the same information.

The absence of a response does not automatically indicate a vulnerability.

---

## 10. Lab Exercise E — FTP Database Integration

### Objective

Understand how Metasploit records discovered FTP service information.

Check the database:

```msf
db_status
```

Display recorded hosts:

```msf
hosts
```

Display recorded services:

```msf
services
```

Filter for FTP:

```msf
services -p 21
```

Review recorded notes:

```msf
notes
```

If the version scanner recorded a banner, inspect the relevant FTP service notes:

```msf
notes -t ftp.banner
```

### Why Database Integration Matters

The Metasploit database helps organize information collected during an assessment.

It can store:

- Host information.
- Discovered services.
- Service banners.
- Notes.
- Other assessment records.

This allows findings from different laboratories to be correlated.

### Exercise Questions

1. Was the FTP target recorded?
2. Was port 21 identified as an FTP service?
3. Was a banner recorded?
4. Why is it useful to preserve service information in a database?

---

## 11. Understanding FTP Security Risks

FTP has several security limitations.

### 1. Unencrypted Authentication

Traditional FTP does not encrypt credentials.

If used without additional protection, authentication information may be exposed to network observation.

### 2. Unencrypted Data Transfer

Traditional FTP does not encrypt transferred files.

Sensitive information may be exposed when transferred over untrusted networks.

### 3. Anonymous Access

Anonymous authentication may expose files or resources that should not be publicly accessible.

### 4. Excessive Permissions

Write access to public FTP directories can create unwanted security and integrity risks.

### 5. Unnecessary Service Exposure

FTP services exposed to networks that do not require them increase the attack surface.

### Defensive Recommendations

- Prefer SFTP or properly configured FTPS where appropriate.
- Disable anonymous access unless explicitly required.
- Restrict anonymous permissions.
- Disable unnecessary FTP services.
- Restrict access using network controls.
- Monitor authentication activity.
- Keep FTP server software updated.
- Avoid storing sensitive files in publicly accessible directories.

---

## 12. Result Interpretation

Consider the following example:

```text
Target: 192.168.56.101
Port: 21/TCP
Service: FTP
Banner: ProFTPD Server Ready
Anonymous Authentication: Permitted
Advertised Features: AUTH TLS, UTF8
```

### Valid Observations

- The target exposes an FTP service on TCP port 21.
- The service returned an FTP banner.
- The server advertised selected FTP capabilities.
- Anonymous authentication was accepted in the laboratory test.

### What Cannot Be Concluded

- That the server is vulnerable.
- That the server exposes sensitive files.
- That anonymous users can upload files.
- That all FTP communication is unencrypted.
- That the server software version is accurate.
- That the server has no additional security controls.

Additional configuration review is necessary before assigning security impact.

---

## 13. Troubleshooting

| Problem | Possible Cause | Suggested Check |
|---|---|---|
| Connection refused | FTP service is unavailable | Verify the service |
| Connection timeout | Firewall or routing issue | Check connectivity |
| No banner received | Server behavior or connection issue | Verify FTP port |
| Anonymous login rejected | Anonymous access disabled | Review server policy |
| FEAT not supported | Server does not implement the command | Inspect available capabilities |
| SYST unavailable | Server restricts system information | Review server configuration |
| TLS negotiation failure | FTPS configuration issue | Inspect TLS settings |
| Database unavailable | Database service disconnected | Check `db_status` |
| Unexpected response | Client/server implementation differences | Compare manual and Metasploit results |

### Useful Metasploit Commands

```msf
search type:auxiliary scanner ftp
info auxiliary/scanner/ftp/ftp_version
info auxiliary/scanner/ftp/ftp_login
show options
show advanced
back
```

---

## 14. Practical Challenge

### Scenario

You are conducting an authorized FTP configuration assessment against an isolated laboratory FTP server.

Your task is to identify the service, inspect its advertised capabilities, and document anonymous authentication behavior.

### Requirements

**Task 1 — Service Verification**

Verify that FTP is reachable on the expected port.

**Task 2 — Banner Identification**

Use the FTP version scanner to collect the server banner.

**Task 3 — Manual Verification**

Compare the banner with a direct connection.

**Task 4 — Capability Inspection**

Review FEAT, SYST, and STAT responses where supported.

**Task 5 — Anonymous Access Assessment**

Perform one controlled anonymous authentication check against the dedicated laboratory server.

**Task 6 — Database Review**

Inspect the recorded FTP service and notes.

**Task 7 — Reporting**

Create a consolidated FTP enumeration report.

### Completion Checklist

- [ ] Verified target authorization.
- [ ] Confirmed FTP service availability.
- [ ] Identified the FTP banner.
- [ ] Compared Metasploit and manual results.
- [ ] Inspected supported FTP capabilities.
- [ ] Assessed anonymous authentication.
- [ ] Avoided credential guessing.
- [ ] Avoided file transfers and modifications.
- [ ] Reviewed Metasploit database records.
- [ ] Documented findings and limitations.

---

## 15. FTP Enumeration Report Template

Create:

`ftp-enumeration-report.md`

```markdown
# FTP Enumeration Report

## 1. Assessment Information

Assessment Name:
Assessment Date:
Analyst:
Target IP:
Authorization Reference:

## 2. Target Information

Target Host:
FTP Port:
Service Status:
Connection Result:

## 3. FTP Service Identification

Metasploit Module:
FTP Banner:
Identified Software:
Reported Version:
Manual Verification:

## 4. FTP Capabilities

| Command | Supported | Observed Response |
|---|---|---|
| FEAT | | |
| SYST | | |
| STAT | | |

Advertised Features:
Additional Information:

## 5. Anonymous Authentication

Anonymous Login Tested:
Result:
Authentication Response:
Testing Scope:
Limitations:

## 6. FTP Security Configuration

Traditional FTP or FTPS:
TLS Availability:
Anonymous Access:
Service Exposure:
Additional Observations:

## 7. Metasploit Database

Database Status:
Workspace:
Recorded Host:
Recorded FTP Service:
Recorded Banner Note:

## 8. Findings

Observation 1:
Evidence:
Potential Impact:
Recommended Review:

Observation 2:
Evidence:
Potential Impact:
Recommended Review:

## 9. Recommendations

Disable unnecessary FTP services.
Prefer secure file transfer protocols.
Restrict anonymous access.
Review directory permissions.
Restrict network exposure.
Monitor authentication activity.
Keep server software updated.

## 10. Limitations

Unavailable Information:
Authentication Restrictions:
Network Restrictions:
Additional Validation Required:

## 11. Conclusion

Summarize the observed FTP configuration.

## 12. Authorization Statement

All testing was restricted to explicitly
authorized laboratory systems.
```

---

## 16. Knowledge Check

Answer these questions before moving to the next laboratory.

1. What does FTP stand for?
2. Which TCP port is commonly used for FTP control communication?
3. What is the difference between the control and data connections?
4. What is the difference between active and passive FTP?
5. What is the difference between FTP, FTPS, and SFTP?
6. What does FTP response code 220 indicate?
7. What does FTP response code 230 indicate?
8. Which Metasploit module identifies FTP server banners?
9. What is anonymous FTP?
10. Why can traditional FTP expose authentication information?
11. Does anonymous login success prove that anonymous users can upload files?
12. Why should FTP services be restricted to networks that require them?

### Suggested Answers

1. File Transfer Protocol.
2. TCP port 21.
3. The control connection carries commands and responses; the data connection carries transferred data and directory listings.
4. Active FTP has the server initiate the data connection; passive FTP has the client initiate it.
5. FTPS protects FTP with TLS; SFTP is a separate protocol operating over SSH.
6. The FTP service is ready for a new user.
7. The user has logged in successfully.
8. `auxiliary/scanner/ftp/ftp_version`.
9. A form of FTP authentication that permits access using an anonymous account.
10. Traditional FTP does not encrypt authentication traffic.
11. No. Authentication and file permissions are separate controls.
12. To reduce unnecessary network exposure and attack surface.

---

## 17. Completion Criteria

This laboratory is complete when you can:

- Explain FTP fundamentals.
- Identify common FTP ports.
- Understand active and passive modes.
- Use the FTP version scanner.
- Inspect FTP server banners.
- Understand FTP capabilities.
- Assess anonymous authentication in an authorized environment.
- Interpret FTP response codes.
- Review Metasploit database records.
- Produce a structured FTP enumeration report.

**Recommended passing score:** 80% on the knowledge check.

---

## 18. Official References

- [Rapid7 — FTP Version Scanner](https://github.com/rapid7/metasploit-framework/blob/master/modules/auxiliary/scanner/ftp/ftp_version.rb)
- [Rapid7 — FTP Authentication Scanner](https://github.com/rapid7/metasploit-framework/blob/master/modules/auxiliary/scanner/ftp/ftp_login.rb)
- [Rapid7 — Metasploit Framework](https://github.com/rapid7/metasploit-framework)
- [RFC 959 — File Transfer Protocol](https://www.rfc-editor.org/rfc/rfc959)
- [RFC 2428 — FTP Extensions for IPv6 and NATs](https://www.rfc-editor.org/rfc/rfc2428)
- [RFC 4217 — Securing FTP with TLS](https://www.rfc-editor.org/rfc/rfc4217)
- [OpenSSH — SFTP](https://www.openssh.com/)

---

## Next Lab

**Lab 13 — SSH Enumeration**

In the next laboratory, you will explore SSH services, identify server banners, inspect protocol information, and document SSH configuration observations using authorized laboratory systems.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
