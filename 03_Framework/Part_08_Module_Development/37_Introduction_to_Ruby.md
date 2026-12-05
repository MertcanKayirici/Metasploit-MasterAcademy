
# 37. Introduction to Ruby

## 1. Introduction

Ruby is a dynamic, object-oriented programming language used extensively within the Metasploit Framework.

Metasploit modules are primarily implemented in Ruby. Understanding Ruby is therefore an important step toward understanding the Framework's internal architecture and developing custom modules.

You do not need to become an expert Ruby developer before studying Metasploit module development. However, you should understand the language features commonly used throughout the Framework.

This lesson introduces the Ruby fundamentals needed for the upcoming module development lessons.

### Learning Objectives

By the end of this lesson, you should understand:

- What Ruby is and why Metasploit uses it.
- Ruby syntax and program structure.
- Variables and data types.
- Strings, arrays, and hashes.
- Conditional statements.
- Loops and iteration.
- Methods and parameters.
- Classes and objects.
- Modules and namespaces.
- Exception handling.
- Basic Ruby conventions used in Metasploit.

---

## 2. What Is Ruby?

Ruby is a high-level, interpreted, dynamically typed, object-oriented programming language.

It was designed to make programming expressive and readable.

### Key Characteristics

| Characteristic | Description |
|---|---|
| Interpreted | Ruby code is executed by the Ruby runtime |
| Dynamic typing | Variable types do not need explicit declarations |
| Object-oriented | Everything is treated as an object |
| Flexible syntax | Supports multiple programming styles |
| Automatic memory management | The runtime manages memory allocation and reclamation |
| Open source | Ruby is freely available |
| Metaprogramming | Programs can inspect and modify aspects of their own structure |

### Why Does Metasploit Use Ruby?

Ruby provides several useful capabilities for the Framework:

- Readable module implementations.
- Flexible object-oriented architecture.
- Reusable libraries.
- Dynamic module loading.
- Extensible application components.
- Integration with networking and system libraries.

Metasploit uses Ruby to implement modules, Framework components, and automation logic.

---

## 3. Ruby Installation and Environment

Ruby code runs through the Ruby interpreter.

### Check Ruby Version

```bash
ruby --version
```

Example output:

```text
ruby 3.x.x
```

The exact version depends on the installed environment.

### Check Ruby Executable

```bash
which ruby
```

On Windows:

```powershell
where.exe ruby
```

### Execute a Ruby File

Create a file:

`hello.rb`

```ruby
puts "Hello, Ruby!"
```

Run:

```bash
ruby hello.rb
```

Expected output:

```text
Hello, Ruby!
```

### Interactive Ruby

Ruby provides an interactive environment called IRB.

Start it with:

```bash
irb
```

Example:

```ruby
puts "Learning Ruby"
```

Expected output:

```text
Learning Ruby
```

Exit IRB:

```ruby
exit
```

### Ruby and Metasploit Compatibility

Metasploit depends on a specific Ruby environment and a collection of Ruby gems.

When working with Metasploit:

- Prefer the Ruby environment supplied by the Metasploit installation.
- Do not replace Framework dependencies with arbitrary system-wide gem versions.
- Check the Framework's supported Ruby version.
- Test custom code in an isolated development environment.

Useful commands:

```bash
msfconsole --version
ruby --version
```

These commands report the Framework and system Ruby versions respectively. They do not necessarily prove that both commands use the same Ruby installation.

---

## 4. Ruby Syntax Fundamentals

Ruby syntax is designed to be readable.

### Example

```ruby
name = "Metasploit"
version = 6

puts name
puts version
```

Output:

```text
Metasploit
6
```

### Important Syntax Rules

- Ruby statements generally do not require semicolons.
- Indentation improves readability.
- Blocks commonly use `do ... end`.
- Conditional structures use `if`, `elsif`, and `else`.
- Comments begin with `#`.
- Ruby is case-sensitive.

### Comments

Single-line comment:

```ruby
# This is a Ruby comment

puts "Hello"
```

Comments can explain the purpose of a code section.

### Multi-line Documentation Comments

