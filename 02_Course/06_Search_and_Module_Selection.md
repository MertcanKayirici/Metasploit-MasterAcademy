
# 06 - Search and Module Selection

## 1. Introduction

Metasploit Framework contains thousands of modules covering different platforms, services, applications, and security assessment operations.

Finding the correct module is an important part of an effective penetration testing workflow.

A good module selection process requires more than searching for a keyword. You must understand the search filters, interpret the results, verify compatibility, and inspect the module documentation.

This lesson focuses on advanced module discovery and selection techniques.

### Learning Objectives

After completing this lesson, you will be able to:

- Perform advanced module searches.
- Use search filters effectively.
- Search by module name and category.
- Search by CVE identifier.
- Filter modules by platform and architecture.
- Understand rank-based filtering.
- Interpret search results.
- Compare candidate modules.
- Select modules based on technical requirements.
- Follow a repeatable module discovery workflow.

---

## 2. Understanding the Search Command

The `search` command is used to find modules within Metasploit Framework.

### Basic Syntax

```text
search <keyword>
```

### Example

```text
msf6 > search http
```

This searches for modules associated with the keyword `http`.

### Search by Module Category

Search for auxiliary modules:

```text
msf6 > search type:auxiliary
```

Search for exploit modules:

```text
msf6 > search type:exploit
```

Search for post modules:

```text
msf6 > search type:post
```

Search for payload modules:

```text
msf6 > search type:payload
```

### Search by Module Name

```text
msf6 > search name:scanner
```

This searches module names containing the specified keyword.

### Search by Technology

```text
msf6 > search smb
```

```text
msf6 > search ssh
```

```text
msf6 > search ftp
```

### Important Note

Search results depend on the installed Metasploit Framework version.

Use the built-in search help to inspect the filters supported by your installation:

```text
msf6 > search -h
```

---

## 3. Understanding Search Filters

Search filters allow you to narrow results based on specific module properties.

Instead of searching the entire module collection, you can focus on modules matching your assessment requirements.

### Common Search Filters

| Filter | Purpose |
|---|---|
| `type:` | Filter by module category. |
| `name:` | Search module names. |
| `platform:` | Filter by supported platform. |
| `arch:` | Filter by architecture. |
| `author:` | Search by module author. |
| `cve:` | Search by CVE identifier. |
| `rank:` | Filter by module rank where applicable. |
| `app:` | Search by application. |
| `path:` | Search module paths. |

Filter availability and accepted values can vary between Framework versions.

### 3.1 Filter by Module Type

```text
msf6 > search type:auxiliary
```

Example with a keyword:

```text
msf6 > search type:auxiliary http
```

This helps identify auxiliary modules related to HTTP.

### 3.2 Filter by Platform

```text
msf6 > search platform:windows
```

Search for Linux modules:

```text
msf6 > search platform:linux
```

Platform filtering is useful when the target operating system is known.

### 3.3 Filter by Architecture

```text
msf6 > search arch:x64
```

Search for x86 modules:

```text
msf6 > search arch:x86
```

Architecture filtering helps identify modules that support a particular processor architecture.

### 3.4 Filter by Rank

```text
msf6 > search rank:excellent
```

Other examples:

```text
msf6 > search rank:great
```

```text
msf6 > search rank:good
```

Rank filtering is especially relevant when searching exploit modules.

Remember that rank is a reliability classification, not a guarantee of success.

### 3.5 Filter by Author

```text
msf6 > search author:Rapid7
```

The search term should match the author information indexed by the Framework.

### 3.6 Filter by Application

```text
msf6 > search app:Apache
```

This can help discover modules associated with a particular application.

### 3.7 Filter by Module Path

```text
msf6 > search path:scanner
```

This can help narrow results to modules whose paths contain a particular term.

---

## 4. Combining Search Filters

One of the most useful search techniques is combining multiple filters.

This allows you to reduce irrelevant results.

### Example 1: Auxiliary HTTP Modules

```text
msf6 > search type:auxiliary http
```

Purpose:

- Focus on auxiliary modules.
- Find modules related to HTTP.

### Example 2: Windows Exploit Modules

```text
msf6 > search type:exploit platform:windows
```

Purpose:

- Find exploit modules.
- Limit results to Windows-related modules.

### Example 3: Linux x64 Modules

```text
msf6 > search platform:linux arch:x64
```

Purpose:

- Find Linux-related modules.
- Filter for x64 architecture.

### Example 4: High-Rank Windows Exploits

```text
msf6 > search type:exploit platform:windows rank:excellent
```

