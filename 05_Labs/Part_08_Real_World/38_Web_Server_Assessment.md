
# Lab 38 — Web Server Assessment

## Overview

Web servers are critical components of modern infrastructure. They host websites, APIs, business applications, and internal services.

A web server assessment evaluates the security configuration, exposure, and operational posture of these components.

This laboratory introduces a structured methodology for reviewing web server security using HTTP fundamentals, TLS configuration, security headers, service identification, and evidence-based reporting.

**Safety boundary:** All assessment activities must be explicitly authorized. This laboratory focuses on configuration review, non-invasive information gathering, and defensive validation. It does not include exploitation, authentication attacks, or unauthorized access.

## Learning Objectives

By the end of this laboratory, you should be able to:

- Explain the purpose of a web server assessment.
- Identify common web server technologies.
- Understand HTTP and HTTPS behavior.
- Review HTTP response headers.
- Evaluate basic TLS configuration.
- Identify common web server security weaknesses.
- Understand the role of Metasploit auxiliary modules in service identification.
- Prepare a structured web server assessment report.

## 1. Understanding Web Server Assessments

A web server assessment evaluates the security posture of a web-facing service.

The assessment may include:

- Server software identification.
- HTTP and HTTPS configuration.
- Security header review.
- TLS configuration.
- Certificate validity.
- Directory and resource exposure review.
- Error-message handling.
- Version and patch management.
- Logging and monitoring.
- Application and server separation.

### 1.1 Web Server vs. Web Application

These components are related but different.

| Component | Responsibility |
|---|---|
| Web server | Handles HTTP communication and serves content |
| Web application | Implements business functionality |
| Application server | Provides the runtime environment for applications |
| Reverse proxy | Receives requests and forwards them to backend services |
| Load balancer | Distributes requests across multiple servers |
| Database server | Stores and manages application data |

A web application vulnerability and a web server misconfiguration are not necessarily the same finding.

### 1.2 Common Web Server Technologies

| Technology | General description |
|---|---|
| Apache HTTP Server | Open-source web server |
| Nginx | Web server and reverse proxy |
| Microsoft IIS | Microsoft web server platform |
| Caddy | Web server with automated HTTPS capabilities |
| LiteSpeed | Web server technology |
| Tomcat | Java application server |

Technology identification is useful, but the presence of a particular server does not automatically indicate a vulnerability.

## 2. Scope and Authorization

Before assessing a web server, define the approved targets and permitted activities.

### 2.1 Scope Definition

| Field | Description |
|---|---|
| Assessment ID | Unique assessment identifier |
| Organization | Organization requesting the assessment |
| Target hostname | Approved hostname |
| Target IP | Approved server address |
| Application owner | Responsible team |
| Assessment window | Approved testing period |
| Permitted activities | Explicitly approved assessment actions |
| Excluded resources | Systems or paths outside scope |
| Emergency contact | Responsible escalation contact |

### 2.2 Rules of Engagement

The assessment plan should define:

- Written authorization.
- Approved hostnames and IP addresses.
- Approved HTTP and HTTPS endpoints.
- Request-rate restrictions.
- Testing schedule.
- Prohibited actions.
- Data-handling requirements.
- Evidence retention.
- Incident escalation.

Do not assess unrelated virtual hosts, third-party services, or infrastructure simply because they share an IP address.

## 3. HTTP Fundamentals

HTTP is an application-layer protocol used for communication between clients and web servers.

### 3.1 HTTP Request Structure

An HTTP request generally contains:

1. Request method.
2. Request target.
3. HTTP version.
4. Request headers.
5. Optional message body.

Common HTTP methods include:

| Method | General purpose |
|---|---|
| GET | Retrieve a resource |
| HEAD | Retrieve response headers without the normal response body |
| POST | Submit data for processing |
| PUT | Create or replace a resource |
| PATCH | Partially modify a resource |
| DELETE | Request resource deletion |
| OPTIONS | Describe supported communication options |