Ruby also supports documentation-oriented comment conventions, including RDoc-style comments.

Example:

```ruby
# Displays a framework status message.
#
# @return [String] the status description
def status_message
  "Framework is ready"
end
```

---

## 5. Variables

Variables store references to values.

Ruby does not require explicit variable type declarations.

### Example

```ruby
name = "Metasploit"
version = 6
active = true

puts name
puts version
puts active
```

### Variable Naming Conventions

| Variable Type | Convention | Example |
|---|---|---|
| Local variable | lowercase with underscores | `host_name` |
| Instance variable | starts with `@` | `@target` |
| Class variable | starts with `@@` | `@@counter` |
| Global variable | starts with `$` | `$debug_mode` |
| Constant | uppercase | `DEFAULT_PORT` |

### Local Variables

```ruby
framework_name = "Metasploit"
module_count = 10

puts framework_name
puts module_count
```

### Instance Variables

Instance variables belong to an object.

```ruby
class LabEnvironment
  def initialize(name)
    @name = name
  end

  def display_name
    puts @name
  end
end

lab = LabEnvironment.new("Training Lab")
lab.display_name
```

Output:

```text
Training Lab
```

### Constants

```ruby
DEFAULT_TIMEOUT = 30

puts DEFAULT_TIMEOUT
```

Constants are conventionally written in uppercase.

Ruby permits some constant reassignment, but doing so produces warnings and is generally discouraged.

---

## 6. Data Types

Ruby provides several built-in data types.

### 6.1 String

A string represents text.

```ruby
tool = "Metasploit"
description = 'Security testing framework'

puts tool
puts description
```

Both single and double quotation marks can create strings.

Double-quoted strings support interpolation and escape sequences.

### 6.2 Integer

Integers represent whole numbers.

```ruby
port = 443
count = 25

puts port
puts count
```

### 6.3 Float

Floats represent decimal numbers.

```ruby
timeout = 2.5
percentage = 99.9

puts timeout
puts percentage
```

### 6.4 Boolean

Ruby uses:

- `true`
- `false`

Example:

```ruby
database_connected = true

if database_connected
  puts "Database is available"
end
```

### 6.5 Nil

`nil` represents the absence of a value.

```ruby
result = nil

puts result.nil?
```

Output:

```text
true
```

### 6.6 Symbol

Symbols are immutable identifiers commonly used as keys and labels.

```ruby
status = :active

puts status
puts status.class
```

Output:

```text
active
Symbol
```

### Type Inspection

Ruby provides the `class` method.

```ruby
name = "Ruby"
port = 443
enabled = true

puts name.class
puts port.class
puts enabled.class
```

---

## 7. Strings

Strings are frequently used in Metasploit for descriptions, messages, paths, and module information.

### String Interpolation

```ruby
tool = "Metasploit"
version = 6

message = "#{tool} version #{version}"

puts message
```

Output:

```text
Metasploit version 6
```

### String Concatenation

```ruby
first = "Metasploit"
second = "Framework"

combined = first + " " + second

puts combined
```

### Common String Methods

| Method | Purpose |
|---|---|
| `length` | Returns string length |
| `upcase` | Converts text to uppercase |
| `downcase` | Converts text to lowercase |
| `strip` | Removes surrounding whitespace |
| `include?` | Checks whether text contains a substring |
| `start_with?` | Checks the beginning of a string |
| `end_with?` | Checks the ending of a string |
| `empty?` | Checks whether the string is empty |

Example:

```ruby
name = "  Metasploit  "

puts name.strip
puts name.upcase
puts name.length
puts name.include?("Meta")
```

### String Interpolation vs Concatenation

```ruby
name = "Ruby"

puts "Learning #{name}"
puts "Learning " + name
```

Both produce:

```text
Learning Ruby
```

Interpolation is often more readable when combining several values.

---

## 8. Arrays

An array stores an ordered collection of elements.

### Creating an Array

```ruby
tools = ["Nmap", "Burp Suite", "Metasploit"]

puts tools
```

### Accessing Elements

