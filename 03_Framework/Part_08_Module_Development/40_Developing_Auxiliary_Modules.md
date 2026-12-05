
# 40. Developing Auxiliary Modules

## 1. Introduction

Auxiliary modules are one of the major module categories in the Metasploit Framework.

They provide functionality that does not follow the traditional exploit-and-payload model.

Depending on their purpose, auxiliary modules can support:

- Information gathering.
- Service identification.
- Security configuration assessment.
- Protocol analysis.
- Data collection.
- Administrative operations.
- Controlled laboratory testing.

Unlike exploit modules, auxiliary modules do not require an exploit target and payload configuration as their defining execution model.

They commonly inherit from:

```ruby
Msf::Auxiliary
```

This lesson introduces the architecture, development workflow, implementation patterns, and testing principles behind Auxiliary modules.

All practical code examples in this lesson are designed around local data and harmless operations.

### Learning Objectives

By the end of this lesson, you should be able to:

- Explain the purpose of Auxiliary modules.
- Identify the major Auxiliary categories.
- Understand the Auxiliary module lifecycle.
- Create a basic Auxiliary module.
- Organize module metadata and options.
- Understand the role of mixins.
- Distinguish `run` from `run_host`.
- Understand scanner architecture conceptually.
- Implement local validation and reporting.
- Test module structure and behavior.
- Follow development and documentation conventions.

---

## 2. What Is an Auxiliary Module?

An Auxiliary module performs a task that does not require the traditional exploit module workflow.

Its purpose depends on the functionality being implemented.

For example:

| Task | Possible Module Category |
|---|---|
| Collect service information | Gathering |
| Identify service configuration | Scanner |
| Analyze local data | Analyze |
| Provide a protocol test service | Server |
| Perform administrative operations | Admin |
| Test application behavior | Scanner or Gather |

Auxiliary modules can interact with remote services, local resources, databases, and other Framework components.

However, their category does not automatically make an operation safe. Every module must be evaluated according to its actual behavior.

### Auxiliary vs Exploit

| Feature | Auxiliary | Exploit |
|---|---|---|
| Primary purpose | Supporting security tasks | Exploiting vulnerabilities |
| Typical base class | `Msf::Auxiliary` | `Msf::Exploit` |
| Main entry point | `run` | Commonly `exploit` |
| Payload requirement | Not inherent | Depends on exploit type |
| Target configuration | Depends on module | Often central |
| Module rank | Not normally used | Used by exploit modules |

### Important Distinction

Auxiliary modules are not automatically harmless.

Some Auxiliary categories can perform disruptive actions, including denial-of-service testing.

Always inspect the module's implementation and understand its effects before running it.

---

## 3. Auxiliary Module Categories

Metasploit organizes Auxiliary modules into subdirectories based on their primary purpose.

Common categories include:

| Category | Purpose |
|---|---|
| `admin` | Administrative functionality |
| `analyze` | Data analysis |
| `client` | Client-side functionality |
| `dos` | Denial-of-service testing |
| `fuzzers` | Protocol and application fuzzing |
| `gather` | Information gathering |
| `scanner` | Scanning functionality |
| `server` | Server-side functionality |
| `sniffer` | Traffic capture and analysis |

The available categories and directory structure can evolve.

### Example Directory Structure

```text
modules/
└── auxiliary/
    ├── admin/
    ├── analyze/
    ├── client/
    ├── dos/
    ├── fuzzers/
    ├── gather/
    ├── scanner/
    ├── server/
    └── sniffer/
```

### Choosing a Category

A module's location should reflect its primary responsibility.

For example:

- A module that collects local configuration information may belong under `gather`.
- A module that analyzes a supplied file may belong under `analyze`.
- A module using a scanning architecture may belong under `scanner`.

Do not select a category only because its name sounds appropriate.

Inspect similar modules in the current Framework source tree.

---

## 4. Auxiliary Module Architecture

The simplest Auxiliary module is a Ruby class that inherits from `Msf::Auxiliary`.

### Basic Structure

