
# Lab 04 — Searching Metasploit Modules

## 1. Overview

Metasploit Framework contains a large collection of modules designed for different security assessment tasks.

Finding the correct module is an important part of a structured security assessment.

The `search` command allows you to locate modules by keywords, module type, platform, name, path, author, vulnerability reference, and other attributes.

This laboratory focuses on module discovery and evaluation. You will search for modules, apply filters, interpret search results, and inspect module documentation.

**Lab Type:** Module Discovery  
**Difficulty:** Beginner  
**Estimated Time:** 35–50 minutes  
**Platform:** Kali Linux / Metasploit Framework

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

- Understand the Metasploit module search system.
- Perform basic keyword searches.
- Filter modules by type.
- Search by platform and module name.
- Search using CVE identifiers.
- Understand module paths.
- Interpret search result columns.
- Inspect candidate modules.
- Distinguish module discovery from module execution.

---

## 3. Prerequisites

Before starting, make sure you have:

| Requirement | Description |
|---|---|
| Linux attack machine | Prepared in Lab 01 |
| Metasploit Framework | Installed in Lab 02 |
| Msfconsole basics | Completed Lab 03 |
| Terminal access | Required to launch Msfconsole |

Related labs:

- [01 — Lab Environment](01_Lab_Environment.md)
- [02 — Metasploit Installation](02_Metasploit_Installation.md)
- [03 — Msfconsole Basics](03_Msfconsole_Basics.md)

---

## 4. Exercise 1 — Perform a Basic Search

### Objective

Learn how to search for modules using keywords.

### Step 1 — Start Msfconsole

```bash
msfconsole
```

### Step 2 — Search for a Keyword

Inside Msfconsole:

```text
search http
```

Metasploit returns modules matching the search term.

### Step 3 — Review the Results

A result table may contain columns similar to:

| Column | Description |
|---|---|
| # | Result index |
| Name | Module path or name |
| Disclosure Date | Vulnerability disclosure date, when available |
| Rank | Exploit reliability ranking, when applicable |
| Check | Whether the module supports a check method |
| Description | Short module description |

The exact columns and available information may vary by module and Framework version.

### Step 4 — Search Another Keyword

```text
search ssh
```

Then:

```text
search smb
```

Compare the results.

### Expected Result

You can perform basic searches and recognize the information displayed in the result table.

---

## 5. Exercise 2 — Filter by Module Type

### Objective

Find modules belonging to a specific category.

Metasploit supports several module types, including:

- Auxiliary
- Exploit
- Post
- Payload
- Encoder
- Evasion
- NOP

### Step 1 — Search Auxiliary Modules

```text
search type:auxiliary
```

### Step 2 — Search Exploit Modules

```text
search type:exploit
```

### Step 3 — Search Post Modules

```text
search type:post
```

### Step 4 — Compare the Results

| Module Type | General Purpose |
|---|---|
| Auxiliary | Supporting tasks such as enumeration and scanning |
| Exploit | Attempts to leverage a vulnerability |
| Post | Performs tasks after an authorized session has been established |
| Payload | Defines functionality delivered through an exploit or other supported mechanism |
| Encoder | Transforms payload data into a different representation |
| Evasion | Provides supported evasion-related functionality |
| NOP | Provides no-operation instructions for supported architectures |

### Important

A module's category describes its intended role. It does not establish that the module is appropriate for a particular target.

### Expected Result

You can filter search results by module type.

---

## 6. Exercise 3 — Filter by Platform

### Objective

Search for modules associated with a particular operating system or platform.

### Step 1 — Search Windows Modules

```text
search platform:Windows
```

### Step 2 — Search Linux Modules

```text
search platform:Linux
```

### Step 3 — Search PHP-Related Modules

```text
search platform:PHP
```

### Step 4 — Compare Results

Record:

- Search term.
- Number of results.
- Module categories returned.
- Example module paths.
- Relevant descriptions.

### Important

A platform filter describes the platform associated with a module. It does not guarantee compatibility with every version or configuration of that platform.

Always inspect the module documentation before drawing conclusions.

### Expected Result

You can narrow module searches using platform information.

---

## 7. Exercise 4 — Search by Module Name

### Objective

Find modules using their descriptive names.

### Step 1 — Search by Name

```text
search name:title
```

### Step 2 — Search for HTTP-Related Names

```text
search name:http
```

### Step 3 — Compare with a General Search