Ruby arrays use zero-based indexing.

```ruby
tools = ["Nmap", "Burp Suite", "Metasploit"]

puts tools[0]
puts tools[1]
puts tools[2]
```

Output:

```text
Nmap
Burp Suite
Metasploit
```

### Common Array Methods

| Method | Purpose |
|---|---|
| `length` | Returns element count |
| `first` | Returns the first element |
| `last` | Returns the last element |
| `push` | Adds an element |
| `pop` | Removes the last element |
| `include?` | Checks whether an element exists |
| `each` | Iterates over elements |
| `empty?` | Checks whether the array is empty |
| `sort` | Returns a sorted array |

### Adding Elements

```ruby
tools = ["Nmap", "Burp Suite"]

tools.push("Metasploit")

puts tools
```

### Iterating Through an Array

```ruby
tools = ["Nmap", "Burp Suite", "Metasploit"]

tools.each do |tool|
  puts tool
end
```

Output:

```text
Nmap
Burp Suite
Metasploit
```

### Practical Example: Display Laboratory Tools

```ruby
tools = [
  "Nmap",
  "Wireshark",
  "Burp Suite",
  "Metasploit"
]

puts "Laboratory tools:"

tools.each do |tool|
  puts "- #{tool}"
end
```

---

## 9. Hashes

A hash stores key-value pairs.

Hashes are particularly important in Metasploit because module configuration and metadata frequently use structured key-value information.

### Creating a Hash

```ruby
module_info = {
  name: "Example Module",
  category: "auxiliary",
  version: "1.0"
}
```

### Accessing Values

```ruby
puts module_info[:name]
puts module_info[:category]
puts module_info[:version]
```

### Adding a Value

```ruby
module_info[:author] = "Developer"

puts module_info[:author]
```

### Iterating Through a Hash

```ruby
module_info.each do |key, value|
  puts "#{key}: #{value}"
end
```

### Common Hash Methods

| Method | Purpose |
|---|---|
| `keys` | Returns all keys |
| `values` | Returns all values |
| `length` | Returns number of pairs |
| `key?` | Checks whether a key exists |
| `value?` | Checks whether a value exists |
| `fetch` | Retrieves a value with optional fallback |
| `each` | Iterates through key-value pairs |

### Safe Value Retrieval

```ruby
module_info = {
  name: "Example Module"
}

author = module_info.fetch(:author, "Unknown")

puts author
```

Output:

```text
Unknown
```

The second argument supplies a fallback when the key is missing.

---

## 10. Conditional Statements

Conditional statements allow a program to make decisions.

### If Statement

```ruby
database_connected = true

if database_connected
  puts "Database connected"
end
```

### If and Else

```ruby
database_connected = false

if database_connected
  puts "Database connected"
else
  puts "Database unavailable"
end
```

### If, Elsif, and Else

```ruby
status = "ready"

if status == "ready"
  puts "Environment ready"
elsif status == "testing"
  puts "Environment is being tested"
else
  puts "Unknown environment state"
end
```

### Unless

`unless` executes a block when a condition is false.

```ruby
database_connected = false

unless database_connected
  puts "Database connection is missing"
end
```

### Comparison Operators

| Operator | Meaning |
|---|---|
| `==` | Equal |
| `!=` | Not equal |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |
| `eql?` | Checks value and type equality |
| `equal?` | Checks object identity |

### Logical Operators

| Operator | Meaning |
|---|---|
| `&&` | Logical AND |
| `\|\|` | Logical OR |
| `!` | Logical NOT |

Example:

```ruby
database_connected = true
workspace_selected = true

if database_connected && workspace_selected
  puts "Preconditions satisfied"
end
```

### Important: Assignment vs Comparison

```ruby
status = "ready"
```

Assignment stores a value.

```ruby
status == "ready"
```

Comparison checks whether two values are equal.

Confusing these operators can produce unexpected behavior.

---

## 11. Loops and Iteration

Loops allow repeated execution of code.

### 11.1 Each

`each` is commonly used to iterate over collections.

```ruby
ports = [80, 443, 8080]

ports.each do |port|
  puts "Recorded port: #{port}"
end
```

