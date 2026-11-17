# src/celestialvault/instances/inst_file/file_util.py

> 📅 最終更新日: 2026/11/17

## ソースファイル - `src/celestialvault/instances/inst_file/file_util.py`

## モジュール説明

ファイルツリーノードの文字列フォーマット用ツール関数を提供します。

## 依存関係

- `celestialvault.tools.FileOperations.align_width` - 幅を揃えるためのツール

## トップレベル関数

### `to_string(indent, icon, prefix, name, suffix, max_name_len=0)`
- シグネチャ: `to_string(indent: str, icon: str, prefix: str, name: str, suffix: str, max_name_len: int = 0) -> str`
- 説明: ノードをインデント、アイコン、前置、後置を伴う文字列表現にフォーマットします。出力形式: `"{indent}{icon} {prefix}{aligned_name}\t{suffix}"`。
- 引数:
  - `indent` (`str`): インデント文字列（`"    "` は 1 段階のインデントを表す）。
  - `icon` (`str`): ノードのアイコン文字列（`"📁"`、`"📄"` など）。
  - `prefix` (`str`): ノード名の前の前置。
  - `name` (`str`): ノード名の文字列。
  - `suffix` (`str`): ノード名の後の後置（サイズ情報 `"(1KB)"` など）。
  - `max_name_len` (`int`): 整列に使用する最大名前長。既定値は `0`。
- 戻り値: フォーマットされたノード文字列。

- 使用例:

```python
from celestialvault.instances.inst_file.file_util import to_string

line = to_string(
    indent="    ",
    icon="📄",
    prefix="",
    name="readme.txt",
    suffix="(1KB)",
    max_name_len=20,
)
print(line)  # "    📄 readme.txt          (1KB)"
```

- 関連: `file_node.BaseNode.print` から呼び出されてフォーマット出力を行い、`celestialvault.tools.FileOperations.align_width` に依存して幅を揃えます。
