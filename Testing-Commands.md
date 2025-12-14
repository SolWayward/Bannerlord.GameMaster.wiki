# Testing Commands

[Home](Home) / Testing Commands

## Automated Testing Commands

The GameMaster mod includes a comprehensive automated testing framework for validating console commands. These commands allow you to register test suites, execute tests, and review results to ensure command reliability across game updates and modifications.

**Purpose:** The testing system helps validate that all console commands work correctly, handle errors properly, and produce expected results. It's particularly useful for mod developers and testers to ensure reliability after game updates.

## Test Registration

### gm.test.register_standard

**Tag:** REGISTER

Registers the standard test suite containing basic validation tests for core command functionality. These tests verify parameter validation, error handling, and basic command execution.

**Parameters:**

- None - This command takes no parameters

**Examples:**

Register standard tests:
```
gm.test.register_standard
```

**Returns:**

**Success:** "Successfully registered {count} standard tests."

"Use 'gm.test.list' to see them."

---

### gm.test.register_integration

**Tag:** REGISTER

Registers integration test suite that validates game state changes. These tests verify that commands actually modify the game state as expected (e.g., hero gold changes, clan membership transfers).

**Parameters:**

- None - This command takes no parameters

**Examples:**

Register integration tests:
```
gm.test.register_integration
```

**Returns:**

**Success:** "Successfully registered {count} integration tests."

"Use 'gm.test.list' to see them."

**Warning:** Integration tests modify game state. Run them on a test save or backup your save before executing, as they will change hero attributes, clan properties, etc.

---

### gm.test.register_all

**Tag:** REGISTER

Registers all available test suites (both standard and integration tests). This clears any previously registered tests before registering the complete test suite.

**Parameters:**

- None - This command takes no parameters

**Examples:**

Register all tests:
```
gm.test.register_all
```

**Returns:**

**Success:** "Successfully registered {count} tests (standard + integration)."

"Use 'gm.test.list' to see them."

---

### gm.test.register_all_run

**Tag:** QUICK

Convenience command that registers all tests and immediately runs them. Ideal for quick validation of the entire command system.

**Parameters:**

- None - This command takes no parameters

**Examples:**

Quick test run:
```
gm.test.register_all_run
```

**Returns:**

**Success:** "Successfully registered {count} tests (standard + integration)."

Followed by complete test execution report with pass/fail statistics

**Tip:** This is the fastest way to validate the entire command system. Use it after game updates or mod modifications to ensure everything still works correctly.

## Test Execution

### gm.test.run_all

**Tag:** RUN

Executes all currently registered tests and generates a comprehensive report with pass/fail statistics.

**Parameters:**

- None - This command takes no parameters

**Examples:**

Run all registered tests:
```
gm.test.run_all
```

**Returns:**

**Success:** Comprehensive test report including:
- Summary with total tests, passed, failed counts
- Success rate percentage
- Detailed results for each test
- Expected vs actual outcomes for failed tests

**Note:** Tests must be registered first using one of the register commands. If no tests are registered, the command will inform you to register tests first.

---

### gm.test.run_category

**Tag:** RUN

Executes all tests in a specific category. Categories group related tests (e.g., HeroQuery, ClanManagement).

**Parameters:**

- `category` (string, Required) - Category name to run (e.g., "HeroQuery", "ClanManagement")

**Examples:**

Run hero query tests:
```
gm.test.run_category HeroQuery
```

Run clan management tests:
```
gm.test.run_category ClanManagement
```

**Returns:**

**Success:** Test report for the specified category with detailed results

**Tip:** Use `gm.test.list` to see all available categories before running category-specific tests.

---

### gm.test.run_single

**Tag:** RUN

Executes a single specific test by its unique test ID. Useful for debugging or re-running failed tests.

**Parameters:**

- `test_id` (string, Required) - Unique test identifier (e.g., "test_hero_query_001")

**Examples:**

Run a specific test:
```
gm.test.run_single test_hero_query_001
```

**Returns:**

**Success:** Detailed result for the single test including:
- Test ID and description
- Pass/Fail status
- Expected vs actual outcome
- Execution details

## Test Management

### gm.test.list

**Tag:** INFO

Lists all registered tests, organized by category. Optionally filter by a specific category.