```text
search http
```

### Understanding the Difference

A general keyword search can match multiple searchable fields.

The `name:` filter narrows the search to the module's descriptive name.

### Expected Result

You can use name-based filtering to reduce unrelated results.

---

## 8. Exercise 5 — Search by Module Path

### Objective

Understand how module paths can be used to locate modules.

A Metasploit module path identifies the module's location within the Framework module structure.

Example:

```text
auxiliary/scanner/http/title
```

Path components:

| Component | Meaning |
|---|---|
| `auxiliary` | Module category |
| `scanner` | Functional grouping |
| `http` | Technology or service area |
| `title` | Specific module |

### Step 1 — Search by Path

```text
search path:auxiliary/scanner/http
```

### Step 2 — Narrow the Search

```text
search path:scanner/http
```

### Step 3 — Review the Results

Compare the module paths and descriptions.

### Expected Result

You can identify modules by their location in the Framework structure.

---

## 9. Exercise 6 — Search by CVE Identifier

### Objective

Understand vulnerability-reference-based module discovery.

A CVE identifier is a standardized reference assigned to a publicly disclosed vulnerability.

Example format:

```text
CVE-YYYY-NNNN
```

### Step 1 — Search Using a CVE

Use a known vulnerability reference as an example:

```text
search cve:2017-0144
```

### Step 2 — Inspect the Results

If matching modules are available, record:

- Module path.
- Module type.
- Description.
- Rank, if applicable.
- Check support, if displayed.

### Step 3 — Search by Another Reference

```text
search cve:2021
```

This searches for modules associated with matching CVE references.

### Important

A CVE search result does not prove that a target is vulnerable.

A module may be associated with a vulnerability while still requiring specific operating system versions, software versions, configuration conditions, or other prerequisites.

### Expected Result

You can use vulnerability identifiers to discover potentially relevant modules.

---

## 10. Exercise 7 — Search by Author

### Objective

Find modules associated with a particular module author.

### Step 1 — Search by Author

```text
search author:rapid7
```

### Step 2 — Review the Results

Record a few module names and their descriptions.

### Step 3 — Compare with Another Search

```text
search author:hd
```

The second search is an example of a shorter author query.

### Important

Author metadata identifies module attribution. It is not a quality or security guarantee.

### Expected Result

You can filter module results using author information.

---

## 11. Exercise 8 — Combine Search Filters

### Objective

Use multiple filters to narrow down module discovery.

Metasploit supports combining search terms and operators.

### Step 1 — Search Auxiliary HTTP Modules

```text
search type:auxiliary http
```

### Step 2 — Search Windows Exploit Modules

```text
search type:exploit platform:Windows
```

### Step 3 — Search Linux Auxiliary Modules

```text
search type:auxiliary platform:Linux
```

### Step 4 — Search Using a Vulnerability Reference and Module Type

```text
search cve:2017-0144 type:exploit
```

### Understanding Combined Filters

| Search | Purpose |
|---|---|
| `type:auxiliary http` | Auxiliary modules matching HTTP-related terms |
| `type:exploit platform:Windows` | Windows exploit modules |
| `type:auxiliary platform:Linux` | Linux auxiliary modules |
| `cve:2017-0144 type:exploit` | Exploit modules associated with the specified CVE |

### Expected Result

You can combine filters to produce more focused search results.

---

## 12. Exercise 9 — Inspect Search Results

### Objective

Evaluate candidate modules before considering their use.

Searching is only the discovery stage. A result should be inspected before it is considered suitable for an assessment.

### Step 1 — Select a Non-Executing Example

Search for the HTTP title auxiliary module:

```text
search type:auxiliary http title
```

### Step 2 — Inspect the Module

Use its full path:

```text
info auxiliary/scanner/http/title
```

### Step 3 — Review Module Information

Look for:

- Module name.
- Module type.
- Description.
- Author information.
- References.
- Supported platforms.
- Required options.
- Available targets, if applicable.
- Check support, if applicable.

### Step 4 — Select the Module Without Running It

```text
use auxiliary/scanner/http/title
```

Then:

```text
show options
```

Return to the general console:

```text
back
```

### Expected Result

You can inspect a candidate module and understand its configuration requirements without executing it.

---

## 13. Exercise 10 — Understand Module Rankings

### Objective

Understand the meaning and limitations of exploit ranking information.

Some search results display a ranking for exploit modules.

