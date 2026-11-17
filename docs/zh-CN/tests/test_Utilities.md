# tests/test_Utilities.py

> 📅 最后更新日期: 2026/11/17

## 作用

验证 `celestialvault.tools.Utilities` 的对象内存估算与函数计时装饰器。

## 被测模块

| 模块 | 文件 | 说明 |
|------|------|------|
| `get_total_size` | `src/celestialvault/tools/Utilities.py` | 递归统计列表、元组、集合、字典等容器的内存占用，返回 `HumanBytes` |
| `log_time` | `src/celestialvault/tools/Utilities.py` | 装饰器，记录被装饰函数的执行耗时 |

## 测试重点

### `test_get_total_size`

- 构造同时包含列表、元组、集合与嵌套字典的复合对象：

  ```python
  data = {
      "key1": [1, 2, 3],
      "key2": (4, 5),
      "key3": {6, 7, 8},
      "key4": {"nested_key": [9, 10]},
  }
  ```

- 调用 `get_total_size(data)`，日志中给出的期望输出约为 `1KB 423B`。

### `test_log_time`

- 用 `@log_time` 装饰一个 `time.sleep(num)` 后打印数字的函数 `print_num`。
- 调用 `print_num(5)`，检查装饰器能否输出执行耗时且不改变原函数行为。

## 注意事项

> 两个测试都只写日志、不做断言；`get_total_size` 的结果依赖 Python 版本与对象布局，期望值仅作参考。

## 运行方式

```bash
uv run pytest tests/test_Utilities.py -s
```