### 11.2 Times

```ruby
5.times do |number|
  puts "Iteration: #{number}"
end
```

### 11.3 While

```ruby
counter = 0

while counter < 3
  puts counter
  counter += 1
end
```

### 11.4 Until

`until` continues while the condition remains false.

```ruby
counter = 0

until counter >= 3
  puts counter
  counter += 1
end
```

### 11.5 For

```ruby
for number in [1, 2, 3]
  puts number
end
```

### Break and Next

`break` exits a loop.

`next` skips the current iteration.

```ruby
tools = ["Nmap", "Burp Suite", "Metasploit"]

tools.each do |tool|
  next if tool == "Burp Suite"

  puts tool
end
```

Output:

```text
Nmap
Metasploit
```

### Practical Example: Review Inventory Records

```ruby
inventory = [
  { name: "Lab Server A", status: "online" },
  { name: "Lab Server B", status: "offline" },
  { name: "Lab Server C", status: "online" }
]

inventory.each do |record|
  puts "#{record[:name]}: #{record[:status]}"
end
```

This example processes a local collection of synthetic inventory records.

---

## 12. Methods

Methods organize reusable logic.

### Defining a Method

```ruby
def display_message
  puts "Welcome to Ruby"
end

display_message
```

### Methods with Parameters

```ruby
def greet(name)
  puts "Hello, #{name}"
end

greet("Developer")
```

### Methods with Return Values

Ruby returns the value of the last evaluated expression by default.

```ruby
def calculate_total(first, second)
  first + second
end

result = calculate_total(10, 20)

puts result
```

Output:

```text
30
```

### Explicit Return

```ruby
def calculate_total(first, second)
  return first + second
end
```

Both approaches are valid.

### Default Parameters

```ruby
def display_status(status = "unknown")
  puts "Status: #{status}"
end

display_status
display_status("ready")
```

### Keyword Arguments

Keyword arguments make method calls more descriptive.

```ruby
def create_record(name:, status:)
  puts "Name: #{name}"
  puts "Status: #{status}"
end

create_record(
  name: "Lab Server",
  status: "active"
)
```

### Why Methods Matter in Metasploit

Methods help developers:

- Separate module responsibilities.
- Reuse validation logic.
- Organize configuration.
- Reduce duplicate code.
- Improve readability.
- Simplify testing.

---

## 13. Classes and Objects

Ruby is an object-oriented language.

A class defines the structure and behavior of objects.

An object is an instance of a class.

### Creating a Class

```ruby
class Laboratory
  def initialize(name)
    @name = name
  end

  def display
    puts "Laboratory: #{@name}"
  end
end
```

### Creating an Object

```ruby
lab = Laboratory.new("Training Environment")

lab.display
```

Output:

```text
Laboratory: Training Environment
```

### Understanding initialize

`initialize` is called when a new object is created.

```ruby
lab = Laboratory.new("Training Environment")
```

The supplied argument is passed to `initialize`.

### Instance Methods

```ruby
class Laboratory
  def status
    "Ready"
  end
end

lab = Laboratory.new

puts lab.status
```

### Accessors

Ruby provides accessor methods to simplify attribute access.

```ruby
class Laboratory
  attr_accessor :name

  def initialize(name)
    @name = name
  end
end

lab = Laboratory.new("Training Lab")

puts lab.name

lab.name = "Updated Training Lab"

puts lab.name
```

### Accessor Types

| Method | Purpose |
|---|---|
| `attr_reader` | Defines a getter |
| `attr_writer` | Defines a setter |
| `attr_accessor` | Defines both getter and setter |

---

## 14. Inheritance

Inheritance allows one class to reuse behavior from another class.

### Example

```ruby
class BaseTool
  def initialize(name)
    @name = name
  end

  def display_name
    puts @name
  end
end

class SecurityTool < BaseTool
  def category
    puts "Security Testing"
  end
end

tool = SecurityTool.new("Metasploit")

tool.display_name
tool.category
```

Output:

```text
Metasploit
Security Testing
```

