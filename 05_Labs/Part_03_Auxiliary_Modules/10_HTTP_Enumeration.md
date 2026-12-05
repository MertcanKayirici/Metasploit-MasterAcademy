
# Lab 10 — HTTP Enumeration

## Overview

HTTP Enumeration is the process of collecting information from web servers and web applications through authorized HTTP and HTTPS requests.

During a security assessment, identifying a web server's software, response headers, page title, supported HTTP methods, and exposed application paths helps establish an initial understanding of its attack surface.

Metasploit Framework provides auxiliary scanner modules that can collect several types of HTTP information without exploiting the target.

In this laboratory, you will use selected Metasploit modules and standard command-line tools to inspect an intentionally configured web server.

**Lab:** 10  
**Part:** 03 — Auxiliary Modules  
**Difficulty:** Beginner–Intermediate  
**Primary Tool:** Metasploit Framework  
**Focus:** HTTP and HTTPS Enumeration

---

## Learning Objectives

By completing this laboratory, you will be able to:

- Explain the purpose of HTTP enumeration.
- Understand HTTP requests and responses.
- Identify common HTTP response status codes.
- Inspect HTTP response headers.
- Identify web server information.
- Retrieve HTML page titles.
- Identify HTTP methods advertised by a web server.
- Use Metasploit HTTP auxiliary modules.
- Configure HTTP and HTTPS scanner options.
- Interpret enumeration results.
- Document web server information.
- Identify potential security misconfigurations without exploiting them.

---

## 1. Laboratory Requirements

### Required Environment

Prepare the following environment:

| Component | Description |
|---|---|
| Attack Machine | Kali Linux or another supported Linux environment |
| Target Machine | An intentionally configured laboratory web server |
| Metasploit | Installed and operational |
| Network | Isolated virtual network |
| Target Service | HTTP or HTTPS |
| Authorization | Explicitly authorized laboratory target |

### Example Network Configuration

The following addresses are illustrative. Replace them with the addresses assigned to your own laboratory.

| Machine | Example Address |
|---|---|
| Attack Machine | `192.168.56.10` |
| Web Server | `192.168.56.101` |
| HTTP Port | `80/TCP` |
| HTTPS Port | `443/TCP` |

Before continuing, verify that the target is reachable.

```bash
ping -c 4 192.168.56.101
```

Check whether the expected HTTP port is accessible:

```bash
nc -vz 192.168.56.101 80
```

For HTTPS:

```bash
nc -vz 192.168.56.101 443
```

A failed connection does not necessarily mean the host is offline. A service may be unavailable, filtered, or configured on a different port.

---

## 2. Understanding HTTP Enumeration

HTTP stands for Hypertext Transfer Protocol.

It is an application-layer protocol used for communication between clients and web servers.

HTTPS is HTTP protected by TLS encryption.

### Common HTTP Ports

| Port | Protocol | Description |
|---|---|---|
| 80 | HTTP | Common unencrypted web traffic |
| 443 | HTTPS | Common TLS-protected web traffic |
| 8080 | HTTP | Frequently used alternative HTTP port |
| 8443 | HTTPS | Frequently used alternative HTTPS port |

These are common conventions, not strict requirements. Web applications can use other ports.

### HTTP Request Structure

A simplified HTTP request:

```http
GET / HTTP/1.1
Host: 192.168.56.101
User-Agent: Mozilla/5.0
Accept: text/html
Connection: close
```

Important elements:

| Element | Description |
|---|---|
| Method | Action requested by the client |
| URI | Requested resource |
| HTTP Version | Protocol version |
| Host | Requested virtual host |
| User-Agent | Client identification |
| Accept | Accepted response content types |

### HTTP Response Structure

A simplified response:

```http
HTTP/1.1 200 OK
Server: Apache
Content-Type: text/html
Content-Length: 1250
Connection: close
```

Important response elements:

| Element | Description |
|---|---|
| Status Code | Result of the HTTP request |
| Server | Server software information, if disclosed |
| Content-Type | Response content type |
| Content-Length | Response body size |
| Location | Redirect destination, when provided |

---

## 3. Understanding HTTP Status Codes

HTTP status codes describe the result of a request.

