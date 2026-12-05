
# Lab 14 — DNS Enumeration

## Overview

Domain Name System (DNS) is a fundamental component of network infrastructure. It translates human-readable domain names into IP addresses and provides additional information about domains, mail servers, name servers, and other network services.

DNS enumeration is the process of collecting publicly or internally available DNS information to understand a domain's infrastructure.

During an authorized security assessment, DNS enumeration can help identify:

- Domain IP addresses.
- IPv6 addresses.
- Authoritative name servers.
- Mail exchange servers.
- DNS administrative information.
- Text records.
- Service-related DNS records.

Metasploit Framework includes auxiliary modules that can collect DNS information through DNS queries.

In this laboratory, you will examine DNS record types, use Metasploit to retrieve DNS information, compare results with standard DNS utilities, and document your findings.

All exercises must be performed against domains and DNS servers you own or are explicitly authorized to assess.

---

## Learning Objectives

By completing this laboratory, you will be able to:

- Explain how DNS works.
- Understand common DNS record types.
- Identify authoritative name servers.
- Retrieve A and AAAA records.
- Examine MX and NS records.
- Understand SOA and TXT records.
- Identify SRV records.
- Use Metasploit DNS enumeration modules.
- Perform manual DNS queries.
- Understand DNS zone transfers.
- Interpret DNS responses.
- Document DNS infrastructure findings.

---

## 1. Laboratory Requirements

### Required Environment

| Component | Description |
|---|---|
| Attack Machine | Kali Linux |
| Target | Authorized DNS server |
| Metasploit | Installed and operational |
| DNS Utilities | `dig`, `nslookup` |
| Network | Isolated laboratory network |
| Domain | Controlled laboratory domain |

### Example Configuration

The following values are illustrative.

| Component | Example |
|---|---|
| Domain | `lab.example.test` |
| DNS Server | `192.168.56.101` |
| DNS Port | `53` |
| Protocol | UDP/TCP |

Use a domain that you control in your laboratory. Do not substitute an unrelated public domain without authorization.

### Verify DNS Utilities

```bash
which dig
which nslookup
```

If `dig` is unavailable on Kali Linux:

```bash
sudo apt update
sudo apt install dnsutils
```

### Verify Connectivity

```bash
ping -c 4 192.168.56.101
```

Check DNS port reachability:

```bash
nc -vz -u 192.168.56.101 53
```

**Note:** UDP connectivity checks can be inconclusive. A DNS query and its response provide better evidence that the service is functioning.

---

## 2. Understanding DNS

DNS is a distributed naming system.

When a client requests a domain name, DNS resolvers locate the information needed to return the corresponding records.

### Simplified DNS Resolution

```text
Client
  |
  v
DNS Resolver
  |
  v
Root DNS Servers
  |
  v
TLD DNS Servers
  |
  v
Authoritative DNS Server
  |
  v
DNS Response
  |
  v
Client
```

### Important DNS Components

| Component | Description |
|---|---|
| DNS Client | Application requesting DNS information |
| Recursive Resolver | Resolves DNS requests on behalf of clients |
| Root Server | Provides referrals to TLD servers |
| TLD Server | Provides information about domain authorities |
| Authoritative Server | Stores authoritative DNS records |
| DNS Zone | Administrative portion of the DNS namespace |

### Common DNS Ports

| Port | Protocol | Description |
|---|---|---|
| 53 | UDP | Common DNS queries |
| 53 | TCP | DNS responses and other DNS operations |

DNS uses both UDP and TCP. TCP is important for responses that cannot be handled through a single UDP response and for operations such as zone transfers.

---

## 3. Understanding DNS Record Types

DNS records contain different types of information.

### A Record

Maps a domain name to an IPv4 address.

Example:

```text
lab.example.test.  IN  A  192.168.56.101
```

### AAAA Record

Maps a domain name to an IPv6 address.

Example:

```text
lab.example.test.  IN  AAAA  2001:db8::101
```

### MX Record

Identifies mail exchange servers.

Example:

```text
lab.example.test.  IN  MX  10 mail.example.test.
```

The number represents the mail server preference.

### NS Record

