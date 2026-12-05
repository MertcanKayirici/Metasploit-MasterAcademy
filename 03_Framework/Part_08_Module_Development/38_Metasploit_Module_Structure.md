
# 38. Metasploit Module Structure

## 1. Introduction

Metasploit Framework is built around a modular architecture.

Each module provides a specific capability and follows conventions that allow the Framework to identify, load, configure, and execute it.

Most Metasploit modules are implemented as Ruby classes. They inherit from Framework base classes and define metadata, configuration options, and module-specific behavior.

Understanding module structure is essential before developing custom Metasploit modules.

This lesson examines the anatomy of a module without implementing exploitation functionality.

### Learning Objectives

By the end of this lesson, you should understand:

- How Metasploit organizes module files.
- How module directory structures work.
- What the `MetasploitModule` class represents.
- How inheritance connects modules to the Framework.
- What the `initialize` method does.
- How `update_info` defines metadata.
- What module metadata fields represent.
- How mixins extend module functionality.
- How the Framework identifies module paths.
- How private modules are organized.

---

## 2. What Is a Metasploit Module?

A Metasploit module is an individual Framework component designed to perform a particular security-related task.

Examples include:

- Information gathering.
- Service inspection.
- Vulnerability verification.
- Exploitation.
- Post-exploitation administration.
- Payload handling.
- Encoding.

Each module follows a defined structure.

### Conceptual Module Architecture

```text
                 Metasploit Framework
                         |
                         v
                  Module Subsystem
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      Auxiliary       Exploit         Post
          |              |              |
          v              v              v
      Ruby Class      Ruby Class     Ruby Class
          |              |              |
          +--------------+--------------+
                         |
                         v
                   Module Metadata
                         |
                         v
                  Framework Loading
                         |
                         v
                  Module Discovery
```

A module is not simply a Ruby script.

It is a Ruby component that follows Framework-specific conventions.

---

## 3. Module Directory Structure

Metasploit organizes modules into directories according to their types.

The main module directories are located inside the Framework's `modules/` directory.

### Main Directory Structure

```text
modules/
|
+-- auxiliary/
|
+-- exploits/
|
+-- payloads/
|
+-- encoders/
|
+-- nops/
|
+-- post/
|
+-- evasion/
```

Each directory contains modules belonging to a particular category.

### Module Type and Directory Mapping

| Module Type | Directory | Purpose |
|---|---|---|
| Auxiliary | `auxiliary/` | Supporting security operations |
| Exploit | `exploits/` | Exploitation functionality |
| Payload | `payloads/` | Payload implementations |
| Encoder | `encoders/` | Payload encoding |
| NOP | `nops/` | No-operation generation |
| Post | `post/` | Post-session operations |
| Evasion | `evasion/` | Evasion-related functionality |

The directory name is part of the module's organization and identification.

### Important Naming Difference

Most module directories use plural names:

```text
auxiliary/
exploits/
payloads/
encoders/
nops/
post/
evasion/
```

`auxiliary` and `post` are singular.

This distinction matters when organizing custom modules.

---

## 4. Module Categories and Subdirectories

Module directories are further organized into categories.

For example:

```text
modules/
|
+-- auxiliary/
|   |
|   +-- scanner/
|   |   |
|   |   +-- http/
|   |   +-- smb/
|   |   +-- ftp/
|   |
|   +-- admin/
|   |
|   +-- gather/
|
+-- exploits/
|   |
|   +-- windows/
|   |
|   +-- linux/
|   |
|   +-- multi/
|
+-- post/
    |
    +-- linux/
    |
    +-- windows/
    |
    +-- multi/
```

These categories help developers organize modules by purpose, platform, protocol, or functionality.

### Example Module Path

```text
modules/auxiliary/scanner/http/example.rb
```

Breakdown:

| Path Component | Meaning |
|---|---|
| `modules/` | Main module directory |
| `auxiliary/` | Module type |
| `scanner/` | Functional category |
| `http/` | Protocol category |
| `example.rb` | Ruby module file |

