
# 42. Module Options and Validation

> **Metasploit Master Academy — Framework / Module Development**

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain how Metasploit module options work.
- Distinguish required, optional, basic, and advanced options.
- Select appropriate option classes.
- Register options using `register_options` and `register_advanced_options`.
- Read configured values through the datastore.
- Understand how Metasploit validates option values.
- Design clear, predictable, and maintainable module configuration interfaces.

---

## 1. Introduction to Module Options

Metasploit modules often need configuration before they can perform their intended task.

Examples include:

- A text value used as a local label.
- A timeout value.
- A Boolean feature toggle.
- A file path.
- A choice selected from a predefined list.

Metasploit provides a structured option system for defining these inputs.

Each module has an **OptionContainer** that stores its registered options and a **datastore** that stores their configured values.

The two concepts have different responsibilities:

| Component | Responsibility |
|---|---|
| OptionContainer | Defines and organizes available options |
| Datastore | Stores configured option values |
| Option class | Defines the expected type and validation rules |
| Module validation | Checks configured values against registered requirements |

### 1.1 Configuration lifecycle

A simplified configuration lifecycle looks like this:

```text
Module Initialization
        |
        v
Register Options
        |
        v
Create / Populate Datastore
        |
        v
User Configures Values
        |
        v
Validate Options
        |
        v
Module Uses Validated Values
```

The option system separates configuration from implementation.

A module should not need to reinvent basic type validation for every string, integer, or Boolean input.

---

## 2. Required and Optional Options

Every option has a required or optional status.

### 2.1 Required options

A required option must contain a valid value before the module can pass its normal option validation.

Example:

```ruby
OptString.new(
  'LABEL',
  [true, 'A descriptive label']
)
```

The first Boolean value is `true`, meaning the option is required.

A required option should represent information that the module genuinely needs.

### 2.2 Optional options

An optional option does not need to be configured by the user.

Example:

```ruby
OptString.new(
  'COMMENT',
  [false, 'An optional comment']
)
```

An optional option may have a default value:

```ruby
OptInt.new(
  'TIMEOUT',
  [false, 'Local processing timeout in seconds', 30]
)
```

### 2.3 Required does not mean non-empty by itself

An option's required status and its type validation work together.

For example:

- `OptString` checks string input and required-value conditions.
- `OptInt` checks integer-compatible input.
- `OptBool` checks Boolean-compatible input.
- `OptEnum` restricts input to defined choices.

Do not assume that every non-empty value is valid simply because it exists.

---

## 3. Basic and Advanced Options

Metasploit separates commonly configured options from advanced configuration options.

### 3.1 Basic options

Register basic options using:

```ruby
register_options([...])
```

Example:

```ruby
register_options(
  [
    OptString.new(
      'LABEL',
      [true, 'A descriptive module label']
    ),
    OptBool.new(
      'DISPLAY_DETAILS',
      [false, 'Display additional local information', false]
    )
  ]
)
```

Basic options are intended for settings users commonly need to configure.

### 3.2 Advanced options

Register advanced options using:

```ruby
register_advanced_options([...])
```

Example:

```ruby
register_advanced_options(
  [
    OptInt.new(
      'ProcessingTimeout',
      [true, 'Maximum local processing time in seconds', 30]
    )
  ]
)
```

Advanced options are generally intended for less frequently changed or more specialized configuration.

### 3.3 Naming conventions

Metasploit documentation recommends different naming conventions:

| Option category | Typical naming |
|---|---|
| Basic options | `UPPERCASE` |
| Advanced options | `CamelCase` |
| Evasion options | `Prefixed::CamelCase` |

Use consistent names so that users can understand the configuration interface.

---

## 4. Common Option Classes

Metasploit provides different option classes for different kinds of input.

Choosing the correct class is important because each class has its own validation behavior.

### 4.1 OptString

Used for text values.

```ruby
OptString.new(
  'LABEL',
  [true, 'A descriptive label', 'Example']
)
```

Typical use cases:

- Labels
- Names
- Descriptions
- Text configuration

