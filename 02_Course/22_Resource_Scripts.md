
# 22 - Resource Scripts

## 1. Introduction

The Metasploit Framework provides automation capabilities that help security professionals organize and repeat common assessment workflows.

One of these capabilities is the **Resource Script** system.

Resource scripts are files containing sequences of Metasploit console commands.

They allow analysts to organize repetitive tasks into reusable workflows.

Instead of manually entering the same approved commands every time, an analyst can prepare a resource script and execute it within the appropriate Metasploit environment.

This lesson covers:

- What resource scripts are.
- Resource script structure.
- The `.rc` file extension.
- Resource script execution concepts.
- Reproducible assessment workflows.
- Variables and command organization.
- Logging and documentation.
- Error handling.
- Safe automation practices.
- Practical exercises using harmless commands.
- Common mistakes and troubleshooting.

> **Important:** Resource scripts automate actions. They do not make an action safe or authorized simply because it is placed inside a script. Always review the contents and verify the assessment scope before execution.

---

## 2. What Are Resource Scripts?

A Resource Script is a text file containing commands intended to be executed by the Metasploit console.

Resource scripts commonly use the `.rc` extension.

For example:

```text
basic_workflow.rc
```

A resource script can contain commands that configure the console, organize an assessment, and execute other supported framework operations.

### 2.1 Why Use Resource Scripts?

Resource scripts are useful when:

- The same configuration is required repeatedly.
- An assessment follows a documented sequence.
- Analysts want consistent workflows.
- Training exercises need repeatable setup.
- Console configuration should be standardized.
- A workflow needs to be reviewed before execution.

### 2.2 Manual Workflow vs. Automated Workflow

**Manual workflow:**

```text
Open Metasploit
    |
    v
Configure workspace
    |
    v
Configure console settings
    |
    v
Review assessment context
    |
    v
Continue approved activity
```

**Resource script workflow:**

```text
Prepare Resource Script
    |
    v
Review Script Contents
    |
    v
Confirm Authorization
    |
    v
Execute Script
    |
    v
Review Results
```

Automation improves consistency, but human review remains necessary.

---

## 3. Resource Script File Structure

A resource script is generally a plain-text file.

It contains Metasploit console commands arranged in the intended execution order.

### 3.1 Basic Example

Create a file named:

```text
basic_setup.rc
```

Example contents:

```text
# Metasploit Resource Script
# Purpose: Basic console setup

version
help
workspace
```

This example uses informational commands.

It does not perform exploitation, credential collection, or target modification.

### 3.2 Understanding the Structure

| Element | Purpose |
|---|---|
| Comments | Explain the script |
| Commands | Define the operations |
| Command Order | Determines execution sequence |
| File Extension | Commonly `.rc` |
| Filename | Identifies the workflow |

### 3.3 Comments

Comments help explain why a command exists.

Example:

```text
# Display the Metasploit version
version

# Display available console commands
help

# Review available workspaces
workspace
```

Good comments should describe the purpose of the operation rather than simply repeat the command.

### 3.4 Command Order

Commands are generally processed in sequence.

For example:

```text
version
help
workspace
```

The framework processes each command in the order it appears.

Therefore, a command that depends on earlier configuration should not be placed before that configuration.

---

## 4. Creating Resource Scripts

Resource scripts can be created with ordinary text editors.

### 4.1 Linux

Create a file:

```bash
nano basic_setup.rc
```

Add:

```text
version
help
workspace
```

Save the file.

### 4.2 Windows

Create a new text file using:

- Notepad.
- Visual Studio Code.
- Another plain-text editor.

Save it as:

```text
basic_setup.rc
```

Ensure the filename does not accidentally become:

```text
basic_setup.rc.txt
```

### 4.3 File Encoding

For predictable behavior:

- Use UTF-8 encoding.
- Avoid unnecessary formatting.
- Keep commands on separate lines.
- Use plain-text files.
- Avoid hidden formatting characters.

### 4.4 Organizing Script Files

A project can organize resource scripts like this:

```text
Metasploit-Lab/
|
+-- resource_scripts/
|   |
|   +-- 01_basic_setup.rc
|   +-- 02_workspace_review.rc
|   +-- 03_information_review.rc
|
+-- notes/
|   |
|   +-- workflow-notes.md
|   +-- execution-log.md
|
+-- evidence/
    |
    +-- README.md
```

This structure separates automation, documentation, and evidence.

---

## 5. Executing Resource Scripts