### Module Naming Convention

A module's filesystem path is reflected in its Framework module reference.

For example:

```text
auxiliary/scanner/http/example
```

This is the logical module path used for discovery and selection.

The `.rb` extension is omitted when referencing the module in MSFconsole.

---

## 5. The MetasploitModule Class

Most Metasploit module files define a class named:

```ruby
class MetasploitModule
```

This class represents the module implementation.

It inherits from an appropriate Framework base class.

### Example: Auxiliary Module Structure

```ruby
class MetasploitModule < Msf::Auxiliary

  def initialize(info = {})
    super(
      update_info(
        info,
        'Name' => 'Example Information Module',
        'Description' => %q{
          A demonstration module used to explain
          Metasploit module structure.
        },
        'Author' => ['Academy Developer'],
        'License' => MSF_LICENSE
      )
    )
  end

  def run
    print_status('Demonstration module initialized')
  end

end
```

This is a structural teaching example. It performs no scanning, exploitation, or external system interaction.

### Understanding the Class Definition

```ruby
class MetasploitModule < Msf::Auxiliary
```

This statement defines a class named `MetasploitModule`.

The `<` symbol indicates inheritance.

The class inherits functionality from `Msf::Auxiliary`.

### Why Is the Class Name Important?

The Framework expects module implementations to follow its module loading conventions.

Using the expected class structure allows the Framework to recognize and instantiate the module correctly.

### Important

The appropriate parent class depends on the module type.

An auxiliary module and an exploit module do not necessarily inherit from the same base class.

---

## 6. Module Inheritance

Inheritance connects a custom module to the Metasploit Framework.

A module inherits common behavior from a Framework base class.

### Simplified Inheritance Structure

```text
                  Framework Core
                        |
                        v
                   Module Base
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
       Auxiliary      Exploit        Post
          |             |             |
          v             v             v
    Custom Module  Custom Module  Custom Module
```

This is a conceptual representation, not a complete Ruby inheritance hierarchy.

### Common Base Classes

| Module Type | Common Base Class |
|---|---|
| Auxiliary | `Msf::Auxiliary` |
| Remote Exploit | `Msf::Exploit::Remote` |
| Local Exploit | `Msf::Exploit::Local` |
| Post | `Msf::Post` |

Other module types have their own Framework base classes.

### Why Inheritance Matters

Inheritance provides:

- Shared Framework functionality.
- Common configuration behavior.
- Standardized module initialization.
- Consistent interfaces.
- Reusable helper methods.
- Integration with the module subsystem.

Without inheritance, developers would need to implement many Framework-level behaviors themselves.

---

## 7. The initialize Method

The `initialize` method is an important part of a Metasploit module.

It is responsible for initializing the module and supplying its metadata to the Framework.

### Basic Structure

```ruby
def initialize(info = {})
  super(
    update_info(
      info,
      'Name' => 'Example Module',
      'Description' => 'Module description',
      'Author' => ['Developer'],
      'License' => MSF_LICENSE
    )
  )
end
```

### Breaking Down the Method

| Component | Purpose |
|---|---|
| `initialize` | Ruby object initialization method |
| `info = {}` | Optional metadata hash |
| `super` | Calls the parent implementation |
| `update_info` | Merges module information with Framework metadata |
| Metadata fields | Describe the module |

### What Does super Do?

`super` calls the corresponding method in the parent class.

In Metasploit, this is important because the Framework's parent implementation performs additional initialization.

It helps establish:

- Module metadata.
- Configuration options.
- Compatibility information.
- Framework-related state.

### What Happens If super Is Missing?

The module may not initialize correctly because required parent-class behavior is skipped.

For Framework module development, follow the initialization pattern used by the relevant module type and current Framework templates.

---

## 8. Understanding update_info

`update_info` is a Framework-provided method used to combine module metadata with existing information.

It commonly appears inside the `initialize` method.