**Important:** `OptString` has special handling for values beginning with `file:`. It may attempt to read the referenced file. If the intention is to request a local file path, prefer `OptPath`.

### 4.2 OptBool

Used for Boolean values.

```ruby
OptBool.new(
  'DISPLAY_DETAILS',
  [false, 'Display additional details', false]
)
```

Boolean-compatible values can include representations such as:

- `true`
- `false`
- `yes`
- `no`
- `1`
- `0`

The option class handles the conversion and validation behavior.

### 4.3 OptInt

Used for integer values.

```ruby
OptInt.new(
  'RETRY_COUNT',
  [true, 'Number of local processing attempts', 3]
)
```

`OptInt` supports decimal and hexadecimal integer representations.

Do not use an integer option for values that are conceptually text.

### 4.4 OptEnum

Used when a value must belong to a predefined set.

```ruby
OptEnum.new(
  'OUTPUT_FORMAT',
  [true, 'Select an output format', 'text', %w[text json]]
)
```

In this example, accepted values are:

- `text`
- `json`

An arbitrary value outside the defined choices should not pass enum validation.

### 4.5 OptPort

Used for port-number values.

```ruby
OptPort.new(
  'LOCAL_PORT',
  [true, 'Local demonstration port', 8080]
)
```

The documented port range is 0–65535.

Use `OptPort` rather than a generic integer option when the value represents a port.

### 4.6 OptAddress

Used for an IP address or hostname.

```ruby
OptAddress.new(
  'ADDRESS',
  [true, 'Address value for configuration']
)
```

Use this class when the semantic meaning of the input is an address.

This lesson uses address options only to explain their validation type. It does not require connecting to any address.

### 4.7 OptAddressRange

Used for address ranges.

```ruby
OptAddressRange.new(
  'ADDRESS_RANGE',
  [true, 'Address range for configuration']
)
```

This option type is intended for range-based address input.

### 4.8 OptPath

Used for local filesystem paths.

```ruby
OptPath.new(
  'CONFIG_FILE',
  [false, 'Path to a local configuration file']
)
```

Use `OptPath` when the input represents a file path.

Remember that registering a path option does not automatically mean the file's contents are safe or appropriate to process. File access should be handled deliberately.

### 4.9 OptRegexp

Used for regular-expression values.

```ruby
OptRegexp.new(
  'NAME_PATTERN',
  [false, 'Pattern used for local text matching', '^Example']
)
```

Use this option when the input is intended to represent a regular expression.

### 4.10 Additional option types

The Framework also contains other specialized option classes.

Examples include:

- `OptRaw`
- `OptFloat`
- `OptAddressRange`

Check the current Framework API before selecting a less commonly used option type.

### 4.11 Option type reference

| Class | Purpose |
|---|---|
| `OptString` | Text |
| `OptRaw` | Raw text |
| `OptBool` | Boolean |
| `OptInt` | Integer |
| `OptFloat` | Floating-point number |
| `OptEnum` | Predefined choices |
| `OptPort` | Port number |
| `OptAddress` | IP address or hostname |
| `OptAddressRange` | Address range |
| `OptPath` | Local path |
| `OptRegexp` | Regular expression |

---

## 5. Registering Multiple Options

A module can register multiple options in one call.

Example:

```ruby
register_options(
  [
    OptString.new(
      'PROJECT_NAME',
      [true, 'Name of the local demonstration project']
    ),

    OptEnum.new(
      'OUTPUT_FORMAT',
      [true, 'Output format', 'text', %w[text json]]
    ),

    OptBool.new(
      'VERBOSE_OUTPUT',
      [false, 'Enable additional local output', false]
    ),

    OptInt.new(
      'RETRY_COUNT',
      [false, 'Number of local processing attempts', 3]
    )
  ]
)
```

This approach is easier to maintain than registering every option separately.

### 5.1 Why registration matters

Registration tells Metasploit:

1. Which options exist.
2. Which types they use.
3. Whether they are required.
4. Which defaults they have.
5. How their values should be validated.

