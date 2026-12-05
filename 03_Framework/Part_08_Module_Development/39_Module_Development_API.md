
# 39. Metasploit Module Development API

## 1. Introduction

The Metasploit Framework API provides the interfaces and reusable functionality required to develop modules that integrate with the Framework.

A Metasploit module is more than a Ruby class. It interacts with Framework components responsible for:

- Module initialization.
- Configuration management.
- Datastore operations.
- Option registration.
- Input validation.
- Logging and output.
- Error handling.
- Module execution.
- Framework integration.

Understanding these interfaces is essential for developing maintainable and compatible modules.

This lesson focuses on the API features commonly encountered during auxiliary module development. The examples use harmless local data and do not perform external operations.

### Learning Objectives

By the end of this lesson, you should understand:

- What the Metasploit Module API provides.
- How module base classes expose Framework functionality.
- How initialization interacts with the API.
- How to register module options.
- How datastore values are accessed.
- How option types perform validation.
- How to distinguish basic and advanced options.
- How to use Framework output methods.
- How to handle module errors.
- How to organize API interactions.
- How to inspect existing Framework implementations.

---

## 2. What Is the Metasploit Module API?

An API, or Application Programming Interface, defines how software components interact.

The Metasploit Module API provides a standardized interface between custom modules and the Framework.

Instead of implementing every capability independently, developers can use existing Framework functionality.

### Conceptual Architecture

```text
             Custom Metasploit Module
                       |
                       v
               Module API Layer
                       |
        +--------------+--------------+
        |              |              |
        v              v              v
    Datastore       Options        Output
        |              |              |
        v              v              v
    Validation     Configuration   Logging
        |              |              |
        +--------------+--------------+
                       |
                       v
               Framework Core
```

### Main API Responsibilities

| Component | Responsibility |
|---|---|
| Module Base Class | Provides common module behavior |
| Datastore | Stores module configuration |
| Option Container | Manages registered options |
| Option Classes | Define input types and validation |
| Output Methods | Display status and information |
| Framework Interfaces | Provide access to Framework services |
| Module Mixins | Add reusable functionality |

The API is implemented across multiple Framework classes and modules. It is not a single standalone library.

---

## 3. Understanding the Module Base Class

The central module base class is:

```ruby
Msf::Module
```

It provides common functionality shared by different module types.

The Framework's module hierarchy builds upon this common foundation.

### Conceptual Inheritance

```text
                 Msf::Module
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
      Auxiliary     Exploit      Post
          |           |           |
          v           v           v
     Custom Class  Custom Class Custom Class
```

This is a simplified conceptual representation.

### Responsibilities of the Base Class

The module base class supports:

- Module metadata.
- Module initialization.
- Datastore management.
- Option containers.
- Default configuration.
- Module identity.
- Framework integration.

### Inspecting the Source

The main implementation can be examined in:

```text
lib/msf/core/module.rb
```

Useful repository location:

https://github.com/rapid7/metasploit-framework/blob/master/lib/msf/core/module.rb

### Why Study the Base Class?

When a developer encounters an unfamiliar method inside a module, understanding its parent class can help identify where that method originates.

A method may belong to:

1. Standard Ruby.
2. A Framework base class.
3. A module-specific mixin.
4. Another Framework component.

Knowing the distinction makes source-code analysis significantly easier.

---

## 4. Module Initialization and API Integration

Module initialization establishes the relationship between the custom module and the Framework.

### Typical Structure

```ruby
class MetasploitModule < Msf::Auxiliary

  def initialize(info = {})
    super(
      update_info(
        info,
        'Name' => 'Academy API Demonstration',
        'Description' => %q{
          A harmless module demonstrating
          Framework API integration.
        },
        'Author' => ['Academy Developer'],
        'License' => MSF_LICENSE
      )
    )

    register_options(
      [
        OptString.new(
          'LABEL',
          [true, 'A descriptive laboratory label', 'Training']
        )
      ]
    )
  end

  def run
    print_status("Label: #{datastore['LABEL']}")
  end

end
```