### Example

```ruby
update_info(
  info,
  'Name' => 'Example Module',
  'Description' => 'Demonstration module',
  'Author' => ['Developer'],
  'License' => MSF_LICENSE
)
```

### Why Use update_info?

It provides a standardized way to define module information.

The Framework can then use this information for:

- Module identification.
- Search results.
- Module information displays.
- Compatibility information.
- Documentation and reporting.

### Important Distinction

`update_info` is not a standard Ruby method.

It belongs to the Metasploit Framework environment.

This is an example of the difference between Ruby language features and Framework-provided functionality.

---

## 9. Module Metadata

Metadata describes a module.

It tells users and the Framework what the module is, who created it, and what requirements or capabilities it declares.

### Common Metadata Fields

| Field | Description |
|---|---|
| `Name` | Human-readable module name |
| `Description` | Detailed module explanation |
| `Author` | Module author or contributors |
| `License` | License identifier |
| `References` | External references |
| `Platform` | Supported platform information |
| `Arch` | Supported architecture |
| `Targets` | Supported target definitions where applicable |
| `DisclosureDate` | Public disclosure date where applicable |
| `DefaultTarget` | Default target index where applicable |
| `Notes` | Additional module information |

Not every metadata field is required or relevant to every module type.

### Example Metadata Hash

```ruby
{
  'Name' => 'Example Information Module',

  'Description' => %q{
    A demonstration module for studying
    Metasploit module metadata.
  },

  'Author' => [
    'Academy Developer'
  ],

  'License' => MSF_LICENSE,

  'References' => [
    ['URL', 'https://example.org']
  ]
}
```

This example uses illustrative metadata and does not describe a real vulnerability.

---

## 10. The Name Field

The `Name` field provides a human-readable module name.

Example:

```ruby
'Name' => 'Example Information Module'
```

A good module name should be:

- Descriptive.
- Understandable.
- Concise.
- Consistent with the module's actual purpose.

Avoid names such as:

```text
Test
New Module
My Script
Module 123
```

These names do not communicate useful information.

---

## 11. The Description Field

The `Description` field explains the module's purpose and relevant behavior.

Example:

```ruby
'Description' => %q{
  A demonstration module that illustrates
  Framework metadata and initialization.
}
```

A good description should answer:

1. What does the module do?
2. What is its intended purpose?
3. What requirements does it have?
4. What limitations should users understand?
5. What should users expect from its output?

### Why Description Quality Matters

Users should not need to read the entire source file to understand a module's purpose.

Clear descriptions improve usability and reduce misunderstandings.

---

## 12. The Author and License Fields

### Author

The `Author` field identifies the people responsible for the module.

Example:

```ruby
'Author' => [
  'Developer One',
  'Developer Two'
]
```

Multiple authors can be listed.

### License

The `License` field identifies the applicable module license.

Example:

```ruby
'License' => MSF_LICENSE
```

`MSF_LICENSE` is a Framework-defined constant.

It is not a standard Ruby constant.

### Best Practices

- Identify contributors accurately.
- Follow the Framework's contribution requirements.
- Do not claim authorship of someone else's work.
- Use the appropriate license identifier.
- Review licensing requirements before redistribution.

---

## 13. References and Disclosure Information

Some modules include external references that identify relevant research or advisories.

### Example

```ruby
'References' => [
  ['CVE', '2024-12345'],
  ['URL', 'https://example.org/advisory']
]
```

The identifiers above are illustrative.

### Common Reference Types

| Reference | Purpose |
|---|---|
| CVE | Common Vulnerabilities and Exposures |
| BID | Bugtraq identifier |
| URL | External information source |
| OSVDB | Historical vulnerability database identifier |
| ATT&CK | MITRE ATT&CK technique reference |

Supported reference identifiers depend on Framework implementation and conventions.

### DisclosureDate

Example:

```ruby
'DisclosureDate' => '2024-01-15'
```

The disclosure date should represent the actual relevant public disclosure date.

