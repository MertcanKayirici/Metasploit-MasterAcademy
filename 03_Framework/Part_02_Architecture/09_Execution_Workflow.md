
# 09. Metasploit Execution Workflow

## 1. Overview

The Metasploit execution workflow describes how users move from identifying a suitable module to configuring, validating, executing, and evaluating its results.

Understanding this workflow is essential for using the Metasploit Framework in a structured and repeatable way.

Metasploit execution is not simply a matter of selecting a module and running it. A reliable workflow requires understanding the target environment, reviewing module behavior, validating configuration, monitoring execution, and documenting the results.

This lesson focuses on the general execution lifecycle and the interactions between MSFconsole, framework modules, sessions, and supporting components.

### Learning Objectives

By the end of this lesson, you will be able to:

- Explain the general Metasploit execution lifecycle.
- Understand the relationship between module selection and execution.
- Identify the stages of module configuration and validation.
- Explain how execution results are evaluated.
- Understand session creation as a possible execution outcome.
- Recognize common execution failures.
- Apply structured troubleshooting and documentation practices.
- Distinguish between execution initiation and verified results.

---

## 2. Understanding the Execution Workflow

A Metasploit workflow is a sequence of activities performed through the framework to achieve a defined assessment objective.

A typical workflow includes:

1. Assessment planning.
2. Module discovery.
3. Module selection.
4. Module inspection.
5. Configuration.
6. Configuration validation.
7. Authorized execution.
8. Result analysis.
9. Documentation and cleanup.

### 2.1 High-Level Workflow

```text
+----------------------------+
|     Assessment Planning    |
+----------------------------+
              |
              v
+----------------------------+
|       Module Discovery     |
+----------------------------+
              |
              v
+----------------------------+
|       Module Selection     |
+----------------------------+
              |
              v
+----------------------------+
|       Module Inspection    |
+----------------------------+
              |
              v
+----------------------------+
|        Configuration      |
+----------------------------+
              |
              v
+----------------------------+
|     Configuration Review  |
+----------------------------+
              |
              v
+----------------------------+
|    Authorized Execution   |
+----------------------------+
              |
              v
+----------------------------+
|       Result Analysis     |
+----------------------------+
              |
              v
+----------------------------+
| Documentation and Cleanup |
+----------------------------+
```

The exact sequence can vary depending on the module category and assessment objective.

---

## 3. Stage 1: Assessment Planning

Before interacting with Metasploit, the assessment objective and authorization boundaries should be clearly defined.

Planning prevents accidental activity outside the approved scope.

### 3.1 Define the Objective

An assessment objective should describe what needs to be evaluated.

Examples include:

- Identifying whether an approved service exposes a known configuration issue.
- Validating a vulnerability in an isolated laboratory.
- Checking whether a service responds as expected.
- Collecting information about an authorized test environment.
- Evaluating a security control.

### 3.2 Define the Scope

The scope establishes which systems and services are approved for testing.

A scope document may contain:

| Scope Element | Description |
|---|---|
| Target systems | Approved hosts or systems |
| Network boundaries | Approved network ranges |
| Services | Services included in the assessment |
| Testing window | Approved testing period |
| Restrictions | Prohibited activities |
| Contacts | Responsible technical personnel |

### 3.3 Understand the Expected Impact

Different module categories can have different operational effects.

Before selecting a module, consider:

- Whether it only gathers information.
- Whether it performs an active test.
- Whether it changes system state.
- Whether it may interrupt a service.
- Whether it can establish an interactive session.

Only perform activities that are explicitly authorized.

---

## 4. Stage 2: Module Discovery

Once the assessment objective is defined, the next step is identifying potentially relevant modules.

Metasploit provides a module search interface through MSFconsole.

### 4.1 Module Search

Example:

```text
msf6 > search type:auxiliary
```

This searches for auxiliary modules.

Search results can include:

- Module paths.
- Module names.
- Descriptions.
- Module categories.
- References.
- Other metadata.

### 4.2 Search by Keyword

A keyword can help narrow the search.

Example:

```text
msf6 > search http
```

The search results should be treated as candidates rather than proof that a module is appropriate.

### 4.3 Search Strategy

A structured discovery process should consider:

| Search Criterion | Purpose |
|---|---|
| Module type | Identify the relevant module category |
| Technology | Find modules related to a specific platform |
| Service | Narrow results by service |
| Vulnerability reference | Locate modules associated with a documented issue |
| Description | Understand the module's intended behavior |

### 4.4 Discovery Is Not Validation

Finding a module does not prove that:

- The target is vulnerable.
- The module supports the target version.
- The module is safe for the environment.
- The module is suitable for the assessment.

Module discovery is only the beginning of the selection process.

---

## 5. Stage 3: Module Selection

After discovering possible candidates, select a module that matches the assessment objective.

### 5.1 Selecting a Module

The `use` command selects a module.

Example:

```text
msf6 > use auxiliary/scanner/example/example_module
```

The console enters the selected module's context.

### 5.2 Module Category Considerations

Different module categories serve different purposes.

| Module Category | General Purpose |
|---|---|
| Auxiliary | Supporting operations such as information gathering and service checks |
| Exploit | Exploitation-related functionality |
| Payload | Components defining post-exploitation execution behavior |
| Encoder | Payload encoding functionality |
| NOP | No-operation functionality |
| Post | Post-exploitation operations |

The category alone does not establish whether a module is appropriate.

Its documentation and implementation must also be reviewed.

### 5.3 Selection Criteria

Before selecting a module, evaluate:

- Does its description match the objective?
- Does it support the relevant platform?
- Are its required options understood?
- Are there documented limitations?
- Is its expected impact acceptable?
- Is it appropriate for the approved testing environment?

---

## 6. Stage 4: Module Inspection

Module inspection is an important step before configuration or execution.

It helps users understand what a module does and what conditions it expects.

### 6.1 Inspecting Module Information

The `info` command displays information about the selected module.

Example:

```text
msf6 auxiliary(scanner/example/example_module) > info
```

Depending on the module, the information may include:

- Description.
- Author.
- References.
- Module options.
- Supported targets.
- Platform information.
- Relevant notes.

### 6.2 Reviewing Module Options

The following command displays the module's available options:

```text
show options
```

Reviewing options helps identify required configuration values and defaults.

### 6.3 Reviewing Advanced Options

Some modules provide additional configuration options.

These can be inspected using:

```text
show advanced
```

Advanced options may affect:

- Connection behavior.
- Timeouts.
- Output verbosity.
- Execution characteristics.
- Module-specific functionality.

Do not change an advanced option unless its purpose is understood.

### 6.4 Inspection Checklist

| Inspection Item | Question |
|---|---|
| Description | What does the module do? |
| References | Which documentation supports its purpose? |
| Platform | Which environments are supported? |
| Options | Which values are required? |
| Defaults | What behavior do default values produce? |
| Limitations | What conditions may prevent successful operation? |
| Impact | Could the module change system state? |

---

## 7. Stage 5: Configuration

Configuration prepares the selected module for its intended operation.

Module configuration is performed through MSFconsole commands and module-specific options.

### 7.1 Basic Configuration

The `set` command assigns a value to an option.

Example:

```text
set RHOSTS 192.0.2.10
```

The address shown is a documentation example from the TEST-NET-1 range, reserved for illustrative use.

### 7.2 Reviewing Configuration

After assigning values, inspect the configuration again:

```text
show options
```

This helps identify missing or incorrect values before execution.

### 7.3 Global and Module-Specific Options

Metasploit supports different configuration scopes.

| Scope | Description |
|---|---|
| Module-specific | Applies to the selected module |
| Global | Can be shared across applicable modules |

The `setg` command is used to configure global options.

