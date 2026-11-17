# src/celestialvault/instances/inst_file/__init__.py

> 📅 最后更新日期: 2026/11/17

## 源文件
- `src/celestialvault/instances/inst_file/__init__.py`

## 模块说明
无模块级文档字符串。该文件将 `file_diff` 与 `file_tree` 中的公开符号汇总导出，并提供 `__all__`，使调用方可以直接 `from celestialvault.instances.inst_file import FileTree`。

## 导入依赖
- `from .file_diff import FileDiff, compare_trees`
- `from .file_tree import FileTree`

## 模块常量
- `__all__` = `["FileDiff", "FileTree", "compare_trees"]`（顺序与源码一致）

## 公开导出（按子模块分组）

| 子模块 | 导出符号 | 类型 | 说明 |
|--------|---------|------|------|
| `file_diff` | `FileDiff` | 数据类 | 两个目录的差异比较结果，含 `is_identical`、`print_diff_tree`、`sync_dirs`、`to_dict` 等方法 |
| `file_diff` | `compare_trees` | 函数 | 对比两棵 `FileTree`，返回 `FileDiff` |
| `file_tree` | `FileTree` | 类 | 文件树构建、JSON 缓存、增量更新与打印 |

> `file_node`（`BaseNode`/`FileNode`/`DirNode`/`ExcludedFilesNode`/`ExcludedDirsNode`）与 `file_util`（`to_string`）未通过本 `__init__` 导出，需从对应子模块导入。

## 顶层函数
- 无（`compare_trees` 由 `file_diff` 重导出）

## 类
- 无（`FileDiff`、`FileTree` 由子模块重导出）

## 使用示例

```python
from celestialvault.instances.inst_file import FileDiff, FileTree, compare_trees

tree1 = FileTree.build_from_path("./dir1")
tree2 = FileTree.build_from_path("./dir2")
diff = compare_trees(tree1, tree2)
print(diff.is_identical())
```
