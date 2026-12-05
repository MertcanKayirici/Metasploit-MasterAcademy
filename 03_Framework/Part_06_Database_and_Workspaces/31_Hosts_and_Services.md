
# 31. Hosts and Services

## 1. Introduction

Hosts and services are fundamental components of Metasploit's database.

During an authorized security assessment, identifying systems and understanding their exposed services are important steps in building an accurate picture of the environment.

Metasploit stores host and service information in its database, allowing security professionals to review, organize, filter, and correlate assessment data.

This lesson explores how host and service records work and how to manage them through `msfconsole`.

### Learning Objectives

By the end of this lesson, you should understand:

- What hosts represent in Metasploit.
- How host records are stored and organized.
- What service records represent.
- The relationship between hosts, ports, and services.
- How to inspect host and service information.
- How to filter and export records.
- How to maintain accurate assessment data.

---

## 2. Understanding Hosts

A host represents a device or system identified during an assessment.

A host record may contain information such as:

| Attribute | Description |
|---|---|
| Address | IP address of the host |
| Name | Hostname |
| MAC | Network interface MAC address |
| OS Name | Identified operating system |
| OS Flavor | Operating system edition or variant |
| Architecture | System architecture |
| Purpose | Intended system role |
| Info | Additional host information |
| Comments | Analyst observations |
| State | Recorded host state |

### Example Host Record

```text
Address:      192.0.2.10
Name:         lab-server
OS:           Linux
Architecture: x64
Purpose:      Application Server
Info:         Authorized training environment
```

The address uses the documentation-only TEST-NET-1 range.

### Important Concept

A host record represents a system, not an individual network service.

One host can have multiple services associated with it.

---

## 3. Understanding Services

A service represents a network service associated with a host.

Services are commonly identified through port and protocol information.

Examples include:

| Port | Protocol | Common Service |
|---:|---|---|
| 22 | TCP | SSH |
| 53 | UDP/TCP | DNS |
| 80 | TCP | HTTP |
| 443 | TCP | HTTPS |
| 25 | TCP | SMTP |
| 3306 | TCP | MySQL |
| 5432 | TCP | PostgreSQL |

These are common associations, not guarantees. A service may operate on a non-standard port.

### Service Attributes

A service record can contain:

- Port number.
- Network protocol.
- Service name.
- Service state.
- Additional information.
- Associated host.

### Example Service Record

```text
Host:     192.0.2.10
Port:     443
Protocol: TCP
Name:     HTTPS
State:    open
Info:     Web service
```

---

## 4. Relationship Between Hosts and Services

A host can have multiple service records.

```text
                 HOST
              192.0.2.10
                   |
        +----------+----------+
        |          |          |
        v          v          v
      TCP/22     TCP/80     TCP/443
        |          |          |
        v          v          v
       SSH        HTTP       HTTPS
```

This relationship allows Metasploit to organize discovered network information.

### Why This Relationship Matters

A host address alone provides limited information.

Service records add context about the network-facing applications associated with that system.

For example:

- A host with TCP/22 may provide SSH.
- A host with TCP/443 may provide HTTPS.
- A host with TCP/5432 may expose a PostgreSQL service.

These observations help analysts understand the environment and prioritize further authorized investigation.

---

## 5. Viewing Host Records

The `hosts` command displays host records stored in the active workspace.

```text
hosts
```

### Example Output

```text
Hosts
=====

address      name          os_name
-------      ----          -------
192.0.2.10   lab-server    Linux
192.0.2.20   lab-client    Windows
```

Actual output depends on the available records and Framework version.

### Display Hosts That Are Up

```text
hosts -u
```

This filters the displayed records to hosts marked as up.

Remember that stored host state is assessment data. It does not necessarily represent a real-time connectivity check.

### Display Selected Columns

```text
hosts -c address,name,os_name
```

The `-c` option allows selected host columns to be displayed.

This is useful when reviewing large datasets.

### Display Host Command Help

```text
hosts -h
```

Use this command to inspect the options supported by your installed version.

---

## 6. Adding Host Records

Metasploit supports manually adding host records to the active workspace.

```text
hosts -a 192.0.2.10
```

This creates a host record for the specified address.

### When Is Manual Host Addition Useful?

- Recording an authorized laboratory system.
- Organizing an assessment inventory.
- Adding a known asset to an existing project.
- Documenting systems that were identified through another approved process.

### Important Considerations

Adding a host record does not mean that the system has been scanned.

It also does not automatically establish its operating system, services, or vulnerabilities.

Keep manually entered information distinguishable from verified observations.

---

## 7. Understanding Service Records in Metasploit

The `services` command displays service records stored in the active workspace.

```text
services
```

### Example Output

