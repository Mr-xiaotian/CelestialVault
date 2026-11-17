# src/celestialvault/instances/inst_file/file_util.py

> 📅 Last Updated: 2026/11/17

## Source File - `src/celestialvault/instances/inst_file/file_util.py`

## Module Description

Provides a string formatting utility function for file tree nodes.

## Imports

- `celestialvault.tools.FileOperations.align_width` - width alignment utility

## Top-Level Functions

### `to_string(indent, icon, prefix, name, suffix, max_name_len=0)`
- Signature: `to_string(indent: str, icon: str, prefix: str, name: str, suffix: str, max_name_len: int = 0) -> str`
- Description: Formats a node into a string representation with indentation, icon, prefix, and suffix. Output format: `"{indent}{icon} {prefix}{aligned_name}\t{suffix}"`.
- Parameters:
  - `indent` (`str`): Indentation string (e.g. `"    "` for one level of indentation).
  - `icon` (`str`): Node icon string (e.g. `"📁"`, `"📄"`).
  - `prefix` (`str`): Prefix before the node name.
  - `name` (`str`): Node name string.
  - `suffix` (`str`): Suffix after the node name (e.g. the size information `"(1KB)"`).
  - `max_name_len` (`int`): Maximum name length, used for alignment, defaults to `0`.
- Returns: The formatted node string.

- Usage Example:

```python
from celestialvault.instances.inst_file.file_util import to_string

line = to_string(
    indent="    ",
    icon="📄",
    prefix="",
    name="readme.txt",
    suffix="(1KB)",
    max_name_len=20,
)
print(line)  # "    📄 readme.txt          (1KB)"
```

- Related: Called by `file_node.BaseNode.print` for formatted output; relies on `celestialvault.tools.FileOperations.align_width` for width alignment.