| Status Code | Meaning | Interpretation |
|---|---|---|
| 200 | OK | Request succeeded |
| 301 | Moved Permanently | Permanent redirect |
| 302 | Found | Temporary redirect |
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Authentication required |
| 403 | Forbidden | Access is denied |
| 404 | Not Found | Resource was not found |
| 405 | Method Not Allowed | Method is not allowed for the resource |
| 500 | Internal Server Error | Server encountered an error |
| 502 | Bad Gateway | Invalid upstream response |
| 503 | Service Unavailable | Service temporarily unavailable |

### Important Notes

- A `200` response does not prove that an application is secure.
- A `403` response does not prove that a resource does not exist.
- A `404` response may be customized by the application.
- A redirect may lead to another hostname, path, or protocol.
- Status codes should be interpreted alongside response headers and application behavior.

---

## 4. Understanding HTTP Headers

HTTP headers provide additional information about requests and responses.

### Common Response Headers

| Header | Purpose |
|---|---|
| `Server` | May identify server software |
| `Content-Type` | Describes response content |
| `Content-Length` | Indicates response body size |
| `Location` | Specifies a redirect destination |
| `Set-Cookie` | Sends cookie information |
| `Cache-Control` | Defines caching behavior |
| `Strict-Transport-Security` | Provides an HTTPS enforcement policy |
| `Content-Security-Policy` | Defines browser content restrictions |
| `X-Content-Type-Options` | Controls MIME type sniffing behavior |
| `X-Frame-Options` | Provides clickjacking-related framing restrictions |

### Security Considerations

Some headers disclose useful server information.

For example:

```http
Server: Apache/2.4.x
```

This may reveal the web server family and a version string.

However:

- Headers can be removed.
- Header values can be modified.
- Version strings can be inaccurate.
- A disclosed version alone does not prove a vulnerability.

Record observations as evidence, not as confirmed vulnerabilities.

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

Search for HTTP auxiliary modules:

```msf
search type:auxiliary scanner http
```

You can narrow the search:

```msf
search type:auxiliary http title
```

Inspect a module before using it:

```msf
info auxiliary/scanner/http/title
```

Metasploit auxiliary modules can perform data gathering and administrative tasks without necessarily exploiting a target.

---

## 6. Lab Exercise A — HTTP Server Identification

### Objective

Identify the HTTP server software information disclosed by the target.

### Module

```text
auxiliary/scanner/http/http_version
```

This module retrieves version information exposed by the HTTP service.

### Step 1 — Select the Module

```msf
use auxiliary/scanner/http/http_version
```

### Step 2 — Inspect Options

```msf
show options
```

Important options:

| Option | Description |
|---|---|
| `RHOSTS` | Authorized target address or range |
| `RPORT` | Target TCP port |
| `SSL` | Enables TLS for HTTPS |
| `VHOST` | Specifies an HTTP virtual host |
| `THREADS` | Controls concurrent scanner threads |

### Step 3 — Configure the Target

For the example HTTP target:

```msf
set RHOSTS 192.168.56.101
set RPORT 80
set SSL false
```

Use the actual address and port of your laboratory web server.

### Step 4 — Execute the Scanner

```msf
run
```

### Example Output

```text
[+] 192.168.56.101:80 Apache/2.4.x
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

The output above is illustrative. Your results depend on the target configuration.

### Step 5 — Record the Result

Document:

- Target IP address.
- Target port.
- Detected server information.
- Whether a response was received.
- Any limitations or uncertainty.

### Exercise Questions

1. Which web server information was disclosed?
2. Was a version string returned?
3. Does the version string prove that the server is vulnerable?
4. What could prevent the server from disclosing its identity?

---

## 7. Lab Exercise B — HTTP Page Title Enumeration

### Objective

Retrieve the HTML page title and selected response information.

### Module

```text
auxiliary/scanner/http/title
```

The module sends an HTTP GET request and can return:

- HTTP response status.
- Server header.
- HTML title.
- Redirect location, if provided.

It can also store captured information in Metasploit notes.

### Step 1 — Select the Module

```msf
use auxiliary/scanner/http/title
```

### Step 2 — Inspect Options

```msf
show options
```

Important options:

| Option | Description |
|---|---|
| `RHOSTS` | Target address |
| `RPORT` | Target HTTP port |
| `SSL` | Enables HTTPS |
| `TARGETURI` | Base path to request |
| `VHOST` | Virtual host |
| `SHOW_TITLES` | Displays captured page titles |
| `STORE_NOTES` | Stores captured information in notes |
| `THREADS` | Concurrent scanner threads |

### Step 3 — Configure the Target

```msf
set RHOSTS 192.168.56.101
set RPORT 80
set TARGETURI /
set SSL false
```

For a specific authorized application path, `TARGETURI` can be changed accordingly.

### Step 4 — Execute the Module

```msf
run
```

### Example Output

```text
[+] [192.168.56.101:80] [C:200] [R:] [S:Apache/2.4.x] Laboratory Web Portal
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