The presence of a method does not prove that it is safely or appropriately configured.

### 3.2 HTTP Response Structure

An HTTP response generally contains:

1. HTTP version.
2. Status code.
3. Response headers.
4. Optional response body.

### 3.3 Common HTTP Status Codes

| Status code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 301 | Moved Permanently |
| 302 | Found |
| 304 | Not Modified |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

A status code must be interpreted in context. For example, a 403 response does not independently prove that a resource is securely protected.

## 4. HTTP and HTTPS

HTTP communication does not inherently provide transport encryption.

HTTPS uses HTTP over TLS.

TLS helps provide:

- Confidentiality.
- Integrity.
- Server authentication through certificates.

### 4.1 TLS Review Areas

An HTTPS assessment should consider:

- Certificate validity.
- Certificate expiration.
- Certificate hostname.
- Certificate chain.
- Supported TLS versions.
- Cipher-suite configuration.
- Certificate renewal process.
- HTTP-to-HTTPS redirection.
- HSTS policy.

### 4.2 Certificate Review

A certificate review should record:

| Field | Description |
|---|---|
| Subject | Certificate identity |
| Issuer | Certificate authority |
| Valid from | Start of validity period |
| Valid until | Expiration date |
| Subject Alternative Names | Associated hostnames |
| Signature algorithm | Certificate signing algorithm |
| Chain status | Certificate-chain validation result |

A valid certificate does not guarantee that the web application is secure.

### 4.3 TLS Security Considerations

Review whether:

- Unsupported TLS versions are disabled.
- Modern TLS versions are supported.
- Certificate names match the intended hostname.
- Expired certificates are replaced.
- Certificate chains are valid.
- HTTP traffic is redirected appropriately.
- HSTS is configured where appropriate.

Do not modify production TLS configuration during an assessment without approved change control.

## 5. HTTP Security Headers

Security headers allow web servers and applications to communicate important browser security policies.

### 5.1 Common Security Headers

| Header | Purpose |
|---|---|
| Strict-Transport-Security | Instructs browsers to use HTTPS for a specified period |
| Content-Security-Policy | Defines permitted content sources and browser content restrictions |
| X-Content-Type-Options | Helps prevent MIME-type sniffing |
| X-Frame-Options | Controls whether a page may be displayed in a frame |
| Referrer-Policy | Controls referrer information sent by browsers |
| Permissions-Policy | Controls access to selected browser features |
| Cache-Control | Defines caching behavior |
| Set-Cookie | Sets cookie values and attributes |

### 5.2 Strict-Transport-Security

HSTS helps ensure that browsers use HTTPS for a domain after receiving the policy.

Assessment considerations:

- Is the header present?
- Is the `max-age` value appropriate?
- Are subdomains included where required?
- Is preload behavior relevant to the deployment?

### 5.3 Content-Security-Policy

CSP can reduce the impact of certain content-injection vulnerabilities by restricting permitted content sources.

Assessment considerations:

- Is the policy present?
- Are overly broad sources permitted?
- Are unsafe directives used?
- Does the policy match application requirements?

A CSP header should be reviewed in the context of the application's legitimate dependencies.

### 5.4 Cookie Security Attributes

Review cookies for appropriate attributes.

| Attribute | Purpose |
|---|---|
| Secure | Restricts cookie transmission to secure connections |
| HttpOnly | Prevents ordinary client-side scripts from accessing the cookie |
| SameSite | Controls cross-site cookie behavior |
| Path | Restricts the cookie's applicable URL path |
| Domain | Defines the cookie's domain scope |
| Expires / Max-Age | Controls cookie lifetime |

Not every cookie requires identical attributes. Requirements depend on the application's behavior and security model.

## 6. Web Server Information Gathering

Service identification helps establish which technologies and configurations are present.

### 6.1 HTTP Response Review

An approved HTTP response review may include:

- Status code.
- Server response headers.
- Content type.
- Redirect behavior.
- Cache directives.
- Security headers.
- Response size.
- Timing information.

