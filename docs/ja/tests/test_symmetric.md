# tests/test_symmetric.py

> 📅 最終更新日: 2026/11/17

## 役割

`celestialvault.instances.inst_symmetric.SymmetricMap` の対称マッピングのセマンティクスを検証します。キー・値のペアを 1 組書き込むと、正方向からも逆方向からも照会でき、任意のキーまたは値は最大 1 つのペアにのみ属します。

## 対象モジュール

| モジュール | ファイル | 説明 |
|------|------|------|
| `SymmetricMap` | `src/celestialvault/instances/inst_symmetric.py` | key ↔ value の双方向インデックスを自動で維持するマッピングコンテナ |

## テストの要点

### `test_symmetric_map_basic`

- `m["a"] = "b"` を書き込んだ後に以下をアサートします：
  - `m["a"] == "b"` かつ `m["b"] == "a"`（双方向で読み取り可能）
  - `"a" in m` と `"b" in m`
  - `len(m) == 1`（1 組は 1 回だけ数える）
- `m["x"] = "y"` を追加し、`keys()`、`values()`、`items()` がそれぞれペアの片側のみを返し、その集合が `{"a", "x"}`、`{"b", "y"}`、`{("a", "b"), ("x", "y")}` であることを検証します。
- 冪等な書き込み：再度 `m["a"] = "b"` を実行しても、長さは `2` のままで内容は変わりません。
- 再結合：`m["a"] = "y"` を実行すると、古い `a↔b` と `x↔y` が先に解除され、次に `a↔y` が確立されます。`"b" not in m`、`"x" not in m`、`len(m) == 1`、`m["a"] == "y"` をアサートします。

## 実行方法

```bash
uv run pytest tests/test_symmetric.py -s
```

> このファイルはテスト群の中で最も完全なアサートを持つもので、外部ファイルやネットワークに依存しないため、`SymmetricMap` の挙動回帰テストとしてそのまま利用できます。