This example uses Framework interfaces and displays a locally configured value.

### Initialization Sequence

```text
          Module Instantiation
                  |
                  v
              initialize
                  |
                  v
             update_info
                  |
                  v
                super
                  |
                  v
          Framework Initialization
                  |
                  v
           Option Registration
                  |
                  v
          Datastore Configuration
                  |
                  v
            Module Available
```

The exact internal sequence includes additional Framework processing.

### Important Concepts

- `initialize` is a Ruby lifecycle method.
- `update_info` is Framework functionality.
- `super` calls the parent implementation.
- `register_options` registers configuration options.
- `datastore` provides access to module configuration.

---

## 5. The Datastore

The datastore is one of the most important interfaces in Metasploit module development.

It stores configurable values used by modules and other Framework components.

A datastore option can represent:

- A string.
- An integer.
- A Boolean value.
- A port.
- An address.
- A file path.
- An enumerated choice.
- Other supported configuration types.

### Reading a Datastore Value

```ruby
label = datastore['LABEL']

print_status("Current label: #{label}")
```

The datastore uses option names as keys.

### Accessing Options in MSFconsole

The following commands are useful when examining a module:

```text
show options
```

Displays basic module options.

```text
show advanced
```

Displays advanced options.

```text
show missing
```

Displays required options that have not been configured.

```text
set LABEL Training
```

Sets a module-level option.

### Global Options

Metasploit also supports global datastore settings.

```text
setg VERBOSE true
```

Global settings can be inherited by modules, subject to their configuration and option definitions.

### Module-Level vs Global Configuration

| Feature | Module-Level | Global |
|---|---|---|
| Scope | Active module | Shared Framework configuration |
| Console command | `set` | `setg` |
| Purpose | Configure one module | Reuse configuration across modules |
| Persistence | Depends on module lifecycle | Depends on Framework configuration |

### Important Development Rule

Inside a module, use the module's `datastore` interface to retrieve its configuration.

```ruby
current_label = datastore['LABEL']
```

Avoid assuming that `framework.datastore` contains every module-specific setting.

---

## 6. Registering Module Options

A module must register the configuration options it expects users to provide.

Metasploit provides:

```ruby
register_options
```

This method registers basic options.

### Example

```ruby
register_options(
  [
    OptString.new(
      'LABEL',
      [true, 'Laboratory label', 'Training']
    ),

    OptBool.new(
      'VERIFICATION',
      [false, 'Enable local validation', false]
    )
  ]
)
```

### Understanding the Option Definition

A common option definition follows this structure:

```ruby
OptSomething.new(
  'OPTION_NAME',
  [
    required,
    'Description',
    default_value
  ]
)
```

| Argument | Meaning |
|---|---|
| Option name | Identifies the configuration option |
| Required | Determines whether a value is required |
| Description | Explains the option |
| Default value | Provides an initial value |
| Additional arguments | May define accepted values or other behavior |

Exact constructor arguments depend on the option class.

### Required Option

```ruby
OptString.new(
  'LABEL',
  [true, 'Laboratory label']
)
```

The option is required.

### Optional Option

```ruby
OptString.new(
  'COMMENT',
  [false, 'Optional laboratory comment']
)
```

The option is optional.

### Option Defaults

```ruby
OptString.new(
  'LABEL',
  [true, 'Laboratory label', 'Training']
)
```

The default value is `Training`.

### Why Registration Matters

Option registration allows the Framework to:

- Display configuration options.
- Validate values.
- Identify missing required settings.
- Provide descriptions.
- Manage defaults.
- Expose configuration through MSFconsole.

---

## 7. Basic and Advanced Options

Metasploit distinguishes between basic and advanced configuration options.

### Basic Options

Basic options are registered using:

```ruby
register_options
```

They are generally the options users are expected to understand and configure directly.

Example:

```ruby
register_options(
  [
    OptString.new(
      'LABEL',
      [true, 'Laboratory label', 'Training']
    )
  ]
)
```