Common ranking labels include:

| Ranking | General Meaning |
|---|---|
| Excellent | Very high expected reliability |
| Great | High expected reliability |
| Good | Generally reliable under expected conditions |
| Normal | Reliability depends on specific conditions |
| Average | Less reliable or more difficult |
| Low | Low expected reliability |
| Manual | Requires significant manual consideration |

### Important Considerations

A ranking is not a guarantee of success.

It does not establish:

- That the target is vulnerable.
- That the target matches the module's supported version.
- That execution is safe.
- That the module will not disrupt a service.
- That the module is authorized for a particular environment.

Always review the module documentation and test only within an explicitly authorized scope.

### Expected Result

You understand that ranking is one evaluation factor, not a substitute for technical validation.

---

## 14. Exercise 11 — Search Help and Advanced Filters

### Objective

Discover additional search capabilities available in your installed Framework version.

### Step 1 — Display Search Help

```text
search -h
```

Or:

```text
help search
```

### Step 2 — Review Available Search Operators

The current Framework implementation supports a broader set of search fields than basic examples.

Common operators include:

| Operator | Purpose |
|---|---|
| `action` | Search module actions |
| `arch` | Search by architecture |
| `author` | Search by author |
| `cve` | Search by CVE reference |
| `description` | Search descriptions |
| `edb` | Search by Exploit-DB reference |
| `name` | Search descriptive names |
| `path` | Search module paths |
| `platform` | Search platforms |
| `port` | Search associated ports |
| `rank` | Search by ranking |
| `reference` | Search references |
| `type` | Search module types |

Available operators can change between Framework versions.

### Step 3 — Review Sorting Options

The search command may support sorting options.

For example:

```text
search type:auxiliary -s name
```

This requests sorting by module name.

Another example:

```text
search type:exploit -s rank -r
```

This requests sorting by rank in reverse order.

Check `search -h` for the exact options supported by your installed version.

### Expected Result

You can discover advanced search syntax and sorting options from the console itself.

---

## 15. Module Discovery Workflow

Use this workflow when looking for a module during an authorized assessment.

```text
1. Identify the technology or vulnerability
             |
             v
2. Search using relevant keywords
             |
             v
3. Apply module type and platform filters
             |
             v
4. Review matching module paths
             |
             v
5. Inspect module documentation
             |
             v
6. Check references and prerequisites
             |
             v
7. Record the candidate and its limitations
```

### Evaluation Checklist

Before considering a module suitable, ask:

- Does the module address the technology being assessed?
- Does its platform match the environment?
- Are the required software versions known?
- Are the module references relevant?
- Are the required options understood?
- Are the module's limitations documented?
- Is the activity explicitly authorized?
- Is the proposed test appropriate for the environment?

---

## 16. Common Search Mistakes

| Mistake | Why It Happens | Recommended Approach |
|---|---|---|
| Using an incorrect module type | Module categories are confused | Review module categories |
| Searching only by a broad keyword | Too many unrelated results | Add filters |
| Assuming a CVE match proves vulnerability | Search results are misunderstood | Verify target version and configuration |
| Selecting a module based only on rank | Ranking is treated as a guarantee | Read full module documentation |
| Confusing module name and path | Module structure is unfamiliar | Inspect the full path |
| Ignoring module references | Supporting evidence is overlooked | Review `info` output |
| Assuming every search operator exists in every version | Framework versions differ | Run `search -h` |

---

## 17. Practical Assessment

### Scenario

You are reviewing an isolated, authorized training environment.

Your task is to discover and document modules that may be relevant to HTTP and Linux service assessment.

Do not execute any modules.

### Tasks

**Task 1 — General Search**

```text
search http
```

Record three relevant results.

**Task 2 — Auxiliary Filter**

```text
search type:auxiliary http
```

Record two module paths.

**Task 3 — Platform Filter**

```text
search platform:Linux
```

Record two relevant results.

**Task 4 — Combined Search**

```text
search type:auxiliary platform:Linux
```

Compare the result set with Task 3.

**Task 5 — Module Inspection**

Inspect:

```text
info auxiliary/scanner/http/title
```

Record:

- Module description.
- Module type.
- References.
- Required options.
- Limitations.

**Task 6 — Module Context**

```text
use auxiliary/scanner/http/title
show options
back
```

Confirm that you returned to the default console context.

### Submission Table