Metasploit provides a resource-loading mechanism for executing resource scripts.

The console command commonly used is:

```text
resource
```

The general form is:

```text
resource <script-path>
```

For example:

```text
resource basic_setup.rc
```

This loads the specified resource script into the Metasploit console.

### 5.1 Execution Requirements

Before executing a script, verify:

1. Metasploit is available.
2. The script exists.
3. The file path is correct.
4. The script contents have been reviewed.
5. The active workspace is appropriate.
6. All actions are within the approved scope.

### 5.2 Using an Absolute Path

An absolute path identifies the complete file location.

Linux example:

```text
resource /home/analyst/labs/basic_setup.rc
```

Windows example:

```text
resource C:\Labs\basic_setup.rc
```

### 5.3 Execution Context

A resource script runs within the current Metasploit console context.

This means existing framework state may affect its behavior.

For example:

- The current workspace may already be selected.
- A module may already be loaded.
- A session may already exist.
- Console configuration may already have been changed.

Do not assume that every script begins with a completely clean environment.

---

## 6. Resource Scripts and Reproducibility

Reproducibility means that a workflow can be repeated under documented conditions.

Resource scripts help make this possible.

### 6.1 Benefits of Reproducibility

- Consistent configuration.
- Reduced manual mistakes.
- Easier training.
- Better documentation.
- Easier peer review.
- More predictable workflows.

### 6.2 Example Workflow Documentation

```text
Workflow:
Basic Metasploit Environment Review

Script:
01_basic_setup.rc

Purpose:
Display framework information and
review available workspaces.

Requirements:
Metasploit Framework

Expected Results:
- Framework version information
- Console help information
- Workspace listing

Impact:
Informational only
```

### 6.3 Reproducibility Is Not Guaranteed

A script may behave differently because of:

- Framework version differences.
- Different module availability.
- Different database configuration.
- Existing sessions.
- Missing dependencies.
- Different workspace state.
- Environmental changes.

A resource script should always document its assumptions.

---

## 7. Organizing Resource Scripts by Purpose

A professional repository should avoid putting every operation into one large script.

Separate scripts by responsibility.

### 7.1 Recommended Categories

| Category | Purpose |
|---|---|
| Setup | Prepare console configuration |
| Information | Display framework information |
| Workspace | Review assessment organization |
| Training | Provide educational workflows |
| Reporting | Support documentation processes |
| Cleanup | Organize approved lab cleanup procedures |

### 7.2 Example Directory Structure

```text
resource_scripts/
|
+-- setup/
|   |
|   +-- basic_setup.rc
|
+-- information/
|   |
|   +-- framework_review.rc
|
+-- workspace/
|   |
|   +-- workspace_review.rc
|
+-- training/
|   |
|   +-- introductory_exercise.rc
|
+-- documentation/
    |
    +-- reporting_workflow.rc
```

### 7.3 Single Responsibility Principle

Each script should have a clear purpose.

For example:

- A setup script should not unexpectedly modify target systems.
- An information script should not perform unrelated operations.
- A documentation workflow should not contain hidden actions.

Smaller scripts are easier to inspect and maintain.

---

## 8. Variables and Dynamic Values

Automation often requires configurable values.

A script may need to work with different workspaces or lab environments.

However, resource-script variable behavior depends on the specific Metasploit command and execution context.

Do not assume that every shell variable syntax is supported inside a resource script.

### 8.1 Configuration Documentation

A safe way to manage environment-specific values is to document them separately.

Example:

```text
Workflow:
Training Environment Review

Required Context:
- Approved training workspace
- Isolated virtual lab
- Synthetic data

Optional Context:
- Framework version
- Lab identifier
- Execution date
```

### 8.2 Avoid Hardcoded Sensitive Values

Do not embed:

- Real passwords.
- API secrets.
- Private keys.
- Active tokens.
- Production credentials.

A resource script is a text file and may be copied, committed, shared, or exposed accidentally.

### 8.3 Configuration Separation

Separate reusable workflow logic from environment-specific configuration.

This reduces accidental exposure and makes scripts easier to maintain.

---

## 9. Resource Scripts and Logging

Automation should produce enough documentation to explain what happened.

### 9.1 Why Logging Matters

Logs can help answer:

- Which script was executed?
- When was it executed?
- Which environment was used?
- Which framework version was involved?
- Were errors reported?
- Were the expected results observed?

### 9.2 Recommended Execution Record

