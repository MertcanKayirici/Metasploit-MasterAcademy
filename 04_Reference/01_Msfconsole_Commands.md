
# MSFconsole Commands Reference

> **Metasploit Master Academy — Quick Reference**

## 1. Overview

MSFconsole is the primary command-line interface of the Metasploit Framework.

It provides access to:

- Module discovery and selection.
- Module configuration.
- Framework information.
- Database and workspace management.
- Session and job management.
- Console automation.
- Framework plugins.

This document is a quick-reference guide. For detailed explanations, consult the corresponding lessons in `02_Course/` and `03_Framework/`.

**Important:** Use Metasploit only in systems you own or have explicit authorization to assess. Commands that execute modules or interact with sessions must be restricted to approved laboratory environments.

---

## 2. Starting MSFconsole

| Command | Description |
|---|---|
| `msfconsole` | Start MSFconsole |
| `msfconsole -q` | Start without the startup banner |
| `msfconsole --help` | Display startup options |
| `msfconsole -v` | Display version information, where supported |
| `exit` | Exit the console |
| `quit` | Exit the console |

Linux source installation:

```bash
cd metasploit-framework
./msfconsole
```

If dependencies are missing in a source checkout:

```bash
bundle install
```

Then start the console again.

---

## 3. General Console Commands

| Command | Description |
|---|---|
| `help` | Display available commands |
| `?` | Display command help |
| `help <command>` | Display help for a specific command |
| `version` | Display Framework and console versions |
| `banner` | Display the Metasploit banner |
| `history` | Display command history |
| `color` | Toggle console color |
| `sleep <seconds>` | Pause execution for a specified duration |
| `exit` | Exit MSFconsole |
| `quit` | Exit MSFconsole |

Example:

```text
msf > help
msf > help search
msf > version
msf > history
```

**Tip:** Use `help` whenever you are unsure about a command's supported arguments.

---

## 4. Module Discovery Commands

### 4.1 Search

Search for modules by name, description, or supported search filters.

```text
search <keyword>
```

Examples:

```text
search http
search type:auxiliary
search type:exploit platform:linux
search cve:2021-44228
search name:scanner
```

Common search filters include:

| Filter | Purpose |
|---|---|
| `type:` | Filter by module type |
| `name:` | Search module names |
| `platform:` | Filter by platform |
| `author:` | Filter by author |
| `cve:` | Search by CVE identifier |
| `port:` | Filter by port |
| `rank:` | Filter by exploit rank |
| `app:` | Filter by application |
| `description:` | Search descriptions |

Available filters may vary by Framework version.

### 4.2 Show module categories

| Command | Description |
|---|---|
| `show all` | Display all available modules |
| `show auxiliary` | Display Auxiliary modules |
| `show exploits` | Display Exploit modules |
| `show payloads` | Display Payload modules |
| `show encoders` | Display Encoder modules |
| `show nops` | Display NOP modules |
| `show post` | Display Post modules |

### 4.3 Module information

```text
info <module_path>
```

Example:

```text
info auxiliary/scanner/http/title
```

Useful commands:

| Command | Description |
|---|---|
| `info` | Display information about the active module |
| `info <module>` | Display information about a specified module |
| `info -d` | Display detailed module documentation where available |
| `show options` | Display module options |
| `show advanced` | Display advanced options |
| `show targets` | Display supported target definitions |

---

## 5. Module Selection and Navigation

| Command | Description |
|---|---|
| `use <module_path>` | Select a module |
| `back` | Leave the current module context |
| `previous` | Select the previously active module |
| `pushm` | Push a module onto the module stack |
| `popm` | Restore a module from the module stack |
| `reload` | Reload the active module where supported |
| `reload_all` | Reload modules from configured paths |

Example:

```text
msf > use auxiliary/scanner/http/title
msf auxiliary(scanner/http/title) >
```

Leave the module context:

```text
msf auxiliary(scanner/http/title) > back
msf >
```

---

## 6. Module Configuration Commands

These commands manage the options associated with the active module.