Purpose:

- Focus on exploit modules.
- Filter for Windows.
- Display modules with an Excellent rank.

### Example 5: HTTP Auxiliary Modules by Name

```text
msf6 > search type:auxiliary name:http
```

Purpose:

- Focus on auxiliary modules.
- Search names containing HTTP.

### Important Note

Combining filters narrows the search space, but it does not automatically establish that a module is suitable for a particular target.

Always inspect the results.

---

## 5. Searching by CVE

CVE stands for Common Vulnerabilities and Exposures.

A CVE identifier provides a standardized reference for a publicly disclosed security vulnerability.

Metasploit can search for modules associated with CVE identifiers.

### Basic Syntax

```text
search cve:<CVE-ID>
```

### Example 1

```text
msf6 > search cve:2021-44228
```

### Example 2

```text
msf6 > search cve:2017-0144
```

### Example 3

```text
msf6 > search cve:2019-0708
```

These are examples of vulnerability identifiers used for module discovery.

### CVE Search Workflow

```text
CVE Identifier
      |
      v
Search in MSFconsole
      |
      v
Review Matching Modules
      |
      v
Inspect Module Information
      |
      v
Verify References
      |
      v
Check Target Compatibility
      |
      v
Select an Appropriate Module
```

### Important Considerations

A CVE search result does not prove that:

- The target contains the vulnerability.
- The target uses an affected software version.
- The module supports the target configuration.
- The module will operate successfully.

CVE-based discovery is only one part of vulnerability validation.

---

## 6. Searching by Reference and Vulnerability Information

Metasploit modules may contain references to external vulnerability information.

These references can include:

- CVE identifiers.
- Security advisories.
- Vendor documentation.
- Technical research.
- Vulnerability databases.

### Inspect Module References

```text
msf6 > info <module_path>
```

Look for the references section.

### Why References Matter

References help you:

1. Understand the vulnerability.
2. Identify affected versions.
3. Review technical details.
4. Verify module purpose.
5. Compare module behavior with published information.

### Reference Verification

A responsible workflow should compare:

| Information | What to Verify |
|---|---|
| CVE | Correct vulnerability identifier. |
| Vendor Advisory | Affected software versions. |
| Module Description | Intended functionality. |
| Module References | Supporting technical information. |
| Target Version | Whether the target is potentially affected. |

Do not rely on a CVE identifier alone when determining vulnerability status.

---

## 7. Understanding Search Results

Search results provide a summary of matching modules.

Example:

```text
Matching Modules
================

 #  Name                              Rank       Description
 -  ----                              ----       -----------
 0  auxiliary/scanner/http/title      normal     HTTP HTML Title Tag
 1  auxiliary/scanner/http/robots_txt normal     HTTP robots.txt Scanner
 2  auxiliary/scanner/http/options    normal     HTTP OPTIONS Method Detection
```

The actual results depend on the installed Framework version.

### Search Result Columns

| Column | Description |
|---|---|
| `#` | Result index. |
| `Name` | Module path. |
| `Rank` | Reliability classification where applicable. |
| `Description` | Module functionality. |

### Interpreting the Name

Consider:

```text
auxiliary/scanner/http/title
```

This tells you:

- The module category is auxiliary.
- The module is associated with scanning.
- The relevant technology is HTTP.
- Its purpose is retrieving page title information.

### Interpreting the Rank

The rank column provides reliability information for applicable modules.

Not all module categories use rank in the same way.

### Interpreting the Description

The description provides a short explanation of the module.

It should be treated as an introduction, not a replacement for full documentation.

---

## 8. Selecting a Module from Search Results

Metasploit allows you to select a module using its path.

### Method 1: Select by Module Path

```text
msf6 > use auxiliary/scanner/http/title
```

This is generally the clearest selection method.

### Method 2: Select by Search Result Index

After performing a search:

```text
msf6 > search type:auxiliary http
```

You may select a result using its displayed index:

```text
msf6 > use 0
```

This selects the module associated with index `0` in the applicable search results.

### Verify the Selected Module

```text
msf6 auxiliary(scanner/http/title) > info
```

### Review Its Options

```text
msf6 auxiliary(scanner/http/title) > show options
```

### Return to the Main Console

```text
msf6 auxiliary(scanner/http/title) > back
```

### Recommendation

Prefer the full module path when documenting workflows.

It makes commands easier to understand and reproduce.

---

## 9. Comparing Candidate Modules

A search can return multiple modules that appear relevant.

Selecting the first result is not necessarily the best decision.

