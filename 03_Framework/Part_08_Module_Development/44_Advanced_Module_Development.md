
# 44. Advanced Module Development

> **Metasploit Master Academy — Framework / Module Development**

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain advanced Metasploit module design principles.
- Understand how mixins extend module functionality.
- Recognize challenges associated with multiple mixins.
- Understand Framework component boundaries and integration points.
- Design maintainable module architectures.
- Apply compatibility and dependency management practices.
- Understand module documentation and contribution expectations.
- Plan advanced testing and code review workflows.
- Evaluate module quality beyond whether the code simply works.

---

## 1. Introduction to Advanced Module Development

Developing a basic Metasploit module requires familiarity with:

- Ruby.
- Module inheritance.
- Metadata.
- Datastore options.
- Module lifecycle.
- Framework APIs.
- Testing.

Advanced module development introduces additional architectural considerations.

A module may need to interact with several Framework components, reuse shared functionality, handle multiple configuration sources, or support different environments.

The challenge is no longer just implementing a feature.

It is implementing that feature in a way that remains:

- Maintainable.
- Predictable.
- Testable.
- Compatible.
- Documented.
- Consistent with Framework conventions.

### 1.1 Advanced development principles

| Principle | Meaning |
|---|---|
| Reusability | Prefer existing Framework functionality where appropriate |
| Separation of concerns | Keep responsibilities clearly divided |
| Compatibility | Respect supported Framework and dependency versions |
| Testability | Design components that can be verified independently |
| Documentation | Explain behavior, requirements, and limitations |
| Maintainability | Avoid unnecessary complexity |
| Reliability | Describe expected behavior and possible side effects accurately |

---

## 2. Understanding Framework Integration

Metasploit is not simply a collection of independent Ruby files.

Modules operate within a larger Framework environment.

The Framework provides shared components for:

- Module management.
- Datastore configuration.
- Sessions.
- Database integration.
- Event handling.
- Logging.
- User interfaces.
- Networking abstractions.
- Payload handling.

A module should use the appropriate Framework interfaces instead of independently rebuilding functionality that already exists.

### 2.1 Conceptual architecture

```text
Metasploit Framework
        |
        +----------------------+
        |                      |
        v                      v
   Module Manager         Framework Services
        |                      |
        v                      |
   Module Instance <-----------+
        |
        +----------------------+
        |          |           |
        v          v           v
    Metadata   Datastore    Mixins
        |          |           |
        +----------+-----------+
                   |
                   v
             Module Logic
                   |
                   v
             Result / Output
```

This is a conceptual diagram, not a complete representation of the Framework's internal class hierarchy.

### 2.2 Framework boundaries

A module should avoid unnecessary dependencies on internal implementation details.

Prefer documented APIs and established Framework conventions.

Before relying on a component:

1. Locate its official documentation.
2. Inspect the relevant API.
3. Confirm its intended responsibility.
4. Check whether the API is stable.
5. Review existing Framework usage.
6. Add tests for the integration.

---

## 3. Advanced Mixin Architecture

Mixins are one of Ruby's most important mechanisms for reusing functionality.

Metasploit uses mixins extensively to provide shared module capabilities.

A mixin can introduce:

- Helper methods.
- Configuration options.
- Lifecycle behavior.
- Shared interfaces.
- Specialized functionality.

### 3.1 Why mixins matter

Without reusable components, developers may repeatedly implement the same logic.

This can create:

- Duplicate code.
- Inconsistent behavior.
- Difficult maintenance.
- More testing requirements.
- Increased defect risk.

Mixins provide a way to share functionality while keeping module classes relatively focused.

### 3.2 Including a mixin

Ruby example:

```ruby
module LocalFormatting
  def format_label(value)
    value.to_s.strip.upcase
  end
end

class ReportGenerator
  include LocalFormatting

  def generate(value)
    format_label(value)
  end
end
```

The class receives the methods defined by the included module.