```text
Services
========

host         port  proto  name    state
----         ----  -----  ----    -----
192.0.2.10   22    tcp    ssh     open
192.0.2.10   443   tcp    https   open
192.0.2.20   80    tcp    http    open
```

The example is illustrative.

### Why Review Services?

Service records help analysts:

- Understand exposed network functionality.
- Identify service distribution across hosts.
- Review previously collected information.
- Organize assessment observations.
- Prepare technical reports.

---

## 8. Filtering Service Records

Metasploit provides filtering options for service records.

### 8.1 Filter by Port

```text
services -p 443
```

Displays records associated with port 443.

Multiple ports can be specified:

```text
services -p 80,443
```

### 8.2 Filter by Protocol

```text
services -r tcp
```

Displays TCP service records.

### 8.3 Filter by Service Name

```text
services -s http
```

Filters records by service name.

Multiple names can be specified:

```text
services -s http,https
```

### 8.4 Display Only Services Marked Up

```text
services -u
```

Displays services whose recorded state is up.

### 8.5 Display Service Command Help

```text
services -h
```

Use the help output to verify available options and supported syntax.

---

## 9. Understanding Service States

Service records may contain state information.

Common states include:

| State | Meaning |
|---|---|
| Open | A service was recorded as accepting connections |
| Closed | The port was recorded as closed |
| Filtered | Filtering prevented a definitive determination |
| Unknown | The state could not be determined |

### Why States Matter

A port number alone does not tell the complete story.

For example:

```text
192.0.2.10:443/tcp
```

This identifies an address, port, and protocol.

Additional service information helps explain what was identified and what its recorded state was.

### Important Distinction

Service state is stored assessment information. It can become outdated as the environment changes.

Always consider when and how the information was collected.

---

## 10. Adding and Updating Service Records

Metasploit provides options for managing service records.

### Add a Service Record

The `-a` option changes the command to add mode.

Example:

```text
services -a -p 443 -r tcp -s https 192.0.2.10
```

This is an illustrative example of recording a service in an authorized laboratory.

### Update Existing Service Information

The `-U` option requests an update of existing service information.

```text
services -U
```

Consult the installed command help for the complete requirements and supported options.

### Important

Manual service records are not equivalent to independently verified service discoveries.

Document the source and confidence of manually entered information.

---

## 11. Searching and Reviewing Host-Service Relationships

Host and service records can be reviewed together to understand an environment.

### Example Assessment Inventory

```text
Workspace: Internal_Lab

Host: 192.0.2.10
    |
    +-- TCP/22
    |      +-- SSH
    |
    +-- TCP/443
           +-- HTTPS

Host: 192.0.2.20
    |
    +-- TCP/80
           +-- HTTP
```

This representation helps analysts understand:

- How many systems are recorded.
- Which services are associated with each system.
- Which ports are documented.
- Where additional validation may be needed.

### Analyst Questions

When reviewing records, consider:

1. Is the host inside the authorized assessment scope?
2. When was the information collected?
3. Is the service name verified?
4. Is the recorded state still relevant?
5. Does the information need additional validation?

---

## 12. Exporting Host and Service Data

Metasploit supports exporting database information.

The `-o` option can be used to write command output to a file.

### Export Host Information

```text
hosts -o hosts.csv
```

### Export Service Information

```text
services -o services.csv
```

The exact output format and file handling behavior should be verified using the installed Framework help.

### Why Export Data?

Exported records can support:

- Assessment documentation.
- Asset inventory reviews.
- Offline analysis.
- Reporting workflows.
- Data comparison between assessment periods.

### Data Handling Recommendations

- Store exports in approved locations.
- Restrict access to assessment data.
- Avoid committing sensitive exports to public repositories.
- Remove unnecessary sensitive information before sharing.
- Follow the organization's retention policy.

---

## 13. Host and Service Data Quality

Database records are only useful when they are accurate and understandable.

### Common Data Quality Problems

| Problem | Impact |
|---|---|
| Duplicate host records | Confusing inventory |
| Incorrect hostnames | Misidentification |
| Outdated service states | Incorrect assessment conclusions |
| Incorrect service names | Misleading documentation |
| Missing timestamps | Difficult historical comparison |
| Incorrect workspace | Data associated with the wrong project |
| Unverified manual entries | Reduced confidence |

### Recommended Data Quality Practices

1. Verify the assessment scope.
2. Use dedicated workspaces.
3. Record the source of observations.
4. Distinguish verified information from assumptions.
5. Review outdated records.
6. Keep assessment notes clear.
7. Export data only when necessary.
8. Protect sensitive records.

---

