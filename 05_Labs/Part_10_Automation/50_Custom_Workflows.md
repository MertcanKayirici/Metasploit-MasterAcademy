
# Lab 50 — Custom Metasploit Workflows

## 1. Lab Overview

Custom workflows allow security professionals to organize Metasploit operations around specific assessment objectives.

Instead of repeatedly entering individual commands, a workflow combines related tasks into a documented and reusable process.

A well-designed workflow should be:

- Purpose-driven.
- Modular.
- Repeatable.
- Documented.
- Easy to review.
- Appropriate for its authorized environment.

In this laboratory, you will learn how to design custom Metasploit workflows using Resource Scripts, Msfconsole commands, and structured documentation.

**Lab Type:** Practical  
**Difficulty:** Intermediate  
**Primary Tool:** Metasploit Framework  
**Automation Interface:** Msfconsole and Resource Scripts

> **Safety requirement:** All practical workflows in this laboratory are limited to environment verification, database review, asset inventory inspection, and module metadata analysis. Do not automate exploitation, payload delivery, credential collection, persistence, or unauthorized access.

## 2. What Is a Custom Workflow?

A custom workflow is a predefined sequence of tasks designed to achieve a specific operational objective.

For example, an assessment preparation workflow may include:

1. Verify the Metasploit version.
2. Check database connectivity.
3. Review available workspaces.
4. Inspect existing host records.
5. Review available service records.
6. Document the environment status.

These tasks can be organized into a reusable Resource Script.

### 2.1 Workflow Architecture

```text
Assessment Objective
        |
        v
Workflow Design
        |
        v
Command Selection
        |
        v
Resource Script
        |
        v
Controlled Execution
        |
        v
Output Review
        |
        v
Documentation
```

### 2.2 Workflow vs. Individual Command

| Individual Command | Custom Workflow |
|---|---|
| Performs one operation | Combines related operations |
| Usually entered manually | Can be executed repeatedly |
| Limited context | Organized around an objective |
| Requires repeated input | Reduces repetitive input |
| May lack documentation | Can include structured documentation |

## 3. Principles of Workflow Design

Before creating a custom workflow, define its purpose.

### 3.1 Define the Objective

Every workflow should solve a specific problem.

Examples:

| Workflow | Objective |
|---|---|
| Environment Verification | Check framework readiness |
| Workspace Review | Inspect assessment workspaces |
| Asset Inventory Review | Review stored host records |
| Service Inventory Review | Inspect stored service records |
| Module Metadata Review | Examine module documentation |
| Reporting Preparation | Organize assessment information |

Avoid combining unrelated tasks into one large script.

### 3.2 Identify Required Inputs

Document any information required before execution.

Examples:

- Metasploit installation.
- Database availability.
- Correct workspace.
- Required file paths.
- Appropriate permissions.
- Authorized assessment context.

### 3.3 Define Expected Outputs

Every workflow should have an expected result.

For example:

| Task | Expected Output |
|---|---|
| Version Verification | Framework version |
| Database Check | Connection status |
| Workspace Review | Available workspaces |
| Host Review | Stored host records |
| Service Review | Stored service records |

### 3.4 Consider Side Effects

Before execution, determine whether commands:

- Modify database records.
- Change workspace configuration.
- Interact with remote systems.
- Create files.
- Modify system settings.
- Execute additional code.

For this laboratory, prefer commands that inspect existing information without changing system state.

## 4. Workflow One — Environment Verification

The first custom workflow verifies that the Metasploit environment is ready.

### 4.1 Objective

Verify:

- Framework version.
- Database status.
- Workspace availability.
- Console command availability.

### 4.2 Create the Script

Create a directory:

```bash
mkdir -p ~/metasploit-academy/custom-workflows
```

Create:

```bash
nano ~/metasploit-academy/custom-workflows/environment_verification.rc
```

Add:

```text
version
db_status
workspace
help
```

### 4.3 Execute the Workflow