This output is illustrative.

### Step 5 — Review Stored Notes

If note storage is enabled:

```msf
notes -t http.title
```

This can help preserve captured information for later reporting.

### Exercise Questions

1. What was the HTML page title?
2. What HTTP status code was returned?
3. Was a server header available?
4. Was a redirect reported?
5. Why might a page have no HTML title?

---

## 8. Lab Exercise C — HTTP Method Enumeration

### Objective

Identify HTTP methods advertised by the web server.

### Module

```text
auxiliary/scanner/http/options
```

This module queries the web server for its available HTTP methods.

### Step 1 — Select the Module

```msf
use auxiliary/scanner/http/options
```

### Step 2 — Inspect Options

```msf
show options
```

Review the target, port, TLS, virtual host, and concurrency options.

### Step 3 — Configure the Target

```msf
set RHOSTS 192.168.56.101
set RPORT 80
set SSL false
```

### Step 4 — Execute the Scanner

```msf
run
```

### Example Output

```text
[*] 192.168.56.101 allows OPTIONS, GET, HEAD, POST
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

This output is illustrative.

### Understanding Common HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve a resource |
| HEAD | Retrieve response headers without the normal response body |
| POST | Submit data |
| OPTIONS | Discover communication options |
| PUT | Create or replace a resource |
| DELETE | Request resource deletion |
| PATCH | Apply a partial modification |
| TRACE | Diagnostic request method |

### Important Security Note

A method being advertised does not automatically mean that it can successfully perform an operation.

For example:

- An advertised `DELETE` method does not prove that deletion is permitted.
- An advertised `PUT` method does not prove that arbitrary files can be uploaded.
- An advertised `TRACE` method does not automatically establish a vulnerability.

This exercise is limited to identifying advertised methods. Do not test destructive or state-changing methods.

### Exercise Questions

1. Which methods were advertised?
2. Was `OPTIONS` available?
3. Were any methods unexpected for the application?
4. Why should advertised methods be reviewed by the server administrator?
5. Why is method advertisement different from authorization?

---

## 9. Lab Exercise D — Manual HTTP Verification

### Objective

Compare Metasploit results with direct HTTP observations.

You can use `curl` to inspect the target independently.

### Retrieve Response Headers

```bash
curl -I http://192.168.56.101/
```

This sends a HEAD request.

### Retrieve the HTML Page

```bash
curl -i http://192.168.56.101/
```

This displays response headers and the response body.

### Retrieve Headers from HTTPS

```bash
curl -I https://192.168.56.101/
```

For a laboratory HTTPS service using a self-signed certificate, certificate validation may fail. Only in that isolated test environment, you can use:

```bash
curl -k -I https://192.168.56.101/
```

The `-k` option disables certificate verification. Do not use it as a general security recommendation.

### Inspect the HTML Title

```bash
curl -s http://192.168.56.101/ | grep -i "<title"
```

This is a simple text-based inspection and may not detect titles generated dynamically by JavaScript.

### Compare Results

| Observation | Metasploit | curl |
|---|---|---|
| HTTP status | | |
| Server header | | |
| Page title | | |
| Redirect information | | |
| Response behavior | | |

### Analysis

If results differ, investigate:

- Whether the same path was requested.
- Whether the same HTTP or HTTPS port was used.
- Whether a virtual host was required.
- Whether redirects were followed.
- Whether the application generated dynamic content.
- Whether the server changed its response between requests.

---

## 10. Lab Exercise E — HTTPS Enumeration

### Objective

Understand how HTTP enumeration changes when the target uses HTTPS.

HTTPS protects HTTP communication using TLS.

For a laboratory HTTPS service, configure the appropriate port and enable SSL in the Metasploit module.

### Example: HTTP Version Module

```msf
use auxiliary/scanner/http/http_version
set RHOSTS 192.168.56.101
set RPORT 443
set SSL true
show options
run
```

### Example: HTTP Title Module

```msf
use auxiliary/scanner/http/title
set RHOSTS 192.168.56.101
set RPORT 443
set SSL true
set TARGETURI /
show options
run
```

These commands assume that the target actually provides HTTPS on port 443.

### Important Considerations

- HTTPS requires TLS negotiation.
- A certificate may be self-signed or expired.
- The certificate hostname may not match the target address.
- Virtual hosting may affect the response.
- A TLS connection does not guarantee that the web application is secure.

Record certificate and connection issues separately from application-level observations.

---

## 11. Understanding Virtual Hosts

A single web server can host multiple websites.

This is commonly implemented using HTTP virtual hosting.

The `Host` header identifies the requested hostname.

Example:

```http
GET / HTTP/1.1
Host: portal.lab.local
```

The same IP address may serve different websites depending on the hostname.

Metasploit HTTP modules may provide a `VHOST` option.

Example:

```msf
set VHOST portal.lab.local
```

Only use hostnames that are part of your authorized laboratory configuration.

### Exercise

1. Determine whether the laboratory server uses virtual hosting.
2. Identify the expected hostname from the lab configuration.
3. Compare the response with and without the correct virtual host.
4. Record any differences.

---

## 12. Result Interpretation

HTTP enumeration produces observations that need to be interpreted carefully.

### Example Finding

```text
Target: 192.168.56.101
Port: 80/TCP
Service: HTTP
Server Header: Apache/2.4.x
Page Title: Laboratory Web Portal
Status Code: 200
Advertised Methods: GET, HEAD, POST, OPTIONS
```

### What Can Be Concluded?

- An HTTP service responded on port 80.
- The server disclosed an Apache-related version string.
- The application returned a page title.
- The observed response used HTTP status code 200.
- The server advertised several HTTP methods.

### What Cannot Be Concluded?

- That the server is vulnerable.
- That the disclosed software version is accurate.
- That every advertised method is usable.
- That authentication is properly configured.
- That the application has no hidden endpoints.
- That the web application is secure.

Further validation requires additional evidence and an authorized assessment scope.

---

## 13. Troubleshooting

| Problem | Possible Cause | Suggested Check |
|---|---|---|
| Connection refused | Service is not listening | Verify the target service |
| Connection timeout | Firewall or routing issue | Check network connectivity |
| No HTTP response | Wrong port or protocol | Verify HTTP/HTTPS configuration |
| TLS error | Certificate or TLS configuration | Inspect the certificate and service |
| Unexpected page title | Wrong virtual host or path | Review `VHOST` and `TARGETURI` |
| No server header | Header is hidden or removed | Inspect the complete response |
| No title returned | Missing or dynamically generated title | Inspect the HTML manually |
| Unexpected status code | Application behavior or redirect | Review response headers |
| Different Metasploit and curl results | Different request behavior | Compare paths, headers, and protocols |

### Useful Metasploit Commands

```msf
show options
show advanced
info
back
search type:auxiliary http
```

When troubleshooting, inspect the module's documentation before changing options.

---

## 14. Practical Challenge

### Scenario

You are responsible for conducting an authorized HTTP enumeration exercise against a laboratory web server.

Your task is to collect and document the available HTTP information.

### Requirements

**Task 1 — Service Verification**

Verify that the target HTTP service is reachable.

**Task 2 — Server Identification**

Use the HTTP version scanner to collect server information.

**Task 3 — Page Title**

Use the HTTP title module to identify the page title.

**Task 4 — Method Enumeration**

Use the HTTP options module to identify advertised methods.

**Task 5 — Manual Verification**

Use `curl` to independently inspect the response.

**Task 6 — HTTPS Comparison**

If the laboratory provides HTTPS, compare the HTTP and HTTPS observations.

**Task 7 — Reporting**

Create a consolidated HTTP enumeration report.

### Completion Checklist

- [ ] Verified the target is in scope.
- [ ] Confirmed HTTP service availability.
- [ ] Identified the HTTP server information.
- [ ] Retrieved the page title.
- [ ] Identified advertised HTTP methods.
- [ ] Inspected response headers.
- [ ] Compared Metasploit and curl results.
- [ ] Investigated any unexpected behavior.
- [ ] Documented findings and limitations.

---

## 15. HTTP Enumeration Report Template

Create:

`http-enumeration-report.md`

```markdown
# HTTP Enumeration Report