### Advanced Options

Advanced options are registered using:

```ruby
register_advanced_options
```

Example:

```ruby
register_advanced_options(
  [
    OptInt.new(
      'TIMEOUT',
      [false, 'Local processing timeout in seconds', 30]
    )
  ]
)
```

### Comparison

| Feature | Basic Options | Advanced Options |
|---|---|---|
| Registration | `register_options` | `register_advanced_options` |
| Visibility | `show options` | `show advanced` |
| Purpose | Common configuration | Additional configuration |
| Typical audience | Most users | Users needing finer control |

### Naming Conventions

Metasploit commonly follows these conventions:

| Option Category | Naming Style | Example |
|---|---|---|
| Basic | Uppercase | `TARGETURI` |
| Advanced | CamelCase | `ConnectTimeout` |
| Namespaced advanced | Prefixed CamelCase | `TCP::ReadTimeout` |

Follow the conventions of the relevant Framework component.

---

## 8. Common Option Types

Metasploit provides specialized option classes.

Choosing the correct type improves validation and makes module configuration more reliable.

### Option Type Reference

| Option Class | Purpose |
|---|---|
| `OptString` | String input |
| `OptBool` | Boolean input |
| `OptInt` | Integer input |
| `OptPort` | Port number |
| `OptPath` | Local filesystem path |
| `OptAddress` | IP address |
| `OptAddressLocal` | Local IP address |
| `OptAddressRange` | Address range |
| `OptEnum` | One value from a predefined set |
| `OptRegexp` | Regular expression |
| `OptRaw` | Raw string-style input |

Availability and details should be checked against the installed Framework version.

### 8.1 OptString

Used for text values.

```ruby
OptString.new(
  'LABEL',
  [true, 'Laboratory label', 'Training']
)
```

### 8.2 OptBool

Used for true/false configuration.

```ruby
OptBool.new(
  'VERBOSE',
  [false, 'Enable detailed output', false]
)
```

### 8.3 OptInt

Used for integer values.

```ruby
OptInt.new(
  'COUNT',
  [true, 'Number of local records', 5]
)
```

### 8.4 OptPort

Used for port-number configuration.

```ruby
OptPort.new(
  'PORT',
  [true, 'Example port value', 443]
)
```

### 8.5 OptPath

Used for local filesystem paths.

```ruby
OptPath.new(
  'REPORT',
  [false, 'Path to a local report file']
)
```

### 8.6 OptEnum

Restricts input to predefined choices.

```ruby
OptEnum.new(
  'MODE',
  [
    true,
    'Select a demonstration mode',
    'basic',
    ['basic', 'detailed']
  ]
)
```

### Why OptEnum Is Useful

Without an enumerated option, users might enter unsupported values.

An enum restricts the input to a known set of choices.

### 8.7 OptAddress

Used for IP address values.

```ruby
OptAddress.new(
  'LAB_ADDRESS',
  [true, 'Authorized laboratory address', '127.0.0.1']
)
```

The exact accepted address forms depend on the option class.

---

## 9. Reading and Using Datastore Values

Once an option is registered, the module can read it through `datastore`.

### Example

```ruby
class MetasploitModule < Msf::Auxiliary

  def initialize(info = {})
    super(
      update_info(
        info,
        'Name' => 'Datastore Demonstration',
        'Description' => 'Demonstrates local configuration access',
        'Author' => ['Academy Developer'],
        'License' => MSF_LICENSE
      )
    )

    register_options(
      [
        OptString.new(
          'LABEL',
          [true, 'Laboratory label', 'Training']
        ),

        OptInt.new(
          'COUNT',
          [true, 'Number of records', 3]
        )
      ]
    )
  end

  def run
    label = datastore['LABEL']
    count = datastore['COUNT']

    print_status("Label: #{label}")
    print_status("Count: #{count}")
  end

end
```

### Important Type Consideration