## 14. Common Problems and Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| `hosts` returns no records | No host data in the active workspace | Verify workspace and database status |
| `services` returns no records | No service records available | Check assessment data and workspace |
| Host missing | Incorrect workspace or incomplete import | Verify workspace and data source |
| Incorrect service information | Outdated or manually entered data | Review the original observation |
| Filtering returns no results | Incorrect filter or service name | Review command help and stored values |
| Export fails | Invalid path or insufficient permissions | Check output path and permissions |
| Database unavailable | Database connection problem | Run `db_status` |

### Troubleshooting Workflow

```text
Host or Service Problem
          |
          v
      db_status
          |
          v
   Verify Workspace
          |
          v
    Run hosts
          |
          v
   Run services
          |
          v
  Review Filters
          |
          v
  Validate Records
          |
          v
 Document Findings
```

---

## 15. Practical Exercises

All exercises must be performed in an authorized local laboratory.

### Exercise 1: Inspect Host Records

Run:

```text
hosts
```

Then:

```text
hosts -h
```

Record:

- Number of visible hosts.
- Available host columns.
- Which fields contain useful system information.

### Exercise 2: Inspect Service Records

Run:

```text
services
```

Then:

```text
services -h
```

Identify:

- Port.
- Protocol.
- Service name.
- Service state.
- Additional information.

### Exercise 3: Filter Service Information

Use the following examples against your own laboratory records:

```text
services -p 443
services -r tcp
services -s http
services -u
```

Record how the results differ.

### Exercise 4: Compare Host and Service Data

Create a small table based on existing laboratory records:

| Host | Port | Protocol | Service |
|---|---:|---|---|
| Your lab host | Your observation | Your observation | Your observation |

Explain why one host can have multiple service records.

### Exercise 5: Data Quality Review

Choose three existing records and evaluate:

- Is the address correct?
- Is the service information clear?
- Is the state documented?
- Is the information current?
- Is its source known?

Do not delete records during this exercise.

### Exercise 6: Export Review

In your laboratory, test the output options documented by your installed Framework version.

Determine:

- Where the output file is written.
- Whether the output contains the expected columns.
- Whether sensitive information needs to be removed before sharing.

---

## 16. Knowledge Check

### Question 1

What does a host record represent?

A. A network device or system  
B. A payload  
C. A Metasploit module  
D. A database password  

### Question 2

Which command displays host records?

A. `services`  
B. `hosts`  
C. `workspace -d`  
D. `db_status`  

### Question 3

Which command displays service records?

A. `hosts`  
B. `notes`  
C. `services`  
D. `loot`  

### Question 4

Which attribute identifies the network port associated with a service?

A. OS name  
B. Port number  
C. Hostname  
D. Architecture  

### Question 5

What does `hosts -u` display?

A. Hosts marked as up  
B. Deleted hosts  
C. Unknown services  
D. All database workspaces  

### Question 6

Which option filters services by port?

A. `-s`  
B. `-r`  
C. `-p`  
D. `-u`  

### Question 7

Can one host have multiple service records?

A. Yes  
B. No  

### Question 8

Does manually adding a host automatically prove that it is reachable?

A. Yes  
B. No  

### Question 9

Why is service state information important?

A. It provides context about the recorded port state  
B. It changes the operating system  
C. It creates a new workspace  
D. It installs PostgreSQL  

### Question 10

Why should assessment exports be protected?

A. They may contain sensitive infrastructure information  
B. They are always public  
C. They cannot be edited  
D. They automatically delete database records  

---

## 17. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | A |
| 2 | B |
| 3 | C |
| 4 | B |
| 5 | A |
| 6 | C |
| 7 | A |
| 8 | B |
| 9 | A |
| 10 | A |

---

## 18. Key Takeaways

- Hosts represent systems recorded in an assessment.
- Services represent network services associated with hosts.
- One host can have multiple services.
- `hosts` displays host records.
- `services` displays service records.
- `hosts -u` filters hosts marked as up.
- Service filters include port, protocol, and service name.
- Host and service records belong to the active workspace context.
- Manually entered information should not be confused with verified discoveries.
- Data quality and secure record handling are essential.

---

## 19. References

- [Rapid7 — Managing Hosts](https://docs.rapid7.com/metasploit/managing-hosts/)
- [Rapid7 — Managing Metasploit](https://docs.rapid7.com/metasploit/managing-metasploit/)
- [Rapid7 — Metasploit Framework Database Support](https://docs.metasploit.com/docs/using-metasploit/intermediate/metasploit-database-support.html)
- [Metasploit Framework — Database Command Implementation](https://github.com/rapid7/metasploit-framework/blob/master/lib/msf/ui/console/command_dispatcher/db.rb)
- [Rapid7 — Metasploit REST API Endpoints](https://docs.rapid7.com/metasploit/rest-api-endpoints/)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
