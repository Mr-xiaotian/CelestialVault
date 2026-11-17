# tests/test_findiff.py

> 📅 最后更新日期: 2026/11/17

## 作用

验证 `celestialvault.instances.inst_findiff.Findiffer` 的差异对比能力，覆盖纯字符串差异与键值对（字典）差异两类场景。

## 被测模块

| 模块 | 文件 | 说明 |
|------|------|------|
| `Findiffer` | `src/celestialvault/instances/inst_findiff.py` | 按分隔符切分并对差异片段做高亮输出 |
| `str_to_dict` | `src/celestialvault/tools/TextTools.py` | 将 Cookie 风格字符串解析成字典，供 `fd_dict` 使用 |

## 测试重点

### `test_fd_str`

- 创建 `Findiffer("[", "]", "[]")` 实例，分别用 `norm_end`、`diff_end`、`split_part_str` 三个标记参数控制输出。
- 依次比较 6 组字符串，覆盖：
  - 纯数字局部差异：`"1657"` vs `"1626"`
  - 数字中夹杂字母：`"1234dtyjdtyjdtyj6789"` vs `"123456789"`
  - 位数不同的数字：`"1239945"` vs `"2923476"`
  - 键值对形式的字符串：`"WBtopGlobal_register_version=..."` vs `"wb_view_log=..."`（含 `=` 与 `\*`）
  - 单字符差异：`"GGT"` vs `"GTT"`
  - 无公共字符：`"132"` vs `"456"`
- `fd_str` 直接向控制台输出差异与相似度，测试不做断言。

### `test_fd_dict`

- 用 `str_to_dict(str_0, line_delimiter=";", key_value_delimiter="=")` 将两条浏览器 Cookie 串解析成字典。
- 调用 `findiffer.fd_dict(dict_a, dict_b)`，输出新增、删除、修改的键值对。
- 同样只打印结果，不做断言。

## 运行方式

```bash
uv run pytest tests/test_findiff.py -s
```

> 必须带 `-s`，否则看不到 `Findiffer` 的高亮输出；测试价值在于人工核对差异标记是否符合预期。
