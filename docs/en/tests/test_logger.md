# tests/test_logger.py

> 📅 Last Updated: 2026/11/17

## Purpose

Verify how `loguru` logging is configured and how it coexists with the standard library `logging` in the same process; it also demonstrates format settings for both console and file sinks.

## Modules Under Test

| Module | Source | Description |
|------|------|------|
| `loguru.logger` | Third-party dependency `loguru` | Structured logger supporting custom sinks and formats |
| `logging` | Python standard library | Standard logging API, used to confirm it does not interfere with loguru |

## Test Focus

### `test_log`

- Calls `logger.remove()` to clear the default sink, then adds `sys.stderr` with the level set to `INFO`.
- Outputs three messages in sequence:
  - `logger.info('"logger success"')`
  - `print("print success")`
  - `logging.info("logging success")`
- Used to confirm that both loguru and the standard library logging can output normally in the test environment (the standard library usually has no handler at this point, so nothing appears in the terminal).

### `test_logger`

- Defines two formats:
  - Console format: `<green>{time}</green> <level>{level}</level> <cyan>{message}</cyan>`, with colors and time
  - File format: `{time} {level} {message}`, plain text
- First calls `logger.remove()`, then adds two sinks:
  - Console: `lambda msg: print(msg, end="")`, avoiding loguru's default appended newline
  - File: `thread_manager.log`
- Outputs one log record containing ANSI escape sequences (`\033[1;31m...\033[0m`) to check whether the highlighted content is written verbatim.

## Dependencies and Notes

> `loguru` is an optional `dev` dependency of the project (`[project.optional-dependencies].dev` in `pyproject.toml`) and is not included in a default installation. If it is not installed, this test module reports `ModuleNotFoundError: No module named 'loguru'` at the collection stage.

- `test_logger` generates `thread_manager.log` in the current working directory, appending on repeated runs.
- Both tests execute `logger.remove()`, so whichever test runs later in the same process takes over the global logger configuration.

## How to Run

```bash
uv sync --extra dev
uv run pytest tests/test_logger.py -s
```