Never invent a disclosure date.

### Why References Matter

References improve:

- Traceability.
- Research quality.
- Vulnerability identification.
- Documentation.
- Assessment reporting.

---

## 14. Platform and Architecture Metadata

Platform and architecture metadata describe the environments a module supports.

### Platform

Example:

```ruby
'Platform' => 'linux'
```

Another example:

```ruby
'Platform' => ['windows', 'linux']
```

### Architecture

Example:

```ruby
'Arch' => ARCH_X64
```

The Framework provides architecture constants.

Common architecture concepts include:

| Architecture | Meaning |
|---|---|
| x86 | 32-bit Intel-compatible architecture |
| x64 | 64-bit Intel-compatible architecture |
| ARM | ARM architecture |
| AARCH64 | 64-bit ARM architecture |

### Important

Platform and architecture values are not interchangeable.

A platform describes an operating-system family or environment.

Architecture describes the processor instruction set or execution architecture.

The appropriate values depend on the module type and Framework conventions.

---

## 15. Targets and DefaultTarget

Some module types, particularly exploit modules, define target information.

A target describes a supported target configuration.

### Conceptual Example

```ruby
'Targets' => [
  ['Example Target', {}]
],

'DefaultTarget' => 0
```

This is an illustrative structural example only.

### Understanding DefaultTarget

`DefaultTarget` identifies an entry in the `Targets` array.

Ruby arrays use zero-based indexing.

For example:

| Index | Target |
|---|---|
| 0 | Example Target A |
| 1 | Example Target B |
| 2 | Example Target C |

If the default index is `0`, the first target is selected as the default.

### Important

Target metadata is specific to module designs that support target selection.

It is not a universal requirement for every Metasploit module.

---

## 16. Mixins

A mixin is a Ruby module included in a class to provide reusable functionality.

Metasploit uses mixins extensively.

### Basic Ruby Example

```ruby
module StatusHelper
  def display_status
    puts "Environment ready"
  end
end

class ExampleModule
  include StatusHelper
end

example = ExampleModule.new
example.display_status
```

### Conceptual Metasploit Example

```ruby
class MetasploitModule < Msf::Auxiliary

  include Msf::Auxiliary::Scanner

end
```

This illustrates how a module can include Framework-provided functionality.

### Why Mixins Are Useful

Mixins help provide:

- Shared behavior.
- Reusable helper methods.
- Common protocol functionality.
- Standardized processing patterns.
- Modular code organization.

### Important

A mixin should only be included when its functionality is appropriate for the module.

Do not add mixins simply because another module uses them.

---

## 17. Module-Specific Entry Methods

Different module types use different execution interfaces.

A method that is appropriate for one module type may not be appropriate for another.

### Common Entry Methods

| Module Type | Common Method |
|---|---|
| Auxiliary | `run` |
| Exploit | `exploit` |
| Post | `run` |

These are common conventions, not a complete list of every possible module interface.

### Auxiliary Example

```ruby
def run
  print_status("Demonstration operation")
end
```

### Exploit Example

```ruby
def exploit
  print_status("Demonstration method")
end
```

The example above is intentionally non-operational.

### Post Example

```ruby
def run
  print_status("Post module demonstration")
end
```

### Why Entry Methods Matter

The Framework expects module implementations to follow the execution interface associated with their module type.

The appropriate interface is part of module design.

---

## 18. How the Framework Identifies a Module

Metasploit uses its module subsystem to discover and load modules.

A module's directory path, class structure, and metadata help the Framework integrate it.

### Simplified Discovery Workflow

```text
           Module File
                |
                v
         Module Directory
                |
                v
          File Discovery
                |
                v
         Module Loading
                |
                v
        Ruby Class Loading
                |
                v
       Metadata Initialization
                |
                v
         Module Registration
                |
                v
          Module Available
```

This is a conceptual model. The internal implementation includes additional loading and metadata-processing stages.

### Module References