| Command | Description |
|---|---|
| `show options` | Display basic module options |
| `show advanced` | Display advanced options |
| `show missing` | Display required options that are not configured |
| `show targets` | Display module target definitions |
| `show actions` | Display available module actions where supported |
| `set <OPTION> <VALUE>` | Set a module-level option |
| `unset <OPTION>` | Remove a module-level option value |
| `unset all` | Clear module-level option values |
| `get <OPTION>` | Read a context-specific value |
| `options` | Display module options |

Example using harmless local demonstration values:

```text
msf > use auxiliary/example
msf auxiliary(example) > show options
msf auxiliary(example) > set LABEL Academy_Demo
msf auxiliary(example) > show options
```

The module path above is illustrative, not a claim that `auxiliary/example` exists.

---

## 7. Global Configuration Commands

Global settings can be inherited by subsequently selected modules.

| Command | Description |
|---|---|
| `setg <OPTION> <VALUE>` | Set a global option |
| `unsetg <OPTION>` | Remove a global option |
| `unsetg all` | Clear global option values |
| `getg <OPTION>` | Read a global value |

Example:

```text
msf > setg VERBOSE false
msf > getg VERBOSE
msf > unsetg VERBOSE
```

**Important distinction:**

| Command | Scope |
|---|---|
| `set` | Active module context |
| `setg` | Global datastore |
| `unset` | Active module context |
| `unsetg` | Global datastore |

Avoid placing sensitive values in global configuration unless absolutely necessary.

---

## 8. Module Execution and Validation Commands

The following commands are relevant to module execution and should only be used within authorized environments.

| Command | Description |
|---|---|
| `check` | Invoke a module's check functionality when implemented |
| `run` | Execute a module |
| `exploit` | Execute an Exploit module |
| `rerun` | Repeat the previous module execution where supported |
| `reload` | Reload the active module where supported |

### Important distinctions

- `check` does not guarantee that a module can accurately determine vulnerability status.
- Some modules do not implement `check`.
- `run` is commonly used for Auxiliary and Post modules.
- `exploit` is associated with Exploit modules.
- Execution may have side effects. A successful result does not automatically mean the operation was harmless.

Do not run modules against systems without explicit authorization.

---

## 9. Session Commands

Sessions represent active interaction contexts managed by the Framework.

| Command | Description |
|---|---|
| `sessions` | Display session information |
| `sessions -l` | List sessions |
| `sessions -i <ID>` | Interact with a selected session |
| `sessions -h` | Display session command help |

Session interaction and management should be restricted to explicitly authorized lab sessions.

For detailed information, see:

`04_Reference/09_Session_Management.md`

---

## 10. Job Management Commands

Jobs represent background tasks managed by Metasploit.

| Command | Description |
|---|---|
| `jobs` | Display job information |
| `jobs -l` | List background jobs |
| `jobs -h` | Display job command help |

Use the console's own help output to confirm supported job-management arguments for your Framework version.

---

## 11. Database Commands

These commands interact with the Metasploit database backend.

| Command | Description |
|---|---|
| `db_status` | Display database connection status |
| `db_connect` | Connect to a database |
| `db_disconnect` | Disconnect from a database |
| `db_import` | Import supported scan-result files |
| `db_export` | Export database information |
| `db_rebuild_cache` | Rebuild the module cache |
| `workspace` | Display or switch workspaces |
| `hosts` | List recorded hosts |
| `services` | List recorded services |
| `notes` | List recorded notes |
| `vulns` | List recorded vulnerabilities |
| `creds` | List credential records |
| `loot` | List collected loot records |

Additional details:

`04_Reference/10_Database_Commands.md`

---

## 12. Plugin and Module Path Commands

| Command | Description |
|---|---|
| `load <plugin>` | Load a Framework plugin |
| `unload <plugin>` | Unload a Framework plugin |
| `loadpath <path>` | Add a module path and load modules from it |
| `reload_all` | Reload modules |
| `reload_lib <path>` | Reload Ruby library files from a specified path |

Example:

```text
msf > loadpath /path/to/custom/modules
```

Use only trusted plugins and module sources.

---

## 13. Output and Logging Commands

| Command | Description |
|---|---|
| `spool <file>` | Write console output to a file as well as the screen |
| `spool off` | Stop console spooling |
| `history` | Display command history |
| `grep <pattern> <command>` | Filter command output using a pattern |
| `save` | Save active datastore configuration |

