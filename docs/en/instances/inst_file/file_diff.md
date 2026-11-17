# src/celestialvault/instances/inst_file/file_diff.py

> 📅 Last Updated: 2026/11/17

## Source File - `src/celestialvault/instances/inst_file/file_diff.py`

## Module Description

Provides directory difference comparison functionality, including the difference result data class `FileDiff` and the directory tree comparison function `compare_trees`. `FileDiff.sync_dirs` internally uses `celestialflow.TaskExecutor` to execute deletion/copy tasks in parallel.

## Imports

- `pathlib.Path` - path operations
- `dataclasses.dataclass`, `dataclasses.field` - data classes
- `celestialflow.TaskExecutor` - task execution (concurrently executes deletion/copy in `sync_dirs`)
- `wcwidth.wcswidth` - wide-character width calculation
- `celestialvault.instances.inst_units.HumanBytes` - human-readable byte size
- `celestialvault.instances.inst_units.HumanTimestamp` - human-readable timestamp
- `celestialvault.tools.FileOperations.delete_file_or_dir` - file/directory deletion
- `celestialvault.tools.FileOperations.copy_file_or_dir` - file/directory copy
- `celestialvault.tools.FileOperations.append_hash_to_filename` - append hash to file name
- `celestialvault.tools.TextTools.format_table` - table formatting
- `celestialvault.instances.inst_file.file_node.BaseNode` - base node
- `celestialvault.instances.inst_file.file_node.DirNode` - directory node
- `celestialvault.instances.inst_file.file_node.ExcludedFilesNode` - summary node for excluded files
- `celestialvault.instances.inst_file.file_node.ExcludedDirsNode` - summary node for excluded directories
- `celestialvault.instances.inst_file.file_tree.FileTree` - file tree

## Classes

### `FileDiff`

- Inherits: None (`@dataclass`)
- Description: The difference comparison result of two directories, containing the lists of files that exist on only one side and files whose content differs.

- Fields:
  - `left_path` (`Path`): Path of the left directory.
  - `right_path` (`Path`): Path of the right directory.
  - `only_in_left` (`list[Path]`): List of relative paths of files that exist only on the left side.
  - `only_in_right` (`list[Path]`): List of relative paths of files that exist only on the right side.
  - `different_files` (`list[Path]`): List of relative paths of files that exist on both sides but whose content differs.
  - `compare_hash` (`bool`): Whether to compare file contents by hash value.
  - `diff_size_left` (`HumanBytes`): Total size of the diff files on the left side, defaults to `HumanBytes(0)`.
  - `diff_size_right` (`HumanBytes`): Total size of the diff files on the right side, defaults to `HumanBytes(0)`.
  - `diff_tree` (`FileTree | None`): The diff file tree, defaults to `None`.

- Methods:

  #### `is_identical(self)`
  - Signature: `is_identical(self) -> bool`
  - Description: Determines whether the two directories are completely identical (no differing files).

  #### `print_diff_tree(self)`
  - Signature: `print_diff_tree(self) -> None`
  - Description: Prints the differing files in a tree structure, and displays a summary table of the diff sizes of both directories. If there are no differences, prints "No different files found.".

  #### `sync_dirs(self, mode='->')`
  - Signature: `sync_dirs(self, mode: str = '->') -> None`
  - Description: Synchronizes the two folders based on the difference result.
  - Parameters:
    - `mode` (`str`): Synchronization mode:
      - `'->'`: Left side takes priority; delete files unique to the right side, and copy the left-only and differing files to the right side.
      - `'<-'`: Right side takes priority; reverse the operations.
      - `'<->'`: Bidirectional synchronization; differing files are copied separately after appending a hash to their file names.
  - Raises: `ValueError` - invalid mode.

  #### `to_dict(self)`
  - Signature: `to_dict(self) -> dict`
  - Description: Converts the difference result into a serializable dictionary.

- Usage Example:

```python
from celestialvault.instances.inst_file.file_diff import compare_trees
from celestialvault.instances.inst_file.file_tree import FileTree

tree1 = FileTree.build_from_path("/path/to/dir1")
tree2 = FileTree.build_from_path("/path/to/dir2")

diff = compare_trees(tree1, tree2, compare_hash=True)

if not diff.is_identical():
    diff.print_diff_tree()
    # 以 dir1 为主同步到 dir2
    diff.sync_dirs(mode="->")
```

- Related: Uses `file_node.BaseNode`/`DirNode`/`ExcludedFilesNode`/`ExcludedDirsNode` to build the diff tree; uses `file_tree.FileTree` to store the diff tree; uses `inst_units.HumanBytes`/`HumanTimestamp` to represent sizes and times.

## Top-Level Functions

### `compare_trees(tree1, tree2, compare_hash=False)`
- Signature: `compare_trees(tree1: FileTree, tree2: FileTree, compare_hash: bool = False) -> FileDiff`
- Description: Compares two file trees and returns a `FileDiff` object containing the difference information. Recursively compares the nodes of the two trees:
  - Nodes unique to the left are added to `only_in_left`
  - Nodes unique to the right are added to `only_in_right`
  - When both are files but their size or hash differs, they are added to `different_files`
  - When both are directories, they are compared recursively
  - When one is a file and the other is a directory, each is added to its respective unique list
- Parameters:
  - `tree1` (`FileTree`): The first file tree.
  - `tree2` (`FileTree`): The second file tree.
  - `compare_hash` (`bool`): Whether to compare file contents by hash value, defaults to `False` (size only).
- Returns: A `FileDiff` object containing the difference information of the two trees.