```ruby
class MetasploitModule < Msf::Auxiliary

  def initialize(info = {})
    super(
      update_info(
        info,
        'Name' => 'Academy Auxiliary Demonstration',
        'Description' => %q{
          Demonstrates the structure of an Auxiliary module.
        },
        'Author' => ['Academy Developer'],
        'License' => MSF_LICENSE
      )
    )
  end

  def run
    print_status('Auxiliary module executed')
  end

end
```

### Main Components

| Component | Responsibility |
|---|---|
| `MetasploitModule` | Defines the module class |
| `Msf::Auxiliary` | Provides Auxiliary base functionality |
| `initialize` | Initializes the module |
| `update_info` | Updates module metadata |
| `super` | Invokes parent initialization |
| `run` | Implements the primary operation |

### Architecture Diagram

```text
             Metasploit Framework
                      |
                      v
               Msf::Auxiliary
                      |
                      v
              MetasploitModule
                      |
             +--------+--------+
             |        |        |
             v        v        v
         Metadata  Options   Mixins
             |        |        |
             +--------+--------+
                      |
                      v
                     run
                      |
                      v
               Module Results
```

---

## 5. Auxiliary Module Lifecycle

Understanding the lifecycle is important because the Framework manages more than the `run` method.

The Auxiliary base class provides lifecycle-related methods.

### Important Lifecycle Methods

| Method | Purpose |
|---|---|
| `initialize` | Creates and configures the module |
| `setup` | Performs preparation immediately before execution |
| `run` | Executes the module's primary logic |
| `cleanup` | Performs cleanup after execution |

The exact lifecycle behavior is controlled by Framework execution infrastructure.

### Simplified Lifecycle

```text
          Module Instantiation
                   |
                   v
              initialize
                   |
                   v
          Metadata and Options
                   |
                   v
             Module Loaded
                   |
                   v
                setup
                   |
                   v
                 run
                   |
                   v
               cleanup
                   |
                   v
             Execution Ends
```

### 5.1 initialize

The constructor initializes module metadata and configuration.

```ruby
def initialize(info = {})
  super(
    update_info(
      info,
      'Name' => 'Example Auxiliary Module',
      'Description' => 'A local demonstration module',
      'Author' => ['Academy Developer'],
      'License' => MSF_LICENSE
    )
  )
end
```

### 5.2 setup

The base Auxiliary class provides a `setup` method.

It is called before `run`.

A custom implementation can extend the behavior, but should preserve parent behavior when overriding it.

```ruby
def setup
  super

  print_status('Preparing local demonstration')
end
```

### 5.3 run

The main method of a conventional Auxiliary module is:

```ruby
def run
  print_status('Running local demonstration')
end
```

### 5.4 cleanup

The Auxiliary base class provides cleanup behavior, including closing sockets tracked by the module.

If overriding cleanup, preserve the parent implementation where appropriate.

```ruby
def cleanup
  print_status('Cleaning up demonstration resources')

  super
end
```

Do not override lifecycle methods unnecessarily.

---

## 6. Metadata and Documentation

Module metadata communicates what the module does and how it should be used.

A module should have clear and accurate metadata.

### Common Metadata Fields

| Field | Purpose |
|---|---|
| `Name` | Human-readable module name |
| `Description` | Explains functionality and limitations |
| `Author` | Identifies contributors |
| `License` | Specifies the module license |
| `References` | Links relevant technical references |
| `Notes` | Describes stability, side effects, and reliability |
| `DisclosureDate` | Relevant disclosure date when applicable |

Not every module needs every metadata field.

### Example

```ruby
update_info(
  info,
  'Name' => 'Academy Local Configuration Inspector',
  'Description' => %q{
    Demonstrates how an Auxiliary module can
    inspect supplied local configuration data.
    It performs no network communication.
  },
  'Author' => ['Academy Developer'],
  'License' => MSF_LICENSE,
  'Notes' => {
    'Stability' => [CRASH_SAFE],
    'SideEffects' => [],
    'Reliability' => []
  }
)
```

### Writing a Good Description

A useful description should explain:

1. What the module does.
2. What information it processes.
3. What requirements it has.
4. Whether it communicates with external systems.
5. What side effects may occur.
6. What users should know before execution.

Avoid vague descriptions such as:

```text
This module performs security testing.
```

Prefer precise descriptions that communicate the actual behavior.

---