## 1. Assessment Information

Assessment Name:
Assessment Date:
Analyst:
Target IP:
Authorization Reference:

## 2. Target Information

Target Host:
HTTP Port:
HTTPS Port:
Virtual Host:
Application Path:

## 3. HTTP Service Identification

Metasploit Module:
Detected Server:
Server Version String:
Response Status:
Additional Observations:

## 4. HTTP Page Information

Page Title:
Response Status:
Server Header:
Redirect Location:
Requested URI:

## 5. HTTP Method Enumeration

| Method | Advertised | Notes |
|---|---|---|
| GET | | |
| HEAD | | |
| POST | | |
| OPTIONS | | |
| PUT | | |
| DELETE | | |
| PATCH | | |
| TRACE | | |

## 6. Response Header Analysis

| Header | Observed Value | Notes |
|---|---|---|
| Server | | |
| Content-Type | | |
| Content-Length | | |
| Location | | |
| Cache-Control | | |
| Strict-Transport-Security | | |
| Content-Security-Policy | | |
| X-Content-Type-Options | | |
| X-Frame-Options | | |

## 7. HTTPS Observations

HTTPS Available:
TLS Connection:
Certificate Observations:
Hostname Match:
Additional Notes:

## 8. Tool Comparison

Metasploit Results:
curl Results:
Differences:
Possible Explanations:

## 9. Findings

Observation 1:
Evidence:
Impact:
Recommended Review:

Observation 2:
Evidence:
Impact:
Recommended Review:

## 10. Limitations

Unreachable Services:
Unavailable Information:
Potential False Positives:
Additional Validation Required:

## 11. Conclusion

Summarize the HTTP services and information
identified during the authorized assessment.

## 12. Authorization Statement

All testing was restricted to explicitly
authorized laboratory systems.
```

---

## 16. Knowledge Check

Answer the following questions before moving to the next laboratory.

1. What is the difference between HTTP and HTTPS?
2. Which port is commonly used by HTTP?
3. Which port is commonly used by HTTPS?
4. What information can the `Server` response header disclose?
5. What does an HTTP status code of 403 indicate?
6. Which Metasploit module identifies HTTP server version information?
7. Which Metasploit module retrieves HTML page titles?
8. Which module identifies advertised HTTP methods?
9. What is the purpose of the `VHOST` option?
10. Does an advertised HTTP DELETE method prove that a resource can be deleted?
11. Why should a server version string not be treated as proof of a vulnerability?
12. Why is it useful to compare Metasploit results with `curl`?

### Suggested Answers

1. HTTPS protects HTTP communication using TLS.
2. Port 80.
3. Port 443.
4. It may disclose web server software information.
5. The server refuses access to the requested resource.
6. `auxiliary/scanner/http/http_version`.
7. `auxiliary/scanner/http/title`.
8. `auxiliary/scanner/http/options`.
9. It specifies the virtual hostname requested from the server.
10. No. It only indicates that the method is advertised.
11. The version may be inaccurate, modified, or insufficient to establish vulnerability.
12. Independent verification helps identify differences in request behavior and validate observations.

---

## 17. Completion Criteria

This laboratory is complete when you can:

- Explain the HTTP enumeration process.
- Identify HTTP and HTTPS services.
- Use the three selected Metasploit auxiliary modules.
- Interpret HTTP status codes and response headers.
- Identify page titles and advertised HTTP methods.
- Compare Metasploit results with manual HTTP observations.
- Document findings without overstating their security impact.

**Recommended passing score:** 80% on the knowledge check.

---

## 18. Official References

- [Rapid7 — HTTP and HTTPS Workflows](https://docs.metasploit.com/docs/pentesting/metasploit-guide-http.html)
- [Rapid7 — Running Metasploit Modules](https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html)
- [Rapid7 — HTTP Version Module](https://github.com/rapid7/metasploit-framework/blob/master/documentation/modules/auxiliary/scanner/http/http_version.md)
- [Rapid7 — HTTP Title Module](https://github.com/rapid7/metasploit-framework/blob/master/documentation/modules/auxiliary/scanner/http/title.md)
- [Rapid7 — HTTP Options Module](https://github.com/rapid7/metasploit-framework/blob/master/documentation/modules/auxiliary/scanner/http/options.md)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)
- [curl Documentation](https://curl.se/docs/)

---

## Next Lab

**Lab 11 — SMB Enumeration**

In the next laboratory, you will explore SMB services, understand common SMB ports, inspect service information, and learn how to document SMB enumeration results using authorized laboratory systems.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