```text
Execution ID:
LAB-RC-2026-001

Script:
basic_setup.rc

Framework:
Metasploit Framework

Environment:
Isolated Training Lab

Workspace:
training_lab

Started:
2026-12-05

Purpose:
Review framework and workspace information.

Result:
Completed

Notes:
No target modification performed.
```

### 9.3 Sensitive Log Information

Logs may contain sensitive information.

Avoid unnecessarily recording:

- Authentication secrets.
- Session tokens.
- Private key material.
- Sensitive personal data.
- Unrelated internal information.

Use approved storage and retention policies.

---

## 10. Error Handling and Script Reliability

Resource scripts may encounter errors during execution.

Possible causes include:

- Invalid commands.
- Missing files.
- Incorrect paths.
- Unsupported syntax.
- Missing modules.
- Database connectivity problems.
- Unexpected console state.

### 10.1 Common Reliability Problems

| Problem | Possible Explanation |
|---|---|
| Script cannot be found | Incorrect path |
| Command is unknown | Typographical error or unsupported command |
| Unexpected output | Existing console state |
| Database information unavailable | Database configuration problem |
| Workflow stops early | Command or environment error |
| Results differ | Framework or environment differences |

### 10.2 Review Before Execution

A simple review process:

```text
+--------------------------+
| Open Resource Script     |
+------------+-------------+
             |
             v
+--------------------------+
| Review Every Command     |
+------------+-------------+
             |
             v
+--------------------------+
| Confirm Environment      |
+------------+-------------+
             |
             v
+--------------------------+
| Confirm Authorization    |
+------------+-------------+
             |
             v
+--------------------------+
| Execute Approved Script  |
+------------+-------------+
             |
             v
+--------------------------+
| Review Results and Logs  |
+--------------------------+
```

### 10.3 Test Scripts in Isolation

Before using a script in an important assessment:

- Test it in a disposable training environment.
- Verify command compatibility.
- Review unexpected behavior.
- Document dependencies.
- Confirm the expected output.

---

## 11. Security Risks of Resource Scripts

Resource scripts can automate both harmless and potentially dangerous operations.

The risk depends on the commands they contain.

### 11.1 Common Risks

| Risk | Description |
|---|---|
| Hidden commands | Unexpected operations inside a script |
| Scope violations | Actions against unauthorized systems |
| Secret exposure | Sensitive values stored in plain text |
| Unintended repetition | Repeated execution of operations |
| Configuration changes | Unexpected modification of console state |
| Data contamination | Mixing information from different assessments |
| Unreviewed scripts | Executing scripts from untrusted sources |

### 11.2 Untrusted Resource Scripts

Never assume that a resource script is safe because it has an `.rc` extension.

Before execution:

1. Read the complete file.
2. Identify every command.
3. Review nested script references.
4. Identify possible target interactions.
5. Check for sensitive values.
6. Confirm the source.
7. Execute only when authorized.

### 11.3 Repository Security

When publishing resource scripts:

- Remove sensitive values.
- Use fictional lab addresses.
- Document expected behavior.
- Explain prerequisites.
- Include a license.
- Provide a clear safety notice.
- Review scripts before committing.

---

## 12. Safe Practical Lab: Build a Basic Resource Script

### Lab Objective

Create and execute a harmless resource script that displays basic Metasploit information.

### Requirements

- Metasploit Framework.
- A text editor.
- An isolated training environment.

### Exercise 1: Create the Script

Create:

```text
introductory_review.rc
```

Add:

```text
# Metasploit Master Academy
# Lesson 22 - Resource Scripts
# Purpose: Basic informational review

version
help
workspace
```

### Exercise 2: Review the Script

Before execution, answer:

1. How many commands are present?
2. Which command displays framework information?
3. Which command displays console help?
4. Which command displays available workspaces?
5. Does the script contain a target address?
6. Does the script contain an exploit command?

### Exercise 3: Execute the Script

Open the Metasploit console and load the file:

```text
resource introductory_review.rc
```

Observe the output.

### Exercise 4: Record Results

Create a record:

```text
Lab ID:
RC-LAB-001

Script:
introductory_review.rc

Purpose:
Basic informational review

Commands:
version
help
workspace

Expected Behavior:
Display framework and workspace information.

Actual Behavior:
Record the observed output.

Assessment:
Completed / Requires Review
```

### Exercise 5: Create a Second Script

Create:

```text
workspace_review.rc
```

Contents:

```text
# Review workspace organization

workspace
version
```

Load the script and compare its output with the first exercise.

