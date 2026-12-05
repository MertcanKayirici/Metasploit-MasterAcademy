
# Lab 13 — SSH Enumeration

## Overview

Secure Shell (SSH) is a cryptographic network protocol used to securely access and manage remote systems.

SSH enumeration is the process of collecting information about an SSH service, including its software banner, protocol version, host key fingerprints, and supported cryptographic algorithms.

During an authorized security assessment, SSH enumeration helps administrators identify exposed remote access services and evaluate their configuration.

Metasploit Framework provides an auxiliary scanner that can identify SSH server versions and inspect supported encryption settings.

In this laboratory, you will examine SSH service information, review cryptographic configuration, and document potential configuration concerns.

All exercises must be performed against explicitly authorized laboratory systems.

**Lab:** 13  
**Part:** 03 — Auxiliary Modules  
**Difficulty:** Beginner–Intermediate  
**Primary Tool:** Metasploit Framework  
**Focus:** SSH Enumeration

---

## Learning Objectives

By completing this laboratory, you will be able to:

- Explain the purpose of SSH.
- Identify common SSH ports.
- Understand SSH protocol versions.
- Identify SSH server banners.
- Understand SSH host keys and fingerprints.
- Inspect supported cryptographic algorithms.
- Understand key exchange algorithms.
- Understand encryption and MAC algorithms.
- Use Metasploit SSH auxiliary modules.
- Identify potentially deprecated cryptographic algorithms.
- Compare Metasploit results with manual observations.
- Document SSH service configuration.

---

## 1. Laboratory Requirements

### Required Environment

| Component | Description |
|---|---|
| Attack Machine | Kali Linux |
| Target Machine | Linux or Windows SSH laboratory server |
| Metasploit | Installed and operational |
| Network | Isolated virtual network |
| Target Service | SSH |
| Authorization | Explicitly authorized target |

### Example Network Configuration

The following addresses are illustrative. Replace them with your actual laboratory configuration.

| Machine | Example Address |
|---|---|
| Attack Machine | `192.168.56.10` |
| SSH Server | `192.168.56.101` |
| SSH Port | `22/TCP` |

### Verify Connectivity

```bash
ping -c 4 192.168.56.101
```

Check SSH port availability:

```bash
nc -vz 192.168.56.101 22
```

A successful TCP connection indicates that the port is reachable. It does not prove that authentication is possible or that the service is correctly configured.

---

## 2. Understanding SSH

SSH stands for Secure Shell.

It provides encrypted communication between a client and a server.

Common SSH use cases include:

- Remote system administration.
- Secure command-line access.
- Secure file transfer through SFTP.
- Port forwarding.
- Secure tunneling.
- Remote automation.

### Common SSH Ports

| Port | Protocol | Description |
|---|---|---|
| 22 | TCP | Default SSH port |
| Custom TCP port | SSH | Administratively configured alternative |

SSH does not have to operate on port 22. Administrators can configure another port.

### SSH Protocol Versions

| Version | Description |
|---|---|
| SSH-1 | Legacy protocol version; obsolete |
| SSH-2 | Modern protocol version |

SSH-2 provides significant security improvements over SSH-1.

Modern SSH deployments should use SSH-2.

---

## 3. Understanding SSH Connection Components

SSH uses several components to establish a secure connection.

### 3.1 Identification Exchange

The client and server exchange identification strings.

Example:

```text
SSH-2.0-OpenSSH_9.6
```

This string indicates:

- SSH protocol identifier: `SSH-2.0`
- Server software identification: `OpenSSH_9.6`

The banner may disclose software information, although administrators can modify or hide parts of it.

### 3.2 Key Exchange

Key exchange establishes shared cryptographic material for the connection.

Examples of algorithms include:

- `curve25519-sha256`
- `diffie-hellman-group14-sha256`
- `ecdh-sha2-nistp256`

The actual supported algorithms depend on the SSH implementation and configuration.

### 3.3 Host Keys

Host keys allow clients to verify the identity of an SSH server.

Common host key algorithms include:

| Algorithm | Description |
|---|---|
| Ed25519 | Modern public-key algorithm |
| RSA | Widely supported public-key algorithm |
| ECDSA | Elliptic-curve public-key algorithm |
| DSA | Legacy algorithm; generally deprecated |

A host key fingerprint is a compact representation used to identify a server key.

### 3.4 Encryption Algorithms

Encryption algorithms protect SSH session data.

Examples include:

- AES-128-CTR
- AES-256-CTR
- AES-GCM
- ChaCha20-Poly1305

### 3.5 Message Authentication

Message authentication mechanisms help protect the integrity of SSH communication.

Common examples include:

- HMAC-SHA2-256
- HMAC-SHA2-512
- UMAC

The availability of an algorithm does not necessarily mean it is selected for every connection.

---

## 4. Preparing Metasploit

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

Search for SSH auxiliary modules:

```msf
search type:auxiliary scanner ssh
```

Search specifically for SSH version detection:

```msf
search ssh_version
```

Inspect the module:

```msf
info auxiliary/scanner/ssh/ssh_version
```

The primary module in this laboratory is:

```text
auxiliary/scanner/ssh/ssh_version
```

This module identifies SSH server versions and can inspect cryptographic settings.

---

## 5. Lab Exercise A — SSH Service Identification

### Objective

Identify the SSH service and collect its server identification string.

### Module

```text
auxiliary/scanner/ssh/ssh_version
```

### Step 1 — Select the Module

```msf
use auxiliary/scanner/ssh/ssh_version
```

### Step 2 — Inspect Options

```msf
show options
```

Important options:

| Option | Description |
|---|---|
| `RHOSTS` | Authorized target address or range |
| `RPORT` | SSH service port |
| `TIMEOUT` | SSH probe timeout |
| `EXTENDED_CHECKS` | Enables additional cryptographic checks |

### Step 3 — Configure the Target

```msf
set RHOSTS 192.168.56.101
set RPORT 22
```

Use the actual address and port of your laboratory server.

### Step 4 — Execute the Scanner

```msf
run
```

### Example Output

```text
[*] 192.168.56.101 - SSH server version: SSH-2.0-OpenSSH_9.6
[*] Auxiliary module execution completed
```

The output is illustrative.

### Step 5 — Interpret the Result

| Field | Example |
|---|---|
| Target | 192.168.56.101 |
| Port | 22/TCP |
| Protocol | SSH-2.0 |
| Software | OpenSSH |
| Version String | OpenSSH_9.6 |

### Exercise Questions

1. Was the SSH service reachable?
2. Which protocol identifier was returned?
3. Which SSH implementation was identified?
4. Why might the banner not represent the exact installed software version?
5. Does identifying an older version automatically prove a vulnerability?

---

## 6. Lab Exercise B — SSH Cryptographic Configuration

### Objective

Inspect the cryptographic algorithms advertised by the SSH server.

The `ssh_version` module can perform extended cryptographic checks.

### Step 1 — Select the Module

```msf
use auxiliary/scanner/ssh/ssh_version
```

### Step 2 — Inspect Options

```msf
show options
```

Locate:

```text
EXTENDED_CHECKS
```

This option enables additional cryptographic checks and is enabled by default in the documented module configuration.

### Step 3 — Configure the Target

```msf
set RHOSTS 192.168.56.101
set RPORT 22
set EXTENDED_CHECKS true
```

### Step 4 — Execute the Scanner

```msf
run
```

### Example Output

```text
[*] 192.168.56.101 - SSH server version: SSH-2.0-OpenSSH_9.6

[*] 192.168.56.101 - Server Information and Encryption

Type                       Value
----                       -----
encryption.compression     none
encryption.encryption      aes256-ctr
encryption.encryption      chacha20-poly1305@openssh.com
encryption.host_key        ssh-ed25519
encryption.key_exchange    curve25519-sha256
encryption.hmac            hmac-sha2-256
```

The output is illustrative. Actual results depend on the target configuration and the installed Metasploit version.

### Understanding the Output

| Category | Purpose |
|---|---|
| `encryption.compression` | Compression algorithms |
| `encryption.encryption` | Supported encryption algorithms |
| `encryption.host_key` | Host key algorithms |
| `encryption.key_exchange` | Key exchange algorithms |
| `encryption.hmac` | Message authentication algorithms |

