# src/celestialvault/instances/inst_file/file_tree.py

> 📅 Last Updated: 2026/11/17

## Source File - `src/celestialvault/instances/inst_file/file_tree.py`

## Module Description

Provides the file tree class `FileTree`, which supports recursively building a file tree from a filesystem path, serializing/deserializing to JSON, mtime-based incremental updates, and formatted printing.

## Imports

- `json` - JSON serialization
- `pathlib.Path` - path operations
- `typing.Any` - type annotations
- `wcwidth.wcswidth` - wide-character width calculation
- `celestialvault.constants.FILE_ICONS` - file icon mapping
- `celestialvault.instances.inst_units.HumanBytes` - human-readable byte size
- `celestialvault.instances.inst_units.HumanTimestamp` - human-readable timestamp
- `celestialvault.tools.FileOperations.get_dir_mtime` - get directory modification time
- `celestialvault.tools.FileOperations.get_dir_size` - get directory size
- `celestialvault.tools.FileOperations.get_file_mtime` - get file modification time
- `celestialvault.tools.FileOperations.get_file_size` - get file size
- `celestialvault.instances.inst_file.file_node.BaseNode` - base node
- `celestialvault.instances.inst_file.file_node.FileNode` - file node
- `celestialvault.instances.inst_file.file_node.DirNode` - directory node
- `celestialvault.instances.inst_file.file_node.ExcludedDirsNode` - summary node for excluded directories
- `celestialvault.instances.inst_file.file_node.ExcludedFilesNode` - summary node for excluded files

## Classes

### `FileTree`

- Inherits: None
- Description: File tree, containing the root directory node and the path. Supports building from the filesystem, JSON serialization/deserialization, incremental updates, and formatted printing.

- Constructor: `__init__(self, root: DirNode, path: Path)`
  - Parameters:
    - `root` (`DirNode`): The root directory node.
    - `path` (`Path`): The root directory path.

- Class Attributes:
  - `_CACHE_DIR` (`str`): Cache directory name, with the value `".file_tree"`.

- Methods:

  #### `build_from_path(cls, root_path, exclude_names=None, exclude_exts=None)` (class method)
  - Signature: `build_from_path(cls, root_path: Path | str, exclude_names: set[str] | None = None, exclude_exts: set[str] | None = None) -> FileTree`
  - Description: Recursively builds a file tree from a path. During construction, directory names in `exclude_names` and file extensions in `exclude_exts` are skipped (extension comparison is case-insensitive), and excluded items are recorded as summary nodes.
  - Parameters:
    - `root_path` (`Path | str`): The root directory path.
    - `exclude_names` (`set[str] | None`): Set of directory names to exclude.
    - `exclude_exts` (`set[str] | None`): Set of file extensions to exclude.
  - Returns: The built `FileTree` object.
  - Raises: `ValueError` - raised when the path is not a directory.

  #### `save(self)`
  - Signature: `save(self) -> Path`
  - Description: Serializes the file tree to JSON and saves it to `<root>/.file_tree/<root_name>.json`. The JSON additionally stores `root_mtime` for comparison during `update`.
  - Returns: The path of the written JSON file.

  #### `load(cls, root_path)` (class method)
  - Signature: `load(cls, root_path: str | Path) -> FileTree`
  - Description: Restores the file tree from `<root_path>/.file_tree/<dir_name>.json`.
  - Parameters:
    - `root_path` (`str | Path`): The root directory path.
  - Returns: The restored `FileTree` object.
  - Raises: `FileNotFoundError` - raised when the cache file does not exist.

  #### `update(self)`
  - Signature: `update(self) -> bool`
  - Description: Checks whether the directory mtime has changed; if so, rebuilds and saves. Comparison method: recomputes the root's mtime and compares it with the `root_mtime` recorded in the cached JSON.
  - Returns: `True` means it was updated, `False` means there was no change.

  #### `print_tree(self, max_depth=3, show_files=True)`
  - Signature: `print_tree(self, max_depth: int = 3, show_files: bool = True) -> None`
  - Description: Recursively prints the entire file tree, with directories first and files after. Non-empty directories beyond the maximum depth are shown in a collapsed state; when `show_files=False`, only the directory structure is printed.
  - Parameters:
    - `max_depth` (`int`): Maximum printing depth, defaults to `3`.
    - `show_files` (`bool`): Whether to show file nodes, defaults to `True`.

  #### `_node_to_dict(self, node)` (internal method)
  - Description: Recursively converts a node into a JSON-serializable dictionary.

  #### `_dict_to_node(d)` (static method)
  - Description: Recursively restores a dictionary into a node.

  #### `_cache_path(self)` (internal method)
  - Description: Returns the path of the cache JSON, `<root>/.file_tree/<root_name>.json`.

- Usage Example:

```python
from pathlib import Path
from celestialvault.instances.inst_file.file_tree import FileTree

# 从路径构建文件树，排除 .git 和 node_modules，以及 .pyc/.log 文件
tree = FileTree.build_from_path(
    Path("/path/to/directory"),
    exclude_names={".git", "node_modules"},
    exclude_exts={".pyc", ".log"},
)

# 打印文件树（最大深度 4，显示文件）
tree.print_tree(max_depth=4, show_files=True)

# 保存到 JSON 缓存
tree.save()

# 从缓存加载
tree = FileTree.load("/path/to/directory")

# 增量更新（目录变化时重建）
updated = tree.update()
if updated:
    print("文件树已更新")

# 仅打印目录结构
tree.print_tree(show_files=False)
```

- Related: Uses `file_node.FileNode`, `file_node.DirNode`, `file_node.ExcludedDirsNode`, and `file_node.ExcludedFilesNode` to build the node tree; used by `file_diff.compare_trees` for directory comparison; uses `inst_units.HumanBytes` and `HumanTimestamp` to represent file attributes.