```bash
msfconsole -q -r ~/metasploit-academy/custom-workflows/environment_verification.rc
```

### 4.4 Expected Results

The workflow should display:

- Installed Metasploit version.
- Database connection information.
- Available workspaces.
- Available console commands.

### 4.5 Documentation

Record the results in:

`environment_verification.md`

```markdown
# Environment Verification

## Framework

- Version:
- Installation Status:

## Database

- Connection Status:

## Workspaces

- Available Workspaces:

## Issues

Document errors or unexpected behavior.

## Conclusion

Describe whether the environment is ready.
```

## 5. Workflow Two — Workspace Review

Metasploit workspaces help organize information collected during different assessments.

This workflow reviews existing workspace information.

### 5.1 Objective

Understand the current workspace context and identify available assessment records.

### 5.2 Create the Script

Create:

`workspace_review.rc`

```text
workspace
```

### 5.3 Execute

```bash
msfconsole -q -r ~/metasploit-academy/custom-workflows/workspace_review.rc
```

### 5.4 Manual Review

Inside Msfconsole, additional read-only commands include:

```text
workspace
```

Review the available workspace names.

The currently selected workspace determines the context of relevant database queries.

### 5.5 Important Considerations

- Do not assume that all workspaces belong to the current assessment.
- Verify the selected workspace before reviewing records.
- Avoid switching workspaces without understanding the consequences.
- Do not delete or modify assessment data unnecessarily.

## 6. Workflow Three — Asset Inventory Review

Metasploit can maintain host records in its database.

This workflow reviews existing records without initiating new network discovery.

### 6.1 Objective

Review the host inventory associated with the current workspace.

### 6.2 Create the Script

Create:

`asset_inventory_review.rc`

```text
db_status
workspace
hosts
```

### 6.3 Execute

```bash
msfconsole -q -r ~/metasploit-academy/custom-workflows/asset_inventory_review.rc
```

### 6.4 Interpret the Output

Review available host information.

Depending on the stored records, useful information may include:

- IP address.
- Hostname.
- Operating system information.
- MAC address.
- Status information.
- Additional metadata.

The exact fields depend on the available records and Framework version.

### 6.5 Important Distinction

A database host record is not proof that a system is currently reachable.

It represents information stored in the assessment database.

Additional authorized verification may be necessary to determine whether the information is still accurate.

## 7. Workflow Four — Service Inventory Review

The next workflow examines service records.

### 7.1 Objective

Review previously recorded service information.

### 7.2 Create the Script

Create:

`service_inventory_review.rc`

```text
db_status
workspace
services
```

### 7.3 Execute

```bash
msfconsole -q -r ~/metasploit-academy/custom-workflows/service_inventory_review.rc
```

### 7.4 Interpret the Output

Review:

- Host address.
- Port.
- Protocol.
- Service name.
- Service information.
- Available version metadata.

### 7.5 Inventory Documentation

Create a table:

| Host | Port | Protocol | Service | Version |
|---|---:|---|---|---|
| Example host | 443 | TCP | HTTPS | Recorded version |
| Example host | 22 | TCP | SSH | Recorded version |

Replace example information with actual authorized assessment records.

### 7.6 Avoid Incorrect Conclusions

A recorded service may no longer be available.

An identified version may be incomplete.

An inventory record does not automatically establish a security vulnerability.

## 8. Workflow Five — Module Metadata Review

Metasploit contains different module categories.

This workflow demonstrates how to inspect module documentation.

### 8.1 Objective

Review the purpose and requirements of a candidate module.

### 8.2 Search for a Module

Start Msfconsole:

```bash
msfconsole
```

Search for HTTP auxiliary modules:

```text
search type:auxiliary http
```

### 8.3 Inspect a Candidate

Use a module path returned by your search:

```text
info <MODULE_PATH>
```

Review:

- Module description.
- Module category.
- Supported platforms.
- References.
- Available options.
- Potential side effects.

### 8.4 Review Configuration