Identifies authoritative name servers.

Example:

```text
lab.example.test.  IN  NS  ns1.example.test.
```

### SOA Record

Start of Authority records contain administrative information about a DNS zone.

They include:

- Primary name server.
- Responsible party information.
- Serial number.
- Refresh interval.
- Retry interval.
- Expiration interval.
- Minimum TTL.

### TXT Record

Stores text information associated with a domain.

Common uses include:

- SPF records.
- Domain verification.
- Email security configuration.
- Service verification.

### CNAME Record

Creates an alias pointing to another domain name.

Example:

```text
www.example.test.  IN  CNAME  web.example.test.
```

### PTR Record

Maps an IP address to a domain name through reverse DNS.

### SRV Record

Identifies the location of a service.

An SRV record can contain:

- Priority.
- Weight.
- Port.
- Target hostname.

### DNS Record Summary

| Record | Purpose |
|---|---|
| A | IPv4 address |
| AAAA | IPv6 address |
| MX | Mail server |
| NS | Name server |
| SOA | Zone administration |
| TXT | Text information |
| CNAME | Domain alias |
| PTR | Reverse DNS |
| SRV | Service location |

---

## 4. Preparing Metasploit

Start Metasploit:

```bash
msfconsole
```

Check the framework version:

```msf
version
```

Check database connectivity:

```msf
db_status
```

Search for DNS-related auxiliary modules:

```msf
search type:auxiliary dns
```

Search specifically for DNS enumeration:

```msf
search enum_dns
```

Inspect the module:

```msf
info auxiliary/gather/enum_dns
```

The primary module for this laboratory is:

```text
auxiliary/gather/enum_dns
```

This module can collect DNS information through different query types.

Its capabilities also include zone transfers, reverse lookups, and subdomain enumeration. Those additional capabilities will not be used in this laboratory.

**Important:** The module's default configuration enables zone transfer attempts. We will explicitly disable that option before execution.

---

## 5. Lab Exercise A — Manual DNS Queries

### Objective

Retrieve DNS records using standard DNS utilities before using Metasploit.

This establishes a baseline for comparing results.

### Step 1 — Define the Target Domain

For this example:

```bash
DOMAIN="lab.example.test"
```

Replace the value with your authorized laboratory domain.

### Step 2 — Retrieve the A Record

```bash
dig lab.example.test A
```

Example response:

```text
;; ANSWER SECTION:
lab.example.test. 300 IN A 192.168.56.101
```

The response identifies an IPv4 address associated with the domain.

### Step 3 — Retrieve the AAAA Record

```bash
dig lab.example.test AAAA
```

This query requests an IPv6 address.

An empty answer section does not necessarily indicate a DNS problem. The domain may simply have no AAAA record.

### Step 4 — Retrieve MX Records

```bash
dig lab.example.test MX
```

Example:

```text
lab.example.test. 300 IN MX 10 mail.example.test.
```

### Step 5 — Retrieve NS Records

```bash
dig lab.example.test NS
```

Example:

```text
lab.example.test. 300 IN NS ns1.example.test.
```

### Step 6 — Retrieve SOA Records

```bash
dig lab.example.test SOA
```

Review the serial number and other zone administration fields.

### Step 7 — Retrieve TXT Records

```bash
dig lab.example.test TXT
```

Example:

```text
lab.example.test. 300 IN TXT "v=spf1 -all"
```

This example is illustrative.

### Step 8 — Retrieve SRV Records

```bash
dig _sip._tcp.lab.example.test SRV
```

The queried service name is an example. Use a service that is actually configured in your laboratory.

### Exercise Questions

1. Which IPv4 address was returned?
2. Was an IPv6 address available?
3. Which mail servers were identified?
4. Which name servers were returned?
5. What information did the SOA record contain?
6. Were any TXT records available?
7. Did the queried SRV record exist?

---

## 6. Lab Exercise B — Using Metasploit DNS Enumeration

### Objective

Use Metasploit to retrieve common DNS records from an authorized laboratory domain.

### Module

```text
auxiliary/gather/enum_dns
```

### Step 1 — Load the Module

