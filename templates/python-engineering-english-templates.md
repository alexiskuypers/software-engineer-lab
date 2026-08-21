# English Templates for Software Projects

A compact catalogue of reusable English structures for commits, error messages, docstrings, logs, tests, and pull requests.

Replace the placeholders with words from your project:


# 1. Commit messages

## Structure

```text
<type>: <short action>
<type>(<optional scope>): <short action>
```

Use a lowercase imperative verb after the colon. Do not add a final period.

## `feat` — new capability

```text
feat: add <feature>
feat: implement <workflow>
feat: support <format or behavior>
feat: introduce <component>
feat: add <validation> for <resource>
feat: generate <output>
feat: expose <feature> through <interface>
feat: integrate <service or component>
feat: load <resource> from <source>
feat: add configuration for <feature>
feat: add logging to <workflow>
feat: add <command> command
```

Examples:

```text
feat: add user authentication
feat: support JSON export
```

## `fix` — bug correction

```text
fix: handle <edge case>
fix: prevent <incorrect behavior>
fix: correct <calculation or mapping>
fix: reject <invalid input>
fix: preserve <value> during <operation>
fix: return <expected result> when <condition>
fix: raise <exception> when <condition>
fix: continue <workflow> after <condition>
fix: remove duplicate <items>
```

Example:

```text
fix: handle missing configuration files
```

## `refactor` — internal structure, same behavior

```text
refactor: simplify <component>
refactor: extract <logic> into <component>
refactor: rename <old name> to <new name>
refactor: remove redundant <code or validation>
refactor: centralize <shared behavior>
refactor: split <component> into <parts>
refactor: improve <component> readability
```

## `test` — automated tests

```text
test: add tests for <behavior>
test: cover <edge case>
test: verify <expected behavior>
test: add integration tests for <workflow>
test: add fixtures for <resource>
test: add a factory for <test resource>
test: update tests for <changed behavior>
```

## `docs` — documentation only

```text
docs: document <feature>
docs: clarify <behavior>
docs: add usage examples
docs: update <section>
docs: improve <component> docstrings
```

## `style` — formatting only

```text
style: format <component>
style: clean up <component> formatting
style: apply naming conventions
style: reorder imports
```

## `chore` — project maintenance

```text
chore: update <dependency or tool>
chore: configure <development tool>
chore: remove obsolete <resource>
chore: update project metadata
chore: clean up development files
```
---

# 2. Error messages

## Missing resource

```text
<Resource> was not found.
<Resource> does not exist: <location>.
Required <resource> is missing.
Missing required <resource>: <name>.
No <resource> was provided.
```

## Invalid resource or value

```text
<Resource> is invalid.
<Resource> cannot be empty.
<Resource> must be a <type>.
Invalid value for <field>: <value>.
Unsupported <resource>: <value>.
<Field> must be one of: <allowed values>.
<Field> does not match the expected format.
```

## Expected versus received

```text
<Resource> does not match <expected resource>.
Expected <expected>; received <received>.
<Resource> mismatch: expected <expected>, received <received>.
Unexpected <resource>: <value>.
```

## Duplicates and collections

```text
<Resource> contains duplicate <items>.
<Item names> must be unique.
Duplicate <item> detected: <value>.
<Resource> contains no valid <items>.
```

## Failed operation

```text
Unable to <action> <resource>.
Failed to <action> <resource>: <reason>.
<Operation> failed for <resource>.
Cannot <action> <resource> while <condition>.
```

## Files and structured data

```text
'<path>' is not a valid file.
'<path>' is empty.
'<path>' is not readable.
Unable to open '<path>'.
Unable to read '<path>' using <encoding> encoding.
Invalid value at <location>: <value>.
Missing value at <location>.
<Item> <index> contains <received> values; expected <expected>.
```

Examples:

```text
Configuration file was not found.
Expected an integer; received a string.
Field names must be unique.
Failed to save report: permission denied.
```
---

# 3. Docstrings

Use triple double quotes, an imperative verb, and a final period.

## Load, read, and parse

```python
"""Load <resource> from <source>."""
"""Read <resource> from <path>."""
"""Parse <input> into <result>."""
"""Deserialize <format> data into <result>."""
```

## Validate and check

```python
"""Validate <resource> against <rules>."""
"""Ensure that <condition>."""
"""Raise <exception> if <condition>."""
"""Check whether <condition>."""
"""Reject <resource> when <condition>."""
```

Use `Check whether...` mainly for a boolean function. Use `Validate...`, `Ensure...`, or `Raise...` for a function that raises an exception.

## Build, transform, and classify

```python
"""Build <result> from <input>."""
"""Create <resource> with <properties>."""
"""Return the structured representation of <resource>."""
"""Transform <input> according to <configuration>."""
"""Normalize <resource> into <expected form>."""
"""Collect <items> from <source>."""
"""Classify <items> as <categories>."""
"""Separate <items> into <groups>."""
```