### 5.2 Deregistering options

Metasploit also provides:

```ruby
deregister_options('OPTION1', 'OPTION2')
```

This removes named options from the module's option container and datastore.

Only deregister options when the module's design genuinely requires it.

---

## 6. Reading Values from the Datastore

Registered option definitions and configured values are not the same thing.

To read a configured value, modules commonly use:

```ruby
datastore['OPTION_NAME']
```

Example:

```ruby
project_name = datastore['PROJECT_NAME']
output_format = datastore['OUTPUT_FORMAT']
verbose_output = datastore['VERBOSE_OUTPUT']
retry_count = datastore['RETRY_COUNT']
```

### 6.1 Why use the datastore?

The datastore provides a consistent location for module configuration.

It allows the module to access values supplied through the Framework configuration interface.

### 6.2 Do not confuse definitions with values

Consider:

```ruby
OptString.new(
  'PROJECT_NAME',
  [true, 'Name of the project']
)
```

This defines an option.

By contrast:

```ruby
datastore['PROJECT_NAME']
```

Reads its configured value.

These are separate operations.

### 6.3 Defaults

An option can define a default value:

```ruby
OptInt.new(
  'RETRY_COUNT',
  [false, 'Number of attempts', 3]
)
```

The default helps establish predictable behavior when the user does not supply a different value.

Choose defaults carefully:

- Prefer conservative values.
- Avoid surprising behavior.
- Document non-obvious defaults.
- Do not use a default that implies permission or authorization.

---

## 7. Option Validation

Validation ensures that configured values satisfy the rules defined by their option classes.

Metasploit's module option system exposes:

```ruby
validate
```

The module-level `validate` method delegates validation to the option container using the module's datastore.

Conceptually:

```text
Module
  |
  v
validate
  |
  v
OptionContainer
  |
  v
Validate Datastore Values
  |
  v
Validation Result
```

### 7.1 What validation checks

Depending on the option type and its definition, validation can check:

- Whether a required value is present.
- Whether a value matches the expected type.
- Whether a value belongs to an allowed enum.
- Whether a port is within the supported range.
- Whether a string satisfies its configured constraints.
- Whether the value meets the option class's own validation rules.

### 7.2 Option-level validation

Option classes expose validation behavior through methods such as:

```ruby
valid?
```

For example, the `OptString` API documents a `valid?` method.

Conceptual example:

```ruby
option_valid = option.valid?(candidate_value)
```

This illustrates the idea of validating a value against an option definition. It is not a replacement for the module's normal validation lifecycle.

### 7.3 Module-level validation

The documented module method is:

```ruby
validate
```

Do not assume that a method named `validate_options` is a universal Metasploit module API method.

When developing a module, use the actual methods exposed by the Framework version you are targeting.

---

## 8. Validation Beyond the Option Type

An option class validates the kind of value it represents.

However, some modules need additional application-specific rules.

For example, a module may accept a string but require it to follow a particular naming convention.

A safe local configuration example:

```ruby
def valid_project_name?(value)
  return false unless value.is_a?(String)
  return false if value.strip.empty?

  value.match?(/\A[A-Za-z0-9_-]+\z/)
end
```

This method checks whether a local project name:

- Is a string.
- Is not empty.
- Contains only letters, numbers, underscores, or hyphens.

Usage:

```ruby
project_name = datastore['PROJECT_NAME']

unless valid_project_name?(project_name)
  print_error('PROJECT_NAME must contain only letters, numbers, _ or -')
  return
end
```

This is custom application-level validation, separate from the built-in option validation.

### 8.1 Validation layers

A useful mental model is:

| Layer | Responsibility |
|---|---|
| Option class | Validate basic type and option-specific rules |
| Module validation | Validate registered module options |
| Custom validation | Enforce application-specific constraints |
| Business logic | Ensure the value makes sense for the module's purpose |

Do not duplicate built-in checks unnecessarily.

---

## 9. Error Reporting

Good validation should explain what the user needs to correct.

Poor error:

```text
Invalid input.
```

Better error:

```text
PROJECT_NAME must contain only letters, numbers, underscores, or hyphens.
```

A useful validation message should answer:

1. Which option is invalid?
2. What is wrong with its value?
3. What kind of value is expected?
4. How can the user correct it?

### 9.1 Avoid exposing sensitive values

Error messages should not print passwords, tokens, private keys, or other secrets.

Prefer:

```text
CONFIGURATION_TOKEN is invalid or missing.
```

Avoid printing the actual configured token.

### 9.2 Fail clearly

A module should not silently continue when required configuration is invalid.

Clear errors make debugging easier and reduce unexpected behavior.

---

## 10. Advanced Option Registration

Advanced options are registered separately:

```ruby
register_advanced_options(
  [
    OptInt.new(
      'ProcessingTimeout',
      [true, 'Maximum local processing time in seconds', 30]
    ),

    OptBool.new(
      'DetailedDiagnostics',
      [true, 'Enable detailed local diagnostics', false]
    )
  ]
)
```

Advanced options are useful when a setting:

- Is not commonly changed.
- Is intended for experienced users.
- Controls specialized behavior.
- Would unnecessarily clutter the basic option list.

Do not classify an option as advanced simply because it is difficult to implement.

The classification should reflect how users are expected to interact with the setting.

---

## 11. Option Aliases and Compatibility

Metasploit option definitions support aliases.

Aliases can help preserve compatibility when an option is renamed.

Conceptual example:

```ruby
OptString.new(
  'PROJECT_NAME',
  [true, 'Name of the local project'],
  aliases: %w[OLD_PROJECT_NAME]
)
```

The alias allows the previous option name to remain recognized.

Use aliases when maintaining compatibility is important.

Do not add aliases without a reason: unnecessary aliases make configuration harder to understand.

---

## 12. Conditional Options

Some options are only relevant under certain conditions.

Metasploit supports option conditions.

For example, an option can be associated with a selected action or another option's value.

Conceptual structure:

```ruby
OptString.new(
  'OUTPUT_PATH',
  [false, 'Local output path'],
  conditions: ['OUTPUT_FORMAT', '==', 'json']
)
```

This illustrates the relationship between a configuration choice and an option's visibility or activity.

The supported condition syntax includes:

- `==`
- `!=`
- `in`
- `nin`

Conditions can refer to `ACTION`, `TARGET`, or another datastore option.

Use conditional options when they make the interface clearer. Avoid hiding settings in ways that confuse users.

---

## 13. Changing Defaults

Sometimes an option is registered by a mixin or another shared component.

A module may need a different default.

Metasploit documentation describes two approaches:

1. Registering the option again with a changed default.
2. Using the `DefaultOptions` metadata key.

The documentation recommends `DefaultOptions` when appropriate because it preserves the option's existing description and other attributes.

Example metadata concept:

```ruby
'DefaultOptions' => {
  'VERBOSE' => false
}
```

Always verify the behavior against the Framework version and the option being customized.

---

## 14. Option Design Best Practices

A well-designed module configuration interface should be predictable and easy to understand.

### 14.1 Choose the correct type

Prefer:

- `OptInt` for integer values.
- `OptBool` for Boolean values.
- `OptEnum` for predefined choices.
- `OptPath` for local paths.
- `OptPort` for port numbers.

Avoid using `OptString` for every possible input.

### 14.2 Keep descriptions meaningful

Poor:

```ruby
OptInt.new('COUNT', [false, 'Number', 3])
```

Better:

```ruby
OptInt.new(
  'RETRY_COUNT',
  [false, 'Number of local processing attempts', 3]
)
```

### 14.3 Use conservative defaults

Defaults should be:

- Safe.
- Predictable.
- Documented.
- Appropriate for the module's purpose.

### 14.4 Avoid unnecessary required options

Do not require information that the module does not actually need.

Every required option adds configuration work for the user.

### 14.5 Validate custom constraints

If a value has application-specific rules, implement a separate validation method.

### 14.6 Keep secrets private