```msf
use auxiliary/gather/enum_dns
```

### Step 2 — Inspect Available Options

```msf
show options
```

Review the following options:

| Option | Description |
|---|---|
| `DOMAIN` | Target domain |
| `ENUM_AXFR` | Attempts DNS zone transfer |
| `ENUM_BRT` | Enables subdomain brute-force enumeration |
| `ENUM_A` | Retrieves A records |
| `ENUM_CNAME` | Retrieves CNAME records |
| `ENUM_MX` | Retrieves MX records |
| `ENUM_NS` | Retrieves NS records |
| `ENUM_SOA` | Retrieves SOA records |
| `ENUM_TXT` | Retrieves TXT records |
| `ENUM_SRV` | Retrieves common SRV records |
| `ENUM_RVL` | Performs reverse lookups |
| `IPRANGE` | Address range for reverse lookup |
| `WORDLIST` | Wordlist used for subdomain enumeration |
| `THREADS` | Number of enumeration threads |

### Step 3 — Configure the Domain

```msf
set DOMAIN lab.example.test
```

Use your actual authorized laboratory domain.

### Step 4 — Configure Safe Enumeration

Disable operations that are outside this exercise:

```msf
set ENUM_AXFR false
set ENUM_BRT false
set ENUM_RVL false
set ENUM_TLD false
```

Enable the DNS record queries:

```msf
set ENUM_A true
set ENUM_CNAME true
set ENUM_MX true
set ENUM_NS true
set ENUM_SOA true
set ENUM_TXT true
set ENUM_SRV true
```

### Step 5 — Review Configuration

```msf
show options
```

Verify:

- The correct domain is configured.
- Zone transfers are disabled.
- Brute-force enumeration is disabled.
- Reverse lookups are disabled.
- Only the intended record queries are enabled.

### Step 6 — Execute the Module

```msf
run
```

### Example Output

```text
[*] lab.example.test A: 192.168.56.101

[*] lab.example.test NS:
    ns1.example.test

[*] lab.example.test MX:
    mail.example.test

[*] lab.example.test TXT:
    "v=spf1 -all"

[*] Auxiliary module execution completed
```

This output is illustrative. Actual results depend on the DNS zone.

### Step 7 — Interpret the Results

| Finding | Interpretation |
|---|---|
| A | IPv4 address associated with the domain |
| CNAME | Alias information |
| MX | Mail infrastructure |
| NS | Authoritative DNS infrastructure |
| SOA | DNS zone administration |
| TXT | Domain-associated text information |
| SRV | Service location information |

### Exercise Questions

1. Did Metasploit retrieve the A record?
2. Did it identify any MX records?
3. Were NS records returned?
4. Did the TXT query produce a response?
5. Were any SRV records available?
6. Were the restricted enumeration options disabled?

---

## 7. Lab Exercise C — Querying a Specific DNS Server

### Objective

Understand how to direct DNS queries to a specific authorized DNS server.

A DNS query normally uses the resolver configured on the operating system.

However, administrators and security analysts may need to query a particular DNS server directly.

### Manual Query

Use the `@` syntax with `dig`:

```bash
dig @192.168.56.101 lab.example.test A
```

This requests the A record from the specified DNS server.

### Query an MX Record

```bash
dig @192.168.56.101 lab.example.test MX
```

### Query an NS Record

```bash
dig @192.168.56.101 lab.example.test NS
```

### Query a TXT Record

```bash
dig @192.168.56.101 lab.example.test TXT
```

### Query Using TCP

```bash
dig +tcp @192.168.56.101 lab.example.test A
```

This sends the DNS query over TCP.

### Understanding DNS Response Codes

| Response Code | Meaning |
|---|---|
| NOERROR | Query completed without a DNS error |
| NXDOMAIN | Requested domain name does not exist |
| SERVFAIL | Server could not complete the query |
| REFUSED | Server refused the query |
| FORMERR | Query format error |

### Exercise Questions

1. Why might you query a specific DNS server?
2. What does NXDOMAIN indicate?
3. What does REFUSED indicate?
4. How does `dig +tcp` change the query transport?

---

## 8. Lab Exercise D — Understanding DNS Zone Transfers