## 7. Registering Auxiliary Options

Auxiliary modules use the same general option system introduced in Lesson 39.

### Example

```ruby
register_options(
  [
    OptString.new(
      'LABEL',
      [true, 'Laboratory label', 'Training']
    ),

    OptInt.new(
      'COUNT',
      [true, 'Number of local records', 5]
    )
  ]
)
```

### Reading Options

```ruby
def run
  label = datastore['LABEL']
  count = datastore['COUNT']

  print_status("Label: #{label}")
  print_status("Count: #{count}")
end
```

### Option Design Guidelines

- Use descriptive option names.
- Select appropriate option classes.
- Set requiredness correctly.
- Provide sensible defaults.
- Explain options in their descriptions.
- Avoid unnecessary configuration.
- Validate values before using them.

### Required vs Optional Options

| Option | Required | Example |
|---|---|---|
| `LABEL` | Yes | `Training` |
| `COMMENT` | No | `Local review` |
| `COUNT` | Yes | `5` |

An Auxiliary module should only require values that are genuinely necessary.

---

## 8. Understanding Auxiliary Mixins

Mixins are reusable components that add functionality to module classes.

Auxiliary modules frequently use mixins.

For example:

```ruby
include Msf::Auxiliary::Scanner
```

The scanner mixin provides an execution structure designed for multi-host scanning.

However, it is not required by every Auxiliary module.

### Why Use Mixins?

Mixins can provide:

- Shared functionality.
- Standardized execution patterns.
- Option registration.
- Protocol helpers.
- Reporting helpers.
- Reusable validation behavior.

### Conceptual Structure

```text
             Msf::Auxiliary
                    |
                    v
             Custom Module
                    |
          +---------+---------+
          |                   |
          v                   v
     Scanner Mixin       Reporting Mixin
          |                   |
          v                   v
     Host Handling       Result Reporting
```

### Development Rule

Only include a mixin when its functionality is actually needed.

Before adding a mixin:

1. Read its source.
2. Inspect its initialization behavior.
3. Identify the options it registers.
4. Understand its execution methods.
5. Check its dependencies.
6. Review similar modules.

---

## 9. The Scanner Mixin

The Scanner mixin is a common component in Auxiliary development.

Its source is located at:

```text
lib/msf/core/auxiliary/scanner.rb
```

It supports a host-oriented execution architecture.

### Typical Scanner Structure

```ruby
class MetasploitModule < Msf::Auxiliary

  include Msf::Auxiliary::Scanner

  def initialize(info = {})
    super(
      update_info(
        info,
        'Name' => 'Academy Scanner Structure Example',
        'Description' => 'Demonstrates scanner architecture',
        'Author' => ['Academy Developer'],
        'License' => MSF_LICENSE
      )
    )
  end

  def run_host(ip)
    print_status("Processing authorized lab host: #{ip}")
  end

end
```

This is a structural example only. It does not implement network communication.

### run vs run_host

| Method | Context |
|---|---|
| `run` | Conventional Auxiliary execution |
| `run_host` | Per-host callback used by the Scanner mixin |

When using the Scanner mixin, the developer normally implements `run_host(ip)` rather than writing the entire scanning loop manually.

### Scanner Configuration

The Scanner mixin provides common scanning configuration, including:

| Option | Purpose |
|---|---|
| `RHOSTS` | Target host specification |
| `THREADS` | Concurrent execution setting |
| `ShowProgress` | Progress reporting |
| `ShowProgressPercent` | Progress percentage reporting |

The exact available options depend on the Framework version and mixin implementation.

### Scanner Execution Concept

```text
             Scanner Module
                    |
                    v
              RHOSTS Input
                    |
                    v
              Host Selection
                    |
                    v
             Scanner Scheduler
                    |
           +--------+--------+
           |        |        |
           v        v        v
         Host A   Host B   Host C
           |        |        |
           v        v        v
        run_host run_host run_host
           |        |        |
           +--------+--------+
                    |
                    v
              Result Handling
```

### Important Safety Considerations

A scanner may process multiple systems concurrently.

For this reason:

- Only use explicitly authorized targets.
- Keep concurrency conservative.
- Understand the impact of each operation.
- Avoid scanning public or third-party infrastructure without permission.
- Use isolated laboratory environments for development.

