
# Lab 51 — Final Automation Project

## 1. Project Overview

This is the final practical project of Part 10 — Automation.

Throughout the Metasploit Master Academy, you have learned how to work with Msfconsole, inspect modules, review assessment information, and organize security testing activities.

This project brings those skills together into a structured and reusable automation system.

The goal is to build a Metasploit Assessment Automation Toolkit that standardizes environment verification, workspace review, asset inventory inspection, service inventory inspection, and assessment documentation.

The project emphasizes safe automation, modular design, reproducibility, and maintainability.

**Project Type:** Final Capstone Project  
**Difficulty:** Intermediate  
**Primary Tool:** Metasploit Framework  
**Automation:** Resource Scripts and Msfconsole  
**Deliverable:** Metasploit Assessment Automation Toolkit

> **Safety requirement:** This project is restricted to local framework verification, existing database information, module metadata review, and documentation. It does not automate exploitation, payload delivery, credential collection, persistence, or unauthorized network activity.

## 2. Project Objectives

By completing this project, you will demonstrate that you can:

1. Design a modular Metasploit automation project.
2. Organize Resource Scripts.
3. Automate environment verification.
4. Review database connectivity.
5. Inspect workspace information.
6. Review existing host records.
7. Review existing service records.
8. Document module metadata.
9. Capture and organize execution results.
10. Validate workflow behavior.
11. Identify automation limitations.
12. Produce professional project documentation.

## 3. Project Scenario

### Scenario — Assessment Automation Toolkit

You are responsible for preparing a reusable toolkit for a cybersecurity assessment team.

The team frequently needs to verify its Metasploit environment and review previously collected assessment information.

Performing these tasks manually every time introduces unnecessary repetition.

Your task is to create a toolkit that standardizes these procedures.

### Requirements

The toolkit must:

- Verify the Metasploit installation.
- Review database connectivity.
- Display workspace information.
- Review existing host records.
- Review existing service records.
- Provide a module metadata review procedure.
- Organize execution output.
- Include clear documentation.
- Provide troubleshooting guidance.

### Project Constraints

The toolkit must:

- Use authorized local assessment data.
- Avoid unexpected network activity.
- Avoid destructive database operations.
- Avoid hardcoded secrets.
- Use modular Resource Scripts.
- Document potential side effects.
- Require manual review of results.

## 4. Project Architecture

Use the following directory structure:

```text
Metasploit-Assessment-Automation/
│
├── README.md
│
├── scripts/
│   ├── 01_environment_check.rc
│   ├── 02_workspace_review.rc
│   ├── 03_asset_inventory.rc
│   └── 04_service_inventory.rc
│
├── documentation/
│   ├── PROJECT_OVERVIEW.md
│   ├── WORKFLOW_DESIGN.md
│   ├── MODULE_REVIEW.md
│   ├── EXECUTION_GUIDE.md
│   └── TROUBLESHOOTING.md
│
├── output/
│   ├── environment/
│   ├── workspaces/
│   ├── assets/
│   └── services/
│
└── reports/
    ├── execution-report.md
    └── final-assessment.md
```

### Architecture Explanation

| Directory | Responsibility |
|---|---|
| `scripts/` | Resource Scripts |
| `documentation/` | Project and workflow documentation |
| `output/` | Execution output organization |
| `reports/` | Assessment and execution reports |

Each script has one primary responsibility.

This makes the toolkit easier to maintain and troubleshoot.

## 5. Phase 1 — Environment Preparation

Before creating the toolkit, verify your environment.

### 5.1 Verify Metasploit

```bash
msfconsole --version
```

### 5.2 Verify Installation

```bash
command -v msfconsole
```

### 5.3 Verify Operating System

```bash
uname -a
```

### 5.4 Verify Database Availability

Start Msfconsole:

```bash
msfconsole
```

Execute:

```text
db_status
```

### 5.5 Verify Workspace Information

```text
workspace
```

### 5.6 Record Environment Information

Create:

`documentation/PROJECT_OVERVIEW.md`

