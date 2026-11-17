# tests/test_file.py

> 📅 最后更新日期: 2026/11/17

## 作用

验证 `FileTree` 构建出的目录树根哈希与独立函数 `get_dir_hash` 计算的哈希一致，同时演示目录树的构建与打印流程。

## 被测模块

| 模块 | 文件 | 说明 |
|------|------|------|
| `FileTree` | `src/celestialvault/instances/inst_file/file_tree.py` | 从本地路径构建目录树，由 `instances/inst_file/__init__.py` 导出 |
| `get_dir_hash` | `src/celestialvault/tools/FileOperations.py` | 递归计算目录内容哈希 |

## 测试重点

### `test_print_tree`

- 以当前工作目录 `r"."` 为输入，按固定规则过滤：
  - 排除目录：`.git`、`.pytest_cache`、`.vscode`、`__pycache__`、`logs`、`fallback`、`old_logs`
  - 排除扩展名：`.txt`、`.prof`、`.json`、`.ipynb`
- 调用 `FileTree.build_from_path(r".", exclude_dirs=..., exclude_exts=..., max_depth=99)` 构建目录树，并执行 `file_tree.print_tree()`。
- 断言 `file_tree.root.hash` 等于 `get_dir_hash(r".", exclude_dirs=..., exclude_exts=...)` 的返回值，确认两种目录摘要实现结果一致。

## 当前状态

> ⚠️ 该测试与当前 `FileTree.build_from_path` 签名不一致。现行签名为 `build_from_path(root_path, exclude_names=None, exclude_exts=None)`，不再接受 `exclude_dirs` 与 `max_depth`，因此该测试目前会在构建阶段抛出 `TypeError: ... unexpected keyword argument 'exclude_dirs'`。`get_dir_hash` 仍接受 `exclude_dirs` / `exclude_exts`。

## 运行方式

```bash
uv run pytest tests/test_file.py -s
```

> 因输入是当前目录，结果会随仓库文件变化；测试的判定点是两种摘要方法结果一致，而非固定哈希值。