---

## 10. Auxiliary Reporting

Auxiliary modules may produce information that should be recorded by the Framework.

Reporting functionality can be provided through Framework interfaces and mixins.

Examples of reportable information include:

- Service observations.
- Host information.
- Notes.
- Vulnerability findings.

### Conceptual Reporting Workflow

```text
          Auxiliary Module
                  |
                  v
          Information Collection
                  |
                  v
           Result Validation
                  |
                  v
          Reporting Interface
                  |
                  v
          Framework Database
```

### Reporting Methods

Framework reporting methods can include:

| Method | General Purpose |
|---|---|
| `report_service` | Record service information |
| `report_host` | Record host information |
| `report_note` | Store a note |
| `report_vuln` | Record a vulnerability finding |

Availability and required arguments depend on the Framework version and included components.

### Important Reporting Rule

Do not report an observation as a confirmed vulnerability unless the evidence supports that conclusion.

Distinguish clearly between:

- Observed information.
- Potential security concerns.
- Confirmed vulnerabilities.
- Unverified assumptions.

### Example Reporting Record

A local development report might contain:

```text
Observation:
  Type: Configuration review
  Source: Local test fixture
  Result: Missing security header
  Status: Needs manual verification
```

This illustrates reporting terminology without contacting an external service.

---

## 11. Implementing Local Data Analysis

Not every Auxiliary module needs a network connection.

Some modules can process supplied data.

A local-data Auxiliary module can demonstrate:

- File parsing.
- Configuration analysis.
- Input validation.
- Result classification.
- Console reporting.

### Example: Local Configuration Analyzer

```ruby
class MetasploitModule < Msf::Auxiliary

  def initialize(info = {})
    super(
      update_info(
        info,
        'Name' => 'Academy Local Configuration Analyzer',
        'Description' => %q{
          Demonstrates local configuration analysis
          using synthetic input data.
        },
        'Author' => ['Academy Developer'],
        'License' => MSF_LICENSE
      )
    )

    register_options(
      [
        OptString.new(
          'LABEL',
          [true, 'Analysis label', 'Training']
        ),

        OptBool.new(
          'DETAILED',
          [false, 'Display detailed results', false]
        )
      ]
    )
  end

  def run
    label = datastore['LABEL']
    detailed = datastore['DETAILED']

    if label.nil? || label.empty?
      print_error('LABEL cannot be empty')
      return
    end

    configuration = {
      'encryption' => true,
      'logging' => true,
      'backup' => false
    }

    print_status("Analysis: #{label}")

    configuration.each do |key, value|
      if detailed
        print_status("#{key}: #{value}")
      end
    end

    missing_settings = configuration.select do |_key, value|
      value == false
    end

    if missing_settings.empty?
      print_good('All demonstration settings are enabled')
    else
      print_warning(
        "Settings requiring review: #{missing_settings.keys.join(', ')}"
      )
    end
  end

end
```

### What This Example Demonstrates

| Feature | Implementation |
|---|---|
| Module inheritance | `Msf::Auxiliary` |
| Metadata | `update_info` |
| Configuration | `register_options` |
| Datastore | `datastore` |
| Input validation | Empty-label check |
| Local data | Ruby Hash |
| Iteration | `each` |
| Filtering | `select` |
| Reporting | `print_status`, `print_good`, `print_warning` |

### Why Local Data Is Useful

Local-data modules are valuable for learning because they allow developers to understand the Framework architecture without introducing network dependencies.

They are also easier to test repeatedly.

---

## 12. Auxiliary Module Error Handling

Auxiliary modules should communicate failures clearly.

The base class defines Auxiliary-specific failure behavior.

The source includes:

```ruby
Msf::Auxiliary::Failed
```

It also provides:

```ruby
fail_with
```

This method records a failure reason and raises an Auxiliary failure exception.

### Conceptual Failure Handling

```ruby
def run
  label = datastore['LABEL']

  if label.nil? || label.empty?
    fail_with(
      Msf::Module::Failure::BadConfig,
      'LABEL is required'
    )
  end

  print_good('Configuration is valid')
end
```

The failure reason must be appropriate to the situation.