Example:

```text
msf > spool academy-session.log
msf > version
msf > help
msf > spool off
```

### Sensitive information warning

Console logs may contain:

- Internal addresses.
- Host information.
- Usernames.
- Credential records.
- Configuration values.
- Assessment results.

Protect logs and review them before sharing.

---

## 14. Console Automation Commands

| Command | Description |
|---|---|
| `resource <file>` | Execute commands from a resource script |
| `makerc <file>` | Save console commands to a resource script |
| `history` | Display command history |
| `repeat` | Repeat a command or command sequence where supported |

Example:

```text
msf > resource setup.rc
```

Resource scripts should be reviewed before execution.

Do not run untrusted resource files.

Detailed reference:

`04_Reference/11_Resource_Scripts.md`

---

## 15. Command-Line Context

MSFconsole commands are context-sensitive.

The prompt indicates the current context.

| Prompt | Context |
|---|---|
| `msf >` | Main Framework console |
| `msf auxiliary(...) >` | Auxiliary module |
| `msf exploit(...) >` | Exploit module |
| `meterpreter >` | Meterpreter session |
| `msf post(...) >` | Post module |

A command available in one context may not be available in another.

Use `help` in the current context to see supported commands.

---

## 16. Common Command Aliases and Alternatives

| Command | Alternative / Notes |
|---|---|
| `?` | `help` |
| `options` | `show options` |
| `run` | Common execution command for non-Exploit modules |
| `exploit` | Exploit execution command |
| `quit` | `exit` |

Aliases and supported alternatives may vary by command and Framework version.

---

## 17. Common Mistakes

| Mistake | Explanation | Correction |
|---|---|---|
| Using `setg` unintentionally | Changes global configuration | Use `set` for module-specific values |
| Forgetting the module context | Commands may act on the wrong context | Check the prompt |
| Assuming all modules support `check` | Not every module implements it | Review module information |
| Running unknown resource scripts | Scripts can execute multiple commands | Inspect the script first |
| Sharing console logs without review | Logs may contain sensitive information | Sanitize before sharing |
| Assuming every command is universal | Commands can differ by context or version | Use `help` |
| Ignoring missing required options | Module configuration may be incomplete | Review `show missing` |

---

## 18. Quick Workflow Reference

A general module discovery and configuration workflow:

```text
Start MSFconsole
      |
      v
help
      |
      v
search <keyword>
      |
      v
info <module>
      |
      v
use <module>
      |
      v
show options
      |
      v
Review Configuration
      |
      v
Perform Authorized Lab Assessment
      |
      v
Review Results
      |
      v
back
```

This is a conceptual workflow. The actual commands and available options depend on the selected module.

---

## 19. Quick Command Cheat Sheet

| Category | Command |
|---|---|
| Help | `help` |
| Version | `version` |
| Search | `search <keyword>` |
| Module information | `info <module>` |
| Select module | `use <module>` |
| Leave module | `back` |
| Module options | `show options` |
| Advanced options | `show advanced` |
| Missing options | `show missing` |
| Set module option | `set <OPTION> <VALUE>` |
| Set global option | `setg <OPTION> <VALUE>` |
| Clear module option | `unset <OPTION>` |
| Clear global option | `unsetg <OPTION>` |
| List sessions | `sessions -l` |
| List jobs | `jobs -l` |
| Database status | `db_status` |
| List hosts | `hosts` |
| List services | `services` |
| List workspaces | `workspace` |
| Start resource script | `resource <file>` |
| Save console output | `spool <file>` |
| Exit | `exit` |

---

## 20. References

1. [Metasploit Documentation — Getting Started](https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html)
2. [Metasploit Help — Accessing MSFconsole](https://help.metasploit.com/Content/getting-started/about-msf.html)
3. [Metasploit Unleashed — MSFconsole](https://www.offsec.com/metasploit-unleashed/msfconsole/)
4. [Rapid7 Documentation — Managing Metasploit](https://docs.rapid7.com/metasploit/managing-metasploit/)
5. [Metasploit Documentation — Database Support](https://docs.metasploit.com/docs/using-metasploit/intermediate/metasploit-database-support.html)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