A module path is commonly expressed without its `.rb` extension.

Example:

```text
auxiliary/scanner/http/example
```

This logical reference identifies the module within the Framework.

### Searching for Modules

Inside MSFconsole:

```text
search type:auxiliary
```

This searches for auxiliary modules.

To inspect a selected module:

```text
info auxiliary/scanner/http/example
```

The example path is illustrative. It must correspond to an installed module to return its actual information.

### Module Reloading

Metasploit supports module reloading through the console:

```text
reload_all
```

This asks the Framework to reload its module set.

After adding or modifying a private module, reloading may be necessary before it becomes available.

---

## 19. Private Module Directory Structure

Metasploit supports private modules outside the main Framework repository.

The commonly documented user module directory is:

```text
~/.msf4/modules/
```

Custom modules should mirror the expected Framework directory hierarchy.

### Example

```text
~/.msf4/modules/
|
+-- auxiliary/
|   |
|   +-- custom/
|       |
|       +-- example.rb
|
+-- exploits/
|
+-- post/
|
+-- payloads/
```

### Important Directory Rules

- Use the correct module-type directory.
- Preserve the expected pluralization.
- Include an appropriate category directory.
- Place the Ruby file at the correct location.
- Follow the relevant module class conventions.

For example, placing an auxiliary module directly under `modules/` or under an incorrectly named directory can prevent proper discovery.

### Refresh Module Discovery

After placing a module in the correct directory:

```text
reload_all
```

Then search for the module.

### Private Module Path Example

```text
auxiliary/custom/example
```

This is the logical reference corresponding to the illustrative file:

```text
~/.msf4/modules/auxiliary/custom/example.rb
```

---

## 20. Module Documentation Structure

A module should have useful documentation.

Metasploit maintains module documentation separately from the Ruby implementation.

### Example Repository Relationship

```text
metasploit-framework/
|
+-- modules/
|   |
|   +-- auxiliary/
|       |
|       +-- scanner/
|           |
|           +-- http/
|               |
|               +-- example.rb
|
+-- documentation/
    |
    +-- modules/
        |
        +-- auxiliary/
            |
            +-- scanner/
                |
                +-- http/
                    |
                    +-- example.md
```

### Recommended Documentation Sections

- Overview.
- Purpose.
- Requirements.
- Module options.
- Verification steps.
- Expected results.
- Limitations.
- References.
- Test environment.

### Why Separate Documentation?

Separating documentation from implementation:

- Keeps source code focused.
- Makes module behavior easier to understand.
- Supports independent documentation review.
- Improves usability.

---

## 21. Complete Structural Example

The following example combines the concepts covered in this lesson.

It defines a harmless auxiliary module that displays static information.

It does not perform network operations or interact with external systems.

### File

`example.rb`

```ruby
##
# This module demonstrates the basic structure
# of a Metasploit auxiliary module.
##

class MetasploitModule < Msf::Auxiliary

  def initialize(info = {})
    super(
      update_info(
        info,
        'Name' => 'Academy Structure Demonstration',
        'Description' => %q{
          A harmless educational module that
          demonstrates Metasploit module structure,
          metadata, and initialization.
        },
        'Author' => [
          'Metasploit Master Academy'
        ],
        'License' => MSF_LICENSE
      )
    )
  end

  def run
    print_status('Module structure demonstration')
    print_good('Initialization completed')
  end

end
```

### File Location

```text
~/.msf4/modules/auxiliary/academy/example.rb
```

### Expected Logical Module Reference

```text
auxiliary/academy/example
```

### Structural Breakdown

| Code Element | Responsibility |
|---|---|
| `class MetasploitModule` | Defines the module class |
| `< Msf::Auxiliary` | Establishes inheritance |
| `initialize` | Initializes the module |
| `super` | Calls parent initialization |
| `update_info` | Supplies metadata |
| `Name` | Defines the display name |
| `Description` | Explains the module |
| `Author` | Identifies the author |
| `License` | Identifies the license |
| `run` | Defines the auxiliary entry method |

