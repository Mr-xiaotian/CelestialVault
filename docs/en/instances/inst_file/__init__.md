# src/celestialvault/instances/inst_file/__init__.py

> 📅 Last Updated: 2026/11/17

## Source File
- `src/celestialvault/instances/inst_file/__init__.py`

## Module Description
No module-level docstring. This file aggregates and exports the public symbols from `file_diff` and `file_tree`, and provides `__all__` so that callers can directly use `from celestialvault.instances.inst_file import FileTree`.

## Imports
- `from .file_diff import FileDiff, compare_trees`
- `from .file_tree import FileTree`

## Module Constants
- `__all__` = `["FileDiff", "FileTree", "compare_trees"]` (the order matches the source)

## Public Exports (grouped by submodule)

| Submodule | Exported Symbol | Type | Description |
|--------|---------|------|------|
| `file_diff` | `FileDiff` | Data class | The difference comparison result of two directories, with methods such as `is_identical`, `print_diff_tree`, `sync_dirs`, and `to_dict` |
| `file_diff` | `compare_trees` | Function | Compares two `FileTree` instances and returns a `FileDiff` |
| `file_tree` | `FileTree` | Class | File tree construction, JSON caching, incremental updates, and printing |

> `file_node` (`BaseNode`/`FileNode`/`DirNode`/`ExcludedFilesNode`/`ExcludedDirsNode`) and `file_util` (`to_string`) are not exported through this `__init__`; they must be imported from their respective submodules.

## Top-Level Functions
- None (`compare_trees` is re-exported from `file_diff`)

## Classes
- None (`FileDiff` and `FileTree` are re-exported from submodules)

## Usage Example

```python
from celestialvault.instances.inst_file import FileDiff, FileTree, compare_trees

tree1 = FileTree.build_from_path("./dir1")
tree2 = FileTree.build_from_path("./dir2")
diff = compare_trees(tree1, tree2)
print(diff.is_identical())
```