### Common Failure Concepts

The Framework defines failure categories under:

```ruby
Msf::Module::Failure
```

Examples include:

- `BadConfig`
- `Unreachable`
- `NotVulnerable`
- `Unknown`

Consult the installed Framework source for the complete list and current meanings.

### When to Use fail_with

Use it when a module must terminate execution because of a meaningful failure condition.

For smaller local validation paths, an explicit error message followed by `return` may also be appropriate.

### Error Handling Comparison

| Approach | Use |
|---|---|
| `print_error` | Display an error |
| `return` | Stop the current method |
| `fail_with` | Report a Framework-recognized module failure |
| Ruby `raise` | Raise a Ruby exception when appropriate |

Avoid using exceptions as ordinary control flow.

---

## 13. Auxiliary Module Directory and File Naming

Module location determines its logical Framework path.

For example:

```text
modules/
└── auxiliary/
    └── academy/
        └── local_config_analyzer.rb
```

Its logical module path is:

```text
auxiliary/academy/local_config_analyzer
```

### Private Module Development Directory

For local development, a private module directory can be used:

```text
~/.msf4/modules/
```

Example:

```text
~/.msf4/modules/
└── auxiliary/
    └── academy/
        └── local_config_analyzer.rb
```

After adding a module, reload module definitions:

```text
reload_all
```

Then search for it:

```text
search type:auxiliary academy
```

Inspect its metadata:

```text
info auxiliary/academy/local_config_analyzer
```

### Naming Guidelines

Use:

- Lowercase file names.
- Underscores between words.
- Descriptive module names.
- A directory that reflects the module's purpose.

Avoid generic names such as:

```text
test.rb
module1.rb
example2.rb
```

Prefer:

```text
local_config_analyzer.rb
```

---

## 14. Testing an Auxiliary Module

Testing should verify both the module's structure and its behavior.

A module that loads successfully is not necessarily correct.

### Testing Layers

| Layer | What to Verify |
|---|---|
| Syntax | Ruby syntax is valid |
| Loading | Framework discovers the module |
| Metadata | Information is displayed correctly |
| Options | Options are registered correctly |
| Validation | Invalid values are handled |
| Execution | Expected behavior occurs |
| Reporting | Results are accurate |
| Cleanup | Resources are handled correctly |

### 14.1 Ruby Syntax Validation

Run:

```bash
ruby -c local_config_analyzer.rb
```

Expected output:

```text
Syntax OK
```

This checks Ruby syntax only. It does not verify Framework integration.

### 14.2 Module Discovery

Inside MSFconsole:

```text
reload_all
```

Then:

```text
search type:auxiliary academy
```

### 14.3 Metadata Inspection

```text
info auxiliary/academy/local_config_analyzer
```

Check:

- Name.
- Description.
- Author.
- References.
- Options.
- Module path.

### 14.4 Option Inspection

```text
use auxiliary/academy/local_config_analyzer
show options
```

### 14.5 Local Execution

For the synthetic local-data example:

```text
set LABEL Training
set DETAILED true
run
```

No target host is required for this particular example.

### 14.6 Negative Testing

Test invalid configuration:

```text
set LABEL ""
run
```

Verify that the module reports the missing value rather than continuing incorrectly.

### Testing Principle

Test expected behavior and failure behavior.

A module should not only work when all inputs are valid.

---

## 15. Debugging Auxiliary Modules

Debugging helps identify errors in module structure and execution.

### Common Problems

| Problem | Possible Cause |
|---|---|
| Module not found | Incorrect directory or module path |
| Syntax error | Invalid Ruby syntax |
| Missing option | Registration problem |
| Incorrect default | Option definition issue |
| Unexpected nil | Missing or incorrect configuration |
| Mixin method unavailable | Missing include or dependency |
| Unexpected execution flow | Incorrect method implementation |
| Cleanup problem | Resource lifecycle issue |

### Debugging Workflow

```text
         Module Does Not Behave Correctly
                       |
                       v
                Check Ruby Syntax
                       |
                       v
                Check File Location
                       |
                       v
                Reload Framework
                       |
                       v
                Inspect Metadata
                       |
                       v
                Inspect Options
                       |
                       v
                Review Execution
                       |
                       v
                Inspect Framework API
                       |
                       v
                 Retest Module
```

