
# 43. Debugging and Testing

> **Metasploit Master Academy — Framework / Module Development**

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain why debugging and testing are essential to module development.
- Prepare a controlled Metasploit development environment.
- Identify common Ruby and Metasploit module errors.
- Use logs, output, and stack traces to investigate failures.
- Understand the role of RSpec in the Metasploit Framework.
- Run individual test files and selected test examples.
- Design unit, integration, and functional tests.
- Test module metadata, options, validation, and cleanup behavior.
- Document reproducible test results.

---

## 1. Introduction

A module that loads successfully is not necessarily a correct module.

It may still contain:

- Incorrect metadata.
- Invalid option definitions.
- Ruby syntax errors.
- Unexpected exceptions.
- Incorrect return values.
- Resource cleanup problems.
- Behavior that differs from its documentation.

Testing helps identify these problems before a module is used in an authorized environment.

Debugging is the process of investigating unexpected behavior. Testing is the process of systematically checking whether expected behavior is maintained.

These activities complement each other:

| Activity | Purpose |
|---|---|
| Debugging | Find and understand the cause of a problem |
| Unit testing | Verify an isolated component |
| Integration testing | Verify interactions between components |
| Functional testing | Verify observable module behavior |
| Regression testing | Ensure previous functionality still works |
| Static checks | Detect issues without executing the module |