Datastore values are managed by the Framework's option and datastore system.

Do not assume every value will behave like an ordinary Ruby object of the type you expect.

Use the option class appropriate for the input and validate any additional application-specific constraints.

### Avoid Modifying Configuration During Execution

Prefer storing derived values separately.

For example:

```ruby
def run
  configured_count = datastore['COUNT']
  normalized_count = configured_count.to_i

  print_status("Configured count: #{normalized_count}")
end
```

Keep the original configuration unchanged unless there is a clear Framework-supported reason to update it.

---

## 10. Framework Output Methods

Metasploit provides output methods that standardize messages displayed by modules.

These methods are not ordinary Ruby `puts` calls.

They are supplied through Framework functionality.

### Common Output Methods

| Method | Purpose |
|---|---|
| `print_status` | General progress information |
| `print_good` | Successful result |
| `print_error` | Error message |
| `print_warning` | Warning |
| `print_line` | Plain output line |
| `vprint_status` | Verbose status message |
| `vprint_good` | Verbose success message |
| `vprint_error` | Verbose error message |

### Example

```ruby
def run
  print_status('Starting local review')
  print_good('Configuration loaded')
  print_warning('Optional setting is missing')
  print_error('Demonstration error message')
end
```

### Output Design Principles

Use the appropriate output method.

| Situation | Recommended Method |
|---|---|
| Normal progress | `print_status` |
| Successful validation | `print_good` |
| Unexpected failure | `print_error` |
| Non-critical concern | `print_warning` |
| Detailed progress | `vprint_status` |

### Good Output Practices

- Keep messages concise.
- Explain what happened.
- Avoid exposing secrets.
- Do not label an operation successful unless it actually succeeded.
- Provide enough context to diagnose failures.

---

## 11. Module Validation

Option classes provide input validation, but developers may need additional checks.

For example, an integer option may accept a value that is syntactically valid but outside the application's acceptable range.

### Example: Additional Validation

```ruby
def validate_count(value)
  return false unless value.is_a?(Integer)

  value >= 1 && value <= 100
end
```

### Using the Validation Method

```ruby
def run
  count = datastore['COUNT']

  unless validate_count(count)
    print_error('COUNT must be between 1 and 100')
    return
  end

  print_good('COUNT validation completed')
end
```

### Validation Layers

```text
        User Input
             |
             v
      Option Type Check
             |
             v
      Requiredness Check
             |
             v
     Application Validation
             |
             v
       Module Processing
```

### Validation Responsibilities

| Layer | Responsibility |
|---|---|
| Option class | Validate the input type and format |
| Requiredness | Determine whether a value is present |
| Application validation | Enforce module-specific constraints |
| Execution logic | Use only validated values |

### Important

Validation should occur before a value is used in a sensitive operation.

Do not rely solely on a default value or the fact that MSFconsole accepted an option.

---

## 12. Advanced Option Management

The Framework supports additional option-management methods.

### Register Advanced Options

```ruby
register_advanced_options(
  [
    OptBool.new(
      'DETAILED_OUTPUT',
      [false, 'Enable detailed local reporting', false]
    )
  ]
)
```

### Deregister Options

The Framework also provides:

```ruby
deregister_options('OPTION_NAME')
```

This removes a registered option from the module's option configuration.

### When Is Deregistration Useful?

It may be appropriate when:

- A module does not need an inherited option.
- A particular configuration is irrelevant.
- Module behavior requires a different option set.

Do not remove options without understanding whether a parent class or mixin depends on them.

### DefaultOptions Metadata

A module can also define default values through metadata.

Example:

```ruby
'DefaultOptions' => {
  'VERBOSE' => false
}
```

This is useful when changing the default value of an option already registered by another Framework component.

Prefer metadata-based defaults when preserving the original option definition is important.

---

## 13. Module Actions

Some modules support multiple actions.

Actions allow a module to expose different modes of operation through a common module interface.

### Conceptual Example