### Debugging Recommendations

- Read the complete exception message.
- Identify the method where the error occurred.
- Check the method's source definition.
- Verify the option's registered type.
- Inspect inherited methods.
- Review mixin dependencies.
- Reproduce the problem with minimal input.
- Test again after each change.

---

## 16. Module Development Best Practices

A good Auxiliary module should be understandable, predictable, and maintainable.

### Code Organization

Separate responsibilities into methods when necessary.

For example:

```ruby
def run
  validate_configuration
  analyze_configuration
  display_results
end
```

This makes the primary execution method easier to read.

### Input Validation

Validate:

- Required values.
- Supported formats.
- Numeric boundaries.
- File existence when applicable.
- Data structure assumptions.

### Resource Management

When a module uses resources:

- Track resources appropriately.
- Close resources after use.
- Preserve parent cleanup behavior.
- Handle exceptions during cleanup.
- Avoid unnecessary persistent state.

### Documentation

Document:

- Purpose.
- Requirements.
- Configuration options.
- Expected output.
- Limitations.
- Side effects.
- Testing instructions.

### Development Checklist

- [ ] Correct Auxiliary base class.
- [ ] Correct module directory.
- [ ] Descriptive module filename.
- [ ] Complete metadata.
- [ ] Appropriate option definitions.
- [ ] Requiredness is correct.
- [ ] Input validation is implemented.
- [ ] Mixins are necessary and understood.
- [ ] Execution logic is clear.
- [ ] Output is informative.
- [ ] Failures are handled appropriately.
- [ ] Cleanup behavior is correct.
- [ ] Ruby syntax is valid.
- [ ] Framework discovery is verified.
- [ ] Local tests pass.
- [ ] Documentation is complete.

---

## 17. Complete Mini Project: Local Configuration Inspector

This project combines the concepts covered in this lesson.

### Project Goal

Create a harmless Auxiliary module that evaluates a synthetic local configuration.

It will:

1. Accept a configuration label.
2. Accept a detailed-output setting.
3. Analyze local synthetic data.
4. Identify disabled settings.
5. Display a summary.
6. Report validation results.

It will not:

- Connect to remote hosts.
- Execute payloads.
- Modify system configuration.
- Access credentials.
- Perform unauthorized operations.

### Directory

```text
~/.msf4/modules/
└── auxiliary/
    └── academy/
        └── local_config_inspector.rb
```

### Source Code

```ruby
class MetasploitModule < Msf::Auxiliary

  def initialize(info = {})
    super(
      update_info(
        info,
        'Name' => 'Academy Local Configuration Inspector',
        'Description' => %q{
          Analyzes synthetic local configuration data
          and displays a security review summary.
          No network communication is performed.
        },
        'Author' => ['Metasploit Master Academy'],
        'License' => MSF_LICENSE,
        'Notes' => {
          'Stability' => [CRASH_SAFE],
          'SideEffects' => [],
          'Reliability' => []
        }
      )
    )

    register_options(
      [
        OptString.new(
          'LABEL',
          [true, 'Configuration review label', 'Training']
        ),

        OptBool.new(
          'DETAILED',
          [false, 'Display individual settings', false]
        )
      ]
    )
  end

  def run
    label = datastore['LABEL']
    detailed = datastore['DETAILED']

    validate_label(label)

    configuration = load_demo_configuration

    print_status("Starting review: #{label}")

    findings = analyze_configuration(configuration)

    display_configuration(configuration) if detailed

    display_findings(findings)

    print_good('Local configuration review completed')
  end

  private

  def validate_label(label)
    if label.nil? || label.strip.empty?
      fail_with(
        Msf::Module::Failure::BadConfig,
        'LABEL cannot be empty'
      )
    end
  end

  def load_demo_configuration
    {
      'encryption' => true,
      'logging' => true,
      'backup' => false,
      'access_review' => false
    }
  end

  def analyze_configuration(configuration)
    configuration.select do |_setting, enabled|
      enabled == false
    end
  end

  def display_configuration(configuration)
    print_status('Configuration details:')

    configuration.each do |setting, enabled|
      print_status("#{setting}: #{enabled}")
    end
  end

  def display_findings(findings)
    if findings.empty?
      print_good('No disabled demonstration settings found')
      return
    end

    print_warning('Settings requiring review:')

    findings.each_key do |setting|
      print_warning("- #{setting}")
    end
  end

end
```

