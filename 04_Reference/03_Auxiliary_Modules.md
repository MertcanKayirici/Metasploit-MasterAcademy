
# Auxiliary Modules

> A practical reference to Metasploit Auxiliary modules, their categories, options, architecture, and assessment workflows.

## Table of Contents

- [1. Introduction](#1-introduction)
- [2. What Are Auxiliary Modules?](#2-what-are-auxiliary-modules)
- [3. Auxiliary Module Categories](#3-auxiliary-module-categories)
- [4. Auxiliary Module Architecture](#4-auxiliary-module-architecture)
- [5. Important Auxiliary Components](#5-important-auxiliary-components)
- [6. Common Module Options](#6-common-module-options)
- [7. Discovering and Inspecting Modules](#7-discovering-and-inspecting-modules)
- [8. Understanding Module Actions](#8-understanding-module-actions)
- [9. Scanner Concepts](#9-scanner-concepts)
- [10. Output and Reporting](#10-output-and-reporting)
- [11. Safety and Operational Considerations](#11-safety-and-operational-considerations)
- [12. Common Mistakes](#12-common-mistakes)
- [13. Practical Assessment Workflow](#13-practical-assessment-workflow)
- [14. Quick Reference](#14-quick-reference)
- [15. Knowledge Check](#15-knowledge-check)
- [16. Related References](#16-related-references)
- [17. Official Resources](#17-official-resources)

---

## 1. Introduction

Auxiliary modules are one of the most frequently used module categories in Metasploit Framework.

They provide supporting functionality for security assessments without necessarily exploiting a vulnerability.

Their functionality includes:

- Service discovery.
- Information gathering.
- Protocol analysis.
- Vulnerability scanning.
- Security configuration assessment.
- Administrative operations.
- Server support.
- Protocol testing.

Auxiliary modules are useful throughout different stages of a security assessment.

**Important:** Auxiliary does not automatically mean harmless. Some modules can modify remote systems, interact with authentication services, or disrupt availability.

---

## 2. What Are Auxiliary Modules?

Auxiliary modules are Metasploit components that perform tasks outside the framework's conventional exploit-and-payload model.

They are based on:

```ruby
Msf::Auxiliary
```

Unlike exploit modules, auxiliary modules do not inherently attempt to leverage a vulnerability to execute a payload.

Their behavior depends on their implementation.

### Main characteristics

| Characteristic | Description |
|---|---|
| Module type | `auxiliary` |
| Base class | `Msf::Auxiliary` |
| Main method | Usually `run` |
| Payload requirement | Not inherently required |
| Session requirement | Depends on the module |
| Typical purpose | Assessment and supporting operations |
| Module location | `modules/auxiliary/` |

Auxiliary modules can use different Framework mixins to provide functionality such as scanning, protocol communication, reporting, and other operations.

---

## 3. Auxiliary Module Categories

Auxiliary modules are organized into subdirectories according to their general purpose.

The categorization is not perfectly uniform across the Framework. Some directories represent broad functionality, while others reflect historical organization or specialized implementations.

### 3.1 Admin

**Directory:** `modules/auxiliary/admin/`

Administrative modules interact with or manage services and systems.

Typical purposes:

- Reviewing administrative interfaces.
- Inspecting service configuration.
- Performing authorized management operations.
- Validating administrative functionality.

**Caution:** Some administrative operations modify the target system. Review the module documentation before use.

### 3.2 Analyze

**Directory:** `modules/auxiliary/analyze/`

Analysis-oriented modules process information or perform specialized analysis.

The category has historically included password-analysis functionality.

Typical considerations:

- Input data requirements.
- Processing time.
- Resource consumption.
- Sensitivity of analyzed data.

### 3.3 Client

**Directory:** `modules/auxiliary/client/`

Client-oriented modules implement functionality that interacts with remote services as a client.

The exact behavior depends on the individual module.

Review:

- Protocol requirements.
- Connection behavior.
- Expected service responses.
- Possible interactions with users or external systems.

### 3.4 DoS

**Directory:** `modules/auxiliary/dos/`

DoS stands for Denial of Service.

Modules in this category are associated with testing or producing service availability failures.

Potential effects include:

- Service slowdown.
- Application instability.
- Resource exhaustion.
- Service interruption.

**Safety note:** Do not run DoS modules against production systems or systems without explicit authorization. Availability testing should use isolated environments with controlled limits.

### 3.5 Fuzzers

**Directory:** `modules/auxiliary/fuzzers/`

Fuzzing modules test how software responds to unexpected, malformed, or unusual input.

Typical assessment objectives:

- Input validation testing.
- Protocol robustness testing.
- Error-handling analysis.
- Crash detection in isolated environments.

Fuzzing can consume significant resources or crash the tested application.

Use dedicated test environments and preserve relevant logs.

### 3.6 Gather

**Directory:** `modules/auxiliary/gather/`

Gather modules collect information from a target or service.

Possible assessment objectives:

- Service metadata collection.
- Configuration information review.
- Application information discovery.
- Protocol-related information collection.

Gathering can still involve sensitive information. Handle collected data according to the assessment scope and data-handling requirements.

### 3.7 Scanner

**Directory:** `modules/auxiliary/scanner/`

Scanner modules examine services or hosts for specific characteristics.

Common assessment areas:

- HTTP services.
- SMB services.
- SSH services.
- Database services.
- Network protocols.
- Known vulnerability indicators.

Scanner modules may use the Framework's scanner mixin to support multiple target hosts.

**Important:** A scan result is evidence for further investigation, not automatic proof that a vulnerability can be exploited.

### 3.8 Server

**Directory:** `modules/auxiliary/server/`

Server modules provide server-side functionality for supported protocols.

They can be used in controlled environments to support testing scenarios.

Before using a server module, review:

- Listening interfaces.
- Listening ports.
- Network exposure.
- Data exchanged.
- Cleanup requirements.

### 3.9 Sniffer

**Directory:** `modules/auxiliary/sniffer/`

Sniffer-related modules are associated with capturing or inspecting network traffic.

Relevant concepts include:

- Packet capture.
- Network interfaces.
- Protocol analysis.
- Traffic visibility.
- Capture permissions.

Packet captures can contain credentials, session identifiers, personal information, and other sensitive data.

Only capture traffic within an authorized environment.

### Category summary

| Category | Main Purpose | Main Concern |
|---|---|---|
| `admin` | Administrative operations | Unintended configuration changes |
| `analyze` | Data analysis | Sensitive input data |
| `client` | Client-side protocol interaction | External service interaction |
| `dos` | Availability testing | Service disruption |
| `fuzzers` | Input robustness testing | Crashes and resource usage |
| `gather` | Information collection | Sensitive information exposure |
| `scanner` | Service and vulnerability scanning | Scope and scan impact |
| `server` | Server-side testing support | Network exposure |
| `sniffer` | Traffic inspection | Data privacy |

Additional subdirectories may exist. Always inspect the current Framework tree rather than assuming this list is exhaustive.

---

## 4. Auxiliary Module Architecture

Auxiliary modules follow the Framework's module architecture.

A simplified conceptual structure:

```text
modules/
└── auxiliary/
    └── scanner/
        └── protocol/
            └── example_module.rb
```

An auxiliary module commonly contains:

| Component | Responsibility |
|---|---|
| Module metadata | Name, description, author, references |
| Options | User-configurable settings |
| Mixins | Reusable Framework functionality |
| Main method | Implements module behavior |
| Reporting | Stores or displays assessment results |

### Basic Ruby structure

The following is a simplified educational skeleton. It does not perform network operations.

```ruby
class MetasploitModule < Msf::Auxiliary

  def initialize(info = {})
    super(
      update_info(
        info,
        'Name' => 'Example Auxiliary Module',
        'Description' => 'An educational auxiliary module example.',
        'Author' => ['Academy'],
        'License' => MSF_LICENSE
      )
    )
  end

  def run
    print_status('Auxiliary module example started.')
    print_good('Educational execution completed.')
  end

end
```

### Important implementation concepts

- `Msf::Auxiliary` identifies the module's base class.
- `initialize` defines module metadata and configuration.
- `update_info` adds descriptive information.
- `run` is the common main execution method.
- `print_status` displays informational output.
- `print_good` displays successful status output.

The actual implementation may include options, mixins, actions, reporting, and error handling.

---

## 5. Important Auxiliary Components

### 5.1 Module metadata

Module metadata describes the module and helps users understand its behavior.

Common metadata fields include:

| Field | Purpose |
|---|---|
| `Name` | Human-readable module name |
| `Description` | Module functionality and limitations |
| `Author` | Module author information |
| `License` | License identifier |
| `References` | Related advisories and technical references |
| `Notes` | Stability, side effects, and reliability information |

### 5.2 Options

Auxiliary modules can register configurable options.

Options define the information required by a module.

Examples of option concepts:

- Target address.
- Target port.
- Protocol selection.
- Timeout.
- Thread count.
- Output behavior.

Not every auxiliary module uses the same options.

### 5.3 Mixins

Mixins provide reusable functionality to modules.

For example:

```ruby
include Msf::Auxiliary::Scanner
```

This includes scanner-related functionality.

Other mixins may support protocol communication, reporting, or other Framework features.

### 5.4 Error handling

Well-designed auxiliary modules should handle unexpected conditions appropriately.

Examples:

- Connection failures.
- Unsupported protocols.
- Invalid configuration.
- Unexpected responses.
- Timeout conditions.

A module should provide understandable output instead of exposing unnecessary internal errors.

---

## 6. Common Module Options

Options vary by module. The following table describes common option names found in relevant auxiliary modules.

| Option | General Meaning |
|---|---|
| `RHOST` | A remote target host |
| `RHOSTS` | One or more remote target hosts |
| `RPORT` | Remote service port |
| `THREADS` | Number of concurrent scanner workers |
| `TIMEOUT` | Time limit for an operation |
| `SSL` | Whether SSL/TLS is used |
| `TARGETURI` | Base path for an HTTP application |
| `VHOST` | HTTP virtual host value |
| `Proxies` | Configured proxy chain |

These options are not universal.

### Inspecting options

```text
show options
```

Displays the current module's regular options.

```text
show advanced
```

Displays advanced configuration options.

```text
show missing
```

Helps identify required options that have not been configured.

```text
info
```

Displays module documentation and metadata.

### Option interpretation

When reviewing an option, identify:

1. Its purpose.
2. Whether it is required.
3. Its default value.
4. Its accepted format.
5. Its effect on module behavior.

Never assume an option has the same meaning across every module.

---

## 7. Discovering and Inspecting Modules

MSFconsole provides several commands for discovering auxiliary modules.

### List all auxiliary modules

```text
show auxiliary
```

### Search auxiliary modules

```text
search type:auxiliary
```

### Search by functionality

```text
search type:auxiliary http
```

### Inspect a module

```text
info <module_path>
```

### Inspect detailed documentation

```text
info -d
```

When supported, detailed module documentation provides additional usage information and module-specific guidance.

### Example discovery path

```text
msfconsole
```

```text
search type:auxiliary http
```

```text
info auxiliary/scanner/http/title
```

These commands demonstrate discovery and documentation inspection. They do not execute the module.

---

## 8. Understanding Module Actions

Some auxiliary modules support multiple actions.

An action represents a selectable behavior provided by a module.

The available actions depend on the module implementation.

Useful inspection commands:

```text
show actions
```

Displays the available actions for the selected module when supported.

```text
show options
```

Displays its configurable options.

```text
info
```

Provides module documentation.

### Action vs. module

| Module | Action |
|---|---|
| A separate Framework component | A behavior within a module |
| Has its own module path | Selected within the module |
| Defines the overall functionality | Selects a supported operation |

A module can expose multiple actions without requiring a separate module file for each one.

---

## 9. Scanner Concepts

Scanner functionality is an important part of the Auxiliary category.

The Framework provides:

```ruby
Msf::Auxiliary::Scanner
```

This mixin supports scanner-oriented modules.

### Scanner concepts

| Concept | Explanation |
|---|---|
| Target collection | Hosts or services included in the assessment |
| Worker threads | Concurrent processing units |
| Per-host execution | Work performed for an individual target |
| Timeout | Maximum waiting period |
| Progress reporting | Information about assessment progress |

### Scanner implementation model

A scanner module commonly uses:

```ruby
include Msf::Auxiliary::Scanner
```

With this mixin, scanner modules commonly implement:

```ruby
def run_host(ip)
  # Per-host assessment logic
end
```

The Framework invokes the per-host method for the targets being processed.

### Important scanner options

| Option | Purpose |
|---|---|
| `RHOSTS` | Defines the target collection |
| `THREADS` | Controls concurrency |
| `ShowProgress` | Controls progress reporting |
| `ShowProgressPercent` | Controls progress percentage reporting |

The exact behavior and availability depend on the module and Framework version.

### Scanner considerations

Before conducting a scan:

- Confirm the authorized target scope.
- Review the expected request volume.
- Consider service capacity.
- Use conservative concurrency.
- Review timeout settings.
- Preserve relevant output.
- Avoid scanning unrelated systems.

---

## 10. Output and Reporting

Auxiliary modules may produce information in the console or store assessment data through Framework reporting functionality.

### Common output helpers

| Helper | Purpose |
|---|---|
| `print_status` | Informational status |
| `print_good` | Positive result |
| `print_warning` | Warning message |
| `print_error` | Error message |
| `print_line` | General output |

### Reporting concepts

Depending on the module and included reporting functionality, results may be stored as:

- Services.
- Hosts.
- Notes.
- Vulnerability records.
- Credentials or other sensitive assessment data.

Reporting support is module-dependent.

### Evidence management

A useful assessment record should include:

| Field | Description |
|---|---|
| Timestamp | When the result was obtained |
| Target | Authorized system or service |
| Module | Module used |
| Configuration | Relevant options |
| Result | Observed outcome |
| Evidence | Supporting output |
| Limitations | Known uncertainty or missing information |

Do not treat an informational result as confirmed vulnerability evidence without appropriate validation.

---

## 11. Safety and Operational Considerations

Auxiliary modules can have different levels of operational impact.

A module's category alone is not enough to determine whether it is safe.

### Review before use

| Question | Why It Matters |
|---|---|
| Is the target authorized? | Confirms assessment scope |
| Does the module modify data? | Prevents unintended changes |
| Can it affect availability? | Reduces service disruption |
| Does it process sensitive information? | Protects confidential data |
| Does it generate significant traffic? | Prevents excessive load |
| Does it interact with authentication? | Avoids account lockouts and unintended access |
| Is cleanup required? | Ensures the environment is restored |

### Recommended environments

Use:

- Isolated virtual machines.
- Dedicated test networks.
- Intentionally vulnerable lab applications.
- Systems owned by the tester.
- Explicitly authorized assessment environments.

### Documentation checklist

For every auxiliary assessment, record:

1. Assessment objective.
2. Authorized target scope.
3. Module path.
4. Module documentation reviewed.
5. Relevant configuration.
6. Expected impact.
7. Observed result.
8. Evidence and limitations.
9. Cleanup or restoration actions, if required.

---

## 12. Common Mistakes

| Mistake | Better Approach |
|---|---|
| Assuming every auxiliary module is passive | Review its implementation and documentation |
| Ignoring required options | Inspect `show options` |
| Confusing `RHOST` and `RHOSTS` | Check the module's option definitions |
| Assuming every module supports multiple hosts | Verify scanner functionality |
| Ignoring thread configuration | Review concurrency and service capacity |
| Treating scan output as proof of exploitation | Validate findings independently |
| Ignoring module actions | Inspect `show actions` |
| Using modules outside the approved scope | Confirm authorization first |
| Ignoring sensitive output | Protect and securely store assessment evidence |

---

## 13. Practical Assessment Workflow

The following workflow focuses on safe module discovery and documentation review.

### Step 1 — Start MSFconsole

```text
msfconsole
```

### Step 2 — Discover auxiliary modules

```text
show auxiliary
```

### Step 3 — Search by category and topic

```text
search type:auxiliary http
```

### Step 4 — Inspect the selected module

```text
info auxiliary/scanner/http/title
```

### Step 5 — Review its documentation

```text
info -d
```

### Step 6 — Inspect configuration

```text
use auxiliary/scanner/http/title
show options
show advanced
show actions
```

### Step 7 — Document the module

Record:

- Module purpose.
- Required options.
- Optional settings.
- Supported protocols.
- Expected behavior.
- Potential side effects.
- Assessment limitations.

This workflow ends with module inspection and documentation. Any subsequent execution must be separately authorized and performed within the approved test environment.

---

## 14. Quick Reference

| Command | Purpose |
|---|---|
| `show auxiliary` | List auxiliary modules |
| `search type:auxiliary` | Search auxiliary modules |
| `info <module>` | Inspect module information |
| `info -d` | Display detailed module documentation when supported |
| `show options` | Display module options |
| `show advanced` | Display advanced options |
| `show missing` | Identify missing required options |
| `show actions` | Display supported actions |
| `get <option>` | Display an option value |
| `set <option> <value>` | Configure an option |
| `unset <option>` | Clear an option |
| `back` | Leave the current module context |

---

## 15. Knowledge Check

### Question 1

Which Ruby class is the base class for auxiliary modules?

A. `Msf::Exploit`  
B. `Msf::Auxiliary`  
C. `Msf::Payload`  
D. `Msf::Post`

### Question 2

Which auxiliary subcategory is commonly associated with host and service scanning?

A. `scanner`  
B. `server`  
C. `admin`  
D. `sniffer`

### Question 3

What is the purpose of the `Msf::Auxiliary::Scanner` mixin?

A. Generate payloads  
B. Support scanner-oriented functionality  
C. Create Meterpreter sessions  
D. Encode executable files

### Question 4

Which method is commonly used for per-host execution in scanner modules?

A. `exploit`  
B. `initialize`  
C. `run_host`  
D. `payload`

### Question 5

Which command displays a module's configurable options?

A. `show options`  
B. `show sessions`  
C. `show jobs`  
D. `show encoders`

### Question 6

Which statement about auxiliary modules is correct?

A. They are always harmless.  
B. They always require a payload.  
C. They can perform administrative and information-gathering tasks.  
D. They always create a session.

### Answer Key

| Question | Answer |
|---|---|
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | C |
| 5 | A |
| 6 | C |

---

## 16. Related References

- [MSFconsole Commands](01_Msfconsole_Commands.md)
- [Module Categories](02_Module_Categories.md)
- [Exploit Modules](04_Exploit_Modules.md)
- [Payload Types](05_Payload_Types.md)
- [MSFconsole Options](08_Msfconsole_Options.md)
- [Common Troubleshooting](14_Common_Troubleshooting.md)

---

## 17. Official Resources

- [Metasploit Module Documentation](https://docs.metasploit.com/docs/modules.html)
- [Writing an Auxiliary Module](https://docs.metasploit.com/docs/development/developing-modules/guides/how-to-get-started-with-writing-an-auxiliary-module.html)
- [Running Metasploit Modules](https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html)
- [Module Documentation](https://docs.metasploit.com/docs/using-metasploit/basics/module-documentation.html)
- [Msf::Auxiliary API Documentation](https://docs.metasploit.com/api/Msf/Auxiliary.html)
- [Metasploit Framework Source Code](https://github.com/rapid7/metasploit-framework)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