```ruby
class MetasploitModule < Msf::Auxiliary

  def initialize(info = {})
    super(
      update_info(
        info,
        'Name' => 'Action Demonstration',
        'Description' => 'Demonstrates module action concepts',
        'Author' => ['Academy Developer'],
        'License' => MSF_LICENSE
      )
    )

    register_actions(
      [
        ['SUMMARY', { 'Description' => 'Display a summary' }],
        ['DETAILS', { 'Description' => 'Display additional details' }]
      ],
      'SUMMARY'
    )
  end

  def run
    case action.name
    when 'SUMMARY'
      print_status('Summary action selected')
    when 'DETAILS'
      print_status('Details action selected')
    end
  end

end
```

This illustrates the action concept. Exact action registration interfaces and behavior should be verified against the module type and installed Framework version.

### Action-Related Console Commands

```text
show actions
```

Displays available actions when supported.

```text
set ACTION SUMMARY
```

Selects an action.

### Why Actions Are Useful

Actions can:

- Group related functionality.
- Avoid creating unnecessary separate modules.
- Provide selectable workflows.
- Make module behavior easier to organize.

---

## 14. Framework Error Handling

Metasploit modules should handle errors clearly and consistently.

Ruby exception handling is available, while the Framework also provides its own error and failure conventions.

### Basic Ruby Exception Handling

```ruby
begin
  value = Integer("invalid")
rescue ArgumentError => error
  print_error("Invalid input: #{error.message}")
end
```

### Returning After an Error

```ruby
def run
  label = datastore['LABEL']

  if label.nil? || label.empty?
    print_error('LABEL cannot be empty')
    return
  end

  print_good('Label validation completed')
end
```

### Framework Failure Concepts

Metasploit has module-related failure and error handling mechanisms.

These are more specific than ordinary Ruby exceptions.

When developing a real module:

- Review the relevant module base class.
- Follow the conventions used by similar modules.
- Use Framework-specific failure handling where appropriate.
- Avoid swallowing unexpected exceptions.
- Preserve diagnostic information.

### Error Handling Principles

| Principle | Explanation |
|---|---|
| Specific handling | Handle expected errors explicitly |
| Clear messages | Explain what failed |
| Safe termination | Stop when required conditions are not met |
| Diagnostic value | Preserve useful debugging information |
| No false success | Do not report success after failure |

---

## 15. Framework Access

A module can access its associated Framework instance through the Framework interface.

For example:

```ruby
framework
```

The base module implementation provides access to the Framework object.

### Conceptual Example

```ruby
def run
  if framework
    print_good('Framework object is available')
  else
    print_error('Framework object is unavailable')
  end
end
```

### Why Framework Access Matters

The Framework object provides access to broader application services.

Depending on context, these can include:

- Module management.
- Database services.
- Configuration.
- Framework-level state.
- Other Framework components.

### Development Recommendation

Avoid using broad Framework access when a narrower module interface is sufficient.

For example, use:

```ruby
datastore['LABEL']
```

for module configuration instead of attempting to retrieve it from unrelated global objects.

This makes modules easier to understand and test.

---

## 16. Working with Mixins and the API

Mixins provide additional interfaces to module classes.

They are frequently used to add functionality without duplicating code.

### Conceptual Example

```ruby
class MetasploitModule < Msf::Auxiliary

  include Msf::Auxiliary::Scanner

end
```

### What a Mixin Can Provide

A mixin may introduce:

- Additional methods.
- Option registration.
- Protocol-related helpers.
- Shared execution behavior.
- Configuration defaults.

### API Relationship

```text
            Custom Module
                  |
                  v
            Base Class
                  |
                  v
               Mixins
                  |
        +---------+---------+
        |         |         |
        v         v         v
     Options   Helpers   Protocol API
```

### Important

A mixin can affect the options and methods available to a module.

Before including one:

1. Inspect its source.
2. Understand its initialization behavior.
3. Identify the options it registers.
4. Review its method requirements.
5. Check whether it is appropriate for the module type.

---