### Code Breakdown

| Method | Responsibility |
|---|---|
| `initialize` | Module initialization |
| `run` | Main execution workflow |
| `validate_label` | Input validation |
| `load_demo_configuration` | Creates synthetic data |
| `analyze_configuration` | Identifies disabled settings |
| `display_configuration` | Displays detailed information |
| `display_findings` | Displays analysis results |

### Test Procedure

Check syntax:

```bash
ruby -c local_config_inspector.rb
```

Reload modules:

```text
reload_all
```

Search:

```text
search type:auxiliary academy
```

Load:

```text
use auxiliary/academy/local_config_inspector
```

Inspect options:

```text
show options
```

Run a basic review:

```text
run
```

Enable detailed output:

```text
set DETAILED true
run
```

Test invalid input:

```text
set LABEL ""
run
```

### Expected Learning Outcome

You should now understand how a complete Auxiliary module combines:

- Framework inheritance.
- Metadata.
- Option registration.
- Datastore access.
- Ruby methods.
- Input validation.
- Local analysis.
- Framework output.
- Error handling.

---

## 18. Practical Exercises

Complete these exercises in your local development environment.

### Exercise 1: Auxiliary Module Anatomy

Create a diagram showing:

- Base class.
- Initialization.
- Metadata.
- Options.
- Main execution method.
- Cleanup.

Explain how these components interact.

### Exercise 2: Category Classification

Classify the following hypothetical modules:

| Module Description | Expected Category |
|---|---|
| Local configuration analyzer | Analyze |
| Synthetic service information collector | Gather |
| Controlled protocol test server | Server |
| Authorized service identification tool | Scanner |
| Local packet capture analyzer | Sniffer |

Explain why you selected each category.

### Exercise 3: Basic Module

Create a module named:

```text
academy_basic.rb
```

Requirements:

- Inherit from `Msf::Auxiliary`.
- Define metadata.
- Implement `run`.
- Display three status messages.
- Perform no external operations.

### Exercise 4: Option Management

Add:

- `LABEL` using `OptString`.
- `COUNT` using `OptInt`.
- `DETAILED` using `OptBool`.

Read all three values from the datastore.

### Exercise 5: Input Validation

Implement a validation method that:

- Rejects empty labels.
- Accepts counts between 1 and 50.
- Rejects invalid values.
- Displays an appropriate error message.

### Exercise 6: Scanner Architecture

Study:

```text
lib/msf/core/auxiliary/scanner.rb
```

Answer:

1. What is the purpose of the Scanner mixin?
2. What is `run_host`?
3. How does the mixin manage host-oriented execution?
4. Which options does it register?
5. Why should concurrency be controlled?

Do not run scanning operations against external systems.

### Exercise 7: Lifecycle

Inspect the Auxiliary base class.

Explain:

- `initialize`
- `setup`
- `run`
- `cleanup`
- `abort_sockets`

Identify which methods are implemented by the base class.

### Exercise 8: Error Handling

Create a local demonstration module that handles:

- Empty input.
- Invalid numeric input.
- Unexpected local data.
- Successful validation.

Use appropriate output and failure mechanisms.

### Exercise 9: Reporting Design

Design a synthetic report containing:

- Observation.
- Evidence.
- Severity.
- Verification status.
- Recommended next step.

Distinguish an observation from a confirmed vulnerability.

### Exercise 10: Mini Project Extension

Extend the Local Configuration Inspector.

Add:

- A third configuration option.
- A summary count.
- A percentage calculation.
- A clearly documented output format.
- At least three negative test cases.

Keep all data synthetic.

---

## 19. Knowledge Check

### Question 1

Which base class is commonly used by Auxiliary modules?

A. `Msf::Auxiliary`  
B. `Msf::Payload`  
C. `Msf::Encoder`  
D. `Msf::Nop`

### Question 2

What is the conventional main execution method of an Auxiliary module?