### Objective

Understand DNS zone transfers and why they matter during a security assessment.

A DNS zone transfer copies DNS zone information from one DNS server to another.

The common transfer mechanisms are:

| Type | Description |
|---|---|
| AXFR | Full zone transfer |
| IXFR | Incremental zone transfer |

Zone transfers are legitimate DNS administration operations.

However, an incorrectly configured DNS server may allow unauthorized parties to retrieve zone information.

### Why Zone Transfers Matter

A zone transfer may expose:

- Internal hostnames.
- Subdomain names.
- Mail server names.
- Network service names.
- Infrastructure naming conventions.

This information may increase the visibility of an organization's infrastructure.

### Safe Laboratory Policy

For this academy:

- Do not attempt zone transfers against third-party domains.
- Do not enable `ENUM_AXFR` in the standard enumeration exercise.
- Do not assume that an unsuccessful transfer proves the DNS server is secure.
- If you administer a DNS zone, review transfer permissions in the server configuration.
- Validate transfer behavior only in a dedicated test zone that you own.

### Defensive Recommendations

- Restrict AXFR to explicitly authorized secondary DNS servers.
- Use appropriate DNS server access controls.
- Monitor unusual zone transfer requests.
- Review authoritative DNS server configuration.
- Avoid exposing unnecessary internal records.

### Exercise Questions

1. What is AXFR?
2. What is IXFR?
3. Why can unrestricted zone transfers be a security concern?
4. Why should zone transfers be restricted?

---

## 9. Lab Exercise E — DNS Database Integration

### Objective

Understand how Metasploit stores DNS enumeration information.

Check the database:

```msf
db_status
```

Display discovered hosts:

```msf
hosts
```

Display services:

```msf
services
```

Review notes:

```msf
notes
```

The DNS enumeration module can store DNS information as notes when database reporting is available.

### Why Notes Matter

DNS results may contain information that does not fit neatly into a basic host and port record.

Notes help preserve additional assessment information.

Examples include:

- DNS record data.
- Domain information.
- Enumeration observations.
- Infrastructure relationships.

### Exercise Questions

1. Is the Metasploit database connected?
2. Were any DNS-related notes recorded?
3. Why is preserving DNS results useful?
4. How can DNS findings be correlated with service enumeration?

---

## 10. Understanding DNS Security Risks

DNS information is necessary for normal network operations. However, configuration problems can expose unnecessary information or affect service availability.

### 1. Unrestricted Zone Transfers

An improperly configured zone transfer may disclose DNS zone information.

### 2. Excessive Information Disclosure

DNS records may reveal infrastructure details that are not intended for public exposure.

### 3. Incorrect DNS Records

Incorrect or outdated records can direct clients to unintended systems.

### 4. Weak DNS Administration

Poor access controls and inadequate change management may allow unauthorized modifications.

### 5. Inappropriate Recursive Resolution

Publicly accessible recursive resolvers may create security and abuse risks if not configured appropriately.

### Defensive Recommendations

- Restrict zone transfers.
- Configure recursion according to intended resolver use.
- Review public DNS records periodically.
- Remove obsolete records.
- Protect DNS administration interfaces.
- Monitor DNS query patterns.
- Maintain authoritative server updates.
- Use DNSSEC where appropriate for the domain's security requirements.
- Maintain accurate DNS documentation.

---

## 11. Result Interpretation

Consider this illustrative DNS assessment:

```text
Domain: lab.example.test

A:
192.168.56.101

AAAA:
No record returned

NS:
ns1.example.test

MX:
10 mail.example.test

SOA:
ns1.example.test
admin.example.test
Serial: 2026120501

TXT:
"v=spf1 -all"

SRV:
No record returned for the queried service
```

### Valid Observations

- The domain has an IPv4 record.
- No AAAA record was returned for the queried name.
- An authoritative name server was identified.
- A mail exchange record was present.
- SOA administrative information was available.
- A TXT record was returned.
- No SRV record was returned for the specific service query.

### What Cannot Be Concluded