Example:

```text
setg VERBOSE true
```

Global settings can influence later operations. Users should review them carefully to avoid unintended configuration carryover.

### 7.4 Configuration Review Principles

A reliable configuration review should verify:

- Target values are within the approved scope.
- Required options are populated.
- Optional settings are intentional.
- No unexpected global settings are active.
- The selected module is still the intended module.

---

## 8. Stage 6: Configuration Validation

Configuration validation checks whether the selected module has the information it needs.

Validation should happen before an operation is initiated.

### 8.1 Required Options

A module may require specific values before it can run.

For example, a network-related module may require a target address or service configuration.

If a required option is missing, the framework may report an error.

### 8.2 Data Validation

Configuration values may be checked for:

- Correct data types.
- Valid address formats.
- Valid port ranges.
- Required dependencies.
- Supported option values.

### 8.3 Validation Checklist

| Check | Expected Result |
|---|---|
| Module selection | Correct module is active |
| Required options | All required values are present |
| Target scope | Values match the approved scope |
| Option formats | Values use expected formats |
| Global settings | No unintended global configuration |
| Module documentation | Expected behavior is understood |

### 8.4 Validation Does Not Guarantee Success

A valid configuration does not guarantee successful execution.

The environment may still contain:

- Network connectivity problems.
- Service availability issues.
- Version incompatibilities.
- Access restrictions.
- Unexpected target behavior.

Validation reduces configuration errors but cannot eliminate environmental uncertainty.

---

## 9. Stage 7: Authorized Execution

Execution is the stage where the selected module performs its intended operation.

The `run` or `exploit` command is used depending on the module and its intended operation.

### 9.1 Module Execution

For applicable auxiliary modules, the command may be:

```text
run
```

Exploit modules commonly use:

```text
exploit
```

The appropriate command depends on the selected module.

### 9.2 Execution Monitoring

During execution, observe:

- Status messages.
- Error messages.
- Connection information.
- Module output.
- Completion indicators.
- Any unexpected behavior.

### 9.3 Execution Is Not a Single Outcome

A module execution may produce different results.

| Outcome | Meaning |
|---|---|
| Successful completion | The module completed its intended operation |
| No result | The operation completed without producing the expected finding |
| Configuration error | Required settings were missing or invalid |
| Connection failure | The module could not establish the required connection |
| Timeout | The operation exceeded its configured time limit |
| Unexpected behavior | The observed result differed from expectations |

### 9.4 Execution Safety

Before execution:

1. Confirm authorization.
2. Verify the approved target.
3. Review module documentation.
4. Understand the expected impact.
5. Confirm that the testing window is active.
6. Ensure that monitoring and recovery procedures are available.

---

## 10. Stage 8: Result Analysis

After execution, the output must be interpreted.

A result should not be treated as conclusive without understanding what the module actually verified.

### 10.1 Analyze the Output

Review:

- Whether the operation completed.
- Whether the expected response was observed.
- Whether errors occurred.
- Whether the module reported a finding.
- Whether the result is reproducible.
- Whether additional verification is required.

### 10.2 Positive and Negative Results

A positive result indicates that the module observed the condition it was designed to identify.

A negative result indicates that the expected condition was not observed.

However, a negative result does not always prove that a system is secure.

Possible explanations include:

- The service was unavailable.
- The target was outside the supported range.
- A network control blocked the request.
- The module could not identify the expected response.
- The target configuration differed from the module's assumptions.

### 10.3 Evidence Quality

Good assessment evidence should be:

- Relevant to the objective.
- Reproducible where possible.
- Clearly timestamped.
- Supported by observed output.
- Collected within the approved scope.

Avoid making claims that go beyond what the evidence demonstrates.

---

## 11. Stage 9: Session Creation and Management

Some Metasploit workflows may result in the creation of a session.

A session is an interactive communication context managed by the framework.

Not every module creates a session.

