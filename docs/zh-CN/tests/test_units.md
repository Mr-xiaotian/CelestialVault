# tests/test_units.py

> 📅 最后更新日期: 2026/11/17

## 作用

验证 `celestialvault.instances.inst_units` 中三个「人类可读」数值类型 `HumanBytes`、`HumanTime`、`HumanTimestamp` 的构造、运算、格式化与时区切换。

## 被测模块

| 模块 | 文件 | 说明 |
|------|------|------|
| `HumanBytes` | `src/celestialvault/instances/inst_units.py` | 继承 `int`，支持 `"1GB 512MB"` 这类字符串解析与人类可读 `__str__` / `__repr__` |
| `HumanTime` | `src/celestialvault/instances/inst_units.py` | 继承 `float`，支持 `"2h 15m 30s"` 解析、负数时长与算术运算 |
| `HumanTimestamp` | `src/celestialvault/instances/inst_units.py` | 时间戳封装，支持 `now()`、`with_tz()`、`to_iso()` 与时间差运算 |

## 测试重点

### `test_human_types`

- **HumanBytes**
  - 从整数 `123456789` 构造
  - 从字符串 `"1GB 512MB"` 解析（多段数值累加）
  - 测试 `b1 + b2`、`b1 * 2` 的运算结果类型与显示
  - 打印 `repr(b1)`
- **HumanTime**
  - 从浮点秒数 `5400.0` 构造
  - 从字符串 `"2h 15m 30s"` 解析
  - 测试 `t1 + t2`、`t1 * 3`
  - 打印负时长 `HumanTime(-3700)` 的显示
- **HumanTimestamp**
  - 从浮点时间戳 `1742978962.1039817` 构造
  - 调用 `HumanTimestamp.now()` 获取当前时间
  - `ts2 - ts1` 应返回 `HumanTime`
  - 测试 `ts1 + 60`、`repr(ts1)`
  - `ts1.to_iso()` 输出 ISO 格式
  - `ts1.with_tz(ZoneInfo("UTC"))` 切换时区

## 注意事项

> 该测试没有断言，所有结果通过 `print` 输出，用于观察三个类型的字符串表现与运算返回类型；运行时必须加 `-s`。

## 运行方式

```bash
uv run pytest tests/test_units.py -s
```
