# tests/test_NumberUtils.py

> 📅 最后更新日期: 2026/11/17

## 作用

验证 `celestialvault.tools.NumberUtils` 中基于圆周率数字串的提取、定位、组合覆盖率与频次统计函数，数据源为 `celestialvault.constants.pi_digit.PI_STR_1E6`（前 100 万位 π）。

## 被测模块

| 模块 | 文件 | 说明 |
|------|------|------|
| `get_pi_digits` | `src/celestialvault/tools/NumberUtils.py` | 取 π 的单个区间数字；测试中已导入但未调用 |
| `get_pi_digits_from_ranges` | `src/celestialvault/tools/NumberUtils.py` | 批量拼接多个 `(start, end)` 区间的数字 |
| `segment_search_in_pi` | `src/celestialvault/tools/NumberUtils.py` | 将目标串按段切分后在 π 中检索，返回位置字典 |
| `greedy_search_in_pi` | `src/celestialvault/tools/NumberUtils.py` | 贪心策略在 π 中定位目标串 |
| `find_all_combinations_ratio` | `src/celestialvault/tools/NumberUtils.py` | 统计所有定长数字组合在目标串中的覆盖比例 |
| `digit_frequency` | `src/celestialvault/tools/NumberUtils.py` | 统计各数字出现频率 |

## 测试重点

### `test_get_pi_digits_from_ranges`

- 准备 10 组 `(start, end)` 区间，如 `(13783, 13787)`、`(115786, 115790)`、`(167, 169)`。
- 调用 `get_pi_digits_from_ranges(position)` 批量取数。
- 日志中的期望结果为 `552244442871634579700161695178671319555995250019`。

### `test_segment_search_in_pi`

- 目标串为以 `-` 连接的 8 段数字：`"552244-442871-634579-700161-695178-671319-555995-250019"`。
- 调用 `segment_search_in_pi(sequence_1, 5)`，以 5 为段长做分段搜索，打印返回的位置字典。
- 同文件中的 `sequence_0` 仅为对照样例，未被使用。

### `test_greedy_search_in_pi`

- 使用同一目标串调用 `greedy_search_in_pi(sequence_1)`，打印贪心搜索的定位结果。

### `test_find_all_combinations_ratio`

- 以 `PI_STR_1E6` 为输入、窗口长度 `4`，调用 `find_all_combinations_ratio(PI_STR_1E6, 4)`。
- 日志中的期望值约为 `0.9999111111111111`。

### `test_digit_frequency`

- 调用 `digit_frequency(PI_STR_1E6)`，打印 0–9 各数字的出现次数与频率分布。

## 注意事项

> 五个测试都只打印结果，没有 `assert`，需要在命令行用 `-s` 查看输出并与日志中的期望值人工比对。

## 运行方式

```bash
uv run pytest tests/test_NumberUtils.py -s
```

> 依赖 `celestialvault.constants.pi_digit.PI_STR_1E6`，该常量规模较大，导入与统计会有一定内存与时间开销。