**Parameters:**

- `category` (string, Optional) - Filter results to show only tests in specified category

**Examples:**

List all registered tests:
```
gm.test.list
```

List tests in specific category:
```
gm.test.list HeroQuery
```

**Returns:**

**Success:** "=== REGISTERED TESTS ({count}) ==="

Lists tests organized by category with:
- Test ID
- Description
- Command being tested
- Expected outcome

---

### gm.test.last_results

**Tag:** INFO

Displays results from the most recent test run. Supports both summary and verbose output modes.

**Parameters:**

- `verbose` (boolean, Optional) - If true or "verbose", shows detailed results. Otherwise shows summary.

**Examples:**

Show summary of last test run:
```
gm.test.last_results
```

Show detailed results:
```
gm.test.last_results verbose
```

**Returns:**

**Summary Mode:** Quick statistics (Total, Passed, Failed, Success Rate)

**Verbose Mode:** Complete detailed report with all test results

**Tip:** Use summary mode for quick validation, verbose mode for detailed troubleshooting.

---

### gm.test.clear

**Tag:** MANAGEMENT

Clears all registered tests from the test runner. Use this to reset before registering a new test suite.

**Parameters:**

- None - This command takes no parameters

**Examples:**

Clear all tests:
```
gm.test.clear
```

**Returns:**

**Success:** "Cleared {count} registered tests."

---

### gm.test.help

**Tag:** INFO

Displays comprehensive help information about testing commands with usage examples and workflows.

**Parameters:**

- None - This command takes no parameters

**Examples:**

Display testing help:
```
gm.test.help
```

**Returns:**

**Success:** Comprehensive help including:
- Overview of all test commands
- Usage examples and workflows
- Test management commands
- Result viewing options

## Common Testing Workflows

### Quick Validation Workflow

Fastest way to validate the entire command system:

```
gm.test.register_all_run
```

This single command registers all tests and runs them immediately, providing a complete validation report in one step.

### Standard Testing Workflow

Step-by-step testing process:

```
1. gm.test.register_standard
2. gm.test.list (review what will be tested)
3. gm.test.run_all
4. gm.test.last_results verbose (review detailed results)
```

### Full Integration Testing

Complete testing including state changes:

```
1. gm.test.register_all
2. gm.test.run_all
3. gm.test.last_results verbose
```

**Warning:** Run on a test save as this modifies game state!

### Debugging Failed Tests

When tests fail, investigate individual tests:

```
1. gm.test.run_all (identify failures)
2. gm.test.run_single test_hero_query_001 (re-run specific test)
3. (examine detailed output and adjust as needed)
```

### Category-Specific Testing

Test only specific command categories:

```
1. gm.test.register_all
2. gm.test.list HeroQuery (see tests in category)
3. gm.test.run_category HeroQuery (run only that category)
```

## Quick Reference

**Registration:**
- `gm.test.register_standard` - Register standard tests
- `gm.test.register_integration` - Register integration tests
- `gm.test.register_all` - Register all tests
- `gm.test.register_all_run` - Register and run all tests

**Execution:**
- `gm.test.run_all` - Run all registered tests
- `gm.test.run_category <cat>` - Run tests in category
- `gm.test.run_single <id>` - Run specific test

**Management:**
- `gm.test.list [category]` - List registered tests
- `gm.test.last_results [verbose]` - Show last test results
- `gm.test.clear` - Clear registered tests
- `gm.test.help` - Display help

## Best Practices

**Test on Separate Saves**

Integration tests modify game state. Always run comprehensive tests on dedicated test saves or backup your save before running integration tests.

**Regular Validation**

Run tests after game updates, mod updates, or when troubleshooting command issues to ensure everything works correctly.

**Use Categories for Focus**

When troubleshooting specific command types, use category-based testing to focus on relevant tests rather than running the entire suite.

**Review Verbose Results**

When tests fail, always review verbose results to understand what went wrong. The detailed output shows expected vs actual outcomes.

**Enable Logging During Tests**

Use `gm.log.enable` before running tests to create a permanent record of all test command executions for detailed analysis.

---

© 2024 Bannerlord GameMaster Mod - Console Commands Documentation

[Return to Home](Home)