# Quiz 03 — Part 03 — Information Gathering

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Structured Knowledge Assessment
</p>

---

## Assessment Overview

**Scope:** Course auxiliary-module and target-identification concepts; Labs 06–16: host discovery, service enumeration, network information, HTTP, SMB, FTP, SSH, DNS, databases, and vulnerability scanning.  
**Format:** Multiple choice and applied reasoning  
**Questions:** 20  
**Suggested Time:** 45 minutes  
**Total:** 100 points

This assessment checks understanding, interpretation, and professional decision-making. Choose the single best answer for each multiple-choice question. Unless stated otherwise, each question has one correct answer.

### Scoring

- Multiple-choice questions are equally weighted.
- Convert the number of correct answers to a percentage: `(correct answers / 20) × 100`.
- The suggested pass threshold is **70%**.
- The answer key is provided in the separate `Answer_Key.md` file. Complete the quiz before reviewing it.

## Section A — Multiple Choice

### Question 1

What is the primary goal of information gathering in an authorized assessment?

A. Build an evidence-based understanding of in-scope assets and services
B. Modify every discovered service
C. Obtain credentials from every host
D. Execute an exploit against every port

### Question 2

Why should host discovery results be treated as time-sensitive?

A. Network reachability and asset state can change
B. Host records never expire
C. IP addresses always identify one physical device
D. Discovery output is a legal authorization

### Question 3

What is the difference between a host and a service record?

A. A host record describes an asset; a service record describes a service observed on a host and port
B. They are identical
C. A service record always contains credentials
D. A host record is a payload

### Question 4

What does a TCP port number generally identify?

A. An endpoint associated with a transport-layer service or application
B. A physical machine's serial number
C. A user's identity
D. A vulnerability severity score

### Question 5

Why is service version information valuable?

A. It can help compare observed software with vendor advisories and known vulnerabilities
B. It guarantees exploitability
C. It replaces patch verification
D. It always reveals the operating system

### Question 6

What is a key limitation of banner-based service identification?

A. Banners can be hidden, modified, proxied, or inaccurate
B. Banners always reveal exact patch levels
C. Banners are only available for databases
D. Banners are legally binding

### Question 7

Which protocol is commonly associated with encrypted web traffic?

A. HTTPS
B. FTP
C. Telnet
D. TFTP

### Question 8

Which service is commonly associated with SMB?

A. File and printer sharing in Windows-oriented networks
B. Domain name resolution
C. Secure remote shell
D. Web browsing

### Question 9

Which protocol is used for secure remote command-line access?

A. SSH
B. FTP
C. HTTP
D. DNS

### Question 10

What is the primary function of DNS?

A. Translate names and provide distributed naming information
B. Encrypt all web traffic
C. Assign local file permissions
D. Manage Metasploit sessions

### Question 11

What does an MX record identify?

A. Mail exchange servers for a domain
B. An IPv6 address
C. A web server certificate
D. A TCP port scan result

### Question 12

Why should database enumeration be carefully scoped?

A. Database services may contain sensitive business data and enumeration can affect availability
B. Database services cannot be assessed
C. Database ports are always public
D. Enumeration automatically patches databases

### Question 13

What is the purpose of vulnerability scanning?

A. Identify potential weaknesses for further validation and prioritization
B. Prove every finding is exploitable
C. Replace patch management
D. Guarantee no vulnerabilities remain

### Question 14

What is a false positive?

A. A reported issue that is not actually present or applicable
B. A confirmed vulnerability
C. A successful backup
D. An out-of-scope host

### Question 15

What is a false negative?

A. A real issue that the assessment fails to identify
B. A scanner alert that is incorrect
C. A duplicate host record
D. A valid service banner

### Question 16

Which evidence is strongest when identifying a service?

A. Multiple consistent observations, such as protocol behavior, product metadata, and version evidence
B. A port number alone
C. An old inventory spreadsheet only
D. A guess based on the hostname

### Question 17

Why should an analyst record scan time and source?

A. To preserve context and reproducibility of observations
B. To make the report longer
C. To avoid documenting scope
D. Because timestamps identify passwords

### Question 18

What should happen when an in-scope test unexpectedly reaches an out-of-scope asset?

A. Stop the activity, preserve relevant evidence, and follow the rules-of-engagement escalation process
B. Continue because the asset is reachable
C. Add it to scope without approval
D. Delete the logs

### Question 19

Which is the best description of enumeration?

A. Collecting more detailed information about identified systems, services, or resources
B. Automatically exploiting a service
C. Changing firewall rules
D. Generating payloads

### Question 20

What is the correct conclusion when a service scanner returns no result?

A. The service is not proven absent; consider filtering, timeout, protocol, and tool limitations
B. The host is definitely secure
C. The host does not exist
D. The port is definitely closed

## Section B — Applied Reflection

Answer in your own words. These prompts are intended for discussion or instructor review and are not included in the multiple-choice score.

1. Which concept in this section is easiest to misunderstand, and why?
2. What evidence would you collect before making a technical conclusion?
3. Identify one operational risk and one mitigation relevant to this section.
4. Explain how you would document uncertainty rather than presenting an assumption as fact.

## Submission Checklist

- [ ] Every multiple-choice question answered.
- [ ] Applied reflection completed.
- [ ] Uncertain answers marked for later review.
- [ ] Answers checked only after completing the assessment.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
