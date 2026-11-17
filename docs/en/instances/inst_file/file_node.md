# src/celestialvault/instances/inst_file/file_node.py

> 📅 Last Updated: 2026/11/17

## Source File - `src/celestialvault/instances/inst_file/file_node.py`

## Module Description

Defines the node types of a file tree: the base class `BaseNode`, the file node `FileNode`, the directory node `DirNode`, and the summary nodes for excluded items, `ExcludedFilesNode` and `ExcludedDirsNode`. Nodes contain metadata such as name, path, size, and modification time, and support lazy hash computation and formatted printing.

## Imports

- `hashlib` - hash computation
- `pathlib.Path` - path operations
- `dataclasses.dataclass` - data class decorator
- `celestialvault.instances.inst_units.HumanBytes` - human-readable byte size
- `celestialvault.instances.inst_units.HumanTimestamp` - human-readable timestamp
- `celestialvault.tools.FileOperations.get_file_hash` - file hash computation
- `celestialvault.tools.FileOperations.get_file_mtime` - file modification time retrieval
- `celestialvault.tools.FileOperations.get_dir_mtime` - directory modification time retrieval
- `celestialvault.instances.inst_file.file_util.to_string` - node string formatting

## Classes

### `BaseNode`

- Inherits: None
- Description: Common base class for file and directory nodes.

- Constructor: `__init__(self, name: str, node_path: Path, size: HumanBytes, mtime: HumanTimestamp, icon: str, level: int)`
  - Parameters:
    - `name` (`str`): Node name.
    - `node_path` (`Path`): The node's filesystem path.
    - `size` (`HumanBytes`): Node size.
    - `mtime` (`HumanTimestamp`): Node modification time.
    - `icon` (`str`): Node display icon.
    - `level` (`int`): The node's depth in the file tree.
  - Attributes:
    - `self._hash` (`str | None`): Cached hash value, initially `None`.

- Methods:

  #### `hash` (property)
  - Signature: `hash(self) -> str`
  - Description: Returns the cached hash value. The base class returns `_hash` or an empty string by default; subclasses override it with lazy computation.

  #### `is_dir(self)`
  - Signature: `is_dir(self) -> bool`
  - Description: Returns whether the node is a directory. The base class returns `False` by default; subclasses override it.

  #### `children` (property)
  - Signature: `children(self) -> list[BaseNode]`
  - Description: Returns the list of child nodes. Leaf nodes return an empty list.

  #### `print(self, level=None, prefix=None, name=None, suffix=None, max_name_len=None)`
  - Signature: `print(self, level: int | None = None, prefix: str | None = None, name: str | None = None, suffix: str | None = None, max_name_len: int | None = None) -> None`
  - Description: Prints the node information, using `to_string` for formatted output.
  - Parameters:
    - `level` (`int | None`): Indentation level; defaults to the node's own level.
    - `prefix` (`str | None`): Prefix string, empty by default.
    - `name` (`str | None`): Display name; defaults to the node name.
    - `suffix` (`str | None`): Suffix string; displays the size `(size)` by default.
    - `max_name_len` (`int | None`): Maximum length for name alignment.

- Related: Inherited by `FileNode`, `DirNode`, `ExcludedFilesNode`, and `ExcludedDirsNode`.

---

### `FileNode`

- Inherits: `BaseNode` (`@dataclass` decorated)
- Description: File node, representing a file in the file tree.

- Constructor: `__init__(self, name: str, suffix: str, node_path: Path, size: HumanBytes, mtime: HumanTimestamp, icon: str, level: int)`
  - Parameters:
    - `name` (`str`): File name.
    - `suffix` (`str`): File suffix.
    - `node_path` (`Path`): File path.
    - `size` (`HumanBytes`): File size.
    - `mtime` (`HumanTimestamp`): File modification time.
    - `icon` (`str`): Display icon.
    - `level` (`int`): Node depth.

- Methods:

  #### `hash` (property)
  - Signature: `hash(self) -> str`
  - Description: Lazily computes the file hash. Returns an empty string if the file does not exist; returns the cached value if the mtime has not changed; otherwise recomputes.

  #### `is_dir(self)`
  - Signature: `is_dir(self) -> bool`
  - Description: Returns `False`, indicating a file node.

- Related: Built and used by `file_tree.FileTree`; compared by `file_diff.compare_trees`.

---

### `DirNode`

- Inherits: `BaseNode` (`@dataclass` decorated)
- Description: Directory node, maintaining a list of child nodes. The icon is fixed to "📁".

