# Logger Commands

[Home](Home) / Logger Commands

## Command Logger Commands

Commands for managing the command logging system. The logger automatically records all executed GameMaster commands with timestamps, parameters, and results for debugging, analysis, and audit trail purposes.

**Tip:** Enable logging when troubleshooting issues or when you need to track command history. The log file can be reviewed later to understand what commands were executed and their outcomes.

## Logger Control

### gm.log.enable

**Tag:** CONTROL

Enables command logging and initializes the log file. All subsequent GameMaster commands will be recorded with timestamps, parameters, and results.

**Parameters:**

- `custom_path` (string, Optional) - Custom file path for the log file. If not specified, uses default location.

**Examples:**

Enable with default path:
```
gm.log.enable
```

Enable with custom path:
```
gm.log.enable C:\MyLogs\commands.txt
```

**Returns:**

**Success:** "Command logging enabled."

"Log file: {file_path}"

**Default Log Location:**

Documents\Mount and Blade II Bannerlord\Configs\GameMaster\command_log.txt

The logger will automatically create the directory and file if they don't exist.

---

### gm.log.disable

**Tag:** CONTROL

Disables command logging. Previously logged commands remain in the file, but new commands will not be recorded.

**Parameters:**

- None - This command takes no parameters

**Examples:**

Disable logging:
```
gm.log.disable
```

**Returns:**

**Success:** "Command logging disabled."

**Note:** Disabling logging does not delete the log file. The file remains intact and can be reviewed at any time. Re-enabling logging will append to the existing file.

## Logger Status & Information

### gm.log.status

**Tag:** INFO

Displays current logging status, file location, size, and entry count statistics.

**Parameters:**

- None - This command takes no parameters

**Examples:**

Check logging status:
```
gm.log.status
```

**Returns:**

**Success:** "Command Logger Status:"

"Status: ENABLED" (or DISABLED)

"Log File: {file_path}"

"File Size: {size in KB/MB}"

"Log Entries: {count}"

**Note:** This command provides a quick overview of the logging system state without opening or modifying the log file. Useful for verifying logging is active before performing important operations.

## Log File Management

### gm.log.clear

**Tag:** MANAGEMENT

Clears all content from the log file while keeping the file and logging system intact. A new session header is written after clearing.

**Parameters:**

- None - This command takes no parameters

**Examples:**

Clear the log file:
```
gm.log.clear
```

**Returns:**

**Success:** "Log file cleared."

"Log file: {file_path}"

**Warning:** This action permanently deletes all logged command history from the file. Consider backing up the log file first if you need to preserve the command history for reference.

---

### gm.log.help

**Tag:** INFO

Displays comprehensive help information about logging commands including usage examples and best practices.

**Parameters:**

- None - This command takes no parameters

**Examples:**

Display logger help:
```
gm.log.help
```

**Returns:**

**Success:** Displays a comprehensive help message including:
- Overview of all logger commands
- Usage examples for each command
- Default log location information
- Integration notes for command developers

## Log File Format

The command logger writes entries in a structured, human-readable format. Each log entry includes:

**Session Header**

Marks the beginning of a logging session with a timestamp

```
========================================
Command Logging Started: 2024-01-15 14:30:00
========================================
```

**Command Entry**

Each command execution is logged with:
- Timestamp of execution
- Full command with parameters
- Execution result (success/error message)
- Separator line for readability

```
[2024-01-15 14:30:15] gm.hero.set_gold lord_1_1 10000
Result: Success: Raganvad's gold changed from 5000 to 10000.
----------------------------------------
```

## Common Usage Scenarios

### Debugging Workflow

When troubleshooting issues, enable logging before executing commands:

```
1. gm.log.enable
2. (execute your commands)
3. gm.log.status (check entries were recorded)
4. (review log file in Documents folder)
```

### Audit Trail

For important save games, keep logging enabled to maintain a complete command history:

```
gm.log.enable C:\MySaves\campaign1_commands.txt
```

This creates a permanent record of all modifications made through console commands.

### Performance Testing

Clear logs before running tests to get a clean record:

```
1. gm.log.clear
2. gm.test.register_all_run
3. (review log to see all test command executions)
```

## Quick Reference

**Logger Control:**
- `gm.log.enable [path]` - Enable logging
- `gm.log.disable` - Disable logging

**Status & Info:**
- `gm.log.status` - Show logging status
- `gm.log.help` - Display help information

**Management:**
- `gm.log.clear` - Clear log file contents

## Integration Notes

**For Developers:** Commands integrated with the CommandLogger.Cmd wrapper automatically benefit from logging when enabled. The logging system captures the command string, arguments, and result without requiring additional code in individual commands.

**Performance:** Logging has minimal performance impact. File writes are performed asynchronously and only occur when logging is enabled. The system automatically handles file creation, directory creation, and error handling.

## Best Practices

**Regular Backups**

Periodically save copies of your log file, especially before clearing or when it contains important command history for a save game.

**Organized Storage**

Use custom paths to organize logs by save game or purpose:
```
gm.log.enable C:\MyLogs\SaveGame1\commands.txt
```

**File Size Management**

Check log file size with `gm.log.status` periodically. Clear or archive large log files to prevent them from growing too large.

**Enable During Testing**

Always enable logging when testing new mod features or troubleshooting issues. The log provides valuable diagnostic information.

---

© 2024 Bannerlord GameMaster Mod - Console Commands Documentation

[Return to Home](Home)