Compare candidate modules based on their actual capabilities.

### Comparison Criteria

| Criterion | Question |
|---|---|
| Purpose | Does the module perform the required task? |
| Category | Is it the correct module type? |
| Platform | Does it support the target platform? |
| Architecture | Does it support the target architecture? |
| Version | Does it support the relevant software version? |
| References | Are the references relevant and accurate? |
| Options | Are the required parameters available? |
| Rank | What is its reliability classification, where applicable? |
| Impact | Could it disrupt or modify the target? |

### Example Comparison

Suppose an assessment requires collecting basic HTTP information.

Possible candidates:

| Module | Function | Assessment |
|---|---|---|
| `auxiliary/scanner/http/title` | Retrieves the HTTP page title. | Suitable for title collection. |
| `auxiliary/scanner/http/robots_txt` | Retrieves robots.txt information. | Suitable for robots.txt inspection. |
| `auxiliary/scanner/http/options` | Checks supported HTTP methods. | Suitable for HTTP method inspection. |

The modules have different purposes even though they all relate to HTTP.

### Selection Principle

Choose the module that directly supports the assessment objective.

Do not choose a module simply because its name contains a relevant keyword.

---

## 10. Advanced Search Workflow

A structured search workflow makes module discovery more efficient.

### Step 1: Define the Objective

Example:

```text
Objective: Identify HTTP information gathering modules.
```

### Step 2: Search by Category

```text
msf6 > search type:auxiliary
```

### Step 3: Narrow by Technology

```text
msf6 > search type:auxiliary http
```

### Step 4: Narrow by Name

```text
msf6 > search type:auxiliary name:title
```

### Step 5: Inspect the Candidate

```text
msf6 > info auxiliary/scanner/http/title
```

### Step 6: Select the Module

```text
msf6 > use auxiliary/scanner/http/title
```

### Step 7: Review Configuration

```text
msf6 auxiliary(scanner/http/title) > show options
```

### Step 8: Review Advanced Configuration

```text
msf6 auxiliary(scanner/http/title) > show advanced
```

### Step 9: Document the Selection

Record:

- Search query.
- Module path.
- Module purpose.
- Required options.
- Compatibility.
- References.
- Operational considerations.

### Search Workflow Diagram

```text
        Define Objective
               |
               v
        Select Module Type
               |
               v
        Search Keywords
               |
               v
        Apply Search Filters
               |
               v
        Review Search Results
               |
               v
        Compare Candidates
               |
               v
        Inspect Module Metadata
               |
               v
        Verify Compatibility
               |
               v
        Select Appropriate Module
               |
               v
        Document the Decision
```

---

## 11. Practical Module Discovery Lab

This lab focuses on discovering, filtering, comparing, and inspecting modules.

No exploit execution or payload generation is required.

### Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Kali Linux or supported Linux |
| Tool | Metasploit Framework |
| Interface | MSFconsole |
| Target | Not required |
| Objective | Advanced module discovery |

### Exercise 1: Display Search Help

```text
msf6 > search -h
```

Identify the search options supported by your installation.

### Exercise 2: Search for Auxiliary Modules

```text
msf6 > search type:auxiliary
```

Observe the module categories and descriptions.

### Exercise 3: Search for HTTP Modules

```text
msf6 > search type:auxiliary http
```

Identify at least three HTTP-related modules.

### Exercise 4: Search by Module Name

```text
msf6 > search name:title
```

Compare the results with Exercise 3.

### Exercise 5: Search by Platform

```text
msf6 > search platform:linux
```

Observe the available Linux-related modules.

### Exercise 6: Search by Architecture

```text
msf6 > search arch:x64
```

Identify modules associated with x64 architecture.

### Exercise 7: Search by Rank

```text
msf6 > search rank:excellent
```

Observe the results and identify the module categories.

### Exercise 8: Search by CVE

```text
msf6 > search cve:2021-44228
```

Inspect any matching results.

If no module is returned, record that no matching module was found in your installed Framework version.

### Exercise 9: Inspect an HTTP Module

```text
msf6 > info auxiliary/scanner/http/title
```

Record:

- Module name.
- Description.
- Author.
- References.
- Options.

### Exercise 10: Select the Module

```text
msf6 > use auxiliary/scanner/http/title
```

Verify the prompt.

### Exercise 11: Inspect Module Configuration

```text
msf6 auxiliary(scanner/http/title) > show options
```

Identify the required and optional parameters.

### Exercise 12: Compare HTTP Modules

Inspect the following modules:

```text
msf6 > info auxiliary/scanner/http/title
```

```text
msf6 > info auxiliary/scanner/http/robots_txt
```

```text
msf6 > info auxiliary/scanner/http/options
```

Compare their purposes and configuration requirements.

### Exercise 13: Document Your Findings

Create a comparison table:

| Module Path | Purpose | Required Options | References |
|---|---|---|---|
| Module 1 | Your findings | Your findings | Your findings |
| Module 2 | Your findings | Your findings | Your findings |
| Module 3 | Your findings | Your findings | Your findings |

### Exercise 14: Return to Main Context

```text
msf6 auxiliary(scanner/http/title) > back
```

### Exercise 15: Review Command History

```text
msf6 > history
```

Review the commands used throughout the lab.

---

## 12. Common Search and Selection Mistakes

| Mistake | Problem | Solution |
|---|---|---|
| Searching with vague keywords | Too many irrelevant results. | Use specific keywords and filters. |
| Ignoring module categories | Results may contain unrelated functionality. | Use `type:` filters. |
| Assuming a CVE match proves vulnerability | Search results do not validate the target. | Verify software versions and configuration. |
| Selecting the first result | The first result may not fit the objective. | Compare candidate modules. |
| Ignoring architecture | Module may be incompatible. | Check architecture metadata. |
| Ignoring rank | Reliability information may be overlooked. | Review rank where applicable. |
| Selecting by name alone | Names do not describe every operational detail. | Read module documentation. |
| Ignoring module options | Required configuration may be missing. | Use `show options`. |
| Assuming filters are universal | Search syntax can vary by Framework version. | Use `search -h`. |

---

## 13. Best Practices

### 13.1 Start With a Clear Objective

Know what information or validation task you need to perform before searching.

### 13.2 Use Multiple Filters

Combine category, platform, architecture, and keyword filters where appropriate.

### 13.3 Verify Search Syntax

Use:

```text
msf6 > search -h
```

This helps avoid relying on filters unsupported by your installed version.

### 13.4 Inspect Every Candidate

Use:

```text
info <module_path>
```

Do not select modules based only on their names.

### 13.5 Verify Technical References

Compare module references with vendor advisories and other reliable technical documentation.

### 13.6 Consider Operational Impact

A module may send requests, alter state, or affect service availability.

Review its behavior before execution.

### 13.7 Document Your Search Process

Keep records of:

- Search queries.
- Selected modules.
- Selection criteria.
- Compatibility findings.
- References.
- Assessment decisions.

### 13.8 Stay Within Authorized Scope

Module discovery and execution must remain within systems you own or have explicit permission to assess.

---

## 14. Knowledge Check

Answer these questions before continuing.

1. What is the purpose of the `search` command?
2. Which filter searches by module category?
3. Which filter searches module names?
4. How can you search for Linux-related modules?
5. What does the `arch:` filter represent?
6. How can you search for a CVE identifier?
7. Does a CVE search result prove that a target is vulnerable?
8. What information is displayed in search results?
9. Why should module descriptions be reviewed?
10. What is the advantage of combining search filters?
11. How can you select a module by its full path?
12. How can you select a module using a search result index?
13. Why is comparing candidate modules important?
14. What should be checked before selecting an exploit module?
15. Why should operational impact be considered?
16. Which command displays search-specific help?
17. Why should the module selection process be documented?
18. What is the difference between discovering a module and executing it?

---

## 15. Lesson Summary

In this lesson, you learned how to discover and select Metasploit modules effectively.

### Key Takeaways

- `search` is the primary module discovery command.
- Search filters help reduce irrelevant results.
- `type:` filters module categories.
- `name:` searches module names.
- `platform:` filters by platform.
- `arch:` filters by architecture.
- `cve:` searches by vulnerability identifier.
- `rank:` filters applicable modules by rank.
- Search results provide module paths and descriptions.
- `info` provides detailed module documentation.
- Candidate modules should be compared before selection.
- Module compatibility must be verified.
- A structured selection workflow improves assessment quality.

---

## 16. Next Lesson

Continue with:

**07 - Options and Configuration**

In the next lesson, you will learn:

- Understanding the Metasploit datastore.
- Required and optional module options.
- Module-specific configuration.
- Global configuration.
- Advanced options.
- Target configuration.
- Payload configuration.
- Reading configuration output.
- Managing inherited values.
- Troubleshooting configuration errors.
- Practical configuration exercises.

---

**Metasploit Master Academy**

*Learn. Practice. Understand. Master.*

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>