A. `run`  
B. `exploit`  
C. `payload`  
D. `compile`

### Question 3

What does the Auxiliary Scanner mixin provide?

A. Host-oriented scanning architecture  
B. Automatic payload generation  
C. Ruby compilation  
D. Database installation

### Question 4

Which method is commonly implemented when using the Scanner mixin?

A. `run_host`  
B. `run_payload`  
C. `exploit_host`  
D. `scan_payload`

### Question 5

What is the purpose of module metadata?

A. Describe module identity and behavior  
B. Execute operating system commands  
C. Replace Ruby inheritance  
D. Create network interfaces

### Question 6

Which method is called before the Auxiliary module's `run` method?

A. `setup`  
B. `compile`  
C. `install`  
D. `destroy`

### Question 7

What is the purpose of `cleanup`?

A. Perform cleanup after module execution  
B. Register module metadata  
C. Generate payloads  
D. Install Framework dependencies

### Question 8

Which method is associated with Framework-recognized Auxiliary failure handling?

A. `fail_with`  
B. `puts`  
C. `initialize`  
D. `register_options`

### Question 9

Where are private modules commonly stored?

A. `~/.msf4/modules/`  
B. `/etc/modules/`  
C. `/var/log/modules/`  
D. `/tmp/framework/`

### Question 10

What does `reload_all` do?

A. Reloads Framework module definitions  
B. Deletes all modules  
C. Updates the operating system  
D. Clears the Ruby installation

### Question 11

Which statement about Auxiliary modules is correct?

A. Every Auxiliary module is harmless  
B. Auxiliary modules never use network communication  
C. Auxiliary modules can perform different supporting security tasks  
D. Auxiliary modules always require payloads

### Question 12

Why should developers inspect mixin source code?

A. To understand its methods, options, and dependencies  
B. To disable Framework inheritance  
C. To remove module metadata  
D. To avoid testing

### Question 13

What is the best way to validate a module's Ruby syntax?

A. `ruby -c module.rb`  
B. `git status`  
C. `msfvenom --help`  
D. `show options`

### Question 14

Why should module reporting distinguish observations from confirmed vulnerabilities?

A. To avoid overstating security findings  
B. To increase module execution speed  
C. To remove required options  
D. To disable error handling

---

## 20. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | A |
| 2 | A |
| 3 | A |
| 4 | A |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | A |
| 11 | C |
| 12 | A |
| 13 | A |
| 14 | A |

---

## 21. Key Takeaways

- Auxiliary modules perform supporting security tasks outside the traditional exploit workflow.
- Most Auxiliary modules inherit from `Msf::Auxiliary`.
- The conventional entry point is `run`.
- Scanner-based modules commonly implement `run_host`.
- Auxiliary modules have lifecycle methods such as `setup` and `cleanup`.
- Module metadata should describe behavior accurately.
- Options are registered through Framework option interfaces.
- Mixins provide reusable functionality.
- The Scanner mixin supports host-oriented execution.
- Reporting interfaces help preserve assessment findings.
- `fail_with` provides Framework-specific failure handling.
- Local-data modules are useful for learning and testing.
- Syntax validation alone does not prove Framework compatibility.
- Safe development requires understanding module side effects.

---

## 22. References

- [Metasploit Documentation — Writing an Auxiliary Module](https://docs.metasploit.com/docs/development/developing-modules/guides/how-to-get-started-with-writing-an-auxiliary-module.html)
- [Metasploit Framework — Auxiliary Base Class](https://github.com/rapid7/metasploit-framework/blob/master/lib/msf/core/auxiliary.rb)
- [Metasploit Framework — Auxiliary Scanner Mixin](https://github.com/rapid7/metasploit-framework/blob/master/lib/msf/core/auxiliary/scanner.rb)
- [Metasploit Framework — Auxiliary Modules](https://github.com/rapid7/metasploit-framework/tree/master/modules/auxiliary)
- [Metasploit Framework — Module Development Guidelines](https://github.com/rapid7/metasploit-framework/blob/master/AGENTS.md)
- [Metasploit Documentation — Using Metasploit](https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html)
- [Ruby Documentation](https://docs.ruby-lang.org/en/master/)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