### Educational Verification

After placing the example in a suitable private module directory:

```text
reload_all
```

Search:

```text
search Academy Structure Demonstration
```

Inspect:

```text
info auxiliary/academy/example
```

The example depends on a compatible Metasploit Framework installation and the expected private module directory.

---

## 22. Common Structural Mistakes

| Mistake | Potential Result |
|---|---|
| Incorrect directory name | Module discovery failure |
| Incorrect category path | Module path mismatch |
| Incorrect class structure | Module loading failure |
| Missing parent initialization | Incorrect module initialization |
| Invalid Ruby syntax | Ruby parsing error |
| Incorrect metadata format | Metadata processing problems |
| Incorrect entry method | Module behavior does not match its type |
| Missing documentation | Reduced usability |
| Incorrect file placement | Module not discovered |
| Unsupported Framework API | Compatibility problems |

### Troubleshooting Checklist

If a module does not appear:

1. Verify the Ruby file location.
2. Check the directory hierarchy.
3. Confirm the file extension.
4. Check the class name.
5. Verify the parent class.
6. Review Ruby syntax.
7. Check metadata structure.
8. Execute `reload_all`.
9. Search using the expected module reference.
10. Review Framework error messages.

---

## 23. Practical Exercises

All exercises should be completed in an authorized local development environment.

### Exercise 1: Inspect the Framework Module Directory

Locate the Framework's `modules/` directory.

Identify:

- Auxiliary modules.
- Exploit modules.
- Payload modules.
- Encoder modules.
- NOP modules.
- Post modules.

Document the directory structure.

### Exercise 2: Analyze an Existing Auxiliary Module

Choose a harmless auxiliary module from the official Framework source.

Identify:

- Class name.
- Parent class.
- Initialization method.
- Metadata fields.
- Included mixins.
- Main entry method.

Explain the purpose of each component.

### Exercise 3: Analyze Module Metadata

Create a table describing these fields:

- `Name`
- `Description`
- `Author`
- `License`
- `References`
- `Platform`
- `Arch`
- `Notes`

Explain which fields are relevant to different module types.

### Exercise 4: Draw the Module Structure

Create a diagram showing:

```text
Module File
    |
    v
Ruby Class
    |
    v
Parent Class
    |
    v
Initialization
    |
    v
Metadata
    |
    v
Entry Method
```

Explain how each component contributes to module behavior.

### Exercise 5: Create a Harmless Private Module

Use the structural example from Section 21.

Requirements:

- Use an auxiliary module.
- Use a descriptive name.
- Include a meaningful description.
- Include author information.
- Include a valid license identifier.
- Implement a harmless `run` method.
- Do not perform external operations.

Place it in:

```text
~/.msf4/modules/auxiliary/academy/
```

### Exercise 6: Verify Module Discovery

Inside MSFconsole:

```text
reload_all
```

Then:

```text
search Academy Structure Demonstration
```

Finally:

```text
info auxiliary/academy/example
```

Document whether the module was discovered and which metadata fields were displayed.

### Exercise 7: Review Module Documentation

Create a Markdown documentation file for your educational module.

Include:

- Overview.
- Purpose.
- Requirements.
- Module structure.
- Expected output.
- Limitations.

### Exercise 8: Structural Code Review

Review your module and answer:

1. Does the class inherit from the correct parent?
2. Does `initialize` call `super`?
3. Is `update_info` used correctly?
4. Is the metadata meaningful?
5. Is the entry method appropriate?
6. Is the module path correct?
7. Does the code avoid unnecessary operations?

---

## 24. Knowledge Check

### Question 1

What is a Metasploit module?

A. A Framework component that provides a specific capability  
B. A database server  
C. A Ruby installation package  
D. An operating system  

### Question 2

Which directory contains auxiliary modules?

A. `auxiliary/`  
B. `exploits/`  
C. `payloads/`  
D. `encoders/`  