```text
use <MODULE_PATH>
```

```text
show options
```

```text
show advanced
```

```text
show missing
```

These commands are for inspection.

Do not execute the selected module in this laboratory.

### 8.5 Workflow Documentation

Record:

| Field | Description |
|---|---|
| Module | Full module path |
| Category | Auxiliary / Exploit / Other |
| Purpose | Intended functionality |
| Requirements | Required configuration |
| Compatibility | Supported target characteristics |
| References | Documentation and advisories |
| Decision | Relevant / Not Relevant |

## 9. Combining Workflows

Separate workflows can be organized into a larger assessment preparation process.

### 9.1 Recommended Structure

```text
custom-workflows/
│
├── 01_environment_verification.rc
├── 02_workspace_review.rc
├── 03_asset_inventory_review.rc
├── 04_service_inventory_review.rc
├── 05_module_metadata_review.md
│
├── documentation/
│   ├── environment.md
│   ├── assets.md
│   ├── services.md
│   └── modules.md
│
└── README.md
```

The module review file is Markdown documentation rather than an executable Resource Script.

### 9.2 Workflow Sequence

```text
Environment Verification
          |
          v
Workspace Review
          |
          v
Asset Inventory Review
          |
          v
Service Inventory Review
          |
          v
Module Metadata Review
          |
          v
Assessment Documentation
```

### 9.3 Why Separate Scripts?

Modular scripts provide several advantages:

- Easier maintenance.
- Better troubleshooting.
- Clearer responsibilities.
- Reusable components.
- Easier review.
- Reduced accidental execution.

### 9.4 Manual Orchestration

For this laboratory, execute each script individually.

This makes it easier to verify each stage and identify errors before continuing.

Do not assume that one workflow completed successfully simply because the previous one ran.

## 10. Workflow Documentation Standards

A professional workflow should include documentation.

### 10.1 Required Metadata

Every workflow should define:

| Field | Purpose |
|---|---|
| Name | Identifies the workflow |
| Objective | Explains its purpose |
| Requirements | Describes prerequisites |
| Inputs | Lists required information |
| Commands | Documents operations |
| Outputs | Describes expected results |
| Side Effects | Identifies potential changes |
| Limitations | Documents known restrictions |
| Version | Identifies workflow revision |

### 10.2 Example Documentation

```markdown
# Asset Inventory Review

## Objective

Review existing host records in the selected
Metasploit workspace.

## Requirements

- Metasploit Framework installed.
- Database connection available.
- Correct workspace selected.

## Commands

- db_status
- workspace
- hosts

## Expected Output

Existing host records from the current workspace.

## Side Effects

The workflow is designed for information review
and does not intentionally modify records.

## Limitations

Stored host records may be incomplete or outdated.
```

## 11. Workflow Validation

Before using a custom workflow, validate its behavior.

### 11.1 Syntax Validation

Check:

- Commands are valid.
- File paths are correct.
- Resource Script formatting is correct.
- No unexpected characters exist.

### 11.2 Environment Validation

Check:

- Metasploit is installed.
- Database status is understood.
- The correct workspace is selected.
- Required files are available.

### 11.3 Behavior Validation

Check:

- Each command produces expected output.
- No unintended network activity occurs.
- No unexpected system modifications occur.
- Output is understandable.
- Errors are documented.

### 11.4 Reproducibility

Run the same workflow again in the same controlled environment.

Compare the results.

Differences may indicate:

- Database changes.
- Environment changes.
- Different workspace context.
- Framework version differences.
- External system changes.

## 12. Troubleshooting Custom Workflows

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Missing output | Empty database or workspace | Review database records |
| Incorrect records | Wrong workspace | Verify workspace context |
| Unknown command | Invalid syntax | Check Msfconsole help |
| Script not found | Incorrect path | Verify the full path |
| Database error | Database unavailable | Review `db_status` |
| Unexpected results | Stale records | Document limitations |
| Inconsistent output | Environment changes | Compare execution conditions |