### Exercise 6: Compare Manual and Automated Workflows

Answer:

- Which method is more consistent?
- Which method is easier to repeat?
- Why should scripts be reviewed before execution?
- What happens if the script contains an unsupported command?
- Why should each script have a clear purpose?

---

## 13. Safe Practical Lab: Script Documentation

### Lab Objective

Create documentation for a reusable resource script.

Use this template:

```markdown
# Resource Script Documentation

## Script Name

introductory_review.rc

## Purpose

Display basic Metasploit framework information.

## Requirements

- Metasploit Framework
- Isolated training environment

## Commands

- version
- help
- workspace

## Expected Behavior

Display informational console output.

## Security Impact

No target interaction is intended.

## Limitations

Output depends on the current framework
version and console environment.

## Authorization

Training environment only.

## Maintenance

Review compatibility before reuse.
```

### Completion Criteria

- [ ] Script exists.
- [ ] Commands are documented.
- [ ] Script contents have been reviewed.
- [ ] Execution was performed in a training environment.
- [ ] Results were recorded.
- [ ] No sensitive information was included.

---

## 14. Common Misconceptions

### Misconception 1: Resource Scripts Are Shell Scripts

**Reality:** Resource scripts contain commands intended for the Metasploit console. They are not ordinary Bash or PowerShell scripts.

### Misconception 2: Every Resource Script Is Safe

**Reality:** A resource script can contain operations with significant security impact.

### Misconception 3: Automation Removes the Need for Authorization

**Reality:** Every automated action must remain within the approved assessment scope.

### Misconception 4: Resource Scripts Always Produce Identical Results

**Reality:** Framework versions, database state, sessions, and environment configuration can change results.

### Misconception 5: An `.rc` File Cannot Contain Sensitive Information

**Reality:** It is a text file and can expose secrets if they are included.

### Misconception 6: One Large Script Is Always Better

**Reality:** Smaller scripts with clear responsibilities are easier to inspect and maintain.

### Misconception 7: A Successful Script Execution Means Every Operation Succeeded

**Reality:** Output and errors must be reviewed. Execution alone does not prove that the intended result was achieved.

---

## 15. Troubleshooting

### Problem 1: Resource Script Cannot Be Found

Possible causes:

- Incorrect path.
- Wrong filename.
- Incorrect working directory.
- File extension mismatch.

Recommended approach:

- Verify the filename.
- Check the complete path.
- Confirm the file exists.
- Check whether the extension is `.rc`.

### Problem 2: Resource Script Contains an Unknown Command

Possible causes:

- Typographical error.
- Command unavailable in the installed version.
- Command entered in the wrong context.

Recommended approach:

- Review the command spelling.
- Consult the console help.
- Verify framework compatibility.
- Test the corrected script in an isolated environment.

### Problem 3: Script Produces Unexpected Results

Possible causes:

- Existing workspace state.
- Existing sessions.
- Framework version differences.
- Missing configuration.

Recommended approach:

- Review the current console context.
- Compare the script against its documentation.
- Record the framework version.
- Reproduce the issue in a clean training environment.

### Problem 4: Script Executes Only Part of the Expected Workflow

Possible causes:

- An earlier command failed.
- A required component is unavailable.
- The environment differs from the documented requirements.

Recommended approach:

- Inspect the console output.
- Identify the first unexpected result.
- Review command dependencies.
- Test individual informational commands separately.

### Problem 5: Script Contains an Exposed Secret

Recommended approach:

- Stop distributing the file.
- Restrict access to affected copies.
- Follow the organization's incident procedure.
- Rotate or revoke the exposed secret when authorized.
- Remove the secret from maintained copies.
- Review repository history and backups according to policy.

### Problem 6: Script Works on One System but Not Another

Possible causes:

- Framework version differences.
- Different operating systems.
- Different module availability.
- Different database configurations.

Recommended approach:

- Document supported environments.
- Verify dependencies.
- Test compatibility.
- Avoid assuming that all installations behave identically.

---

## 16. Knowledge Check

### Question 1

What is a Metasploit Resource Script?

A. A network protocol  
B. A text file containing Metasploit console commands  
C. A database engine  
D. A firewall configuration

### Question 2

Which file extension is commonly used for resource scripts?

A. `.exe`  
B. `.py`  
C. `.rc`  
D. `.sql`

### Question 3

Which console command loads a resource script?

A. `resource`  
B. `route`  
C. `sessions`  
D. `search`

### Question 4

Why are resource scripts useful?