```markdown
# Project Overview

## Project

Metasploit Assessment Automation Toolkit

## Environment

- Operating System:
- Metasploit Version:
- Database Status:
- Workspace:

## Purpose

Describe the purpose of the automation toolkit.

## Scope

Document the authorized environment and project boundaries.

## Limitations

Document known environmental limitations.
```

## 6. Phase 2 — Create the Project Structure

Create the project directory:

```bash
mkdir -p ~/Metasploit-Assessment-Automation
```

Create the subdirectories:

```bash
cd ~/Metasploit-Assessment-Automation

mkdir -p scripts
mkdir -p documentation
mkdir -p output/environment
mkdir -p output/workspaces
mkdir -p output/assets
mkdir -p output/services
mkdir -p reports
```

Verify:

```bash
tree
```

If `tree` is unavailable:

```bash
find . -maxdepth 2 -type d
```

The directory structure should match the architecture described earlier.

## 7. Phase 3 — Environment Verification Script

Create:

`scripts/01_environment_check.rc`

```text
version
db_status
workspace
help
```

### Script Responsibilities

| Command | Purpose |
|---|---|
| `version` | Verify framework version |
| `db_status` | Review database connectivity |
| `workspace` | Display available workspaces |
| `help` | Display console command information |

### Execute

```bash
msfconsole -q -r scripts/01_environment_check.rc
```

### Expected Result

The console should display:

- Metasploit version.
- Database connection status.
- Workspace information.
- Available console commands.

### Validation

Confirm that:

- The script exists.
- The file contains the expected commands.
- Msfconsole loads the file.
- The output is understandable.
- Any errors are documented.

## 8. Phase 4 — Workspace Review Script

Create:

`scripts/02_workspace_review.rc`

```text
db_status
workspace
```

### Objective

Review the available assessment workspaces and understand the current database context.

### Execute

```bash
msfconsole -q -r scripts/02_workspace_review.rc
```

### Validation Questions

1. Is the database connected?
2. Which workspaces are available?
3. Which workspace is currently selected?
4. Does the workspace match the intended assessment?
5. Are there any environment-related limitations?

Do not delete, rename, or modify workspaces as part of this project.

## 9. Phase 5 — Asset Inventory Script

Create:

`scripts/03_asset_inventory.rc`

```text
db_status
workspace
hosts
```

### Objective

Review host records stored in the selected workspace.

### Execute

```bash
msfconsole -q -r scripts/03_asset_inventory.rc
```

### Information to Review

Depending on available database records:

- Host addresses.
- Hostnames.
- Operating system information.
- MAC addresses.
- Status information.
- Additional metadata.

### Important Consideration

The `hosts` command displays stored assessment information.

It does not automatically verify that a host is currently reachable.

### Validation

Record:

- Number of host records displayed.
- Relevant host information.
- Missing information.
- Potentially outdated records.
- Workspace context.

## 10. Phase 6 — Service Inventory Script

Create:

`scripts/04_service_inventory.rc`

```text
db_status
workspace
services
```

### Objective

Review service information already stored in the selected workspace.

### Execute

```bash
msfconsole -q -r scripts/04_service_inventory.rc
```

### Information to Review

- Host address.
- Port number.
- Protocol.
- Service name.
- Version information.
- Available service metadata.

### Example Inventory

| Host | Port | Protocol | Service |
|---|---:|---|---|
| Example Host A | 22 | TCP | SSH |
| Example Host A | 443 | TCP | HTTPS |
| Example Host B | 5432 | TCP | PostgreSQL |

These are illustrative entries, not actual assessment findings.

### Validation

Confirm that service records belong to the selected workspace.

Do not assume that an old service record represents the current state of a remote system.

## 11. Phase 7 — Module Metadata Review

This phase is documented as a manual review procedure.

Its purpose is to demonstrate that the toolkit can support module selection and documentation without executing modules.

### 11.1 Search for a Candidate Module

Start Msfconsole:

```bash
msfconsole
```

Search:

```text
search type:auxiliary http
```

### 11.2 Inspect Module Information

Use a module path returned by the search:

```text
info <MODULE_PATH>
```

### 11.3 Review Options

```text
show options
```