The official Metasploit development documentation recommends writing tests for contributions and provides an RSpec-based testing workflow. [Reference](https://docs.metasploit.com/docs/development/get-started/setting-up-a-metasploit-development-environment.html)

---

## 2. Development Environment

A reproducible development environment is the foundation of reliable testing.

Metasploit is a Ruby-based framework with dependencies managed through Bundler.

### 2.1 Verify the Ruby version

From the Metasploit repository:

```bash
cat .ruby-version
ruby -v
```

The installed Ruby version should match the version specified by the repository.

Do not assume that the version used by an older tutorial is still correct.

### 2.2 Install dependencies

From the repository directory:

```bash
gem install bundler
bundle install
```

Bundler installs the dependencies specified by the project.

If installation fails:

1. Read the complete error message.
2. Identify the failing gem.
3. Check whether a required system dependency is missing.
4. Verify the Ruby version.
5. Retry after correcting the underlying problem.

Avoid randomly upgrading dependencies because that can introduce additional compatibility problems.

### 2.3 Verify the development environment

A basic environment check:

```bash
ruby -v
bundle -v
bundle check
```

Expected result:

- Ruby is available.
- Bundler is available.
- Required dependencies are installed.

### 2.4 Repository structure

The following directories are particularly relevant:

| Directory | Purpose |
|---|---|
| `modules/` | Framework modules |
| `lib/` | Framework libraries |
| `spec/` | RSpec tests |
| `test/` | Additional test-related resources |
| `documentation/` | Module documentation |

The exact structure may evolve between Framework versions.

---

## 3. Understanding Errors

Not every failure is caused by the same layer.

A useful debugging process begins by identifying the category of the error.

### 3.1 Syntax errors

Syntax errors occur when Ruby cannot parse source code.

Example:

```ruby
def calculate_total(value)
  value * 2
```

The method is missing its closing `end`.

Correct version:

```ruby
def calculate_total(value)
  value * 2
end
```

Ruby syntax can be checked without executing the file:

```bash
ruby -c path/to/example.rb
```

A successful check reports:

```text
Syntax OK
```

### 3.2 Name errors

A `NameError` commonly indicates that Ruby cannot resolve a referenced constant or method name.

Example:

```ruby
puts project_nam
```

If the intended variable is `project_name`, the misspelled reference can cause a failure.

Debugging approach:

1. Locate the referenced name.
2. Check its spelling.
3. Confirm where it is defined.
4. Confirm that the required namespace or library is available.

### 3.3 Type errors

A `TypeError` occurs when an operation receives an incompatible value.

Example:

```ruby
count = '5'
result = count + 2
```

The string and integer cannot be combined using this operation.

A corrected version:

```ruby
count = '5'.to_i
result = count + 2
```

However, conversion should not replace validation. A value should be checked before conversion when incorrect input could produce misleading results.

### 3.4 Argument errors

An `ArgumentError` commonly indicates that a method received an unexpected number or form of arguments.

Example:

```ruby
def display_message(message)
  puts message
end

display_message
```

The method requires one argument, but none was supplied.

### 3.5 Runtime errors

Runtime errors occur while a program is executing.

Examples include:

- Accessing an unavailable resource.
- Calling an undefined method.
- Encountering an unexpected `nil` value.
- Receiving an unexpected external dependency response.

Runtime errors require examination of the execution context.

---

## 4. Reading Stack Traces

A stack trace describes the sequence of method calls associated with an exception.

Example:

```text
NoMethodError: undefined method `upcase' for nil

example.rb:12:in `format_name'
example.rb:20:in `run'
```

The important information includes:

| Element | Meaning |
|---|---|
| Exception class | Type of error |
| Error message | Description of the failure |
| File name | Source file containing the relevant code |
| Line number | Location associated with the error |
| Method name | Method in which the failure occurred |

### 4.1 A practical investigation process

When reading a stack trace:

1. Start with the exception class.
2. Read the error message carefully.
3. Locate the first relevant application or module frame.
4. Open the source file at the indicated line.
5. Inspect the values used by that statement.
6. Trace backwards to find where those values originated.
7. Reproduce the issue with the smallest possible test.

Do not immediately modify the line where the exception occurred.

The underlying problem may have been introduced earlier.

### 4.2 Example: unexpected nil value

Problematic code:

```ruby
def format_name(name)
  name.upcase
end

puts format_name(nil)
```

The method assumes that `name` is always a string.

A defensive implementation:

```ruby
def format_name(name)
  raise ArgumentError, 'Name must be a string' unless name.is_a?(String)

  name.upcase
end
```

This produces a clearer error and makes the method's expectations explicit.

---

## 5. Logging and Diagnostic Output

Logging provides information about application behavior.

Metasploit modules commonly use Framework output methods.

Examples include:

```ruby
print_status('Processing started')
print_good('Validation completed')
print_warning('Optional configuration is missing')
print_error('Configuration is invalid')
vprint_status('Detailed diagnostic information')
```

### 5.1 Output method purposes

| Method | Intended use |
|---|---|
| `print_status` | General status information |
| `print_good` | Positive result |
| `print_warning` | Warning or noteworthy condition |
| `print_error` | Error condition |
| `vprint_status` | Verbose diagnostic information |

These methods help communicate module behavior to the user.

### 5.2 Logging best practices

Good diagnostic output should:

- Be concise.
- Describe meaningful state changes.
- Identify errors clearly.
- Avoid printing secrets.
- Avoid exposing unnecessary personal information.
- Distinguish normal status messages from errors.

Poor diagnostic output:

```ruby
print_status('Something happened')
```

Better:

```ruby
print_status('Local configuration validation started')
```

### 5.3 Avoid excessive logging

Excessive logs make important information harder to find.

Use verbose output for details that are useful during troubleshooting but unnecessary during ordinary operation.

---

## 6. Exception Handling

Ruby provides `begin`, `rescue`, `else`, and `ensure` for exception handling.

Example:

```ruby
begin
  result = Integer('42')
  puts result
rescue ArgumentError => e
  warn "Invalid integer: #{e.message}"
ensure
  puts 'Validation attempt completed'
end
```

### 6.1 begin

Starts a protected block.

### 6.2 rescue

Handles a matching exception.

### 6.3 else

Runs when the protected block completes without an exception.

### 6.4 ensure

Runs whether the block succeeds or fails.

### 6.5 Cleanup responsibilities

Cleanup is important when a module allocates resources.

Examples include:

- Temporary files.
- Local test artifacts.
- Open file handles.
- Test fixtures.
- Temporary application state.

A cleanup routine should be safe to execute even when an earlier operation fails.

Do not silently suppress every exception. Broad exception handling can hide defects and make debugging harder.

---

## 7. RSpec Fundamentals

Metasploit uses RSpec for automated testing.

RSpec is a Ruby testing framework that organizes tests into descriptive examples.

A basic RSpec structure:

```ruby
RSpec.describe 'ProjectNameValidator' do
  describe '#valid?' do
    it 'accepts a valid project name' do
      expect('Academy_Project').to match(/\A[A-Za-z0-9_-]+\z/)
    end
  end
end
```

### 7.1 Main RSpec components

| Component | Purpose |
|---|---|
| `RSpec.describe` | Defines the subject or test group |
| `describe` | Groups related examples |
| `context` | Describes a specific situation |
| `it` | Defines an individual test example |
| `expect` | Declares an expectation |
| `eq` | Checks equality |
| `be_truthy` | Checks truthy behavior |
| `be_falsey` | Checks falsey behavior |
| `raise_error` | Checks exception behavior |

### 7.2 Descriptive test names

Good:

```ruby
it 'rejects an empty project name' do
```

Poor:

```ruby
it 'test 1' do
```

Every example should communicate the expected behavior.

The Metasploit development guidance emphasizes human-readable test descriptions. [Reference](https://docs.metasploit.com/docs/development/get-started/setting-up-a-metasploit-development-environment.html)

---

## 8. Writing a Simple RSpec Test

Consider this standalone Ruby class:

```ruby
class ProjectNameValidator
  def valid?(name)
    return false unless name.is_a?(String)
    return false if name.empty?

    name.match?(/\A[A-Za-z0-9_-]+\z/)
  end
end
```

The class validates a local project name.

### 8.1 Test file

Create:

```text
spec/project_name_validator_spec.rb
```

Example:

```ruby
require_relative '../../project_name_validator'

RSpec.describe ProjectNameValidator do
  subject(:validator) { described_class.new }

  describe '#valid?' do
    it 'accepts a valid project name' do
      expect(validator.valid?('Academy_Project')).to be(true)
    end

    it 'rejects an empty name' do
      expect(validator.valid?('')).to be(false)
    end

    it 'rejects a name containing spaces' do
      expect(validator.valid?('Academy Project')).to be(false)
    end

    it 'rejects a non-string value' do
      expect(validator.valid?(42)).to be(false)
    end
  end
end
```

The relative `require` path assumes the example class is located at the repository root. Adjust it to match your actual project structure.

### 8.2 What the tests verify

| Test | Expected result |
|---|---|
| Valid name | Accepted |
| Empty name | Rejected |
| Name containing spaces | Rejected |
| Integer input | Rejected |

### 8.3 Why multiple tests matter

Testing only a valid input is insufficient.

A reliable test suite should include both expected and unexpected input.

---

## 9. Running RSpec Tests

From the Metasploit repository, use Bundler to run RSpec.

### 9.1 Run the test suite

```bash
bundle exec rspec
```

This runs the RSpec suite.

For large repositories, running the entire suite can take significant time.

### 9.2 Run one test file

```bash
bundle exec rspec spec/path/to/example_spec.rb
```

This is useful when developing or debugging a specific component.

### 9.3 Run one example by line number

```bash
bundle exec rspec spec/path/to/example_spec.rb:42
```

This executes the example associated with the specified line.

### 9.4 Read the test output

RSpec output helps identify:

- Passed examples.
- Failed examples.
- Pending examples.
- Exception messages.
- Source locations.

When a test fails, read the failure message before changing the implementation.

The official development guide documents these test commands. [Reference](https://docs.metasploit.com/docs/development/get-started/setting-up-a-metasploit-development-environment.html)

---

## 10. Types of Tests

Different test types answer different questions.

### 10.1 Unit tests

Unit tests verify an isolated component.

Examples:

- A Ruby validation method.
- A metadata transformation.
- A helper method.
- A local parser.

Characteristics:

- Small scope.
- Fast execution.
- Controlled inputs.
- Predictable results.

### 10.2 Integration tests

Integration tests verify interactions between components.

Examples:

- A module using a shared Framework library.
- An option definition interacting with the datastore.
- A component using a test database.

Integration tests help identify problems that isolated unit tests may not reveal.

### 10.3 Functional tests

Functional tests verify observable behavior.

For a module, they may check:

- Whether the module loads.
- Whether its options are registered.
- Whether validation behaves as expected.
- Whether its documented result matches actual behavior.

Metasploit also contains module functional tests under `spec/modules/`. [Reference](https://github.com/rapid7/metasploit-framework/blob/master/AGENTS.md)

### 10.4 Regression tests

Regression tests protect against previously fixed defects.

Suppose a validator previously accepted an invalid value.

After correcting the implementation, add a test that reproduces the original defect.

The test should continue passing in future changes.

### 10.5 Static checks

Static checks inspect code without executing the module's functional behavior.

Examples:

```bash
ruby -c path/to/module.rb
```

Other checks may include:

- Linting.
- Formatting.
- Dependency checks.
- Code review.
- Metadata inspection.

Static checks complement automated tests; they do not replace them.

---

## 11. Testing Metasploit Modules

Module tests should verify the module's contract.

A module contract includes:

- Metadata.
- Options.
- Validation.
- Expected return behavior.
- Error handling.
- Resource management.
- Cleanup behavior.

### 11.1 Metadata checks

Verify that important metadata is present and meaningful.

Examples:

- Module name.
- Description.
- Author.
- License.
- References.
- Platform and architecture where applicable.
- Stability, side effects, and reliability notes where required.

### 11.2 Option checks

Verify:

- Expected options are registered.
- Required options are identified correctly.
- Defaults are sensible.
- Option types match their intended values.
- Invalid values are rejected.

### 11.3 Check behavior

For modules that implement a `check` method, verify that its result accurately represents the state being checked.

Do not treat an inconclusive result as proof that a condition exists or does not exist.

### 11.4 Cleanup checks

Verify that temporary resources are released.

For example:

- Temporary files are removed.
- Local test state is reset.
- Resources are not left open.
- Repeated test execution does not produce unexpected state.

---

## 12. Metasploit Test Modules

Metasploit provides internal test modules intended for developers.

They are not intended for normal operational use.

The official documentation explains that these modules can be loaded for development verification:

```text
msf > loadpath test/modules
```

After loading, they can be searched within the console.

Use these modules to understand the Framework's testing facilities, not as a substitute for a proper test suite.

Reference: [Loading Test Modules](https://docs.metasploit.com/docs/development/quality/loading-test-modules.html)

---

## 13. Reproducible Testing

A test result is much more useful when another developer can reproduce it.

Record the following information:

| Field | Example |
|---|---|
| Framework version | Current Git revision |
| Ruby version | Output of `ruby -v` |
| Operating system | Ubuntu version |
| Test command | Exact RSpec command |
| Test file | Relative file path |
| Expected result | What should happen |
| Actual result | What happened |
| Environment notes | Relevant dependencies or configuration |

### 13.1 Why environment details matter

A failure may be caused by:

- Ruby version differences.
- Dependency differences.
- Missing system packages.
- Incorrect environment variables.
- Database configuration.
- Operating-system differences.

Without environment information, reproducing the issue becomes difficult.

### 13.2 Record the exact command

Prefer:

```text
bundle exec rspec spec/modules/example_spec.rb
```

over:

```text
I ran the tests.
```

The exact command helps another developer repeat the same check.

---

## 14. Debugging Workflow

Use a consistent workflow instead of making random changes.

```text
Unexpected Behavior
        |
        v
Reproduce the Problem
        |
        v
Read the Error / Test Output
        |
        v
Identify the Relevant Component
        |
        v
Inspect Inputs and State
        |
        v
Find the Root Cause
        |
        v
Apply a Minimal Fix
        |
        v
Run Focused Tests
        |
        v
Run Related Regression Tests
        |
        v
Document the Result
```

### 14.1 Reproduce

A problem that cannot be reproduced is difficult to investigate.

Record:

- Initial state.
- Input values.
- Exact command.
- Expected behavior.
- Actual behavior.

### 14.2 Isolate

Determine whether the problem belongs to:

- Ruby syntax.
- Module metadata.
- Option registration.
- Datastore values.
- Framework APIs.
- External dependencies.
- Test configuration.

### 14.3 Fix minimally

Avoid changing unrelated components.

A small, focused fix is easier to review and test.

### 14.4 Verify

After applying a fix:

1. Run the test that originally failed.
2. Run related tests.
3. Run syntax checks where appropriate.
4. Review the final changes.
5. Document the result.

---

## 15. Common Testing Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Testing only valid input | Invalid input may still break the module | Include negative tests |
| Ignoring test failures | Defects remain undetected | Investigate every relevant failure |
| Testing only manually | Results may not be reproducible | Automate repeatable checks |
| Using vague test names | Failures are harder to understand | Use descriptive examples |
| Changing multiple components at once | Root cause becomes unclear | Make focused changes |
| Skipping cleanup checks | Tests may leave unwanted state | Verify cleanup behavior |
| Ignoring environment versions | Results may differ across systems | Record environment details |
| Suppressing exceptions | Real defects may be hidden | Handle expected errors specifically |

---

## 16. Safe Practical Lab

This lab uses a standalone Ruby class and RSpec.

It does not execute Metasploit modules against remote systems or perform exploitation.

### Step 1 — Create the project

```text
debugging-lab/
├── project_name_validator.rb
└── spec/
    └── project_name_validator_spec.rb
```

### Step 2 — Implement the validator

`project_name_validator.rb`:

```ruby
class ProjectNameValidator
  def valid?(name)
    return false unless name.is_a?(String)
    return false if name.strip.empty?

    name.match?(/\A[A-Za-z0-9_-]+\z/)
  end
end
```

### Step 3 — Create the tests

`spec/project_name_validator_spec.rb`:

```ruby
require_relative '../project_name_validator'

RSpec.describe ProjectNameValidator do
  subject(:validator) { described_class.new }

  describe '#valid?' do
    it 'accepts a valid project name' do
      expect(validator.valid?('Metasploit_Academy')).to be(true)
    end

    it 'rejects an empty project name' do
      expect(validator.valid?('')).to be(false)
    end

    it 'rejects a whitespace-only project name' do
      expect(validator.valid?('   ')).to be(false)
    end

    it 'rejects spaces inside the name' do
      expect(validator.valid?('Metasploit Academy')).to be(false)
    end

    it 'rejects a non-string value' do
      expect(validator.valid?(123)).to be(false)
    end
  end
end
```

### Step 4 — Run the tests

If RSpec is installed in the environment:

```bash
rspec spec/project_name_validator_spec.rb
```

For a project using Bundler:

```bash
bundle exec rspec spec/project_name_validator_spec.rb
```

### Step 5 — Introduce a controlled defect

Temporarily change:

```ruby
return false if name.strip.empty?
```

to:

```ruby
return false if name.empty?
```

The whitespace-only test should now fail.

### Step 6 — Investigate and repair

Read the failed expectation.

Restore the correct implementation:

```ruby
return false if name.strip.empty?
```

Run the test again.

### Expected learning outcome

You have practiced:

- Reproducing a defect.
- Reading an RSpec failure.
- Identifying the root cause.
- Applying a minimal fix.
- Verifying the repair.

---

## 17. Practical Exercises

### Exercise 1 — Classify the Error

Identify the likely error category.

| Situation | Your answer |
|---|---|
| Ruby cannot parse a missing `end` | ? |
| An undefined variable is referenced | ? |
| A string is used where an integer is expected | ? |
| A method receives too few arguments | ? |
| A method receives an unexpected `nil` value | ? |

### Exercise 2 — Read the Stack Trace

Given:

```text
NoMethodError: undefined method `upcase' for nil

validator.rb:8:in `format_name'
validator.rb:15:in `run'
```

Answer:

1. What is the exception type?
2. Which method contains the relevant failure?
3. What value is unexpected?
4. What should you inspect first?

### Exercise 3 — Design RSpec Tests

Write three tests for a method that accepts only positive integers.

Include:

- One valid value.
- Zero.
- A negative value.

### Exercise 4 — Testing Strategy

A module loads correctly but has incorrect option defaults.

Which testing category or categories would help detect this problem?

Explain your answer.

### Exercise 5 — Reproducibility

Write a short test report containing:

- Ruby version.
- Framework revision.
- Test command.
- Test file.
- Expected result.
- Actual result.

### Exercise 6 — Root Cause Analysis

A test fails after a developer changes a shared helper method.

Explain why testing only the modified module may be insufficient.

---

## 18. Knowledge Check

**1. What is the primary purpose of debugging?**

A. Add more module options  
B. Investigate and identify the cause of unexpected behavior  
C. Change the Framework version  
D. Generate documentation automatically

**2. Which command checks Ruby syntax without executing the file?**

A. `ruby -c file.rb`  
B. `ruby --run file.rb`  
C. `bundle install file.rb`  
D. `rspec -c file.rb`

**3. What does a stack trace provide?**

A. Only the module name  
B. A sequence of calls associated with an exception  
C. A list of installed gems  
D. A list of available payloads

**4. Which framework is used for automated testing in Metasploit?**

A. Jest  
B. PHPUnit  
C. RSpec  
D. JUnit

**5. Which command runs one RSpec file?**

A. `bundle exec rspec spec/path/to/file_spec.rb`  
B. `ruby install spec/path/to/file_spec.rb`  
C. `msfconsole --test`  
D. `bundle run test`

**6. What is a unit test?**

A. A test of an isolated component  
B. A test of the entire operating system  
C. A network inventory operation  
D. A documentation review

**7. What is the purpose of a regression test?**

A. Measure network speed  
B. Ensure a previously fixed defect does not return  
C. Install Ruby dependencies  
D. Change module metadata

**8. Why are descriptive RSpec examples important?**

A. They make the test suite execute without Ruby  
B. They make test intent and failures easier to understand  
C. They replace assertions  
D. They eliminate the need for documentation

**9. What is the purpose of an `ensure` block in Ruby?**

A. It executes only when no exception occurs  
B. It provides cleanup code that runs whether an exception occurs or not  
C. It defines a new class  
D. It suppresses all exceptions

**10. Why should test environment details be recorded?**

A. To make test reports longer  
B. To help reproduce and investigate results  
C. To avoid writing tests  
D. To replace source control

---

## 19. Answer Key

| Question | Answer |
|---|---|
| Exercise 1 — Missing `end` | Syntax error |
| Exercise 1 — Undefined variable | Name error |
| Exercise 1 — Incompatible types | Type error |
| Exercise 1 — Too few arguments | Argument error |
| Exercise 1 — Unexpected `nil` | Often a `NoMethodError` |
| Q1 | B |
| Q2 | A |
| Q3 | B |
| Q4 | C |
| Q5 | A |
| Q6 | A |
| Q7 | B |
| Q8 | B |
| Q9 | B |
| Q10 | B |

### Exercise 2 — Suggested Answers

1. `NoMethodError`.
2. `format_name`.
3. The receiver of `upcase` is `nil`.
4. Inspect where the value passed to `format_name` is created and why it is `nil`.

### Exercise 3 — Suggested Test Cases

- Positive integer: accepted.
- Zero: rejected.
- Negative integer: rejected.

### Exercise 4 — Suggested Answer

Unit or module-level tests can verify option definitions and defaults. The appropriate scope depends on how the options are registered and how the module is loaded.

### Exercise 5 — Suggested Report

```text
Test Report
-----------
Ruby Version: [ruby -v output]
Framework Revision: [Git commit]
Command: bundle exec rspec spec/example_spec.rb
Test File: spec/example_spec.rb
Expected: All examples pass
Actual: [Observed result]
```

### Exercise 6 — Suggested Answer

A shared helper may be used by multiple modules. Its change can introduce regressions in components that were not directly modified. Related tests should therefore be considered.

---

## 20. Key Takeaways

- Debugging identifies the causes of unexpected behavior.
- Reproducible environments make test results more reliable.
- Stack traces provide valuable information about failures.
- RSpec is a central part of Metasploit's automated testing workflow.
- Unit, integration, functional, and regression tests have different purposes.
- Module tests should verify metadata, options, validation, and cleanup where applicable.
- Test failures should be investigated rather than ignored.
- Small, focused fixes are easier to verify.
- Test reports should include enough information to reproduce the result.
- Reliable module development requires both implementation and verification.

---

## 21. References

1. [Metasploit — Setting Up a Development Environment](https://docs.metasploit.com/docs/development/get-started/setting-up-a-metasploit-development-environment.html)
2. [Metasploit — Loading Test Modules](https://docs.metasploit.com/docs/development/quality/loading-test-modules.html)
3. [Metasploit — Development Documentation](https://docs.metasploit.com/)
4. [Metasploit Framework — AGENTS.md](https://github.com/rapid7/metasploit-framework/blob/master/AGENTS.md)
5. [RSpec Documentation](https://rspec.info/documentation/)
6. [Ruby Documentation](https://docs.ruby-lang.org/en/)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
