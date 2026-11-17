# tests/test_symmetric.py

> 📅 最后更新日期: 2026/11/17

## 作用

验证 `celestialvault.instances.inst_symmetric.SymmetricMap` 的对称映射语义：写入一对键值后，正向与反向都可查询，且任意键或值至多属于一个配对。

## 被测模块

| 模块 | 文件 | 说明 |
|------|------|------|
| `SymmetricMap` | `src/celestialvault/instances/inst_symmetric.py` | 自动维护 key ↔ value 双向索引的映射容器 |

## 测试重点

### `test_symmetric_map_basic`

- 写入 `m["a"] = "b"` 后断言：
  - `m["a"] == "b"` 且 `m["b"] == "a"`（双向可读）
  - `"a" in m` 与 `"b" in m`
  - `len(m) == 1`（一对只计一次）
- 追加 `m["x"] = "y"`，验证 `keys()`、`values()`、`items()` 各自只返回配对的一侧，且集合分别为 `{"a", "x"}`、`{"b", "y"}`、`{("a", "b"), ("x", "y")}`。
- 幂等写入：再次执行 `m["a"] = "b"`，长度仍为 `2`，内容不变。
- 改绑：执行 `m["a"] = "y"`，旧的 `a↔b` 与 `x↔y` 先被解除，再建立 `a↔y`；断言 `"b" not in m`、`"x" not in m`、`len(m) == 1`、`m["a"] == "y"`。

## 运行方式

```bash
uv run pytest tests/test_symmetric.py -s
```

> 该文件是测试集中断言最完整的一个，不依赖外部文件或网络，可直接作为 `SymmetricMap` 的行为回归测试。
