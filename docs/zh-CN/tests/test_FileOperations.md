# tests/test_FileOperations.py

> 📅 最后更新日期: 2026/11/17

## 作用

验证 `celestialvault.tools.FileOperations` 的文件查重链路：先检测内容相同的文件，再生成可读的重复文件报告。

## 被测模块

| 模块 | 文件 | 说明 |
|------|------|------|
| `detect_identical_files` | `src/celestialvault/tools/FileOperations.py` | 先按文件大小初筛、再按内容哈希确认重复文件 |
| `duplicate_report` | `src/celestialvault/tools/FileOperations.py` | 将重复结果格式化为文本报告并打印 |

## 测试重点

### `test_detect_identical_files`

- 以 `"."` 作为 `detect_identical_files` 的输入，扫描当前目录下的普通文件。
- 将返回的重复文件字典交给 `duplicate_report`，由后者打印分组报告。
- 测试没有断言，只要两个函数正常返回即视为通过，重复文件数量需人工查看输出。

### `_test_compress_dir`

- 以下划线开头的占位函数，函数体只有 `pass`，注释中保留了外部目录路径示例；pytest 不会收集它。

## 注意事项

> `detect_identical_files` 的形参为 `dir_list: list[Path]`，而测试直接传入字符串 `"."`。字符串按字符迭代后恰好得到 `"."` 这一项，所以能运行，但与该接口的预期类型不一致；后续扩展为多目录扫描时应改为路径列表。

## 运行方式

```bash
uv run pytest tests/test_FileOperations.py -s
```

> 结果随仓库内容变化，主要用途是检查接口可正常运行。