## 17. Complete Harmless API Demonstration

The following example combines several API concepts.

It:

- Defines an auxiliary module.
- Registers configuration options.
- Reads datastore values.
- Performs local validation.
- Uses Framework output methods.
- Displays a summary.

It does not contact external systems.

### File

`api_demo.rb`

```ruby
class MetasploitModule < Msf::Auxiliary

  def initialize(info = {})
    super(
      update_info(
        info,
        'Name' => 'Academy API Demonstration',
        'Description' => %q{
          A harmless demonstration of Metasploit
          datastore, option registration,
          validation, and output APIs.
        },
        'Author' => ['Metasploit Master Academy'],
        'License' => MSF_LICENSE
      )
    )

    register_options(
      [
        OptString.new(
          'LABEL',
          [true, 'Laboratory label', 'Training']
        ),

        OptInt.new(
          'COUNT',
          [true, 'Number of demonstration records', 3]
        ),

        OptBool.new(
          'DETAILED',
          [false, 'Display detailed information', false]
        )
      ]
    )
  end

  def run
    label = datastore['LABEL']
    count = datastore['COUNT']
    detailed = datastore['DETAILED']

    if label.nil? || label.empty?
      print_error('LABEL cannot be empty')
      return
    end

    unless count.is_a?(Integer) && count.between?(1, 100)
      print_error('COUNT must be between 1 and 100')
      return
    end

    print_status("Laboratory: #{label}")
    print_good('Configuration validation completed')

    if detailed
      print_status("Record count: #{count}")
      print_status('Detailed output enabled')
    end

    print_good('API demonstration completed')
  end

end
```

### Structural Breakdown

| API Element | Purpose |
|---|---|
| `Msf::Auxiliary` | Base class |
| `initialize` | Module initialization |
| `update_info` | Metadata registration |
| `register_options` | Basic option registration |
| `OptString` | String input |
| `OptInt` | Integer input |
| `OptBool` | Boolean input |
| `datastore` | Configuration access |
| `print_status` | Progress output |
| `print_good` | Success output |
| `print_error` | Error output |

### Suggested Verification

After placing the file in an appropriate private module directory:

```text
reload_all
```

Search:

```text
search Academy API Demonstration
```

Inspect:

```text
info auxiliary/academy/api_demo
```

Review its options:

```text
show options
```

Inspect advanced options:

```text
show advanced
```

The logical module path assumes the file is saved as:

```text
~/.msf4/modules/auxiliary/academy/api_demo.rb
```

---

## 18. API Debugging and Source Inspection

Understanding an API requires knowing where its methods are implemented.

When an unfamiliar method appears in a module, follow its definition.

### Recommended Investigation Process

```text
          Find Method Call
                 |
                 v
         Identify Method Name
                 |
                 v
         Search Framework Source
                 |
                 v
        Locate Method Definition
                 |
                 v
        Inspect Parent Classes
                 |
                 v
          Inspect Mixins
                 |
                 v
         Understand Parameters
                 |
                 v
          Review Callers
```

### Useful Repository Locations

| Location | Purpose |
|---|---|
| `lib/msf/core/module.rb` | Common module implementation |
| `lib/msf/core/auxiliary.rb` | Auxiliary module functionality |
| `lib/msf/core/exploit.rb` | Exploit module functionality |
| `lib/msf/core/option_container.rb` | Option management |
| `lib/msf/core/opt_*.rb` | Option class implementations |
| `lib/msf/core/auxiliary/` | Auxiliary-related components |

Exact file organization can change between Framework versions.

### Example: Find an API Method

On a local Framework source checkout:

```bash
grep -R "def register_options" lib/msf/core
```

Search for datastore access:

```bash
grep -R "def datastore" lib/msf/core
```

Search for output methods:

```bash
grep -R "def print_status" lib/msf/core
```

These commands inspect source files locally. They do not execute modules.

### Source Inspection Best Practices