### Understanding Inheritance

```ruby
class SecurityTool < BaseTool
```

The `<` symbol indicates that `SecurityTool` inherits from `BaseTool`.

### Why Inheritance Matters in Metasploit

Metasploit modules use class inheritance extensively.

A module typically inherits from a Framework base class that provides common behavior.

This allows developers to reuse:

- Shared initialization logic.
- Common configuration interfaces.
- Framework helper methods.
- Standardized module behavior.

The exact parent class depends on the module type.

---

## 15. Modules and Namespaces

Ruby modules are different from Metasploit modules.

A Ruby module is a language feature used to organize methods, constants, and namespaces.

### Creating a Ruby Module

```ruby
module LaboratoryTools
  def self.version
    "1.0"
  end
end

puts LaboratoryTools.version
```

Output:

```text
1.0
```

### Namespaces

Namespaces help prevent naming conflicts.

```ruby
module Security
  class Scanner
    def name
      "Laboratory Scanner"
    end
  end
end

scanner = Security::Scanner.new

puts scanner.name
```

The `::` operator accesses a constant or class within a namespace.

### Mixins

Ruby modules can also provide reusable behavior through mixins.

```ruby
module StatusMessages
  def ready_message
    "Environment ready"
  end
end

class Laboratory
  include StatusMessages
end

lab = Laboratory.new

puts lab.ready_message
```

### Ruby Module vs Metasploit Module

| Ruby Module | Metasploit Module |
|---|---|
| Language-level organizational feature | Framework component |
| Provides namespaces and mixins | Implements a Framework capability |
| Defined with `module` | Commonly implemented as a Ruby class |
| Can be included in classes | Loaded and managed by Metasploit |

Do not confuse these two concepts.

---

## 16. Exception Handling

Exceptions represent errors that occur during program execution.

Ruby provides `begin`, `rescue`, `else`, and `ensure` for exception handling.

### Basic Example

```ruby
begin
  result = 10 / 0
rescue ZeroDivisionError
  puts "Cannot divide by zero"
end
```

### Understanding the Structure

| Keyword | Purpose |
|---|---|
| `begin` | Starts the protected code |
| `rescue` | Handles an exception |
| `else` | Runs when no exception occurs |
| `ensure` | Runs whether an exception occurs or not |

### Complete Example

```ruby
begin
  number = Integer("25")

  puts "Conversion successful"
rescue ArgumentError
  puts "Invalid numeric value"
else
  puts "Result: #{number}"
ensure
  puts "Operation finished"
end
```

### Handling Multiple Exception Types

```ruby
begin
  value = Integer("invalid")
rescue ArgumentError, TypeError => error
  puts "Input error: #{error.message}"
end
```

### Best Practices

- Rescue specific exception types where possible.
- Avoid hiding unexpected errors.
- Preserve useful error messages.
- Do not silently ignore failures.
- Avoid using exceptions as a replacement for normal input validation.

---

## 17. Blocks and Iterators

Blocks are a fundamental Ruby feature.

They allow code to be passed to methods.

### Block with do and end

```ruby
3.times do |number|
  puts number
end
```

### Block with Curly Braces

```ruby
3.times { |number| puts number }
```

Both examples perform the same operation.

### Yield

A method can execute a block using `yield`.

```ruby
def execute_task
  puts "Starting task"

  yield

  puts "Task completed"
end

execute_task do
  puts "Processing laboratory data"
end
```

Output:

```text
Starting task
Processing laboratory data
Task completed
```

### Why Blocks Matter

Blocks are commonly used for:

- Collection processing.
- Iteration.
- Resource handling.
- Reusable execution patterns.
- Callback-style behavior.

They appear frequently throughout Ruby libraries and Framework code.

---

## 18. File Operations

Ruby can read and write files.

File operations are useful for configuration processing, report generation, and local data handling.

### Reading a File

```ruby
content = File.read("example.txt")

puts content
```

### Writing a File

```ruby
File.write("report.txt", "Laboratory review completed")
```

### Appending to a File

```ruby
File.open("report.txt", "a") do |file|
  file.puts("Second review completed")
end
```

