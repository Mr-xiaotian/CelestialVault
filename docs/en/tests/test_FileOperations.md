# tests/test_FileOperations.py

> 📅 Last Updated: 2026/11/17

## Purpose

Verify the file deduplication chain of `celestialvault.tools.FileOperations`: first detect files with identical content, then generate a readable duplicate file report.

## Modules Under Test

| Module | File | Description |
|------|------|------|
| `detect_identical_files` | `src/celestialvault/tools/FileOperations.py` | Pre-filters by file size, then confirms duplicates by content hash |
| `duplicate_report` | `src/celestialvault/tools/FileOperations.py` | Formats the duplicate results into a text report and prints it |

## Test Focus

### `test_detect_identical_files`

- Uses `"."` as the input to `detect_identical_files`, scanning the regular files in the current directory.
- Passes the returned duplicate file dictionary to `duplicate_report`, which prints a grouped report.
- The test has no assertions; as long as both functions return normally it is considered passing, and the number of duplicate files must be checked manually in the output.

### `_test_compress_dir`

- A placeholder function whose name starts with an underscore, with a body containing only `pass`; a comment retains an example external directory path. pytest does not collect it.

## Notes

> The parameter of `detect_identical_files` is `dir_list: list[Path]`, but the test passes the string `"."` directly. Iterating a string by character happens to yield exactly one item, `"."`, so it runs, but this does not match the expected type of that interface; when later extended to multi-directory scanning, it should be changed to a list of paths.

## How to Run

```bash
uv run pytest tests/test_FileOperations.py -s
```

> Results vary with repository contents; the main purpose is to check that the interfaces run normally.