- Prefer official Framework source.
- Check the installed Framework version.
- Follow inherited method definitions.
- Inspect mixins before assuming method behavior.
- Read nearby tests when available.
- Do not rely on outdated code examples without verification.

---

## 19. Common API Development Mistakes

| Mistake | Consequence |
|---|---|
| Using an incorrect option class | Invalid or weak input validation |
| Forgetting option registration | Configuration is unavailable |
| Reading the wrong datastore | Unexpected configuration values |
| Ignoring required options | Module cannot operate correctly |
| Using unclear option names | Poor usability |
| Modifying datastore values during execution | Unexpected state changes |
| Using broad exception handling | Important errors may be hidden |
| Including unnecessary mixins | Unneeded complexity |
| Ignoring Framework inheritance | Incorrect API assumptions |
| Using outdated methods | Compatibility failures |

### Development Checklist

Before considering a module implementation complete:

- [ ] The correct parent class is used.
- [ ] Initialization follows the expected pattern.
- [ ] Metadata is meaningful.
- [ ] Options are registered correctly.
- [ ] Option types match their intended values.
- [ ] Requiredness is accurate.
- [ ] Datastore access is correct.
- [ ] Additional input validation is implemented.
- [ ] Output methods are appropriate.
- [ ] Errors are handled clearly.
- [ ] Mixins are justified.
- [ ] Compatibility is checked.
- [ ] Documentation is available.
- [ ] Tests cover important behavior.

---

## 20. Practical Exercises

Complete the exercises in an isolated local development environment.

### Exercise 1: Explore the Module API

Open:

```text
lib/msf/core/module.rb
```

Identify:

1. The module initialization method.
2. The datastore initialization.
3. The option container initialization.
4. The default option import process.
5. The Framework accessor.

Write a short explanation of each.

### Exercise 2: Explore Option Registration

Find the implementation of:

```ruby
register_options
```

Explain:

- What it registers.
- Which object manages options.
- How option definitions are represented.
- Why option types matter.

### Exercise 3: Compare Option Types

Create a comparison table for:

- `OptString`
- `OptBool`
- `OptInt`
- `OptPort`
- `OptPath`
- `OptEnum`
- `OptAddress`

For each, describe its intended input and an appropriate example.

### Exercise 4: Create a Configuration Module

Create a harmless auxiliary module with:

- `LABEL`
- `COUNT`
- `DETAILED`

Requirements:

1. Register all three options.
2. Use suitable option classes.
3. Read them from the datastore.
4. Validate the count.
5. Display the configuration.
6. Avoid network activity.

### Exercise 5: Test Requiredness

Create two versions of a configuration option:

- One required.
- One optional.

Observe how MSFconsole displays the options.

Use:

```text
show options
```

and:

```text
show missing
```

Document the differences.

### Exercise 6: Explore Advanced Options

Register an advanced option.

Then inspect:

```text
show advanced
```

Explain why some options belong in the advanced configuration section.

### Exercise 7: Inspect Output Methods

Find the definitions of:

- `print_status`
- `print_good`
- `print_error`
- `print_warning`

Explain how they contribute to consistent module output.

### Exercise 8: Source Code Investigation

Choose an existing harmless auxiliary module.

Identify:

- Its base class.
- Its mixins.
- Its option registration.
- Its datastore access.
- Its output methods.
- Its error handling.

Document how these components work together.

### Exercise 9: API Code Review

Review the complete example in Section 17.

Identify at least five API-related components and explain their responsibilities.

### Exercise 10: Mini Project

Create:

`academy_api_inventory.rb`

Requirements:

- Define an auxiliary module.
- Register three configuration options.
- Use at least three different option classes.
- Read all values through the datastore.
- Validate input.
- Display a local configuration summary.
- Include appropriate output messages.
- Document expected behavior.

Use synthetic local data only.

---

## 21. Knowledge Check

### Question 1

What is the primary purpose of the Metasploit Module API?

A. Provide interfaces between custom modules and the Framework  
B. Replace the Ruby language  
C. Install operating systems  
D. Manage external websites  