### Checking File Existence

```ruby
if File.exist?("report.txt")
  puts "File exists"
else
  puts "File does not exist"
end
```

### File Handling Best Practices

- Validate paths.
- Avoid overwriting important files unintentionally.
- Handle permission errors.
- Protect sensitive output.
- Close files reliably.
- Use controlled directories.

Ruby's block-based `File.open` pattern automatically closes the file when the block finishes.

---

## 19. Ruby Syntax Commonly Found in Metasploit

Metasploit module source code uses standard Ruby language features.

The following patterns are especially important.

### Class Definition

```ruby
class ExampleModule < SomeBaseClass
end
```

A module class inherits from a Framework base class.

### Initialization

```ruby
def initialize(info = {})
  super(
    update_info(
      info,
      'Name' => 'Example Module'
    )
  )
end
```

This illustrates how initialization and inherited methods can appear in Framework modules.

The exact structure depends on the module type and its parent class.

### Hash-Based Metadata

```ruby
{
  'Name' => 'Example Module',
  'Description' => 'A demonstration module',
  'Author' => ['Developer']
}
```

Ruby hashes are frequently used to represent module metadata and configuration.

### Method Calls

```ruby
print_status("Starting review")
print_good("Validation completed")
print_error("Validation failed")
```

These are examples of Framework-provided methods commonly encountered in module code.

They are not standard Ruby methods.

### Conditional Logic

```ruby
if datastore['RHOSTS']
  print_status("A target option is configured")
end
```

This illustrates conditional access to Framework configuration data.

It does not establish that the value is valid or authorized. Real modules must validate options according to their requirements.

---

## 20. Ruby Development Best Practices

When writing Ruby code for Metasploit-related projects, follow these principles.

### Code Quality

- Use descriptive variable names.
- Keep methods focused.
- Avoid unnecessary global variables.
- Prefer readable expressions.
- Use consistent indentation.
- Add comments where they clarify intent.
- Avoid duplicate logic.

### Error Handling

- Validate external input.
- Handle expected failures.
- Avoid overly broad exception handling.
- Preserve useful diagnostic information.

### Security

- Never hardcode secrets.
- Do not execute untrusted input.
- Validate file paths.
- Avoid unsafe shell command construction.
- Restrict file permissions.
- Test only in authorized environments.

### Compatibility

- Follow the Framework's supported Ruby version.
- Review existing module conventions.
- Avoid unnecessary dependencies.
- Test against the intended Framework version.

### Maintainability

- Keep classes and methods organized.
- Document non-obvious behavior.
- Separate configuration from implementation.
- Write tests for important logic.

---

## 21. Practical Exercises

Complete these exercises using Ruby or IRB.

### Exercise 1: Ruby Environment

Run:

```bash
ruby --version
irb
```

Inside IRB:

```ruby
puts "Metasploit Master Academy"
puts RUBY_VERSION
```

Document your Ruby version.

### Exercise 2: Variables and Data Types

Create:

`variables.rb`

Define variables for:

- Tool name.
- Framework version.
- Database status.
- Laboratory name.
- Default port.

Print each variable and its class.

### Exercise 3: Arrays

Create an array containing five cybersecurity tools.

Your program should:

1. Display all tools.
2. Display the first tool.
3. Display the last tool.
4. Display the number of tools.
5. Check whether Metasploit is included.

### Exercise 4: Hashes

Create a hash describing a fictional laboratory server.

Include:

- Name.
- Operating system.
- Status.
- Port.
- Environment.

Print all key-value pairs.

### Exercise 5: Conditional Statements

Create a program that evaluates a fictional database status.

Requirements:

- If status is `connected`, display a success message.
- If status is `disconnected`, display a warning.
- Otherwise, display an unknown-state message.

### Exercise 6: Iteration

Create an array of five fictional hostnames.

Use `each` to display every hostname.

Do not perform network operations.

### Exercise 7: Methods

Create a method named:

```ruby
display_environment
```

It should accept:

- Environment name.
- Status.

It should print a formatted status message.