A. They eliminate all security risks  
B. They support repeatable workflows  
C. They automatically authorize testing  
D. They replace the Metasploit database

### Question 5

What should happen before executing an untrusted resource script?

A. Execute it immediately  
B. Rename it  
C. Review its complete contents  
D. Upload it publicly

### Question 6

Are resource scripts ordinary Bash scripts?

A. Yes  
B. No  
C. Only on Linux  
D. Only on Windows

### Question 7

Why should scripts be divided by responsibility?

A. To make them harder to read  
B. To improve organization and maintainability  
C. To remove all documentation  
D. To increase unnecessary complexity

### Question 8

What is a major risk of hardcoding secrets?

A. Better formatting  
B. Accidental exposure  
C. Faster execution  
D. Improved compatibility

### Question 9

What should an analyst do when a script produces unexpected output?

A. Ignore the output  
B. Execute it repeatedly  
C. Review the environment and command results  
D. Assume everything succeeded

### Question 10

Does automation remove the requirement for authorization?

A. Yes  
B. No  
C. Only for training  
D. Only for informational commands

---

## 17. Answer Key

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | Resource scripts contain Metasploit console commands. |
| 2 | C | The common extension is `.rc`. |
| 3 | A | The `resource` command loads a resource script. |
| 4 | B | Scripts make workflows easier to repeat. |
| 5 | C | Untrusted scripts must be reviewed before execution. |
| 6 | B | Resource scripts use Metasploit console command syntax. |
| 7 | B | Separation improves clarity and maintenance. |
| 8 | B | Hardcoded secrets may be exposed. |
| 9 | C | Results and environment state must be investigated. |
| 10 | B | Automation does not replace authorization. |

### Score Guide

| Score | Assessment |
|---|---|
| 9–10 | Excellent understanding |
| 7–8 | Good understanding |
| 5–6 | Review important concepts |
| 0–4 | Revisit the lesson |

---

## 18. Best Practices

1. Give every resource script a clear purpose.
2. Use descriptive filenames.
3. Keep scripts organized by responsibility.
4. Add comments explaining important operations.
5. Review every command before execution.
6. Check the current workspace and console state.
7. Use synthetic data in training environments.
8. Never hardcode real passwords or private keys.
9. Document framework requirements.
10. Test scripts in isolated environments.
11. Record execution results.
12. Protect logs and assessment records.
13. Review untrusted scripts before loading them.
14. Avoid unexpected target modifications.
15. Keep automation within approved scope.
16. Maintain scripts alongside their documentation.
17. Review scripts when framework versions change.

---

## 19. Key Takeaways

- Resource scripts automate sequences of Metasploit console commands.
- They commonly use the `.rc` file extension.
- The `resource` command loads a resource script.
- Scripts support consistency and reproducibility.
- Command order matters.
- Existing console state can influence execution.
- Resource scripts are not ordinary shell scripts.
- Automation does not guarantee safety or authorization.
- Untrusted scripts must be reviewed.
- Sensitive information should never be unnecessarily embedded in scripts.
- Logging and documentation improve accountability.
- Smaller scripts are easier to maintain.
- Every automated workflow should be tested in an isolated environment.

---

## 20. What's Next?

In the next lesson, we will study **Plugins and Extensions**.

We will cover:

- Metasploit plugin architecture.
- Built-in and external extensions.
- Plugin loading concepts.
- Framework customization.
- Plugin compatibility.
- Trust and supply-chain risks.
- Extension management.
- Safe plugin evaluation.
- Troubleshooting and best practices.

**Next Lesson:** `23 - Plugins and Extensions`

---

## 21. References

### Official Metasploit Documentation

- Metasploit Documentation: https://docs.metasploit.com/
- Metasploit Framework GitHub: https://github.com/rapid7/metasploit-framework

### Automation and Secure Development

- OWASP Secure Coding Practices: https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/
- OWASP Secrets Management Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html
- NIST Cybersecurity Framework: https://www.nist.gov/cyberframework

### Defensive Security

- MITRE ATT&CK: https://attack.mitre.org/
- CISA: https://www.cisa.gov/

### Learning Recommendations

To strengthen your resource-script skills:

1. Understand Metasploit console commands.
2. Practice creating plain-text `.rc` files.
3. Learn how command execution order affects workflows.
4. Build small informational scripts.
5. Document prerequisites and expected output.
6. Review scripts before execution.
7. Test in isolated environments.
8. Maintain reusable scripts in version control.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