## Write, generate, and orchestrate

```python
"""Write <resource> to <destination>."""
"""Generate <output> from <input>."""
"""Serialize <resource> as <format>."""
"""Load, validate, and return <resource>."""
"""Coordinate <operations> for <workflow>."""
"""Run the complete <workflow>."""
```

Examples:

```python
"""Load configuration from the provided path."""
"""Validate input data against the expected schema."""
"""Build a response object from validated data."""
"""Generate a summary from the processing results."""
```

---

# 4. Logging messages

## `DEBUG` — diagnostic details

```text
Processing <resource>: <context>.
Resolved <field>: <value>.
Applying <operation> to <resource>.
Skipping <resource>: <reason>.
```

## `INFO` — normal workflow

```text
Started <workflow>: <context>.
Completed <workflow>: <summary>.
Loaded <resource>: <summary>.
Validated <resource> successfully.
Generated <output>: <location>.
Saved <resource>: <location>.
Processed <count> <items>.
```

## `WARNING` — unusual result, execution continues

```text
<Workflow> completed with warnings: <summary>.
Skipped <resource>: <reason>.
Using fallback <resource>: <reason>.
Missing optional <resource>: <impact>.
Received <unexpected condition>; continuing with <behavior>.
```

## `ERROR` — current workflow failed

```text
Failed to <action> <resource>: <reason>.
Unable to complete <workflow>: <reason>.
Validation failed for <resource>: <reason>.
Unable to read <resource>: <reason>.
Unable to write <resource>: <reason>.
```

Examples:

```text
Started data import: source=users.json.
Completed data import: processed=120, skipped=3.
Import completed with warnings: invalid_items=3.
Failed to save output: permission denied.
```

---

# 5. Test names

## Structure

```text
test_<unit>_<expected behavior>_<condition>
```

## Templates

```text
test_<unit>_returns_<result>
test_<unit>_accepts_<valid input>
test_<unit>_creates_<resource>
test_<unit>_uses_<configuration>
test_<unit>_preserves_<value>
test_<unit>_continues_after_<condition>
test_<unit>_raises_<exception>_when_<condition>
test_<unit>_rejects_<invalid input>
test_<unit>_reports_<error>
```

Examples:

```text
test_load_config_returns_parsed_data
test_validate_input_accepts_valid_data
test_load_file_raises_error_when_file_is_missing
test_process_items_continues_after_invalid_item
```

Fixture names:

```text
valid_<resource>
invalid_<resource>
empty_<resource>
<resource>_factory
```

---

# 6. Pull requests

## PR title

```text
Add <feature>
Implement <workflow>
Support <format or behavior>
Fix <incorrect behavior>
Refactor <component>
Improve <component>
```

## Short description

```markdown
## Summary

Add <feature> to <purpose>.

## Changes

- Add <main change>.
- Handle <important case>.
- Return or generate <result>.

## Tests

Added tests for <behavior>.

Closes #<issue number>
```

Reusable bullets:

```text
Add <feature>.
Implement <workflow>.
Support <format or behavior>.
Load <resource> from <source>.
Validate <resource> against <rules>.
Reject <invalid condition>.
Return <structured result>.
Generate <output>.
Remove redundant <code or validation>.
Cover <behavior> with automated tests.
```

Test section:

```text
Added unit tests for <component>.
Added integration tests for <workflow>.
Covered valid and invalid cases.
Covered <specific edge cases>.
All automated tests pass.
```
---

# 7. Python File and Module Names

## Structure

Use lowercase `snake_case` and name the module after its main responsibility:

    <resource>.py
    <resource>_<responsibility>.py
    <responsibility>_<resource>.py

Prefer a noun or noun phrase for a module. Use verbs for the functions inside it.

## Common templates

    <resource>_validation.py
    <resource>_processing.py
    <resource>_transformation.py
    <resource>_parsing.py
    <resource>_loading.py
    <resource>_generation.py
    <resource>_service.py
    <resource>_repository.py
    <resource>_models.py
    <resource>_exceptions.py
    <resource>_config.py

## Examples

    input_validation.py
    data_processing.py
    text_transformation.py
    request_parsing.py
    report_generation.py
    user_service.py
    order_repository.py
    domain_models.py
    application_exceptions.py
    logging_config.py

## Choosing the responsibility word

| Word | Responsibility |
|---|---|
| `validation` | Checks whether data satisfies requirements. |
| `processing` | Coordinates several operations on data. |
| `transformation` | Changes data from one form or value to another. |
| `parsing` | Converts raw text or bytes into structured data. |
| `loading` | Reads or retrieves data from a source. |
| `generation` | Creates a new output or resource. |
| `service` | Contains application or business operations. |
| `repository` | Handles persistence and data access. |
| `models` | Defines related data or domain models. |
| `exceptions` | Defines related custom exceptions. |
| `config` | Defines or loads configuration. |