### Exercise Questions

1. Which encryption algorithms were reported?
2. Which host key algorithms were available?
3. Which key exchange algorithms were advertised?
4. What is the purpose of an HMAC?
5. Why should cryptographic algorithms be reviewed periodically?

---

## 7. Lab Exercise C — SSH Host Key Fingerprints

### Objective

Understand how SSH host key fingerprints help identify servers.

During enumeration, Metasploit may display host key information.

Example:

```text
[*] 192.168.56.101 - Key Fingerprint:
    ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA...
```

The displayed public key can be used to derive a fingerprint.

### Manual Verification

Use SSH key scanning against the authorized laboratory target:

```bash
ssh-keyscan -t ed25519 192.168.56.101
```

This retrieves the server's public host key.

To calculate its fingerprint:

```bash
ssh-keyscan -t ed25519 192.168.56.101 2>/dev/null | ssh-keygen -lf -
```

Example output:

```text
256 SHA256:exampleFingerprintValue 192.168.56.101 (ED25519)
```

The example fingerprint is illustrative.

### Why Fingerprints Matter

Host key fingerprints help administrators:

- Identify SSH servers.
- Detect unexpected host key changes.
- Verify server identity.
- Investigate possible interception.
- Maintain trusted host key inventories.

### Important Note

A fingerprint should be verified through a trusted channel.

A fingerprint collected from an untrusted connection is not, by itself, proof of server identity.

### Exercise Questions

1. What is an SSH host key?
2. What is a fingerprint?
3. Why should host key changes be investigated?
4. Why should fingerprints be compared against a trusted source?

---

## 8. Lab Exercise D — Manual SSH Banner Verification

### Objective

Compare Metasploit's SSH version result with manual service inspection.

### Method 1 — Netcat

```bash
nc 192.168.56.101 22
```

A server may return an identification string:

```text
SSH-2.0-OpenSSH_9.6
```

Close the connection with:

```text
QUIT
```

If the server does not close the connection after this input, terminate the local client with `Ctrl+C`.

### Method 2 — SSH Client Verbose Output

```bash
ssh -v -o BatchMode=yes -o ConnectTimeout=5 user@192.168.56.101
```

Replace `user` with an appropriate laboratory account name.

This command is intended to inspect connection negotiation. `BatchMode=yes` prevents interactive authentication prompts.

A connection may terminate with an authentication error. That is acceptable for this identification exercise.

### Compare Results

| Observation | Metasploit | Manual Inspection |
|---|---|---|
| SSH service reachable | | |
| Protocol identifier | | |
| Server banner | | |
| Connection negotiation | | |
| Host key information | | |

### Analysis

Differences may occur because of:

- Banner customization.
- SSH client behavior.
- Server configuration.
- Connection timing.
- Network filtering.
- Different protocol negotiation behavior.

Document the observations rather than assuming that one tool is always correct.

---

## 9. Lab Exercise E — SSH Service Database Integration

### Objective

Understand how Metasploit records SSH service information.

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

Filter SSH services:

```msf
services -p 22
```

Review recorded notes:

```msf
notes
```

### Why Database Integration Matters

The Metasploit database helps organize information gathered during an assessment.

It can preserve:

- Host records.
- Service information.
- Service banners.
- Notes.
- Other assessment observations.

### Exercise Questions

1. Was the target recorded?
2. Was TCP port 22 identified?
3. Was the SSH service banner recorded?
4. Why is it useful to correlate SSH information with other service findings?

---

## 10. Understanding SSH Configuration Risks

SSH is designed to provide secure remote access, but weak configuration can reduce its security.

### 1. Legacy Protocol Support

SSH-1 is obsolete and should not be used.

### 2. Deprecated Cryptographic Algorithms

Older encryption, key exchange, and message authentication algorithms may no longer meet current security recommendations.

### 3. Weak Host Key Configuration

Legacy or weak host key algorithms can reduce the strength of server identity verification.

### 4. Excessive Network Exposure

SSH services exposed to unnecessary networks increase the remote access attack surface.

### 5. Weak Authentication Policy