### 3.3 Metasploit mixin conventions

Metasploit modules commonly include mixins in their class definition.

A conceptual example:

```ruby
class MetasploitModule < Msf::Auxiliary
  include SomeFrameworkMixin

  def initialize(info = {})
    super(
      update_info(
        info,
        'Name' => 'Example Module',
        'Description' => 'A demonstration module structure',
        'Author' => ['Academy'],
        'License' => MSF_LICENSE
      )
    )
  end
end
```

`SomeFrameworkMixin` is a placeholder in this example, not a real mixin name.

Use a real mixin only after reviewing its documented interface and responsibilities.

---

## 4. Multiple Mixins and Method Resolution

Including multiple mixins can introduce complexity.

Potential problems include:

- Overlapping method names.
- Conflicting datastore options.
- Shared instance variables.
- Initialization assumptions.
- Method lookup surprises.
- Lifecycle interactions.

### 4.1 Method lookup

Ruby uses method lookup rules to determine which implementation is called.

When multiple modules define the same method name, the order in which modules are included can affect method resolution.

Example:

```ruby
module FirstBehavior
  def describe
    'First behavior'
  end
end

module SecondBehavior
  def describe
    'Second behavior'
  end
end

class Example
  include FirstBehavior
  include SecondBehavior
end

puts Example.new.describe
```

The method lookup order should be inspected rather than guessed.

Ruby provides:

```ruby
Example.ancestors
```

This can help explain where methods are being resolved from.

### 4.2 Initialization conflicts

Some mixins require initialization behavior.

When several mixins are combined, developers must understand:

- Which initializer is responsible for which setup.
- Whether `super` is required.
- Which class owns the initialization sequence.
- Whether options are registered more than once.

Do not add arbitrary `super` calls to solve an initialization problem.

Understand the inheritance and method lookup chain first.

### 4.3 Datastore option conflicts

Two mixins may register options with the same name.

This can create ambiguity or unexpected configuration behavior.

Before combining mixins:

1. Review their registered options.
2. Check for duplicate names.
3. Inspect default values.
4. Review aliases.
5. Check whether the mixins expect the same configuration semantics.

The official Metasploit guide specifically identifies overlapping datastore options, variables, methods, and `super` behavior as challenges when combining networking mixins.