- That the domain has no IPv6 infrastructure.
- That the organization has no additional mail servers.
- That the DNS configuration is completely secure.
- That no other subdomains exist.
- That no internal DNS zones exist.
- That every DNS record has been discovered.

DNS enumeration results represent the responses to the queries performed.

---

## 12. Troubleshooting

| Problem | Possible Cause | Suggested Check |
|---|---|---|
| DNS query timeout | Server unreachable | Verify network connectivity |
| NXDOMAIN | Domain does not exist | Check domain spelling |
| SERVFAIL | Resolver or authoritative server problem | Review DNS server logs |
| REFUSED | Server policy rejected query | Review DNS access policy |
| No A record | Record unavailable | Query other record types |
| No AAAA record | IPv6 record not configured | Verify DNS zone |
| No MX record | No MX record published | Review mail configuration |
| Metasploit module fails | Incorrect configuration | Inspect `show options` |
| DNS notes unavailable | Database issue | Check `db_status` |
| Unexpected results | Resolver differences or caching | Query the authoritative server |

### Useful Commands

```msf
search type:auxiliary dns
info auxiliary/gather/enum_dns
use auxiliary/gather/enum_dns
show options
show advanced
back
```

Manual DNS utilities:

```bash
dig lab.example.test A
dig lab.example.test MX
dig lab.example.test NS
dig lab.example.test SOA
dig lab.example.test TXT
nslookup lab.example.test
```

---

## 13. Practical Challenge

### Scenario

You are performing an authorized DNS assessment against a dedicated laboratory domain.

Your objective is to collect and document the domain's DNS configuration.

### Requirements

**Task 1 — Domain Verification**

Confirm that the target domain belongs to your authorized laboratory.

**Task 2 — Manual Enumeration**

Retrieve A, AAAA, MX, NS, SOA, TXT, and an appropriate SRV record.

**Task 3 — Metasploit Enumeration**

Use `auxiliary/gather/enum_dns` to retrieve the same record categories.

**Task 4 — Safe Configuration**

Explicitly disable:

- `ENUM_AXFR`
- `ENUM_BRT`
- `ENUM_RVL`
- `ENUM_TLD`

**Task 5 — DNS Server Verification**

Query your designated laboratory DNS server directly.

**Task 6 — Result Comparison**

Compare Metasploit results with manual `dig` queries.

**Task 7 — Database Review**

Inspect hosts, services, and notes.

**Task 8 — Reporting**

Create a structured DNS enumeration report.

### Completion Checklist

- [ ] Verified domain authorization.
- [ ] Identified the DNS server.
- [ ] Retrieved A records.
- [ ] Checked AAAA records.
- [ ] Retrieved MX records.
- [ ] Retrieved NS records.
- [ ] Retrieved SOA records.
- [ ] Retrieved TXT records.
- [ ] Checked an appropriate SRV record.
- [ ] Used Metasploit DNS enumeration.
- [ ] Disabled zone transfer attempts.
- [ ] Disabled brute-force enumeration.
- [ ] Compared manual and Metasploit results.
- [ ] Reviewed database notes.
- [ ] Documented findings.

---

## 14. DNS Enumeration Report Template

Create:

`dns-enumeration-report.md`

