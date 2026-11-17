# tests/test_symmetric.py

> 📅 Last Updated: 2026/11/17

## Purpose

Verify the symmetric mapping semantics of `celestialvault.instances.inst_symmetric.SymmetricMap`: after writing a key-value pair, both directions are queryable, and any key or value belongs to at most one pairing.

## Modules Under Test

| Module | File | Description |
|------|------|------|
| `SymmetricMap` | `src/celestialvault/instances/inst_symmetric.py` | A mapping container that automatically maintains a bidirectional key ↔ value index |

## Test Focus

### `test_symmetric_map_basic`

- After writing `m["a"] = "b"`, asserts:
  - `m["a"] == "b"` and `m["b"] == "a"` (readable in both directions)
  - `"a" in m` and `"b" in m`
  - `len(m) == 1` (a pair is counted once)
- Adds `m["x"] = "y"` and verifies that `keys()`, `values()`, and `items()` each return only one side of the pairing, with the sets being `{"a", "x"}`, `{"b", "y"}`, and `{("a", "b"), ("x", "y")}` respectively.
- Idempotent write: executing `m["a"] = "b"` again leaves the length at `2` and the contents unchanged.
- Rebinding: executing `m["a"] = "y"` first removes the old `a↔b` and `x↔y`, then establishes `a↔y`; asserts `"b" not in m`, `"x" not in m`, `len(m) == 1`, `m["a"] == "y"`.

## How to Run

```bash
uv run pytest tests/test_symmetric.py -s
```

> This file has the most complete assertions in the test suite and depends on no external files or network, so it can be used directly as a behavior regression test for `SymmetricMap`.
