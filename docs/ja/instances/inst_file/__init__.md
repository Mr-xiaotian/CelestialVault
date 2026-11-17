# src/celestialvault/instances/inst_file/__init__.py

> 📅 最終更新日: 2026/11/17

## ソースファイル
- `src/celestialvault/instances/inst_file/__init__.py`

## モジュール説明
モジュールレベルのドックストリングはありません。このファイルは `file_diff` と `file_tree` の公開シンボルをまとめてエクスポートし、`__all__` を提供することで、呼び出し側が `from celestialvault.instances.inst_file import FileTree` と直接書けるようにしています。

## 依存関係
- `from .file_diff import FileDiff, compare_trees`
- `from .file_tree import FileTree`

## モジュール定数
- `__all__` = `["FileDiff", "FileTree", "compare_trees"]`（順序はソースと同一）

## 公開エクスポート（サブモジュール別）

| サブモジュール | エクスポートシンボル | 種別 | 説明 |
|--------|---------|------|------|
| `file_diff` | `FileDiff` | データクラス | 2 つのディレクトリの差分比較結果。`is_identical`、`print_diff_tree`、`sync_dirs`、`to_dict` などのメソッドを含む |
| `file_diff` | `compare_trees` | 関数 | 2 つの `FileTree` を比較し、`FileDiff` を返す |
| `file_tree` | `FileTree` | クラス | ファイルツリーの構築、JSON キャッシュ、増分更新、出力 |

> `file_node`（`BaseNode`/`FileNode`/`DirNode`/`ExcludedFilesNode`/`ExcludedDirsNode`）と `file_util`（`to_string`）はこの `__init__` からはエクスポートされないため、対応するサブモジュールからインポートする必要があります。

## トップレベル関数
- なし（`compare_trees` は `file_diff` から再エクスポート）

## クラス
- なし（`FileDiff`、`FileTree` はサブモジュールから再エクスポート）

## 使用例

```python
from celestialvault.instances.inst_file import FileDiff, FileTree, compare_trees

tree1 = FileTree.build_from_path("./dir1")
tree2 = FileTree.build_from_path("./dir2")
diff = compare_trees(tree1, tree2)
print(diff.is_identical())
```