### Question 3

What is the common class name used in Metasploit module files?

A. `MetasploitModule`  
B. `FrameworkModule`  
C. `RubyExploit`  
D. `MsfConsole`  

### Question 4

What does inheritance provide?

A. Reuse of parent-class functionality  
B. Automatic vulnerability discovery  
C. Database installation  
D. Ruby interpreter compilation  

### Question 5

What is the purpose of `initialize`?

A. Initialize the module object  
B. Delete module metadata  
C. Install the Framework  
D. Start PostgreSQL  

### Question 6

What does `super` do in the module initialization method?

A. Calls the parent implementation  
B. Creates a new directory  
C. Searches for modules  
D. Defines a constant  

### Question 7

What is the purpose of `update_info`?

A. Supplies and updates module metadata  
B. Updates the operating system  
C. Reloads the database  
D. Installs Ruby gems  

### Question 8

Which metadata field identifies the module author?

A. `Author`  
B. `Platform`  
C. `Targets`  
D. `DisclosureDate`  

### Question 9

Which field describes supported processor architecture?

A. `Arch`  
B. `Name`  
C. `License`  
D. `Description`  

### Question 10

What does `DefaultTarget` represent in applicable modules?

A. The default index in the target list  
B. The default operating system  
C. The Framework installation path  
D. The module author  

### Question 11

What is a Ruby mixin?

A. A Ruby module included to provide reusable behavior  
B. A database connection  
C. A module directory  
D. A Framework version  

### Question 12

Where are private user modules commonly stored?

A. `~/.msf4/modules/`  
B. `/tmp/metasploit/`  
C. `/etc/modules/`  
D. `~/.ruby/modules/`  

### Question 13

Which command reloads Metasploit modules?

A. `reload_all`  
B. `reload_database`  
C. `restart_ruby`  
D. `module_update`  

### Question 14

Why should module documentation accompany a custom module?

A. To explain purpose, requirements, options, and expected behavior  
B. To replace the Ruby source file  
C. To disable module discovery  
D. To change the Framework version  

---

## 25. Answer Key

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

## 26. Key Takeaways

- Metasploit uses a modular architecture.
- Modules are primarily implemented as Ruby classes.
- Module files are organized by type and category.
- `MetasploitModule` is the common module class name.
- Inheritance connects modules to Framework base classes.
- `initialize` establishes module initialization.
- `super` calls the parent implementation.
- `update_info` supplies module metadata.
- Metadata describes the module and its requirements.
- Mixins provide reusable functionality.
- Entry methods depend on the module type.
- The module directory structure influences discovery.
- Private modules can be stored under `~/.msf4/modules/`.
- Documentation is an important part of professional module development.

---

## 27. References

- [Rapid7 — Writing an Auxiliary Module](https://docs.metasploit.com/docs/development/developing-modules/guides/how-to-get-started-with-writing-an-auxiliary-module.html)
- [Rapid7 — Getting Started with Exploit Development](https://github.com/rapid7/metasploit-framework/blob/master/docs/metasploit-framework.wiki/Get-Started-Writing-an-Exploit.md)
- [Rapid7 — Writing a Post Module](https://github.com/rapid7/metasploit-framework/blob/master/docs/metasploit-framework.wiki/How-to-get-started-with-writing-a-post-module.md)
- [Rapid7 — Running Private Modules](https://docs.metasploit.com/docs/using-metasploit/intermediate/running-private-modules.html)
- [Rapid7 — Module Documentation](https://docs.metasploit.com/docs/using-metasploit/basics/module-documentation.html)
- [Rapid7 — Module Reference Identifiers](https://github.com/rapid7/metasploit-framework/blob/master/docs/metasploit-framework.wiki/Module-Reference-Identifiers.md)
- [Metasploit Framework Repository](https://github.com/rapid7/metasploit-framework)
- [Ruby Classes and Objects](https://docs.ruby-lang.org/en/master/syntax/classes_rdoc.html)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
