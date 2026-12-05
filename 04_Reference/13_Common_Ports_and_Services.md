
# Common Ports and Services Reference

Ports and services are fundamental concepts in network security and penetration testing. Understanding them helps security professionals identify exposed services, interpret scan results, recognize network architectures, and assess potential security risks.

This reference provides a practical overview of common TCP and UDP ports, their associated services, security considerations, and their relevance to Metasploit Framework workflows.

---

## Table of Contents

1. [Understanding Network Ports](#1-understanding-network-ports)
2. [TCP vs UDP](#2-tcp-vs-udp)
3. [Port Number Ranges](#3-port-number-ranges)
4. [Common TCP Ports](#4-common-tcp-ports)
5. [Common UDP Ports](#5-common-udp-ports)
6. [Web Services](#6-web-services)
7. [File Sharing and Remote Access](#7-file-sharing-and-remote-access)
8. [Database Services](#8-database-services)
9. [Directory Services and Authentication](#9-directory-services-and-authentication)
10. [Infrastructure and Network Services](#10-infrastructure-and-network-services)
11. [Interpreting Port Scan Results](#11-interpreting-port-scan-results)
12. [Ports and Metasploit](#12-ports-and-metasploit)
13. [Security Considerations](#13-security-considerations)
14. [Common Troubleshooting](#14-common-troubleshooting)
15. [Quick Reference](#15-quick-reference)
16. [Knowledge Check](#16-knowledge-check)
17. [Official References](#17-official-references)

---

## 1. Understanding Network Ports

A network port is a logical communication endpoint used by transport-layer protocols.

Ports help a computer distinguish between different network services running on the same host.

For example, one server can provide:

- A website.
- An SSH administration service.
- A DNS service.
- A database service.

Each service can listen on a different port.

### Example

```text
Server: 192.0.2.10
│
├── TCP 22   → SSH
├── TCP 80   → HTTP
├── TCP 443  → HTTPS
├── TCP 3306 → MySQL
└── UDP 53   → DNS
```

These are conventional port assignments. Actual services can use different ports.

### Port and Service Relationship

| Component | Example |
|---|---|
| Host | `192.0.2.10` |
| Protocol | TCP |
| Port | `443` |
| Service | HTTPS |
| Application | Web server |

A port number alone does not prove which application is running.

Service identification requires additional evidence.

---

## 2. TCP vs UDP

TCP and UDP are transport-layer protocols with different communication characteristics.

### TCP — Transmission Control Protocol

TCP provides connection-oriented communication.

Key characteristics:

- Connection establishment.
- Reliable data delivery.
- Ordered data transmission.
- Retransmission of lost data.
- Flow and congestion control.

Common TCP services include:

- SSH.
- HTTP.
- HTTPS.
- SMTP.
- FTP.
- SMB.
- RDP.

### UDP — User Datagram Protocol

UDP provides connectionless communication.

Key characteristics:

- No connection establishment.
- No built-in delivery guarantee.
- No built-in ordering guarantee.
- Lower protocol overhead.
- Useful for latency-sensitive communication.

Common UDP services include:

- DNS.
- DHCP.
- SNMP.
- NTP.
- TFTP.
- Syslog.

### Comparison

| Feature | TCP | UDP |
|---|---|---|
| Connection-oriented | Yes | No |
| Delivery guarantee | Yes | No |
| Ordering | Yes | No |
| Retransmission | Built-in | Application-dependent |
| Header overhead | Higher | Lower |
| Common uses | Web, SSH, file transfer | DNS, DHCP, streaming |

**Important:** Some application protocols can use both TCP and UDP. Always identify the transport protocol rather than relying on the port number alone.

---

## 3. Port Number Ranges

The IANA divides port numbers into three major ranges.

| Range | Name | Description |
|---|---|---|
| 0–1023 | System Ports (Well-Known Ports) | Commonly assigned standard services |
| 1024–49151 | User Ports (Registered Ports) | Registered application services |
| 49152–65535 | Dynamic and/or Private Ports | Commonly used for temporary or private assignments |

### 3.1 System Ports

These ports are commonly associated with fundamental network services.

Examples:

- 22 — SSH
- 25 — SMTP
- 53 — DNS
- 80 — HTTP
- 443 — HTTPS

### 3.2 User Ports

These ports are assigned to registered applications and services.

Examples:

- 1433 — Microsoft SQL Server
- 3306 — MySQL
- 5432 — PostgreSQL
- 8080 — Alternative HTTP

### 3.3 Dynamic and Private Ports

These ports are commonly used for temporary client-side connections and private applications.

The operating system may dynamically allocate a local port when a client establishes a connection.

**Note:** Port range classification does not determine whether a service is secure or vulnerable.

---

## 4. Common TCP Ports

The following table lists frequently encountered TCP ports.

| Port | Service | Description |
|---:|---|---|
| 20 | FTP-Data | FTP data channel in active mode |
| 21 | FTP | File Transfer Protocol control |
| 22 | SSH | Secure Shell |
| 23 | Telnet | Remote terminal communication |
| 25 | SMTP | Email transfer |
| 53 | DNS | Domain Name System over TCP |
| 80 | HTTP | Hypertext Transfer Protocol |
| 110 | POP3 | Email retrieval |
| 111 | RPCBind | RPC service mapping |
| 135 | MSRPC | Microsoft RPC endpoint mapper |
| 139 | NetBIOS-SSN | NetBIOS Session Service |
| 143 | IMAP | Email access |
| 389 | LDAP | Lightweight Directory Access Protocol |
| 443 | HTTPS | HTTP over TLS |
| 445 | SMB | Server Message Block |
| 465 | SMTPS | SMTP over implicit TLS |
| 587 | SMTP Submission | Email submission |
| 631 | IPP | Internet Printing Protocol |
| 993 | IMAPS | IMAP over TLS |
| 995 | POP3S | POP3 over TLS |
| 1433 | MSSQL | Microsoft SQL Server |
| 1521 | Oracle Database | Oracle database listener |
| 2049 | NFS | Network File System |
| 2375 | Docker API | Docker daemon API, commonly unencrypted |
| 2376 | Docker API | Docker daemon API over TLS |
| 3000 | Alternative HTTP | Common application development port |
| 3306 | MySQL | MySQL database |
| 3389 | RDP | Remote Desktop Protocol |
| 4444 | Application-specific | Often associated with test environments; not a universal service assignment |
| 5000 | Alternative HTTP | Common development application port |
| 5432 | PostgreSQL | PostgreSQL database |
| 5900 | VNC | Remote desktop |
| 5985 | WinRM | Windows Remote Management over HTTP |
| 5986 | WinRM | Windows Remote Management over HTTPS |
| 6379 | Redis | Redis database |
| 8000 | Alternative HTTP | Common development server port |
| 8080 | HTTP-Alt | Alternative HTTP service |
| 8443 | HTTPS-Alt | Alternative HTTPS service |
| 8888 | Alternative HTTP | Common development or application port |
| 9200 | Elasticsearch | Elasticsearch HTTP API |
| 27017 | MongoDB | MongoDB database |

Port assignments describe common conventions. A service can listen on a non-standard port.

---

## 5. Common UDP Ports

UDP services are particularly important during network discovery because some services do not establish conventional TCP connections.

| Port | Service | Description |
|---:|---|---|
| 53 | DNS | Domain Name System |
| 67 | DHCP Server | DHCP server communication |
| 68 | DHCP Client | DHCP client communication |
| 69 | TFTP | Trivial File Transfer Protocol |
| 88 | Kerberos | Authentication protocol |
| 111 | RPCBind | RPC service mapping |
| 123 | NTP | Network Time Protocol |
| 137 | NetBIOS-NS | NetBIOS Name Service |
| 138 | NetBIOS-DGM | NetBIOS Datagram Service |
| 161 | SNMP | Simple Network Management Protocol |
| 162 | SNMP Trap | SNMP notification messages |
| 500 | IKE | Internet Key Exchange |
| 514 | Syslog | System logging |
| 520 | RIP | Routing Information Protocol |
| 623 | IPMI | Intelligent Platform Management Interface |
| 1194 | OpenVPN | Common OpenVPN UDP port |
| 1434 | SQL Server Browser | SQL Server instance discovery |
| 1900 | SSDP | Simple Service Discovery Protocol |
| 4500 | IPsec NAT-T | IPsec NAT Traversal |
| 5353 | mDNS | Multicast DNS |
| 5355 | LLMNR | Link-Local Multicast Name Resolution |
| 11211 | Memcached | Common UDP/TCP service assignment |

### UDP Scanning Considerations

UDP scanning can be more difficult to interpret than TCP scanning.

Reasons include:

- Many services do not respond to arbitrary probes.
- Firewalls may silently discard packets.
- ICMP responses may be rate-limited.
- A lack of response does not prove that a service is unavailable.

A scanner may report a port as:

```text
open|filtered
```

This means it cannot determine whether the port is open or filtered from the available response.

---

## 6. Web Services

Web services are among the most frequently encountered network services.

### HTTP — Port 80/TCP

HTTP is an application-layer protocol used for communication between clients and web servers.

Common components include:

- Request methods.
- URLs.
- Headers.
- Status codes.
- Request and response bodies.

Common HTTP methods:

| Method | Purpose |
|---|---|
| GET | Retrieve a resource |
| POST | Submit data |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Request resource deletion |
| HEAD | Retrieve response headers |

### HTTPS — Port 443/TCP

HTTPS is HTTP protected by TLS.

TLS provides:

- Encryption.
- Server authentication.
- Message integrity.

HTTPS does not automatically make a web application secure. Application-level vulnerabilities can still exist.

### Alternative Web Ports

| Port | Common Usage |
|---:|---|
| 3000 | Development applications |
| 5000 | Development applications |
| 8000 | Alternative HTTP |
| 8080 | Alternative HTTP |
| 8443 | Alternative HTTPS |
| 8888 | Development interfaces |

### Security Considerations

When assessing web services, consider:

- TLS configuration.
- Authentication mechanisms.
- Access control.
- Application version.
- Exposed administrative interfaces.
- HTTP security headers.
- Error handling.
- Unnecessary public endpoints.

Related academy tools:

- Nmap — service discovery.
- Burp Suite — HTTP request and response analysis.
- FFUF — authorized web content discovery.
- Gobuster — authorized web path discovery.
- Dirsearch — web path discovery.
- Feroxbuster — recursive content discovery.

---

## 7. File Sharing and Remote Access

File-sharing and remote-administration services can expose important system functionality.

### 7.1 FTP — Ports 20 and 21/TCP

FTP is a file transfer protocol.

Common characteristics:

- Separate control and data channels.
- Active and passive modes.
- Traditional FTP does not encrypt credentials or data.

Security concerns:

- Unencrypted authentication.
- Anonymous access.
- Unnecessary public exposure.
- Weak access controls.

Secure alternatives include SFTP and FTPS, which are different technologies.

### 7.2 SSH — Port 22/TCP

SSH provides encrypted remote access.

Common uses:

- Remote administration.
- Secure file transfer through SCP or SFTP.
- Secure tunneling.
- Remote command execution by authorized administrators.

Security considerations:

- Authentication configuration.
- Key management.
- Access restrictions.
- Software updates.
- Administrative account protection.

### 7.3 Telnet — Port 23/TCP

Telnet provides remote terminal communication.

Its traditional protocol does not provide encryption.

Security considerations:

- Credentials may be exposed in transit.
- Traffic may be intercepted.
- Remote administration should generally use secure alternatives.

### 7.4 SMB — Port 445/TCP

SMB provides network file and resource sharing.

Common environments include Windows networks and Active Directory infrastructures.

Security considerations:

- Share permissions.
- Authentication policies.
- Protocol version.
- Signing configuration.
- Unnecessary network exposure.
- Patch management.

### 7.5 RDP — Port 3389/TCP

Remote Desktop Protocol provides graphical remote access to Windows systems.

Security considerations:

- Network exposure.
- Network Level Authentication.
- Account lockout policies.
- Multi-factor authentication.
- Remote access restrictions.
- Patch management.

### 7.6 VNC — Port 5900/TCP

VNC provides remote graphical desktop access.

Security depends on the implementation and configuration.

Review:

- Authentication.
- Encryption.
- Access restrictions.
- Exposure to untrusted networks.

### 7.7 WinRM — Ports 5985 and 5986

Windows Remote Management provides remote management capabilities.

| Port | Common Configuration |
|---:|---|
| 5985/TCP | HTTP |
| 5986/TCP | HTTPS |

Security depends on authentication, transport protection, authorization, and network restrictions.

---

## 8. Database Services

Database services are frequently found in enterprise and application environments.

| Port | Database | Protocol |
|---:|---|---|
| 1433 | Microsoft SQL Server | TCP |
| 1521 | Oracle Database | TCP |
| 3306 | MySQL | TCP |
| 5432 | PostgreSQL | TCP |
| 6379 | Redis | TCP |
| 9200 | Elasticsearch | TCP |
| 27017 | MongoDB | TCP |

### Microsoft SQL Server — 1433/TCP

Microsoft SQL Server is a relational database management system.

Security considerations:

- Authentication configuration.
- Network access restrictions.
- Database permissions.
- Encryption.
- Patch management.
- Audit logging.

### MySQL — 3306/TCP

MySQL is a relational database management system.

Security considerations:

- Account privileges.
- Remote access configuration.
- Authentication.
- TLS support.
- Database exposure.

### PostgreSQL — 5432/TCP

PostgreSQL is an open-source relational database system.

Security considerations:

- Authentication configuration.
- `pg_hba.conf` rules.
- Network exposure.
- Role permissions.
- TLS configuration.

### Redis — 6379/TCP

Redis is an in-memory data structure server.

Security considerations:

- Network binding.
- Authentication and ACL configuration.
- Protected network access.
- TLS configuration.
- Administrative command restrictions.

### Elasticsearch — 9200/TCP

Elasticsearch exposes an HTTP API commonly used for search and analytics.

Security considerations:

- Authentication.
- Authorization.
- Network exposure.
- TLS.
- Index access controls.

### MongoDB — 27017/TCP

MongoDB is a document-oriented database.

Security considerations:

- Authentication.
- Role-based permissions.
- Network binding.
- Encryption.
- Backup protection.

**Important:** A database port being open does not mean the database is unauthenticated or vulnerable.

---

## 9. Directory Services and Authentication

Enterprise networks often rely on centralized authentication and directory services.

### LDAP — Port 389/TCP and UDP

LDAP is used to access and manage directory information.

Common applications include:

- Directory lookups.
- User information retrieval.
- Organizational directory services.
- Authentication integrations.

### LDAPS — Port 636/TCP

LDAPS commonly refers to LDAP communication protected by TLS.

### Kerberos — Port 88/TCP and UDP

Kerberos is a network authentication protocol.

It is commonly used in Active Directory environments.

Important concepts:

- Tickets.
- Key Distribution Center (KDC).
- Authentication Service.
- Ticket Granting Service.
- Service Principal Names (SPNs).

### Global Catalog — Ports 3268 and 3269/TCP

Active Directory Global Catalog services provide directory search functionality across a forest.

| Port | Service |
|---:|---|
| 3268 | Global Catalog |
| 3269 | Global Catalog over SSL/TLS |

### Active Directory-Related Ports

| Port | Service | Transport |
|---:|---|---|
| 53 | DNS | TCP/UDP |
| 88 | Kerberos | TCP/UDP |
| 135 | RPC Endpoint Mapper | TCP |
| 389 | LDAP | TCP/UDP |
| 445 | SMB | TCP |
| 464 | Kerberos Password Change | TCP/UDP |
| 636 | LDAPS | TCP |
| 3268 | Global Catalog | TCP |
| 3269 | Global Catalog over TLS | TCP |
| 9389 | Active Directory Web Services | TCP |

These services support different parts of an Active Directory environment.

Do not assume that every domain controller exposes every listed port.

---

## 10. Infrastructure and Network Services

Infrastructure services support communication, addressing, monitoring, and network management.

### DNS — Port 53/TCP and UDP

DNS translates domain names into information such as IP addresses.

Common record types:

| Record | Purpose |
|---|---|
| A | IPv4 address |
| AAAA | IPv6 address |
| CNAME | Canonical name |
| MX | Mail exchanger |
| NS | Name server |
| TXT | Text information |
| PTR | Reverse lookup |
| SRV | Service location |

DNS commonly uses UDP, but TCP is also important for certain operations and responses.

### DHCP — Ports 67 and 68/UDP

DHCP automatically assigns network configuration to clients.

| Port | Role |
|---:|---|
| 67 | DHCP Server |
| 68 | DHCP Client |

DHCP can provide:

- IP addresses.
- Subnet masks.
- Default gateways.
- DNS server information.
- Lease information.

### NTP — Port 123/UDP

NTP synchronizes clocks across networked systems.

Accurate time synchronization is important for:

- Authentication.
- Log correlation.
- Incident investigation.
- Certificate validation.
- Distributed systems.

### SNMP — Ports 161 and 162/UDP

SNMP is used for network monitoring and management.

| Port | Purpose |
|---:|---|
| 161 | SNMP requests |
| 162 | SNMP traps and notifications |

Security considerations:

- Prefer SNMPv3 where supported.
- Restrict management access.
- Protect authentication and privacy credentials.
- Review device exposure.

### Syslog — Port 514

Syslog is used for system logging.

It is commonly associated with UDP port 514, although other transports and secure configurations are available.

### IPsec — Ports 500 and 4500/UDP

IPsec supports network-layer security.

| Port | Purpose |
|---:|---|
| 500/UDP | IKE |
| 4500/UDP | NAT Traversal |

### TFTP — Port 69/UDP

TFTP is a simple file transfer protocol.

It does not provide the security features expected from modern authenticated file transfer solutions.

It is sometimes used in network device provisioning and boot processes.

---

## 11. Interpreting Port Scan Results

A port scan provides information about the state of network ports.

Understanding the reported state is as important as recognizing the port number.

### Common Port States

| State | Meaning |
|---|---|
| Open | An application is accepting connections or responding |
| Closed | The port is reachable but no application is listening |
| Filtered | A firewall or network filter prevents a clear determination |
| Unfiltered | The port is accessible, but its open/closed state is not determined by the scan method |
| Open\|Filtered | The scanner cannot distinguish between open and filtered |
| Closed\|Filtered | The scanner cannot distinguish between closed and filtered |

Not every scanner or scan type uses all these states.

### Example Output

```text
PORT     STATE    SERVICE
22/tcp   open     ssh
80/tcp   open     http
443/tcp  open     https
3306/tcp filtered mysql
```

### How to Interpret It

| Result | Interpretation |
|---|---|
| `22/tcp open` | SSH appears to be accepting connections |
| `80/tcp open` | An HTTP service may be available |
| `443/tcp open` | An HTTPS service may be available |
| `3306/tcp filtered` | Network filtering prevents a clear conclusion |

### Service Detection vs Port Detection

Port detection answers:

> Is a port open, closed, or filtered?

Service detection attempts to answer:

> What application is actually listening on that port?

Version detection attempts to answer:

> Which implementation and version is running?

These are separate stages of network analysis.

### Important Principle

A service running on an unusual port is still that service.

For example:

```text
8080/tcp open http
```

The service may be HTTP even though port 8080 is not the conventional HTTP port.

Nmap's version detection uses service probes and response matching rather than relying exclusively on port numbers.

---

## 12. Ports and Metasploit

Metasploit uses service and port information to support module selection, discovery, and assessment workflows.

### 12.1 Module Discovery

The `search` command can be used to identify modules associated with a service or protocol.

General examples:

```text
search type:auxiliary
search type:exploit
search http
search ssh
search smb
search mysql
```

These commands search the local Framework module collection.

A matching module does not prove that a target is vulnerable.

### 12.2 Module Information

Use `info` to inspect a module before considering its use.

```text
info <MODULE_PATH>
```

Review:

- Description.
- Module type.
- References.
- Required options.
- Supported targets.
- Available check functionality.
- Potential side effects.

### 12.3 Service Information and Database

When database integration is available, discovered services can be stored and reviewed.

Common commands include:

```text
db_status
hosts
services
services -h
```

The `services` command is especially useful for reviewing known network services.

### 12.4 Service-to-Module Relationship

The following table illustrates how service knowledge can guide module research.

| Service | Port | Research Focus |
|---|---:|---|
| HTTP | 80 | Web server identification and configuration |
| HTTPS | 443 | TLS and web application configuration |
| SSH | 22 | SSH implementation and configuration |
| SMB | 445 | File sharing and protocol configuration |
| FTP | 21 | File transfer configuration |
| SMTP | 25 | Mail server configuration |
| DNS | 53 | DNS implementation and configuration |
| MSSQL | 1433 | Database version and access configuration |
| MySQL | 3306 | Database version and access configuration |
| PostgreSQL | 5432 | Database version and access configuration |
| RDP | 3389 | Remote access configuration |
| Redis | 6379 | Database exposure and access controls |

This table is intended for service identification and defensive research, not as a claim that a particular vulnerability exists.

### 12.5 Assessment Workflow

```text
Authorized Target Scope
        |
        v
Host Discovery
        |
        v
Port Identification
        |
        v
Service Identification
        |
        v
Version Detection
        |
        v
Configuration Review
        |
        v
Vulnerability Research
        |
        v
Controlled Validation
        |
        v
Documentation and Reporting
```

---

## 13. Security Considerations

An open port is not automatically a vulnerability.

Security assessment requires context.

### Questions to Ask

- Is the service required?
- Should it be publicly accessible?
- Is the service version supported?
- Is the service configured securely?
- Does it require authentication?
- Are access controls correctly implemented?
- Is traffic encrypted where necessary?
- Is the service monitored?
- Is the system patched?

### Common Exposure Risks

| Service | Potential Risk |
|---|---|
| Telnet | Unencrypted remote administration |
| FTP | Unencrypted credentials and data |
| SMB | Excessive file-sharing exposure |
| RDP | Unnecessary remote access exposure |
| Database services | Direct database exposure |
| Redis | Insufficient network access restrictions |
| SNMP | Weak monitoring access configuration |
| Docker API | Unauthorized container management if improperly exposed |
| Elasticsearch | Unprotected API and data exposure |

### Defensive Recommendations

1. Expose only necessary services.
2. Restrict management interfaces to trusted networks.
3. Use encrypted protocols.
4. Apply security updates.
5. Enforce authentication and authorization.
6. Monitor unusual connection attempts.
7. Review firewall policies.
8. Maintain an accurate service inventory.

---

## 14. Common Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Expected port is closed | Service is not running | Verify the service configuration |
| Port appears filtered | Firewall or packet filtering | Review network access policies |
| Wrong service identification | Non-standard port or unusual application | Perform authorized service/version verification |
| UDP result is ambiguous | No response from service | Consider protocol behavior and filtering |
| Service version is missing | Application does not disclose version | Use additional approved identification methods |
| Service is reachable locally but not remotely | Network firewall or routing | Review network path and firewall rules |
| Metasploit has no matching module | No matching module in installed collection | Research the service independently |
| Database service list is empty | Discovery results were not imported | Review database connectivity and data import |

### Troubleshooting Workflow

```text
Unexpected Port Result
        |
        v
Verify Target and Scope
        |
        v
Check TCP or UDP
        |
        v
Review Port State
        |
        v
Identify Actual Service
        |
        v
Verify Version
        |
        v
Review Firewall and Routing
        |
        v
Document Findings
```

---

## 15. Quick Reference

### Common TCP Services

| Port | Service |
|---:|---|
| 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 110 | POP3 |
| 135 | MSRPC |
| 139 | NetBIOS |
| 143 | IMAP |
| 389 | LDAP |
| 443 | HTTPS |
| 445 | SMB |
| 1433 | MSSQL |
| 3306 | MySQL |
| 3389 | RDP |
| 5432 | PostgreSQL |
| 5900 | VNC |
| 5985 | WinRM |
| 5986 | WinRM over HTTPS |
| 6379 | Redis |
| 8080 | HTTP-Alt |
| 8443 | HTTPS-Alt |
| 9200 | Elasticsearch |
| 27017 | MongoDB |

### Common UDP Services

| Port | Service |
|---:|---|
| 53 | DNS |
| 67 | DHCP Server |
| 68 | DHCP Client |
| 69 | TFTP |
| 88 | Kerberos |
| 123 | NTP |
| 137 | NetBIOS-NS |
| 138 | NetBIOS-DGM |
| 161 | SNMP |
| 162 | SNMP Trap |
| 500 | IKE |
| 514 | Syslog |
| 4500 | IPsec NAT-T |
| 5353 | mDNS |

### Essential Concepts

| Concept | Description |
|---|---|
| Port | Logical communication endpoint |
| TCP | Reliable, connection-oriented transport |
| UDP | Connectionless transport |
| Open | Service appears to accept connections |
| Closed | No application is listening |
| Filtered | Filtering prevents a clear determination |
| Service detection | Identification of the application |
| Version detection | Identification of implementation and version |
| IANA | Maintains official service-name and port registry |

---

## 16. Knowledge Check

### Questions

**1. Which transport protocol provides reliable, ordered delivery?**

A. UDP  
B. TCP  
C. ICMP  
D. ARP  

**2. Which port is conventionally associated with SSH?**

A. 21  
B. 22  
C. 23  
D. 25  

**3. Which service commonly uses port 445/TCP?**

A. SMB  
B. DNS  
C. SMTP  
D. SNMP  

**4. Which port is commonly associated with PostgreSQL?**

A. 3306  
B. 1433  
C. 5432  
D. 6379  

**5. Which service commonly uses UDP port 123?**

A. DHCP  
B. NTP  
C. DNS  
D. LDAP  

**6. What does `filtered` generally mean in a port scan?**

A. The service is definitely vulnerable  
B. The port is definitely closed  
C. Filtering prevents a clear determination  
D. The service is encrypted  

**7. What is the primary purpose of service version detection?**

A. Identify the operating system password  
B. Identify the application and potentially its version  
C. Automatically exploit the service  
D. Change the listening port  

**8. Does an open port prove that a service is vulnerable?**

A. Always  
B. Only for TCP  
C. No  
D. Only for UDP  

### Answer Key

| Question | Answer |
|---|---|
| 1 | B |
| 2 | B |
| 3 | A |
| 4 | C |
| 5 | B |
| 6 | C |
| 7 | B |
| 8 | C |

---

## 17. Official References

- [IANA — Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
- [RFC 6335 — Internet Assigned Numbers Authority Procedures](https://www.rfc-editor.org/rfc/rfc6335)
- [RFC 9293 — Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 768 — User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)
- [Nmap — Service and Version Detection](https://nmap.org/book/man-version-detection.html)
- [Nmap — Port Scanning Basics](https://nmap.org/book/man-port-scanning-basics.html)
- [Rapid7 — Discovery Scan](https://docs.rapid7.com/metasploit/discovery-scan/)
- [Rapid7 — Scanning and Managing Hosts](https://docs.rapid7.com/metasploit/scanning-and-managing-hosts/)
- [Metasploit Framework — Using Metasploit](https://github.com/rapid7/metasploit-framework/blob/master/docs/metasploit-framework.wiki/Using-Metasploit.md)

---

## Related References

- [01 — Msfconsole Commands](01_Msfconsole_Commands.md)
- [02 — Module Categories](02_Module_Categories.md)
- [04 — Exploit Modules](04_Exploit_Modules.md)
- [08 — Msfconsole Options](08_Msfconsole_Options.md)
- [10 — Database Commands](10_Database_Commands.md)
- [12 — Metasploit File System](12_Metasploit_File_System.md)
- [14 — Common Troubleshooting](14_Common_Troubleshooting.md)
- [15 — Metasploit Workflow](15_Metasploit_Workflow.md)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