```text
show advanced
```

```text
show missing
```

### 11.4 Record the Results

Create:

`documentation/MODULE_REVIEW.md`

```markdown
# Module Metadata Review

## Module Information

- Module Path:
- Module Category:
- Purpose:

## Compatibility

- Supported Platforms:
- Required Configuration:

## Options

Document relevant configuration options.

## References

List official documentation and advisories.

## Assessment Decision

Explain whether the module is relevant to the assessment.

## Execution Status

Metadata inspection only.
```

### Safety Requirements

- Do not execute the selected module.
- Do not configure unauthorized targets.
- Do not attempt authentication.
- Do not generate payloads.
- Do not perform exploitation.

## 12. Phase 8 — Output and Evidence Management

A professional automation toolkit should keep its results organized.

### 12.1 Output Requirements

Organize information according to its source.

| Output Directory | Content |
|---|---|
| `output/environment/` | Framework verification |
| `output/workspaces/` | Workspace review |
| `output/assets/` | Host inventory |
| `output/services/` | Service inventory |

### 12.2 Evidence Naming Convention

Use descriptive file names.

Examples:

```text
environment_2026-12-05.md
workspace_review_2026-12-05.md
asset_inventory_2026-12-05.md
service_inventory_2026-12-05.md
```

Use the actual execution date when preparing your records.

### 12.3 Evidence Register

Create:

`reports/execution-report.md`

```markdown
# Automation Execution Report

## Execution Information

- Project:
- Date:
- Metasploit Version:
- Environment:

## Workflow Results

| Workflow | Result | Evidence |
|---|---|---|
| Environment Check | | |
| Workspace Review | | |
| Asset Inventory | | |
| Service Inventory | | |
| Module Review | | |

## Errors

Document any errors.

## Limitations

Document missing or incomplete information.

## Conclusion

Summarize the execution results.
```

### 12.4 Sensitive Information

Never include the following in public project output:

- Passwords.
- Private keys.
- Authentication tokens.
- VPN configuration files.
- Confidential host information.
- Restricted challenge flags.
- Sensitive personal information.

Review evidence before publishing it.

## 13. Phase 9 — Workflow Validation

A workflow is not complete merely because it executes.

Its behavior and results must also be reviewed.

### 13.1 Validation Checklist

For every Resource Script:

- [ ] Correct file name.
- [ ] Correct file path.
- [ ] Valid commands.
- [ ] Correct execution context.
- [ ] Expected output.
- [ ] No unexpected state changes.
- [ ] Errors documented.
- [ ] Results reviewed.

### 13.2 Repeatability Test

Run each workflow twice in the same environment.

Compare the results.

Expected differences may occur because:

- Database records changed.
- Workspace context changed.
- Framework version changed.
- Environment configuration changed.

Document these differences rather than assuming that they indicate a script failure.

### 13.3 Consistency Review

Check whether:

- Environment information is consistent.
- Workspace information is correct.
- Host records belong to the expected workspace.
- Service records are associated with the expected hosts.
- Module documentation matches the selected module.

## 14. Phase 10 — Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Msfconsole unavailable | Installation problem | Verify installation |
| Database disconnected | Database service unavailable | Review `db_status` |
| Script not found | Incorrect path | Verify project directory |
| Empty host inventory | No stored host records | Review workspace context |
| Empty service inventory | No stored service records | Review database contents |
| Unexpected output | Different environment | Compare configurations |
| Module not found | Incorrect module path | Repeat module search |
| Incomplete documentation | Missing execution records | Review evidence register |

### Diagnostic Commands

```bash
msfconsole --version
```

```bash
command -v msfconsole
```

Inside Msfconsole:

```text
db_status
workspace
hosts
services
```

## 15. Phase 11 — Final Project Documentation

Create the project `README.md`.

Use this structure:

```markdown
# Metasploit Assessment Automation Toolkit

## Overview

Describe the purpose of the project.

## Features

- Environment verification
- Workspace review
- Asset inventory review
- Service inventory review
- Module metadata review
- Execution documentation

## Project Structure

Explain the directory organization.

## Requirements

- Metasploit Framework
- Supported operating system
- Optional database integration

## Installation

Explain how to prepare the project directory.

## Usage

Document how to execute each Resource Script.

## Output

Explain where execution records are stored.

## Safety

Document authorization and security requirements.

## Limitations

Explain what the toolkit does not automate.

## License

Specify the project license.
```

## 16. Final Practical Assessment

### Project Submission Requirements

Submit the complete project directory with:

1. Four Resource Scripts.
2. Project overview.
3. Workflow design documentation.
4. Module metadata review.
5. Execution guide.
6. Troubleshooting guide.
7. Execution report.
8. Final assessment report.
9. Project README.

### Final Validation

Confirm that:

- Every Resource Script has a clear purpose.
- Every script can be loaded in the intended environment.
- All commands are documented.
- Output is organized.
- Sensitive information is excluded.
- Results are reviewed.
- Limitations are documented.
- The project can be understood by another team member.

## 17. Evaluation Criteria

| Assessment Area | Points |
|---|---:|
| Project Architecture | 10 |
| Environment Verification | 10 |
| Resource Script Design | 15 |
| Workspace Review | 10 |
| Asset Inventory Review | 10 |
| Service Inventory Review | 10 |
| Module Metadata Documentation | 10 |
| Evidence Management | 10 |
| Workflow Validation | 5 |
| Documentation Quality | 10 |
| **Total** | **100** |

### Performance Levels

| Score | Result |
|---:|---|
| 90–100 | Excellent |
| 80–89 | Very Good |
| 70–79 | Good |
| 60–69 | Needs Improvement |
| Below 60 | Repeat the Project |

These are academy project evaluation criteria, not official Metasploit certification scores.

## 18. Knowledge Check

Answer these questions after completing the project.

**Question 1:** What problem does a custom automation toolkit solve?

**Question 2:** Why should Resource Scripts be modular?

**Question 3:** What is the difference between environment verification and workspace review?

**Question 4:** Why should asset and service inventories be reviewed separately?

**Question 5:** What is the purpose of module metadata review?

**Question 6:** Why should automation output be organized?

**Question 7:** What is workflow validation?

**Question 8:** Why should automation be tested more than once?

**Question 9:** What information should never be published in a public automation repository?

**Question 10:** What makes an automation toolkit maintainable?

## 19. Project Completion Checklist

### Architecture

- [ ] Project directory created.
- [ ] Scripts directory created.
- [ ] Documentation directory created.
- [ ] Output directories created.
- [ ] Reports directory created.

### Automation

- [ ] Environment verification script completed.
- [ ] Workspace review script completed.
- [ ] Asset inventory script completed.
- [ ] Service inventory script completed.

### Documentation

- [ ] Project overview completed.
- [ ] Workflow design documented.
- [ ] Module metadata review completed.
- [ ] Execution guide completed.
- [ ] Troubleshooting guide completed.
- [ ] Execution report completed.
- [ ] Final assessment completed.
- [ ] Project README completed.

### Validation

- [ ] Scripts reviewed.
- [ ] Scripts executed.
- [ ] Outputs inspected.
- [ ] Repeatability tested.
- [ ] Limitations documented.
- [ ] Sensitive information excluded.

## 20. Part 10 Completion

Congratulations!

You have completed the final practical project of the Metasploit Automation section.

You have demonstrated how to:

- Design modular automation workflows.
- Use Resource Scripts.
- Execute Msfconsole commands automatically.
- Review workspaces and database information.
- Organize assessment records.
- Inspect module documentation.
- Validate automation behavior.
- Produce reusable technical documentation.

The project provides a foundation for building more advanced, controlled automation systems.

---

## References

- [Rapid7 — Metasploit Documentation](https://docs.metasploit.com/)
- [Rapid7 — Resource Scripts](https://docs.rapid7.com/metasploit/resource-scripts/)
- [Metasploit Framework — Official Repository](https://github.com/rapid7/metasploit-framework)
- [Metasploit Framework — Msfconsole Documentation](https://github.com/rapid7/metasploit-framework/blob/master/documentation/cli/msfconsole.md)
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