### 11.1 Session Creation

A session may be created when an applicable module establishes the required interaction.

The console may display a message indicating that a new session has opened.

### 11.2 Listing Sessions

The following command displays available sessions:

```text
sessions
```

### 11.3 Session Management

Session management can include:

- Listing sessions.
- Inspecting session details.
- Interacting with an authorized laboratory session.
- Returning to the main console.
- Closing sessions.

### 11.4 Session Lifecycle

```text
+----------------------+
|   Module Execution   |
+----------------------+
           |
           v
+----------------------+
| Session Establishment|
+----------------------+
           |
           v
+----------------------+
| Session Management   |
+----------------------+
           |
           v
+----------------------+
| Authorized Review    |
+----------------------+
           |
           v
+----------------------+
| Session Closure      |
+----------------------+
```

This is a conceptual lifecycle. Some module operations do not create sessions.

### 11.5 Session Safety

Sessions may provide access to sensitive environments.

Use them only within the approved scope, and close unnecessary sessions after the assessment.

---

## 12. Stage 10: Documentation and Cleanup

The final stage records what happened and returns the environment to an appropriate state.

### 12.1 Documentation

An execution record should include:

| Field | Description |
|---|---|
| Assessment ID | Identifier for the assessment |
| Date and time | Execution timestamp |
| Module | Selected module path |
| Objective | Reason for the operation |
| Target | Approved target identifier |
| Configuration | Relevant non-sensitive options |
| Result | Observed outcome |
| Evidence | Supporting output or references |
| Limitations | Conditions affecting confidence |
| Analyst notes | Additional observations |

Sensitive information should be protected and excluded from reports unless its inclusion is necessary and authorized.

### 12.2 Cleanup

Cleanup may include:

- Closing unnecessary sessions.
- Stopping temporary laboratory services.
- Removing temporary test files.
- Restoring modified lab configurations.
- Disconnecting unused services.
- Preserving relevant assessment evidence.

Cleanup requirements depend on the operation and environment.

### 12.3 Completion Criteria

An assessment activity should not be considered complete until:

- Its result has been reviewed.
- Relevant evidence has been recorded.
- Unnecessary sessions have been closed.
- Temporary changes have been addressed.
- The activity has been documented.

---

## 13. Common Execution Failures

Execution failures can occur at different stages of the workflow.

| Failure | Possible Cause | Recommended Investigation |
|---|---|---|
| Module not found | Incorrect module path | Review search results and module installation |
| Missing option | Required configuration not supplied | Inspect `show options` |
| Invalid option | Incorrect value format | Review module documentation |
| Connection refused | Service unavailable or connection rejected | Verify approved lab connectivity |
| Timeout | Network delay or service response issue | Review timeout and environment conditions |
| Unsupported target | Version or platform incompatibility | Inspect module target information |
| No expected result | Conditions not met or detection limitations | Review module behavior and evidence |
| Session not created | Operation did not establish an interactive session | Inspect output and module requirements |
| Database error | Database service or configuration issue | Check database status and configuration |

### 13.1 Troubleshooting by Workflow Stage

Instead of changing random settings, identify the stage where the failure occurred.

```text
Failure
   |
   v
Identify Workflow Stage
   |
   +--> Discovery
   |
   +--> Selection
   |
   +--> Inspection
   |
   +--> Configuration
   |
   +--> Validation
   |
   +--> Execution
   |
   +--> Result Analysis
   |
   v
Investigate Relevant Cause
   |
   v
Document Resolution
```

This approach makes troubleshooting more systematic.

---

## 14. Repeatability and Workflow Quality

A professional assessment workflow should be repeatable.

Repeatability means that another authorized analyst can understand the process and evaluate its results.

### 14.1 Good Workflow Practices

- Define objectives before selecting modules.
- Use documented module paths.
- Inspect modules before execution.
- Record relevant configuration.
- Validate target scope.
- Monitor execution.
- Preserve relevant evidence.
- Document limitations.
- Perform cleanup.