Reference: [How to write a module using HttpServer and HttpClient](https://docs.metasploit.com/docs/development/developing-modules/libraries/http/how-to-write-a-module-using-httpserver-and-httpclient.html)

---

## 5. Separation of Concerns

A maintainable module should have clearly defined responsibilities.

Avoid putting unrelated responsibilities into one large method.

### 5.1 A conceptual separation

```text
Module
  |
  +-- Configuration
  |
  +-- Validation
  |
  +-- Processing
  |
  +-- Reporting
  |
  +-- Cleanup
```

Each area has a different purpose.

| Responsibility | Purpose |
|---|---|
| Configuration | Define and read options |
| Validation | Verify input requirements |
| Processing | Perform the module's intended operation |
| Reporting | Communicate meaningful results |
| Cleanup | Release temporary resources |

### 5.2 Example: standalone Ruby design

```ruby
class LocalReport
  def initialize(project_name)
    @project_name = project_name
  end

  def valid?
    @project_name.is_a?(String) &&
      @project_name.match?(/\A[A-Za-z0-9_-]+\z/)
  end

  def generate
    return nil unless valid?

    {
      project: @project_name,
      status: 'completed'
    }
  end
end
```

This example separates validation from report generation.

It is a standalone Ruby design exercise, not a complete Metasploit module.

### 5.3 Why separation matters

Separation of concerns makes it easier to:

- Test individual methods.
- Identify defects.
- Reuse components.
- Review changes.
- Update behavior without affecting unrelated code.

---

## 6. Advanced Datastore Design

Datastore options provide a configuration interface for modules and other Framework components.

Advanced module development requires understanding more than just:

```ruby
datastore['OPTION_NAME']
```

Developers should understand the origin and scope of configuration values.

### 6.1 Datastore sources

Metasploit documentation describes multiple datastore sources:

| Source | Context |
|---|---|
| ModuleDataStore | Module-specific configuration |
| Active module | Currently selected module |
| Session | Session-associated configuration |
| Framework | Global Framework configuration |

The appropriate source depends on the component being developed.

For ordinary module development, the module datastore is generally the most appropriate source.

### 6.2 Global and module-level configuration

Global configuration:

```text
setg OPTION_NAME value
```

Module-level configuration:

```text
set OPTION_NAME value
```

Global configuration may be available to multiple modules.

Module-level configuration belongs to the active module context.

### 6.3 Configuration design

Advanced modules should:

- Avoid unnecessary global dependencies.
- Prefer explicit module options.
- Use clear defaults.
- Document configuration precedence.
- Avoid storing sensitive values in logs.
- Validate values before using them.

Reference: [How to use datastore options](https://docs.metasploit.com/docs/development/developing-modules/module-metadata/how-to-use-datastore-options.html)

---

## 7. Framework Services and Component Reuse

Metasploit exposes shared services through its Framework architecture.

A module developer should understand when to use a Framework service instead of implementing an independent substitute.

Examples include:

- Database reporting interfaces.
- Module metadata facilities.
- Logging methods.
- Datastore access.
- Session abstractions.
- Shared utility libraries.

### 7.1 Database reporting

Framework modules may use established reporting interfaces to store assessment results.

When using reporting functionality:

- Understand the expected data structure.
- Avoid storing unnecessary sensitive information.
- Record only relevant assessment results.
- Handle unavailable database services appropriately.
- Document what information is stored.

### 7.2 Logging

Use Framework logging and output conventions.

Avoid introducing an unrelated logging implementation without a clear reason.

### 7.3 Session abstractions

Session-related behavior should respect the Framework's session interfaces.

Do not assume that every module has an active session.

A module's design should explicitly account for whether session functionality is relevant.

### 7.4 Reuse before reimplementation

Before writing a helper:

1. Search the Framework source.
2. Search the official API documentation.
3. Review existing modules.
4. Determine whether an existing utility is appropriate.
5. Verify its expected behavior.
6. Add tests around your integration.

---

## 8. API Compatibility and Version Awareness

Metasploit evolves over time.

An API that appears in an older example may not behave identically in a newer Framework version.

### 8.1 Common compatibility risks

- Removed methods.
- Changed method signatures.
- Updated dependencies.
- Modified option definitions.
- Changed module loading behavior.
- Altered metadata requirements.
- Ruby version differences.

### 8.2 Compatibility workflow

Before introducing a dependency:

```text
Identify Required API
        |
        v
Review Current Documentation
        |
        v
Inspect Framework Source
        |
        v
Check Supported Versions
        |
        v
Implement Integration
        |
        v
Write Tests
        |
        v
Verify Compatibility
```

### 8.3 Avoid undocumented assumptions

Do not assume:

- An internal method is a public API.
- A mixin behaves identically across versions.
- An undocumented option is stable.
- A private implementation detail will remain available.

Prefer documented interfaces and test the version you intend to support.

---

## 9. Module Reliability, Stability, and Side Effects

Module quality is not measured only by whether it produces a result.

Metasploit uses metadata to communicate reliability, stability, and side effects.

These concepts are important when evaluating module behavior.

### 9.1 Reliability

Reliability describes how consistently a module performs its intended operation.

Consider:

- Whether behavior is repeatable.
- Whether assumptions are documented.
- Whether error conditions are handled.
- Whether the module produces consistent results.

### 9.2 Stability

Stability describes the impact of module execution on the target or environment.

Consider:

- Whether the operation may disrupt a service.
- Whether state may be modified.
- Whether cleanup is available.
- Whether failure could leave an incomplete state.

### 9.3 Side effects

Side effects are changes that occur beyond the intended observation or result.

Examples include:

- Creating temporary files.
- Changing application state.
- Modifying configuration.
- Generating records.
- Leaving resources open.

### 9.4 Responsible metadata

Metadata should accurately reflect the module's actual behavior.

Do not claim a module is stable or reliable without appropriate evidence.

Reference: [Metasploit Documentation — Module Development Guides](https://docs.metasploit.com/docs/development/developing-modules/guides/)

---

## 10. Cleanup and Resource Management

Resource cleanup is an important part of advanced module design.

A module may allocate resources that should be released after its operation.

Examples:

- Temporary files.
- Open file handles.
- Local test resources.
- Temporary directories.
- In-memory state.

### 10.1 Cleanup principles

A cleanup routine should:

- Release resources owned by the module.
- Avoid deleting unrelated resources.
- Be safe when executed after partial failure.
- Avoid assuming every setup step succeeded.
- Be documented and tested.

### 10.2 Conceptual Ruby example

```ruby
class TemporaryResourceExample
  def initialize
    @resource = nil
  end

  def setup
    @resource = 'temporary-state'
  end

  def cleanup
    @resource = nil
  end
end
```

This example represents resource ownership and cleanup conceptually.

### 10.3 Cleanup verification

A useful test should verify:

1. The resource is created.
2. The expected operation completes.
3. Cleanup executes.
4. The resource is no longer retained.
5. Cleanup remains safe when an earlier step fails.

Reference: [Metasploit — How to cleanup after module execution](https://docs.metasploit.com/docs/development/developing-modules/guides/)

---

## 11. Documentation as Part of Module Development

Documentation is not an optional final decoration.

It is part of a module's interface.

A user should understand:

- What the module does.
- What it does not do.
- Which options are available.
- Which options are required.
- What prerequisites exist.
- What results to expect.
- What limitations apply.
- Whether the module may produce side effects.

### 11.1 Module documentation structure

Metasploit supports module-specific knowledge base documentation.

A typical structure includes:

```text
documentation/
└── modules/
    ├── auxiliary/
    ├── exploit/
    ├── payload/
    └── post/
```

The documentation file should correspond to the module's path and name.

### 11.2 Recommended sections

| Section | Purpose |
|---|---|
| Overview | Explain the module |
| Requirements | List prerequisites |
| Options | Explain configuration |
| Verification Steps | Explain expected results |
| Scenarios | Document reproducible use cases |
| Limitations | Describe known constraints |
| References | Provide supporting sources |

### 11.3 Generated documentation

Metasploit supports generating module documentation from the console.

After selecting a module:

```text
info -d
```

This can generate a help page containing basic module information and, where available, supplemental documentation.

Reference: [Metasploit Module Documentation](https://docs.metasploit.com/docs/using-metasploit/basics/module-documentation.html)

---

## 12. Advanced Testing Strategy

Advanced modules require a testing strategy that covers more than one successful execution path.

### 12.1 Test categories

| Test category | What it verifies |
|---|---|
| Unit | Individual helper methods |
| Metadata | Module metadata correctness |
| Options | Registration and defaults |
| Validation | Accepted and rejected inputs |
| Integration | Framework component interactions |
| Functional | Observable module behavior |
| Regression | Previously fixed defects |
| Cleanup | Resource release |
| Compatibility | Behavior across supported environments |

### 12.2 Test the boundaries

Boundary testing is especially useful for:

- Integer ranges.
- Empty strings.
- Missing configuration.
- Optional values.
- Invalid enum values.
- Unexpected `nil` values.
- File path edge cases.

### 12.3 Negative testing

A robust module should be tested with invalid inputs and unexpected conditions.

Examples:

- Missing required options.
- Unsupported configuration values.
- Malformed local data.
- Unavailable optional services.
- Unexpected return values.

### 12.4 Avoid tests that depend on uncontrolled external systems

Tests should be deterministic whenever possible.

Prefer:

- Test fixtures.
- Mocks.
- Stubs.
- Local-only test resources.
- Controlled test databases.

Use external dependencies only when the integration itself is the subject of the test.

---

## 13. Contribution and Code Review

A module may work locally but still need improvements before it is suitable for contribution.

Code review evaluates correctness, clarity, maintainability, and consistency with project expectations.

### 13.1 Review checklist

Before submitting a change, check:

- [ ] Correct module base class.
- [ ] Accurate metadata.
- [ ] Appropriate option definitions.
- [ ] No unnecessary dependencies.
- [ ] Clear validation behavior.
- [ ] Appropriate error handling.
- [ ] Safe resource cleanup.
- [ ] No exposed secrets.
- [ ] Relevant automated tests.
- [ ] Updated documentation.
- [ ] Consistent code style.
- [ ] Reproducible test results.

### 13.2 Contribution workflow

A typical contribution workflow:

```text
Review Contribution Guidelines
        |
        v
Understand Existing Code
        |
        v
Implement a Focused Change
        |
        v
Write / Update Tests
        |
        v
Run Relevant Checks
        |
        v
Update Documentation
        |
        v
Review the Diff
        |
        v
Submit a Pull Request
        |
        v
Address Review Feedback
```

### 13.3 Focused pull requests

A pull request should ideally address one clear objective.

Avoid combining unrelated changes because this makes review more difficult.

Reference: [Guidelines for Accepting Modules and Enhancements](https://docs.metasploit.com/docs/development/maintainers/process/guidelines-for-accepting-modules-and-enhancements.html)

---

## 14. Common Advanced Development Mistakes

| Mistake | Consequence | Better approach |
|---|---|---|
| Including unnecessary mixins | Increased complexity | Use only required functionality |
| Ignoring method lookup | Unexpected behavior | Inspect the ancestor chain |
| Overlapping datastore options | Configuration conflicts | Review option registrations |
| Incorrect initialization assumptions | Setup failures | Understand inheritance and `super` |
| Reimplementing Framework features | Duplicate code | Reuse established interfaces |
| Depending on internal APIs | Compatibility problems | Prefer documented APIs |
| Poor cleanup behavior | Unwanted residual state | Define and test resource ownership |
| Inaccurate metadata | Misleading users | Evaluate real behavior |
| Missing documentation | Difficult module adoption | Document options and limitations |
| Insufficient testing | Undetected defects | Cover positive and negative cases |

---

## 15. Safe Advanced Architecture Exercise

This exercise combines several advanced design principles without implementing an exploit or interacting with a remote system.

### 15.1 Requirements

Design a local reporting component with:

- A configuration object.
- Input validation.
- A formatting component.
- A report generator.
- Cleanup behavior.
- Automated tests.

### 15.2 Suggested architecture

```text
LocalReportSystem
        |
        +-- Configuration
        |
        +-- Validator
        |
        +-- Formatter
        |
        +-- ReportGenerator
        |
        +-- CleanupManager
```

### 15.3 Example implementation

```ruby
class LocalConfiguration
  attr_reader :project_name, :format

  def initialize(project_name:, format: 'text')
    @project_name = project_name
    @format = format
  end
end

class LocalValidator
  def valid?(configuration)
    valid_name =
      configuration.project_name.is_a?(String) &&
      configuration.project_name.match?(/\A[A-Za-z0-9_-]+\z/)

    valid_format =
      %w[text json].include?(configuration.format)

    valid_name && valid_format
  end
end

class LocalFormatter
  def format(configuration)
    case configuration.format
    when 'json'
      {
        project: configuration.project_name,
        status: 'completed'
      }.to_json
    when 'text'
      "Project: #{configuration.project_name}\nStatus: completed"
    end
  end
end

class LocalReportGenerator
  def initialize(validator:, formatter:)
    @validator = validator
    @formatter = formatter
  end

  def generate(configuration)
    raise ArgumentError, 'Invalid configuration' unless @validator.valid?(configuration)

    @formatter.format(configuration)
  end
end
```

For the JSON branch, load Ruby's JSON library before using `to_json`:

```ruby
require 'json'
```

### 15.4 What this architecture demonstrates

- Dependency injection.
- Separation of responsibilities.
- Reusable validation.
- Replaceable formatting behavior.
- Explicit configuration.
- Testable components.

This is a standalone Ruby architecture exercise, not a Metasploit module.

---

## 16. Practical Exercises

### Exercise 1 — Mixin Analysis

Two mixins are included in one class.

Both define a method named `describe`.

Answer:

1. Why might this create ambiguity?
2. How can Ruby's method lookup order be inspected?
3. Why should method naming be considered when designing mixins?

### Exercise 2 — Datastore Architecture

Explain the difference between:

- Module-level datastore.
- Global Framework datastore.
- Session-associated datastore.

Which source is generally appropriate for ordinary module configuration?

### Exercise 3 — Separation of Concerns

A module contains one large method responsible for:

- Reading options.
- Validating input.
- Formatting output.
- Reporting results.
- Cleanup.

Describe how you would divide these responsibilities.

### Exercise 4 — Compatibility

A module works with one Framework revision but fails with another.

Create a troubleshooting checklist that covers:

- Ruby version.
- Dependency versions.
- API changes.
- Mixins.
- Option definitions.
- Tests.

### Exercise 5 — Cleanup Design

Design a cleanup routine for a component that creates a temporary local file.

Explain:

1. Who owns the file?
2. When should it be removed?
3. What happens if setup fails?
4. How would you test cleanup?

### Exercise 6 — Code Review

Review a hypothetical module that:

- Uses undocumented APIs.
- Has no tests.
- Prints sensitive configuration values.
- Does not document required options.
- Leaves temporary files behind.

List the changes required before approving it.

---

## 17. Knowledge Check

**1. What is a primary benefit of mixins?**

A. They replace Ruby classes  
B. They enable reusable behavior  
C. They eliminate testing  
D. They automatically create modules

**2. What can happen when multiple mixins define the same method?**

A. Ruby disables the method  
B. Method lookup order affects which implementation is used  
C. The Framework always raises a syntax error  
D. The datastore is deleted

**3. Why should mixin option definitions be reviewed?**

A. To identify potential configuration conflicts  
B. To generate payloads  
C. To disable the module manager  
D. To remove metadata

**4. What is separation of concerns?**

A. Putting all logic into one method  
B. Dividing responsibilities into clearly defined components  
C. Removing all helper methods  
D. Avoiding automated tests

**5. Which datastore is generally appropriate for ordinary module configuration?**

A. ModuleDataStore  
B. An unrelated global variable  
C. An arbitrary session field  
D. A temporary file

**6. Why should developers prefer documented APIs?**

A. They guarantee every module is correct  
B. They reduce dependence on unstable implementation details  
C. They eliminate the need for compatibility testing  
D. They automatically fix errors

**7. What does reliability describe?**

A. The color of console output  
B. How consistently a module performs its intended operation  
C. The size of the source file  
D. The number of registered options

**8. Why is cleanup important?**

A. It increases the module's complexity  
B. It releases resources owned by the module  
C. It changes the module's author  
D. It removes all Framework logs

**9. What is the purpose of `info -d`?**

A. Generate module documentation  
B. Delete module metadata  
C. Install Ruby dependencies  
D. Run every RSpec test

**10. What is a focused pull request?**

A. A change containing unrelated features  
B. A change addressing one clear objective  
C. A change without tests  
D. A change that avoids code review

---

## 18. Answer Key

| Question | Answer |
|---|---|
| Q1 | B |
| Q2 | B |
| Q3 | A |
| Q4 | B |
| Q5 | A |
| Q6 | B |
| Q7 | B |
| Q8 | B |
| Q9 | A |
| Q10 | B |

### Exercise 1 — Suggested Answer

1. Both mixins introduce the same method name.
2. Use `ClassName.ancestors` and inspect method lookup.
3. Clear naming and explicit interfaces reduce unexpected interactions.

### Exercise 2 — Suggested Answer

- Module datastore: configuration associated with a module.
- Global datastore: shared Framework configuration.
- Session datastore: configuration associated with a session context.

For ordinary module development, use the module datastore.

### Exercise 3 — Suggested Answer

Separate the method into configuration access, validation, processing, reporting, and cleanup responsibilities.

### Exercise 4 — Suggested Answer

Inspect the Ruby version, dependencies, Framework revision, documented APIs, mixin behavior, option definitions, and test results.

### Exercise 5 — Suggested Answer

The component that creates the temporary file should own its cleanup. Cleanup should run after successful execution and failure. Tests should verify that the file is removed and that cleanup remains safe if the file was never created.

### Exercise 6 — Suggested Answer

Replace undocumented dependencies where possible, add automated tests, remove sensitive output, document required options, and implement verified cleanup.

---

## 19. Final Development Checklist

Before considering an advanced module ready for review:

### Architecture
- [ ] Responsibilities are clearly separated.
- [ ] Existing Framework functionality is reused where appropriate.
- [ ] Mixins are necessary and understood.
- [ ] Method lookup and initialization behavior are understood.
- [ ] Dependencies are justified.

### Configuration
- [ ] Options use appropriate types.
- [ ] Defaults are conservative.
- [ ] Required settings are documented.
- [ ] Configuration scope is understood.
- [ ] Sensitive values are protected.

### Reliability
- [ ] Validation is explicit.
- [ ] Errors are handled appropriately.
- [ ] Cleanup is implemented where necessary.
- [ ] Stability and side effects are documented accurately.

### Quality
- [ ] Syntax checks pass.
- [ ] Automated tests pass.
- [ ] Negative cases are tested.
- [ ] Compatibility is considered.
- [ ] Documentation is complete.
- [ ] Changes are focused and reviewable.

---

## 20. Key Takeaways

- Advanced module development is primarily about architecture, integration, and maintainability.
- Mixins provide reusable behavior but introduce method lookup and configuration considerations.
- Multiple mixins must be evaluated for option, method, and initialization conflicts.
- Separation of concerns improves testability and readability.
- The module datastore is the appropriate configuration source for ordinary module development.
- Documented Framework APIs are preferable to unstable implementation details.
- Reliability, stability, and side effects must be evaluated honestly.
- Cleanup is part of responsible resource management.
- Documentation is part of the module's user interface.
- Automated testing and focused code review are essential for high-quality contributions.

---

## 21. References

1. [Metasploit Documentation — Advanced HTTP Module Development](https://docs.metasploit.com/docs/development/developing-modules/libraries/http/how-to-write-a-module-using-httpserver-and-httpclient.html)
2. [Metasploit Documentation — Datastore Options](https://docs.metasploit.com/docs/development/developing-modules/module-metadata/how-to-use-datastore-options.html)
3. [Metasploit Documentation — Module Development Guides](https://docs.metasploit.com/docs/development/developing-modules/guides/)
4. [Metasploit Documentation — Module Documentation](https://docs.metasploit.com/docs/using-metasploit/basics/module-documentation.html)
5. [Metasploit Documentation — Development Environment](https://docs.metasploit.com/docs/development/get-started/setting-up-a-metasploit-development-environment.html)
6. [Metasploit Documentation — Contribution Guidelines](https://docs.metasploit.com/docs/development/maintainers/process/guidelines-for-accepting-modules-and-enhancements.html)
7. [Ruby Documentation — Module](https://docs.ruby-lang.org/en/master/Module.html)
8. [Ruby Documentation — Object and Method Lookup](https://docs.ruby-lang.org/en/master/Object.html)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
