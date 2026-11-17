# tests/test_file.py

> 📅 Last Updated: 2026/11/17

## Purpose

Verify that the root hash of the directory tree built by `FileTree` matches the hash computed by the standalone function `get_dir_hash`, while also demonstrating the directory tree building and printing workflow.

## Modules Under Test

| Module | File | Description |
|------|------|------|
| `FileTree` | `src/celestialvault/instances/inst_file/file_tree.py` | Builds a directory tree from a local path, exported by `instances/inst_file/__init__.py` |
| `get_dir_hash` | `src/celestialvault/tools/FileOperations.py` | Recursively computes a hash of the directory contents |

## Test Focus

### `test_print_tree`

- Uses the current working directory `r"."` as input, filtering by fixed rules:
  - Excluded directories: `.git`, `.pytest_cache`, `.vscode`, `__pycache__`, `logs`, `fallback`, `old_logs`
  - Excluded extensions: `.txt`, `.prof`, `.json`, `.ipynb`
- Calls `FileTree.build_from_path(r".", exclude_dirs=..., exclude_exts=..., max_depth=99)` to build the tree, then executes `file_tree.print_tree()`.
- Asserts that `file_tree.root.hash` equals the return value of `get_dir_hash(r".", exclude_dirs=..., exclude_exts=...)`, confirming both directory digest implementations agree.

## Current Status

> ⚠️ This test is inconsistent with the current `FileTree.build_from_path` signature. The current signature is `build_from_path(root_path, exclude_names=None, exclude_exts=None)`, which no longer accepts `exclude_dirs` or `max_depth`, so this test currently raises `TypeError: ... unexpected keyword argument 'exclude_dirs'` at the build stage. `get_dir_hash` still accepts `exclude_dirs` / `exclude_exts`.

## How to Run

```bash
uv run pytest tests/test_file.py -s
```

> Since the input is the current directory, results vary with repository files; the test's criterion is that both digest methods agree, not a fixed hash value.