Poorly managed accounts and authentication settings can increase unauthorized access risk.

### Defensive Recommendations

- Use SSH-2 only.
- Keep the SSH server software updated.
- Disable deprecated algorithms.
- Prefer modern cryptographic configurations.
- Protect private host keys.
- Restrict SSH access to authorized networks.
- Use strong authentication policies.
- Monitor authentication events.
- Review host key changes.
- Disable unnecessary remote access accounts.

---

## 11. Result Interpretation

Consider the following example:

```text
Target: 192.168.56.101
Port: 22/TCP
Service: SSH
Protocol: SSH-2.0
Software: OpenSSH
Version String: OpenSSH_9.6
Host Key: ssh-ed25519
Key Exchange: curve25519-sha256
Encryption: chacha20-poly1305@openssh.com
HMAC: hmac-sha2-256
```

### Valid Observations

- An SSH service responded on TCP port 22.
- The service identified itself using SSH-2.0.
- The server disclosed an OpenSSH version string.
- An Ed25519 host key was advertised.
- A Curve25519 key exchange algorithm was advertised.
- Modern encryption and authentication algorithms were observed.

### What Cannot Be Concluded

- That the server is completely secure.
- That the software version is accurate.
- That every advertised algorithm is selected during every connection.
- That authentication is correctly configured.
- That no additional SSH-related weaknesses exist.

Enumeration provides evidence for further assessment, not a complete security certification.

---

## 12. Troubleshooting

| Problem | Possible Cause | Suggested Check |
|---|---|---|
| Connection refused | SSH service unavailable | Verify SSH service status |
| Connection timeout | Firewall or routing issue | Check network connectivity |
| No banner returned | Service or connection issue | Verify port 22 |
| SSH protocol negotiation failed | Algorithm incompatibility | Review supported algorithms |
| Extended checks incomplete | Timeout or negotiation issue | Review `TIMEOUT` |
| Host key information unavailable | Server or client behavior | Inspect manual SSH output |
| Unexpected banner | Customized server identification | Compare with server configuration |
| Database unavailable | Database service disconnected | Check `db_status` |

### Useful Metasploit Commands

```msf
search type:auxiliary scanner ssh
info auxiliary/scanner/ssh/ssh_version
show options
show advanced
back
```

---

## 13. Practical Challenge

### Scenario

You are conducting an authorized SSH configuration assessment against an isolated laboratory server.

Your objective is to identify the SSH service and document its cryptographic configuration.

### Requirements

**Task 1 — Service Verification**

Verify that SSH is reachable on the expected port.

**Task 2 — Version Detection**

Identify the SSH protocol and server banner.

**Task 3 — Cryptographic Inspection**

Collect supported encryption, host key, key exchange, and HMAC information.

**Task 4 — Fingerprint Inspection**

Collect the server host key and calculate its fingerprint.

**Task 5 — Manual Verification**

Compare Metasploit results with direct SSH client observations.

**Task 6 — Database Review**

Inspect the recorded host and SSH service.

**Task 7 — Reporting**

Create a consolidated SSH enumeration report.

### Completion Checklist

- [ ] Verified target authorization.
- [ ] Confirmed SSH service availability.
- [ ] Identified the SSH protocol version.
- [ ] Recorded the server banner.
- [ ] Reviewed supported encryption algorithms.
- [ ] Reviewed host key algorithms.
- [ ] Reviewed key exchange algorithms.
- [ ] Reviewed HMAC algorithms.
- [ ] Collected a host key fingerprint.
- [ ] Compared Metasploit and manual results.
- [ ] Reviewed database records.
- [ ] Documented findings and limitations.

---

## 14. SSH Enumeration Report Template

Create:

`ssh-enumeration-report.md`