### Exercise 8: Classes

Create a class named:

```ruby
Laboratory
```

Requirements:

- Initialize it with a name.
- Store the name in an instance variable.
- Add a method that displays the name.
- Create two different objects.

### Exercise 9: Exception Handling

Write a program that converts a string into an integer.

Test it with:

```ruby
"100"
```

and:

```ruby
"invalid"
```

Handle invalid input using `rescue`.

### Exercise 10: Mini Project

Create:

`ruby_lab_inventory.rb`

Your program should:

1. Define a collection of fictional laboratory assets.
2. Store each asset as a hash.
3. Include name, operating system, and status.
4. Iterate through all records.
5. Display each record.
6. Count the total number of records.
7. Count how many records have an `online` status.
8. Display a summary.

Use only local synthetic data.

---

## 22. Knowledge Check

### Question 1

Which programming language is primarily used to implement Metasploit Framework modules?

A. Ruby  
B. PHP  
C. Java  
D. Swift  

### Question 2

Which command displays the installed Ruby version?

A. `ruby --version`  
B. `ruby --install`  
C. `ruby --remove`  
D. `ruby --framework`  

### Question 3

Which symbol starts a Ruby comment?

A. `#`  
B. `//`  
C. `<!--`  
D. `**`  

### Question 4

Which data type represents an ordered collection?

A. Array  
B. Symbol  
C. Boolean  
D. Integer  

### Question 5

Which Ruby structure stores key-value pairs?

A. Hash  
B. Float  
C. String  
D. Boolean  

### Question 6

What does `each` commonly do?

A. Iterates over a collection  
B. Deletes a class  
C. Installs a gem  
D. Creates a database  

### Question 7

Which keyword defines a Ruby method?

A. `def`  
B. `method`  
C. `function`  
D. `define`  

### Question 8

Which method is called when a new object is initialized?

A. `initialize`  
B. `start`  
C. `create_object`  
D. `main`  

### Question 9

What does `nil` represent?

A. Absence of a value  
B. A network connection  
C. A Boolean true value  
D. An array  

### Question 10

Which keyword handles an exception?

A. `rescue`  
B. `repeat`  
C. `catch_error`  
D. `validate`  

### Question 11

What is the difference between a Ruby module and a Metasploit module?

A. A Ruby module is a language feature; a Metasploit module is a Framework component  
B. They are always identical  
C. Ruby modules only exist in Metasploit  
D. Metasploit modules cannot use Ruby classes  

### Question 12

Why is inheritance important in Metasploit?

A. It allows modules to reuse Framework functionality  
B. It replaces all Ruby methods  
C. It disables module loading  
D. It removes the need for validation  

---

## 23. Answer Key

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

---

## 24. Key Takeaways

- Ruby is the primary implementation language used by Metasploit Framework.
- Ruby is dynamically typed and object-oriented.
- Variables store references to values.
- Arrays store ordered collections.
- Hashes store key-value pairs.
- Conditional statements control program flow.
- Iterators process collections.
- Methods organize reusable logic.
- Classes define objects and behavior.
- Inheritance enables code reuse.
- Ruby modules provide namespaces and mixins.
- Exception handling improves reliability.
- File operations support configuration and reporting workflows.
- Understanding Ruby syntax is essential for developing Metasploit modules.

---

## 25. References

- [Ruby Official Website](https://www.ruby-lang.org/)
- [Ruby Documentation](https://docs.ruby-lang.org/en/master/)
- [Ruby Language Documentation](https://docs.ruby-lang.org/en/master/syntax_rdoc.html)
- [Ruby Classes and Objects](https://docs.ruby-lang.org/en/master/syntax/classes_rdoc.html)
- [Ruby Exceptions](https://docs.ruby-lang.org/en/master/syntax/exceptions_rdoc.html)
- [Ruby Standard Library](https://docs.ruby-lang.org/en/master/standard_library_rdoc.html)
- [Metasploit Framework Repository](https://github.com/rapid7/metasploit-framework)
- [Metasploit Framework Documentation](https://docs.metasploit.com/)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
