# tests/test_ListDictTools.py

> 📅 最后更新日期: 2026/11/17

## 作用

验证 `celestialvault.tools.ListDictTools` 的四个基础工具：列表删元素、按规则批量替换、字典键集合运算、迭代器分批。

## 被测模块

| 模块 | 文件 | 说明 |
|------|------|------|
| `list_removes` | `src/celestialvault/tools/ListDictTools.py` | 删除列表中所有指定值并返回新列表 |
| `list_replace` | `src/celestialvault/tools/ListDictTools.py` | 按 `(旧值, 新值)` 规则批量替换列表元素 |
| `dictkey_mix` | `src/celestialvault/tools/ListDictTools.py` | 返回两个字典键的并集、交集与各自差集 |
| `batch_generator` | `src/celestialvault/tools/ListDictTools.py` | 把可迭代对象按固定大小切分成批 |

## 测试重点

### `test_list_removes`

- 输入 `[1, 2, 3, 2, 4, 2]`，移除所有 `2`。
- 日志中给出的期望输出为 `[1, 3, 4]`。

### `test_list_replace`

- 输入列表混合了整数、字符串、lambda、嵌套列表等类型：`[1, 2, "123456", "dfg3", [51, "a"], lambda x: x]`。
- 替换规则覆盖精确值替换 `(2, 5)`、子串替换 `("123", "321")`、字符串换成数字 `("dfg3", 6)`、按函数对象替换 `(lambda x: x, "def")`、列表整体替换 `([51, "a"], [15, "b"])`。
- 日志中的期望输出为 `[1, 5, '321456', 6, [15, 'b'], 'def']`。

### `test_dictkey_mix`

- 输入 `dict_a = {"a": 1, "b": 2, "c": 3}` 与 `dict_b = {"b": 2, "c": 4, "d": 5}`。
- 校验返回四元组：
  - `key_max`：键并集 `['a', 'b', 'c', 'd']`
  - `key_min`：键交集 `['b', 'c']`
  - `dif_key_a`：A 独有键 `['a']`
  - `dif_key_b`：B 独有键 `['d']`

### `test_batch_generator`

- 输入 `iter(range(1, 11))`，批大小 `3`。
- 期望切分为 `[[1, 2, 3], [4, 5, 6], [7, 8, 9], [10]]`，最后一行为不足一批的余数。

## 注意事项

> 四个测试均只通过 `logging.info` 打印「输入 / 期望 / 实际」，没有 `assert`。pytest 只会标记运行异常，正确性需要对照日志人工确认；运行时加 `-s` 并配置日志级别才能看到输出。

## 运行方式

```bash
uv run pytest tests/test_ListDictTools.py -s
```