Avoid collecting sensitive response bodies unless explicitly required and authorized.

### 6.2 Curl-Based Inspection

For an approved test endpoint, response headers can be reviewed using:

```bash
curl -I https://approved-lab.example
```

This is an illustrative command. Replace the hostname only with a target explicitly included in the assessment scope.

The command requests response headers and does not perform exploitation.

### 6.3 Metasploit Auxiliary Modules

Metasploit includes auxiliary modules that can support basic HTTP service identification.

Examples include:

| Module | General purpose |
|---|---|
| `auxiliary/scanner/http/http_version` | Identifies HTTP service information |
| `auxiliary/scanner/http/title` | Retrieves page title information |
| `auxiliary/scanner/http/http_header` | Reviews HTTP response header information where supported |

Module names and available options can vary by Framework version.

Before using any module, inspect its information and options, verify its intended behavior, and confirm that the target is authorized.

This laboratory does not require running a scanner.

### 6.4 Msfconsole Metadata Review

The following commands support module discovery and inspection:

```text
search type:auxiliary http
info auxiliary/scanner/http/http_version
show options
```

These commands inspect Metasploit module information and configuration metadata. They do not require launching a scan.

## 7. Common Web Server Security Weaknesses

A web server assessment should look for configuration weaknesses supported by evidence.

| Observation | Potential risk | Recommended review |
|---|---|---|
| Outdated server software | Known vulnerabilities may remain unpatched | Review vendor advisories and update status |
| Missing security headers | Browser-side protections may be incomplete | Review application security requirements |
| Weak TLS configuration | Reduced transport security | Review TLS policy |
| Exposed server version | Additional technology information is disclosed | Review information-disclosure policy |
| Directory listing enabled | Files may be exposed unintentionally | Review directory access configuration |
| Verbose error messages | Internal implementation details may be disclosed | Review error handling |
| Insecure cookie attributes | Session-related risks may increase | Review cookie policy |
| Unnecessary HTTP methods | Unexpected application functionality may be exposed | Review allowed-method policy |
| Missing access logging | Reduced investigation capability | Review logging configuration |
| Unrestricted administrative interface | Management exposure may be excessive | Review network access controls |

An observation should not be classified as a confirmed vulnerability without adequate supporting evidence.

## 8. Directory and Resource Exposure

Web servers may expose files and directories that are not intended for public access.

Examples of sensitive resource categories include:

- Backup files.
- Temporary files.
- Development artifacts.
- Configuration files.
- Debugging resources.
- Administrative interfaces.
- Unintended documentation.
- Deployment metadata.

### 8.1 Defensive Review

Review:

- Approved web-server document roots.
- Directory listing configuration.
- Access-control policies.
- Deployment procedures.
- Backup storage locations.
- Administrative endpoint restrictions.
- Public resource inventories.

Do not retrieve sensitive files or attempt access-control bypasses as part of this laboratory.

### 8.2 Exposure Classification

| Classification | Description |
|---|---|
| Expected public resource | Intended to be publicly accessible |
| Restricted resource | Requires documented access restrictions |
| Unintended exposure | Publicly visible resource without an approved business purpose |
| Unknown | Insufficient evidence to classify |

## 9. Logging and Monitoring

Web server logs provide important evidence for security monitoring and incident investigation.

### 9.1 Common Log Types

| Log type | Purpose |
|---|---|
| Access log | Records incoming requests and responses |
| Error log | Records server and application-related errors |
| Authentication log | Records relevant authentication events |
| TLS-related logs | May provide certificate or handshake-related information |
| Reverse proxy log | Records requests processed by an intermediary |

### 9.2 Important Log Fields

Common fields include:

- Timestamp.
- Client address.
- Request method.
- Request path.
- HTTP status code.
- User agent.
- Response size.
- Request identifier.
- Processing duration.

### 9.3 Monitoring Questions