### 12.1 Diagnostic Commands

```text
version
```

```text
db_status
```

```text
workspace
```

```text
hosts
```

```text
services
```

Use these commands to understand the environment before changing any configuration.

## 13. Practical Exercise

### Exercise — Build a Custom Assessment Preparation Workflow

**Objective:** Create a modular workflow collection that reviews the Metasploit environment and its existing assessment inventory.

### Task 1 — Create the Directory Structure

```bash
mkdir -p ~/metasploit-academy/custom-assessment/
mkdir -p ~/metasploit-academy/custom-assessment/scripts
mkdir -p ~/metasploit-academy/custom-assessment/documentation
```

### Task 2 — Create Environment Verification

File:

`01_environment.rc`

```text
version
db_status
workspace
```

### Task 3 — Create Asset Inventory Review

File:

`02_assets.rc`

```text
db_status
workspace
hosts
```

### Task 4 — Create Service Inventory Review

File:

`03_services.rc`

```text
db_status
workspace
services
```

### Task 5 — Inspect the Scripts

```bash
cat ~/metasploit-academy/custom-assessment/scripts/01_environment.rc
```

```bash
cat ~/metasploit-academy/custom-assessment/scripts/02_assets.rc
```

```bash
cat ~/metasploit-academy/custom-assessment/scripts/03_services.rc
```

### Task 6 — Execute Each Workflow

Run each script individually:

```bash
msfconsole -q -r ~/metasploit-academy/custom-assessment/scripts/01_environment.rc
```

```bash
msfconsole -q -r ~/metasploit-academy/custom-assessment/scripts/02_assets.rc
```

```bash
msfconsole -q -r ~/metasploit-academy/custom-assessment/scripts/03_services.rc
```

### Task 7 — Document Results

Create:

`documentation/workflow-results.md`

Include:

- Workflow name.
- Execution date.
- Metasploit version.
- Database status.
- Workspace information.
- Available host records.
- Available service records.
- Errors and limitations.

### Task 8 — Compare Results

Determine:

1. Which workflow completed successfully?
2. Which information was available?
3. Were any records missing?
4. Did the workflows produce consistent output?
5. What improvements could be made?

### Task 9 — Create a Project README

Document the purpose of each script and how to execute it.

## 14. Knowledge Check

Answer these questions after completing the exercise.

**Question 1:** What is a custom Metasploit workflow?

**Question 2:** Why should each workflow have a clearly defined objective?

**Question 3:** What is the advantage of modular automation?

**Question 4:** What information can the `hosts` command display?

**Question 5:** What information can the `services` command display?

**Question 6:** Why does a stored host record not prove current availability?

**Question 7:** Why should module documentation be reviewed before using a module?

**Question 8:** What is the difference between workflow execution and workflow validation?

**Question 9:** Why should potential side effects be documented?

**Question 10:** How does modular workflow design improve maintainability?

## 15. Completion Checklist

- [ ] Understand custom workflow architecture.
- [ ] Define workflow objectives.
- [ ] Identify required inputs and expected outputs.
- [ ] Create an environment verification workflow.
- [ ] Create a workspace review workflow.
- [ ] Create an asset inventory workflow.
- [ ] Create a service inventory workflow.
- [ ] Understand module metadata review.
- [ ] Organize multiple workflows.
- [ ] Document workflow requirements.
- [ ] Validate workflow behavior.
- [ ] Complete the practical exercise.
- [ ] Answer the knowledge check.

## 16. References

- [Rapid7 — Metasploit Framework Documentation](https://docs.metasploit.com/)
- [Rapid7 — Resource Scripts](https://docs.rapid7.com/metasploit/resource-scripts/)
- [Metasploit Framework — Official Repository](https://github.com/rapid7/metasploit-framework)
- [Metasploit Framework — Msfconsole Documentation](https://github.com/rapid7/metasploit-framework/blob/master/documentation/cli/msfconsole.md)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