### Question 2

Which class provides common module functionality?

A. `Msf::Module`  
B. `Ruby::Module`  
C. `Msf::Console`  
D. `Msf::Database`  

### Question 3

What does the datastore manage?

A. Module configuration values  
B. Operating system processes  
C. Browser history  
D. Ruby source compilation  

### Question 4

Which method registers basic module options?

A. `register_options`  
B. `create_options`  
C. `load_options`  
D. `start_options`  

### Question 5

Which method registers advanced options?

A. `register_advanced_options`  
B. `register_hidden_options`  
C. `add_private_options`  
D. `create_advanced_options`  

### Question 6

Which option class represents Boolean input?

A. `OptBool`  
B. `OptString`  
C. `OptPath`  
D. `OptInt`  

### Question 7

Which option class is appropriate for a predefined set of choices?

A. `OptEnum`  
B. `OptRaw`  
C. `OptPath`  
D. `OptRegexp`  

### Question 8

How does a module retrieve its `LABEL` option?

A. `datastore['LABEL']`  
B. `framework['LABEL']`  
C. `module.get_label`  
D. `options.read_label`  

### Question 9

Which method displays a successful result?

A. `print_good`  
B. `print_status`  
C. `print_error`  
D. `print_warning`  

### Question 10

What is the purpose of `OptPath`?

A. Represent a local filesystem path  
B. Represent a Boolean value  
C. Represent a port number  
D. Represent a Ruby class  

### Question 11

Why is additional application-level validation sometimes necessary?

A. A syntactically valid value may still violate module-specific requirements  
B. Option classes never validate input  
C. Datastore values cannot be read  
D. Ruby does not support conditions  

### Question 12

Why should developers avoid modifying datastore options during module execution?

A. It can introduce unexpected configuration state changes  
B. It disables Ruby inheritance  
C. It removes module metadata  
D. It prevents Framework loading  

### Question 13

What does `framework` provide inside a module?

A. Access to the associated Framework instance  
B. Access to the Ruby compiler  
C. Automatic module documentation  
D. A replacement for the datastore  

### Question 14

What is the main purpose of a mixin?

A. Add reusable functionality to a class  
B. Replace all module metadata  
C. Remove option validation  
D. Disable inheritance  

---

## 22. Answer Key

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
| 11 | A |
| 12 | A |
| 13 | A |
| 14 | A |

---

## 23. Key Takeaways

- The Metasploit Module API connects custom modules to Framework functionality.
- `Msf::Module` provides common module behavior.
- Module base classes expose configuration and execution interfaces.
- The datastore stores module configuration.
- `register_options` registers basic options.
- `register_advanced_options` registers advanced options.
- Option classes provide input validation.
- `datastore` is the appropriate interface for reading module configuration.
- Framework output methods standardize module messages.
- Application-specific validation is still important.
- Mixins provide reusable functionality.
- Framework access should be limited to what a module actually needs.
- Source-code inspection is essential for understanding API behavior.
- Framework version compatibility must be considered.

---

## 24. References

- [Metasploit Documentation — Datastore Options](https://docs.metasploit.com/docs/development/developing-modules/module-metadata/how-to-use-datastore-options.html)
- [Metasploit Framework — Module Base Class](https://github.com/rapid7/metasploit-framework/blob/master/lib/msf/core/module.rb)
- [Metasploit Framework — Auxiliary Base Class](https://github.com/rapid7/metasploit-framework/blob/master/lib/msf/core/auxiliary.rb)
- [Metasploit Framework — Option Container](https://github.com/rapid7/metasploit-framework/blob/master/lib/msf/core/option_container.rb)
- [Metasploit Framework — Datastore Option Documentation](https://github.com/rapid7/metasploit-framework/wiki/How-to-use-datastore-options)
- [Metasploit Framework — Repository](https://github.com/rapid7/metasploit-framework)
- [Ruby Documentation](https://docs.ruby-lang.org/en/master/)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