1. Are access logs enabled?
2. Are error logs collected centrally?
3. Are timestamps synchronized?
4. Are suspicious request patterns monitored?
5. Are administrative events recorded?
6. Are logs protected from unauthorized modification?
7. Are retention periods documented?

Avoid collecting unnecessary personal or sensitive information.

## 10. Vulnerability Assessment and Validation

Web server vulnerability assessment should combine version information, configuration evidence, and vendor advisories.

### 10.1 Validation Sources

Useful sources include:

- Vendor security advisories.
- CVE records.
- NVD.
- CISA Known Exploited Vulnerabilities catalog.
- Official product lifecycle documentation.

### 10.2 Validation Workflow

```text
Service Identification
        |
        v
Version Verification
        |
        v
Vendor Advisory Review
        |
        v
Configuration Assessment
        |
        v
Patch Status Review
        |
        v
Evidence Classification
        |
        v
Reporting
```

A version match alone is not sufficient proof of vulnerability.

### 10.3 Finding Classification

| Classification | Meaning |
|---|---|
| Confirmed | Evidence supports the finding |
| Potential | An issue may exist but requires further validation |
| Informational | Relevant security observation |
| False positive | Evidence does not support the initial indication |
| Not assessed | Insufficient evidence or authorization |

Intrusive validation requires separate authorization and an approved operational plan.

## 11. Practical Exercise — Web Server Assessment

This exercise uses a fictional environment.

No exploitation, authentication attacks, or unauthorized resource access is required.

### Scenario

An organization has authorized a configuration assessment of a web server.

The fictional server inventory contains:

| Asset ID | Hostname | Service | Port |
|---|---|---|---:|
| WEB-001 | web-lab-01.example | HTTP | 80 |
| WEB-002 | web-lab-01.example | HTTPS | 443 |
| WEB-003 | web-lab-02.example | HTTPS | 443 |

The assessment team has received the following fictional observations:

| Observation ID | Observation |
|---|---|
| OBS-001 | HTTPS certificate is valid |
| OBS-002 | HSTS header was not observed |
| OBS-003 | Server version information appears in a response header |
| OBS-004 | Access logging is enabled |
| OBS-005 | Directory listing configuration is unknown |
| OBS-006 | Application owner is not recorded |

These observations are fictional and do not describe real systems.

### Exercise A: Scope Review

Document:

- Authorized hostnames.
- Approved ports.
- Assessment period.
- Excluded endpoints.
- Permitted inspection methods.
- Evidence-handling requirements.

### Exercise B: HTTP Security Review

For each observation, classify it as:

- Confirmed configuration observation.
- Potential security concern.
- Informational.
- Unknown.

Explain the evidence required to reach a final conclusion.

### Exercise C: TLS Review

Create a TLS assessment record:

| Field | Result |
|---|---|
| Hostname | |
| Certificate issuer | |
| Validity period | |
| Hostname match | |
| Certificate chain | |
| TLS versions | |
| HSTS status | |
| Overall assessment | |

Use `Not assessed` for information that is unavailable.

### Exercise D: Security Header Review

Complete the table:

| Header | Observed | Assessment notes |
|---|---|---|
| Strict-Transport-Security | | |
| Content-Security-Policy | | |
| X-Content-Type-Options | | |
| X-Frame-Options | | |
| Referrer-Policy | | |
| Permissions-Policy | | |
| Cache-Control | | |

Do not assume that every application requires identical header values.

### Exercise E: Findings Preparation

Create at least three findings using the observations supplied in the scenario.

Include:

- Finding title.
- Evidence.
- Potential impact.
- Confidence level.
- Recommended remediation.
- Assessment limitations.

## 12. Web Server Assessment Report

### 12.1 Executive Summary

Summarize:

- Assessment objective.
- Target web servers.
- Main configuration observations.
- Highest-priority findings.
- Recommended improvements.

### 12.2 Assessment Scope