Do not expose sensitive values through:

- Debug output.
- Error messages.
- Logs.
- Screenshots.
- Example configuration files.

### 14.7 Test invalid input

A module should be tested with:

- Missing required values.
- Empty strings.
- Incorrect types.
- Out-of-range numbers.
- Unsupported enum values.
- Invalid custom formats.

---

## 15. Safe Practical Example

The following example demonstrates option registration and local configuration validation.

It does not connect to a remote system, execute an exploit, generate a payload, or perform an offensive operation.

```ruby
class LocalConfigurationExample
  def initialize
    @options = {
      'PROJECT_NAME' => nil,
      'OUTPUT_FORMAT' => 'text',
      'RETRY_COUNT' => 3,
      'VERBOSE_OUTPUT' => false
    }
  end

  def configure(project_name:, output_format:, retry_count:, verbose:)
    @options['PROJECT_NAME'] = project_name
    @options['OUTPUT_FORMAT'] = output_format
    @options['RETRY_COUNT'] = retry_count
    @options['VERBOSE_OUTPUT'] = verbose
  end

  def validate_configuration
    name = @options['PROJECT_NAME']
    format = @options['OUTPUT_FORMAT']
    count = @options['RETRY_COUNT']
    verbose = @options['VERBOSE_OUTPUT']

    unless name.is_a?(String) && name.match?(/\A[A-Za-z0-9_-]+\z/)
      return [false, 'Invalid project name']
    end

    unless %w[text json].include?(format)
      return [false, 'Unsupported output format']
    end

    unless count.is_a?(Integer) && count.between?(1, 10)
      return [false, 'Retry count must be between 1 and 10']
    end

    unless [true, false].include?(verbose)
      return [false, 'Verbose output must be Boolean']
    end

    [true, 'Configuration is valid']
  end
end

config = LocalConfigurationExample.new

config.configure(
  project_name: 'Academy_Project',
  output_format: 'json',
  retry_count: 3,
  verbose: false
)

valid, message = config.validate_configuration

puts message
```

### What this example demonstrates

- Separating configuration from processing.
- Defining defaults.
- Checking value types.
- Restricting allowed values.
- Applying a numeric range.
- Returning clear validation results.

This is a standalone Ruby teaching example, not a complete Metasploit module.

---

## 16. Troubleshooting

| Problem | Possible cause | Recommended approach |
|---|---|---|
| Required option is missing | No value was configured | Review the option definition and configuration |
| Integer option rejects input | Value is not integer-compatible | Check the supplied format |
| Enum option rejects input | Value is not in the allowed list | Review the enum choices |
| Port value is rejected | Value is outside the supported range | Check the port number |
| File path is not accepted | Incorrect path or option type | Review `OptPath` usage |
| Custom validation fails | Application-specific rule was not satisfied | Inspect the validation condition |
| Default is unexpected | Another component may register or override it | Inspect metadata and mixins |
| Alias does not work as expected | Alias definition or compatibility behavior differs | Review the current option API |

---

## 17. Practical Exercises

### Exercise 1 — Identify Option Types

Choose the appropriate option class for each value:

| Requirement | Your answer |
|---|---|
| A local project name | ? |
| A retry count | ? |
| A true/false setting | ? |
| A choice between `text` and `json` | ? |
| A local configuration file path | ? |
| A port number | ? |

### Exercise 2 — Required vs Optional

Consider these settings:

- Project name.
- Optional description.
- Output format.
- Additional diagnostic output.

Decide which should be required and which should be optional. Explain your decisions.

### Exercise 3 — Find the Validation Problem

Review:

```ruby
OptEnum.new(
  'OUTPUT_FORMAT',
  [true, 'Output format', 'xml', %w[text json]]
)
```

Questions:

1. What is the problem?
2. Why might the default be rejected?
3. How would you correct it?

### Exercise 4 — Design an Option Set

Design a configuration interface for a local reporting utility.

It should include:

- A required project name.
- An optional report description.
- A format selection.
- A Boolean verbose setting.
- An integer processing limit.