- Constructor: `__init__(self, name: str, node_path: Path, size: HumanBytes, mtime: HumanTimestamp, level: int, children: list[BaseNode])`
  - Parameters:
    - `name` (`str`): Directory name.
    - `node_path` (`Path`): Directory path.
    - `size` (`HumanBytes`): Total directory size.
    - `mtime` (`HumanTimestamp`): Directory modification time.
    - `level` (`int`): Node depth.
    - `children` (`list[BaseNode]`): List of child nodes.

- Methods:

  #### `hash` (property)
  - Signature: `hash(self) -> str`
  - Description: Lazily computes the directory hash. It is computed from the combination of child node hashes. Returns an empty string if the directory does not exist; returns the cached value if the mtime has not changed.

  #### `_compute_dir_hash(self, algo='sha256')`
  - Signature: `_compute_dir_hash(self, algo: str = 'sha256') -> str`
  - Description: Computes the directory hash from the combination of child nodes. Iterates over child nodes with directories first and sorted by name, concatenates each child node's type marker (D/F), name, and hash, then computes the hash. Uses `[EMPTY]` as input when there are no child nodes.
  - Parameters: `algo` (`str`): Hash algorithm, defaults to `'sha256'`.
  - Returns: The directory's hash string.

  #### `is_dir(self)`
  - Signature: `is_dir(self) -> bool`
  - Description: Returns `True`, indicating a directory node.

- Related: Built and used by `file_tree.FileTree`; used by `file_diff.compare_trees` and `file_diff.FileDiff`; uses `inst_units.HumanBytes` and `HumanTimestamp` to represent size and time; uses `file_util.to_string` for formatted printing.

---

### `ExcludedFilesNode`

- Inherits: `BaseNode`
- Description: Summary node for excluded files, recording the count and total size of excluded files. The icon is fixed to "📄".

- Constructor: `__init__(self, count: int, node_path: Path, size: HumanBytes, mtime: HumanTimestamp, level: int)`
  - Parameters:
    - `count` (`int`): Number of excluded files.
    - `node_path` (`Path`): Path of the containing directory.
    - `size` (`HumanBytes`): Total size of the excluded files.
    - `mtime` (`HumanTimestamp`): The latest modification time among the excluded files.
    - `level` (`int`): Node depth.
  - Attributes:
    - `count` (`int`): Number of excluded files.

- Methods:

  #### `hash` (property)
  - Signature: `hash(self) -> str`
  - Description: Excluded nodes do not compute a hash and return an empty string.

  #### `is_dir(self)`
  - Signature: `is_dir(self) -> bool`
  - Description: Returns `False`; a file summary node is not a directory.

- Related: Created by `file_tree.FileTree.build_from_path` when excluded files exist.

---

### `ExcludedDirsNode`

- Inherits: `BaseNode`
- Description: Summary node for excluded directories, recording the count and total size of excluded directories. The icon is fixed to "📁".

- Constructor: `__init__(self, count: int, node_path: Path, size: HumanBytes, mtime: HumanTimestamp, level: int)`
  - Parameters:
    - `count` (`int`): Number of excluded directories.
    - `node_path` (`Path`): Path of the containing directory.
    - `size` (`HumanBytes`): Total size of the excluded directories.
    - `mtime` (`HumanTimestamp`): The latest modification time among the excluded directories.
    - `level` (`int`): Node depth.
  - Attributes:
    - `count` (`int`): Number of excluded directories.

- Methods:

  #### `hash` (property)
  - Signature: `hash(self) -> str`
  - Description: Excluded nodes do not compute a hash and return an empty string.

  #### `is_dir(self)`
  - Signature: `is_dir(self) -> bool`
  - Description: Returns `True`; a directory summary node is a directory.

- Related: Created by `file_tree.FileTree.build_from_path` when excluded directories exist.

---

- Usage Example:

```python
from pathlib import Path
from celestialvault.instances.inst_file.file_node import FileNode, DirNode
from celestialvault.instances.inst_units import HumanBytes, HumanTimestamp

# 创建文件节点
file_node = FileNode(
    name="readme.txt",
    suffix=".txt",
    node_path=Path("/project/readme.txt"),
    size=HumanBytes(1024),
    mtime=HumanTimestamp.now(),
    icon="📄",
    level=1,
)
file_node.print()  # 打印文件节点信息

# 创建目录节点
dir_node = DirNode(
    name="project",
    node_path=Path("/project"),
    size=HumanBytes(4096),
    mtime=HumanTimestamp.now(),
    level=0,
    children=[file_node],
)
print(dir_node.hash)  # 计算目录哈希
```

- Related: Built and used by `file_tree.FileTree`; used by `file_diff.compare_trees` and `file_diff.FileDiff`; uses `inst_units.HumanBytes` and `HumanTimestamp` to represent size and time; uses `file_util.to_string` for formatted printing.