| Field | Description |
|---|---|
| Assessment ID | |
| Organization | |
| Assessment owner | |
| Assessment period | |
| Authorized hostnames | |
| Authorized ports | |
| Excluded resources | |
| Assessment limitations | |

### 12.3 Technology Inventory

| Hostname | Web server | Version | Protocol | Evidence source |
|---|---|---|---|---|
| | | | | |

### 12.4 TLS and Certificate Summary

| Hostname | Certificate status | TLS assessment | Notes |
|---|---|---|---|
| | | | |

### 12.5 Security Header Summary

| Hostname | Header | Observation | Assessment |
|---|---|---|---|
| | | | |

### 12.6 Findings

For each finding, use the following structure:

**Finding ID:**

**Title:**

**Severity:**

**Affected host:**

**Observation:**

Describe the observed condition.

**Evidence:**

List the supporting records and observations.

**Impact:**

Explain the potential technical or business consequences.

**Recommendation:**

Provide an actionable remediation recommendation.

**Limitations:**

Document missing information or restrictions.

### 12.7 Remediation Plan

| Finding ID | Recommendation | Responsible team | Priority | Status |
|---|---|---|---|---|
| | | | | |

## 13. Common Mistakes

| Mistake | Why it matters |
|---|---|
| Treating HTTPS as proof of complete security | HTTPS protects transport but not every application component |
| Assuming a valid certificate means a secure application | Certificate validity is only one security property |
| Treating every missing header as critical | Impact depends on application architecture |
| Trusting server headers as definitive version evidence | Headers may be inaccurate or intentionally altered |
| Ignoring reverse proxies | The visible server may not be the backend application server |
| Collecting sensitive response bodies | Creates unnecessary data-handling risk |
| Treating a status code as proof of authorization | HTTP responses do not establish business authorization |
| Ignoring logging | Reduces detection and investigation capability |
| Testing unrelated hostnames | Can exceed the approved scope |

## 14. Knowledge Check

1. What is the purpose of a web server assessment?
2. What is the difference between a web server and a web application?
3. What is the difference between HTTP and HTTPS?
4. What information can an HTTP response header provide?
5. What is the purpose of HSTS?
6. What does Content-Security-Policy control?
7. What is the purpose of the Secure cookie attribute?
8. Why is a valid TLS certificate not proof of complete application security?
9. What information can Metasploit HTTP auxiliary modules provide?
10. Why should server version information be validated against vendor sources?
11. What is the purpose of access logs?
12. Why should exposed directories be reviewed carefully?
13. What is the difference between an observation and a confirmed vulnerability?
14. Why must all web server assessment activities remain within the authorized scope?

## 15. Completion Checklist

- [ ] Understood web server assessment objectives.
- [ ] Distinguished web servers and web applications.
- [ ] Reviewed scope and authorization requirements.
- [ ] Understood HTTP request and response structures.
- [ ] Reviewed common HTTP status codes.
- [ ] Understood HTTPS and TLS.
- [ ] Reviewed certificate validation concepts.
- [ ] Identified common security headers.
- [ ] Reviewed cookie security attributes.
- [ ] Understood Metasploit HTTP auxiliary modules.
- [ ] Reviewed common web server weaknesses.
- [ ] Understood logging and monitoring requirements.
- [ ] Completed the fictional web server assessment.
- [ ] Prepared an assessment report.
- [ ] Answered the knowledge check.

## 16. References

- [Rapid7 — Metasploit Documentation](https://docs.metasploit.com/)
- [Rapid7 — HTTP Auxiliary Modules](https://docs.metasploit.com/)
- [OWASP — Secure Headers Project](https://owasp.org/www-project-secure-headers/)
- [OWASP — Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP — Transport Layer Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)
- [Mozilla Observatory](https://observatory.mozilla.org/)
- [NIST — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final)

---

## Next Laboratory

**Lab 39 — Windows Server Assessment**

The next laboratory focuses on Windows Server security configuration, service exposure, remote management, authentication policy, patch management, and defensive assessment reporting.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