Write the option registration code.

### Exercise 5 — Custom Validation

Write a Ruby method that accepts a project name only when:

- It is a string.
- It is not empty.
- It contains only letters, numbers, underscores, and hyphens.

Return `true` for valid input and `false` otherwise.

---

## 18. Knowledge Check

**1. What is the primary purpose of an OptionContainer?**

A. Store executable payloads  
B. Associate named options with their definitions  
C. Manage network connections  
D. Store module source code

**2. Which method registers basic module options?**

A. `register_options`  
B. `add_payload`  
C. `load_options`  
D. `configure_module`

**3. Which method registers advanced options?**

A. `register_basic_options`  
B. `register_advanced_options`  
C. `advanced_datastore`  
D. `set_advanced`

**4. Which option class is appropriate for a Boolean value?**

A. `OptString`  
B. `OptInt`  
C. `OptBool`  
D. `OptPath`

**5. Which option class restricts a value to predefined choices?**

A. `OptEnum`  
B. `OptRaw`  
C. `OptAddress`  
D. `OptFloat`

**6. Which option class is intended for local filesystem paths?**

A. `OptString`  
B. `OptPath`  
C. `OptPort`  
D. `OptInt`

**7. How does a module commonly read a configured option?**

A. `options.read()`  
B. `datastore['OPTION_NAME']`  
C. `module.config()`  
D. `get_option_value()`

**8. What does the module-level `validate` method do?**

A. Executes the module  
B. Validates registered options against the datastore  
C. Reloads the module  
D. Changes every option to optional

**9. What is the purpose of an option alias?**

A. Hide an option permanently  
B. Preserve compatibility with an earlier option name  
C. Disable validation  
D. Convert an integer into a string

**10. Why should custom validation sometimes be added?**

A. Built-in option types never validate values  
B. Application-specific rules may go beyond basic type validation  
C. It removes the need for option registration  
D. It automatically changes defaults

---

## 19. Answer Key

| Exercise / Question | Answer |
|---|---|
| Exercise 1 — Project name | `OptString` |
| Exercise 1 — Retry count | `OptInt` |
| Exercise 1 — Boolean setting | `OptBool` |
| Exercise 1 — Format selection | `OptEnum` |
| Exercise 1 — File path | `OptPath` |
| Exercise 1 — Port number | `OptPort` |
| Exercise 3 | The default is `xml`, but the allowed values are `text` and `json`. Use `text` or `json` as the default. |
| Q1 | B |
| Q2 | A |
| Q3 | B |
| Q4 | C |
| Q5 | A |
| Q6 | B |
| Q7 | B |
| Q8 | B |
| Q9 | B |
| Q10 | B |

---

## 20. Key Takeaways

- Module options define the configuration interface.
- The OptionContainer stores option definitions.
- The datastore stores configured values.
- Required and optional settings serve different purposes.
- Basic and advanced options are registered separately.
- Option classes provide type-specific validation.
- `validate` checks module options against the datastore.
- Custom validation handles application-specific requirements.
- Clear descriptions and errors improve usability.
- Conservative defaults and careful handling of sensitive values are essential.

---

## 21. References

1. [Metasploit Documentation — How to Use Datastore Options](https://docs.metasploit.com/docs/development/developing-modules/module-metadata/how-to-use-datastore-options.html)
2. [Metasploit API — Msf::Module::Options](https://docs.metasploit.com/api/Msf/Module/Options.html)
3. [Metasploit API — Msf::OptionContainer](https://docs.metasploit.com/api/Msf/OptionContainer.html)
4. [Metasploit API — Msf::Opt](https://docs.metasploit.com/api/Msf/Opt.html)
5. [Metasploit API — Msf::OptString](https://docs.metasploit.com/api/Msf/OptString.html)
6. [Metasploit API — Msf::OptInt](https://docs.metasploit.com/api/Msf/OptInt.html)
7. [Metasploit API — Msf::OptEnum](https://docs.metasploit.com/api/Msf/OptEnum.html)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