```markdown
# DNS Enumeration Report

## 1. Assessment Information

Assessment Name:
Assessment Date:
Analyst:
Authorization Reference:

## 2. Target Information

Domain:
DNS Server:
DNS Server Address:
DNS Port:
Transport:

## 3. A Records

| Hostname | IPv4 Address | TTL |
|---|---|---|
| | | |

## 4. AAAA Records

| Hostname | IPv6 Address | TTL |
|---|---|---|
| | | |

## 5. MX Records

| Domain | Priority | Mail Server |
|---|---|---|
| | | |

## 6. NS Records

| Domain | Name Server |
|---|---|
| | |

## 7. SOA Records

Primary Name Server:
Responsible Party:
Serial Number:
Refresh:
Retry:
Expire:
Minimum TTL:

## 8. TXT Records

| Domain | TXT Value |
|---|---|
| | |

## 9. CNAME Records

| Alias | Canonical Name |
|---|---|
| | |

## 10. SRV Records

| Service | Priority | Weight | Port | Target |
|---|---|---|---|---|
| | | | | |

## 11. Metasploit Results

Module:
auxiliary/gather/enum_dns

Domain:
ENUM_AXFR:
ENUM_BRT:
ENUM_RVL:
ENUM_TLD:

Other Enabled Record Queries:

## 12. Manual Verification

Tool:
DNS Server:
Query Types:
Differences:

## 13. Database Integration

Database Status:
Recorded Hosts:
Recorded Services:
Recorded Notes:

## 14. Findings

Observation:
Evidence:
Potential Impact:
Recommended Review:

## 15. Recommendations

Restrict DNS zone transfers.
Review public DNS records.
Remove obsolete records.
Protect DNS administration.
Monitor DNS queries.
Review recursive resolver configuration.

## 16. Limitations

Unavailable Records:
Unqueried Services:
Authorization Restrictions:
Additional Validation Required:

## 17. Conclusion

Summarize the DNS infrastructure observations.

## 18. Authorization Statement

All testing was restricted to explicitly
authorized laboratory systems and domains.
```

---

## 15. Knowledge Check

Answer these questions before moving to the next laboratory.

1. What is DNS?
2. Which port is commonly used by DNS?
3. What is the purpose of an A record?
4. What is the difference between A and AAAA records?
5. What information does an MX record provide?
6. What is an NS record?
7. What is the purpose of an SOA record?
8. What information can a TXT record contain?
9. What is a CNAME record?
10. What is an SRV record?
11. What is the difference between AXFR and IXFR?
12. Why should DNS zone transfers be restricted?
13. Which Metasploit module is used for DNS enumeration?
14. Which option disables zone transfer attempts in the module?
15. Why should manual DNS results be compared with Metasploit results?

### Suggested Answers

1. A distributed naming system that provides information about domain names.
2. Port 53, using UDP and TCP.
3. Maps a domain name to an IPv4 address.
4. A maps to IPv4; AAAA maps to IPv6.
5. Mail exchange servers and their preferences.
6. An authoritative name server for a DNS zone.
7. Provides administrative information about a DNS zone.
8. Text information such as email security or domain verification data.
9. An alias pointing to another domain name.
10. A record that identifies a service location.
11. AXFR transfers a complete zone; IXFR transfers incremental changes.
12. Unrestricted transfers may disclose DNS infrastructure information.
13. `auxiliary/gather/enum_dns`.
14. `ENUM_AXFR false`.
15. To validate observations and identify differences between query methods.

---

## 16. Completion Criteria

This laboratory is complete when you can:

- Explain DNS fundamentals.
- Identify common DNS record types.
- Perform manual DNS queries.
- Use the Metasploit DNS enumeration module.
- Configure safe enumeration options.
- Query a specific DNS server.
- Understand zone transfer security.
- Interpret DNS responses.
- Review Metasploit database records.
- Produce a structured DNS enumeration report.

**Recommended passing score:** 80% on the knowledge check.

---

## 17. Official References

- [Rapid7 — DNS Record Scanner and Enumerator](https://www.rapid7.com/db/modules/auxiliary/gather/enum_dns/)
- [Rapid7 — DNS Enumeration Module Source](https://github.com/rapid7/metasploit-framework/blob/master/modules/auxiliary/gather/enum_dns.rb)
- [Rapid7 — DNS Enumeration API](https://docs.metasploit.com/api/Msf/Exploit/Remote/DNS/Enumeration.html)
- [Rapid7 — Using Metasploit](https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html)
- [RFC 1034 — Domain Names: Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035 — Domain Names: Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 3596 — DNS Extensions to Support IP Version 6](https://www.rfc-editor.org/rfc/rfc3596)
- [RFC 2782 — A DNS RR for Specifying the Location of Services](https://www.rfc-editor.org/rfc/rfc2782)
- [ISC — BIND 9 Documentation](https://bind9.readthedocs.io/)

---

## Next Lab

**Lab 15 — Database Enumeration**

In the next laboratory, you will examine database services, identify common database ports, understand service banners, and learn how to perform controlled database service discovery using Metasploit auxiliary modules.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
```