```markdown
# SSH Enumeration Report

## 1. Assessment Information

Assessment Name:
Assessment Date:
Analyst:
Target IP:
Authorization Reference:

## 2. Target Information

Target Host:
SSH Port:
Service Status:
Connection Result:

## 3. SSH Service Identification

Metasploit Module:
SSH Protocol:
Server Banner:
Identified Software:
Reported Version:

## 4. Host Key Information

Host Key Algorithms:
Host Key Fingerprint:
Fingerprint Verification:
Additional Observations:

## 5. Cryptographic Configuration

### Encryption Algorithms

| Algorithm | Advertised | Notes |
|---|---|---|
| | | |

### Key Exchange Algorithms

| Algorithm | Advertised | Notes |
|---|---|---|
| | | |

### HMAC Algorithms

| Algorithm | Advertised | Notes |
|---|---|---|
| | | |

### Compression Algorithms

| Algorithm | Advertised | Notes |
|---|---|---|
| | | |

## 6. Manual Verification

Tool:
Connection Result:
Server Banner:
Host Key:
Differences:

## 7. Metasploit Database

Database Status:
Workspace:
Recorded Host:
Recorded SSH Service:
Recorded Notes:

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

Use SSH-2 exclusively.
Disable deprecated algorithms.
Protect private host keys.
Restrict SSH network exposure.
Review authentication policies.
Monitor SSH authentication events.
Keep SSH software updated.

## 10. Limitations

Unavailable Information:
Connection Restrictions:
Additional Validation Required:

## 11. Conclusion

Summarize the observed SSH configuration.

## 12. Authorization Statement

All testing was restricted to explicitly
authorized laboratory systems.
```

---

## 15. Knowledge Check

Answer these questions before moving to the next laboratory.

1. What does SSH stand for?
2. Which TCP port is commonly used by SSH?
3. What is the difference between SSH-1 and SSH-2?
4. What information can an SSH server banner disclose?
5. What is an SSH host key?
6. What is a host key fingerprint?
7. What is the purpose of key exchange?
8. What is the purpose of an HMAC?
9. Which Metasploit module identifies SSH server versions?
10. What does the `EXTENDED_CHECKS` option control?
11. Does an advertised cryptographic algorithm prove that it was used in a particular connection?
12. Why should deprecated algorithms be reviewed?

### Suggested Answers

1. Secure Shell.
2. TCP port 22.
3. SSH-2 is the modern protocol version; SSH-1 is obsolete.
4. It may disclose the SSH implementation and version string.
5. A public key used by a server to establish its identity.
6. A compact representation of a host key.
7. It establishes shared cryptographic material for the session.
8. It provides message integrity protection.
9. `auxiliary/scanner/ssh/ssh_version`.
10. It enables additional cryptographic configuration checks.
11. No. Advertisement and actual algorithm selection are different.
12. Deprecated algorithms may no longer meet current security recommendations.

---

## 16. Completion Criteria

This laboratory is complete when you can:

- Explain SSH fundamentals.
- Identify common SSH ports.
- Understand SSH identification strings.
- Use the Metasploit SSH version scanner.
- Inspect cryptographic configuration.
- Understand host keys and fingerprints.
- Interpret key exchange and HMAC information.
- Compare Metasploit results with manual observations.
- Review database records.
- Produce a structured SSH enumeration report.

**Recommended passing score:** 80% on the knowledge check.

---

## 17. Official References

- [Rapid7 — SSH Workflows](https://docs.metasploit.com/docs/pentesting/metasploit-guide-ssh.html)
- [Rapid7 — SSH Version Scanner](https://github.com/rapid7/metasploit-framework/blob/master/documentation/modules/auxiliary/scanner/ssh/ssh_version.md)
- [Rapid7 — SSH Version Scanner Source](https://github.com/rapid7/metasploit-framework/blob/master/modules/auxiliary/scanner/ssh/ssh_version.rb)
- [RFC 4251 — SSH Protocol Architecture](https://www.rfc-editor.org/rfc/rfc4251)
- [RFC 4252 — SSH Authentication Protocol](https://www.rfc-editor.org/rfc/rfc4252)
- [RFC 4253 — SSH Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253)
- [OpenSSH Manual Pages](https://www.openssh.com/manual.html)
- [OpenSSH Security](https://www.openssh.com/security.html)

---

## Next Lab

**Lab 14 — DNS Enumeration**

In the next laboratory, you will explore DNS services, understand common DNS record types, inspect DNS responses, and use Metasploit auxiliary modules for authorized DNS information gathering.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