| Task | Search / Module | Observation |
|---|---|---|
| 1 | `search http` | |
| 2 | `type:auxiliary http` | |
| 3 | `platform:Linux` | |
| 4 | `type:auxiliary platform:Linux` | |
| 5 | HTTP title module | |
| 6 | Module context | |

---

## 18. Knowledge Check

### Questions

**1. Which command searches for Metasploit modules?**

A. `find`  
B. `search`  
C. `locate`  
D. `scan`

**2. Which filter searches by module category?**

A. `type:`  
B. `name:`  
C. `author:`  
D. `path:`

**3. Which filter searches by CVE identifier?**

A. `ref:`  
B. `platform:`  
C. `cve:`  
D. `rank:`

**4. What does `platform:Windows` do?**

A. Changes the operating system  
B. Filters results by Windows platform metadata  
C. Starts a Windows session  
D. Installs Windows modules  

**5. Which command displays detailed information about a module?**

A. `info`  
B. `version`  
C. `banner`  
D. `history`

**6. Does a matching CVE search result prove that a target is vulnerable?**

A. Yes  
B. No  

**7. What is the purpose of `path:`?**

A. Search by module path  
B. Change the Linux PATH variable  
C. Open a file  
D. Start a module  

**8. Why should module documentation be reviewed before use?**

A. To understand prerequisites, options, references, and limitations  
B. To automatically execute the module  
C. To change the Framework version  
D. To disable security controls  

**9. Which command displays search-specific help?**

A. `search -h`  
B. `search --install`  
C. `search --run`  
D. `search --start`

**10. Does selecting a module execute it?**

A. Yes  
B. No  

### Answer Key

| Question | Answer |
|---|---|
| 1 | B |
| 2 | A |
| 3 | C |
| 4 | B |
| 5 | A |
| 6 | B |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | B |

---

## 19. Lab Completion Criteria

This laboratory is complete when:

- Basic module searches have been performed.
- Module type filters have been tested.
- Platform filters have been tested.
- Name and path filters have been explored.
- CVE-based searches have been performed.
- Author-based searches have been explored.
- Combined filters have been tested.
- Search results have been interpreted.
- Module documentation has been inspected.
- Ranking limitations are understood.
- No module has been executed.

### Deliverable

Create a file named:

`module-searching-record.md`

Suggested contents:

```markdown
# Module Searching — Lab Record

## Environment
Operating System:
Metasploit Version:

## Search Exercises
- [ ] Basic keyword search
- [ ] Module type filter
- [ ] Platform filter
- [ ] Name filter
- [ ] Path filter
- [ ] CVE filter
- [ ] Author filter
- [ ] Combined filters
- [ ] Advanced search help

## Selected Module
Module Path:
Module Type:
Description:
References:
Required Options:
Limitations:

## Observations
Search Results:
Useful Filters:
Unexpected Results:

## Safety
Modules Executed: No
Authorized Environment: Yes

## Notes
Problems:
Solutions:
Additional Observations:
```

---

## 20. Official References

- [Rapid7 — Searching and Loading Modules](https://help.rapid7.com/metasploit/Content/pro-console/searching-loading-modules.html)
- [Rapid7 — Manual Exploitation](https://docs.rapid7.com/metasploit/manual-exploitation/)
- [Rapid7 — Metasploit Framework: Using Metasploit](https://github.com/rapid7/metasploit-framework/blob/master/docs/metasploit-framework.wiki/Using-Metasploit.md)
- [Rapid7 — Metasploit Framework Source: Module Search Commands](https://github.com/rapid7/metasploit-framework/blob/master/lib/msf/ui/console/command_dispatcher/modules.rb)

---

## Related Labs

- [03 — Msfconsole Basics](03_Msfconsole_Basics.md)
- [05 — Configuring Modules](05_Configuring_Modules.md)
- [06 — Host Discovery](../Part_02_Information_Gathering/06_Host_Discovery.md)

## Related References

- [01 — Msfconsole Commands](../../04_Reference/01_Msfconsole_Commands.md)
- [02 — Module Categories](../../04_Reference/02_Module_Categories.md)
- [04 — Exploit Modules](../../04_Reference/04_Exploit_Modules.md)
- [14 — Common Troubleshooting](../../04_Reference/14_Common_Troubleshooting.md)
- [15 — Metasploit Workflow](../../04_Reference/15_Metasploit_Workflow.md)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
