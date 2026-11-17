# tests/test_TextTools.py

> 📅 最后更新日期: 2026/11/17

## 作用

验证 `celestialvault.tools.TextTools` 的字符串清洗、字典解析、文本有效性统计、表格格式化与 Reed-Solomon 编解码，以及 `NumberUtils` 中与之配套的容器尺寸计算。

## 被测模块

| 符号 | 文件 | 说明 |
|------|------|------|
| `pro_slash` | `src/celestialvault/tools/TextTools.py` | 折叠多余的反斜杠转义，并把 `\/` 还原为 `/` |
| `str_to_dict` | `src/celestialvault/tools/TextTools.py` | 按行分隔符与键值分隔符把字符串解析成字典 |
| `calculate_valid_chinese_text` | `src/celestialvault/tools/TextTools.py` | 计算中文字符占全文的比例 |
| `calculate_valid_text` | `src/celestialvault/tools/TextTools.py` | 计算有效字符占全文的比例 |
| `format_table` | `src/celestialvault/tools/TextTools.py` | 把二维数据渲染成带列名、行号的文本表格 |
| `string_split` | `src/celestialvault/tools/TextTools.py` | 按分隔符切分并丢弃空片段 |
| `rs_encode` / `rs_decode` | `src/celestialvault/tools/TextTools.py` | Reed-Solomon 编码与纠错解码 |
| `pad_bytes` / `unpad_bytes` | `src/celestialvault/tools/TextTools.py` | 按目标长度补位、按长度头去除补位 |
| `choose_square_container` / `redundancy_from_container` | `src/celestialvault/tools/NumberUtils.py` | 依据载荷长度与阈值计算方形容器边长、有效载荷与冗余长度 |

## 测试重点

### `test_pro_slash`

- 三组输入分别覆盖：
  - 混合斜杠与单反斜杠：`"(W//R\S/H\\U)"`，应保持不变
  - 转义斜杠的 URL：`https:\/\/...`，应还原为 `https://...`
  - 重复反斜杠：`r"this\\is\a\\test\\\\string"`，成对反斜杠折叠为单个
- 期望值与实际值都写入日志，无断言。

### `test_str_to_dict`

- 默认分隔符：输入 `"key1:value1\nkey2:value2\n\n:key3:value3"`，按换行与冒号解析，空行与行首多余冒号被跳过。
- 自定义分隔符：`line_delimiter=";"`、`key_value_delimiter="="`，并保留 `key3=` 这类空值。

### `_test_language_fingerprint`

- 以下划线开头的禁用测试，pytest 不会收集。函数体读取本地小说文件后调用 `language_fingerprint`，该函数已从 `TextTools` 中移除。

### `test_calculate_valid_text`

- 以《夜晚的潜水艇》的推荐语长文本为输入。
- 分别调用 `calculate_valid_chinese_text(text)` 与 `calculate_valid_text(text)`，打印两个比例。

### `test_format_table`

- 输入 4 行不等长数据（含中文与缺列行）、列名 `["Name", "Age", "Job", "City"]`、行名 3 项。
- 以 `index_header=r"行数\属性"`、`align="center"` 调用 `format_table`，缺列由默认 `fill_value="N/A"` 补齐。
- 只打印生成的表格文本。

### `test_string_split`

- 把 `"dfg4354df6g..."` 以 `"3"` 为分隔符切分，打印结果列表（空片段会被丢弃）。

### `test_rs_encode_decode`

- 生成 1KB 随机字节，`nsym=600`，刻意让冗余量大到触发分块逻辑。
- 断言 `len(encoded) == len(data) + nsym`。
- 随机破坏 100 个字节后调用 `rs_decode`，断言解码结果与原始数据逐字节相等。这是本文件唯一带强断言的正常测试。

### `test_rs_workflow`

- 端到端串联容器化 RS 流程：
  1. `choose_square_container(len(raw), 0.7)` 得到 `(side_length, max_payload, nsym)`
  2. `pad_bytes(raw, max_payload)` 补位
  3. `rs_encode(padded, nsym)` 编码
  4. `redundancy_from_container(side_length ** 2, 0.7)` 重新推算冗余长度后 `rs_decode`
  5. `unpad_bytes(decoded)` 去补位
- 通过日志比较 `unpadded == raw`：一致时 `logging.info`，不一致时 `logging.error`，没有 `assert`。

## 当前状态

> 🔴 测试模块顶部的导入仍包含 `language_fingerprint`，而该函数已不在 `TextTools` 中，导致整个文件在收集阶段报 `ImportError: cannot import name 'language_fingerprint'`，本文件内所有测试都无法运行。需删除该导入（及已禁用的 `_test_language_fingerprint`）后才能执行其余用例。

## 运行方式

```bash
uv run pytest tests/test_TextTools.py -s
```

> 除 `test_rs_encode_decode` 外，其余用例以日志输出人工比对为主；`_test_language_fingerprint` 依赖本地小说路径，属于禁用用例。