### 14.2 Avoid Unstructured Execution

Unstructured execution can lead to:

- Incorrect target selection.
- Unexpected configuration carryover.
- Incomplete evidence.
- Difficult troubleshooting.
- Poor reproducibility.
- Accidental activity outside scope.

A documented workflow reduces these risks.

---

## 15. Complete Workflow Summary

The following table summarizes the entire lifecycle.

| Stage | Main Activity | Main Question |
|---|---|---|
| 1. Planning | Define objective and scope | What is authorized? |
| 2. Discovery | Search for modules | What modules are available? |
| 3. Selection | Choose a candidate | Which module matches the objective? |
| 4. Inspection | Review documentation | What does the module do? |
| 5. Configuration | Set options | Is the module configured correctly? |
| 6. Validation | Check configuration | Are required conditions satisfied? |
| 7. Execution | Perform the approved operation | What happened during execution? |
| 8. Analysis | Evaluate output | What does the evidence demonstrate? |
| 9. Session Management | Review and close sessions | Is any interaction still active? |
| 10. Documentation | Record findings and cleanup | Is the activity complete and reproducible? |

---

## 16. Key Takeaways

- Metasploit execution is a structured workflow, not simply a command invocation.
- Assessment planning establishes the objective and authorization boundaries.
- Module discovery identifies potential candidates.
- Module selection should be based on documentation and compatibility.
- Inspection helps users understand module behavior before execution.
- Configuration and validation reduce avoidable errors.
- Successful command submission does not guarantee successful execution.
- Results must be interpreted according to what the module actually verifies.
- Only some workflows create sessions.
- Documentation and cleanup are essential parts of a complete assessment.
- Repeatable workflows improve reliability and accountability.

---

## 17. Knowledge Check

### Questions

**1. What should happen before selecting a Metasploit module?**

A. Close all sessions  
B. Define the assessment objective and scope  
C. Delete the database  
D. Execute a resource script  

**2. What is the purpose of module inspection?**

A. Automatically execute the module  
B. Understand its behavior, requirements, and limitations  
C. Disable module options  
D. Remove framework metadata  

**3. Which command displays the current module's options?**

A. `sessions`  
B. `version`  
C. `show options`  
D. `db_status`  

**4. Does valid module configuration guarantee successful execution?**

A. Yes  
B. No, environmental conditions can still cause failure  
C. Only for auxiliary modules  
D. Only when a database is connected  

**5. What does a negative module result necessarily prove?**

A. The target is completely secure  
B. The target has no vulnerabilities  
C. Only that the expected condition was not observed by that operation  
D. That the module is broken  

**6. Do all Metasploit modules create sessions?**

A. Yes  
B. No  
C. Only database modules  
D. Only encoder modules  

**7. Why is execution documentation important?**

A. It removes the need for module inspection  
B. It supports reproducibility, accountability, and result evaluation  
C. It automatically fixes configuration errors  
D. It prevents all network failures  

**8. What should be done with unnecessary sessions after an assessment activity?**

A. Leave them running indefinitely  
B. Close them according to the approved cleanup procedure  
C. Share them with unrelated users  
D. Disable the framework  

**9. What is the best troubleshooting approach?**

A. Change every option at once  
B. Reinstall Metasploit immediately  
C. Identify the workflow stage where the failure occurred  
D. Ignore the error message  

---

## 18. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | B |
| 3 | C |
| 4 | B |
| 5 | C |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | C |

---

## 19. References

- [Metasploit Documentation](https://docs.metasploit.com/)
- [Metasploit Framework GitHub Repository](https://github.com/rapid7/metasploit-framework)
- [Metasploit Framework Wiki](https://github.com/rapid7/metasploit-framework/wiki)
- [Rapid7 Metasploit Documentation](https://docs.rapid7.com/metasploit/)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
