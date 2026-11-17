# src/celestialvault/instances/inst_file/file_tree.py

> 📅 最終更新日: 2026/11/17

## ソースファイル - `src/celestialvault/instances/inst_file/file_tree.py`

## モジュール説明

ファイルツリークラス `FileTree` を提供し、ファイルシステムのパスからの再帰的なファイルツリー構築、JSON へのシリアライズ/デシリアライズ、mtime に基づく増分更新、フォーマット出力をサポートします。

## 依存関係

- `json` - JSON シリアライズ
- `pathlib.Path` - パス操作
- `typing.Any` - 型アノテーション
- `wcwidth.wcswidth` - 全角文字の幅計算
- `celestialvault.constants.FILE_ICONS` - ファイルアイコンのマッピング
- `celestialvault.instances.inst_units.HumanBytes` - 人間が読みやすいバイトサイズ
- `celestialvault.instances.inst_units.HumanTimestamp` - 人間が読みやすいタイムスタンプ
- `celestialvault.tools.FileOperations.get_dir_mtime` - ディレクトリ更新時刻の取得
- `celestialvault.tools.FileOperations.get_dir_size` - ディレクトリサイズの取得
- `celestialvault.tools.FileOperations.get_file_mtime` - ファイル更新時刻の取得
- `celestialvault.tools.FileOperations.get_file_size` - ファイルサイズの取得
- `celestialvault.instances.inst_file.file_node.BaseNode` - 基本ノード
- `celestialvault.instances.inst_file.file_node.FileNode` - ファイルノード
- `celestialvault.instances.inst_file.file_node.DirNode` - ディレクトリノード
- `celestialvault.instances.inst_file.file_node.ExcludedDirsNode` - 除外ディレクトリの集約ノード
- `celestialvault.instances.inst_file.file_node.ExcludedFilesNode` - 除外ファイルの集約ノード

## クラス

### `FileTree`

- 継承: なし
- 説明: ファイルツリー。ルートディレクトリノードとパスを含みます。ファイルシステムからの構築、JSON のシリアライズ/デシリアライズ、増分更新、フォーマット出力をサポートします。

- コンストラクタ: `__init__(self, root: DirNode, path: Path)`
  - 引数:
    - `root` (`DirNode`): ルートディレクトリノード。
    - `path` (`Path`): ルートディレクトリのパス。

- クラス属性:
  - `_CACHE_DIR` (`str`): キャッシュディレクトリ名。値は `".file_tree"`。

- メソッド:

  #### `build_from_path(cls, root_path, exclude_names=None, exclude_exts=None)`（クラスメソッド）
  - シグネチャ: `build_from_path(cls, root_path: Path | str, exclude_names: set[str] | None = None, exclude_exts: set[str] | None = None) -> FileTree`
  - 説明: パスから再帰的にファイルツリーを構築します。構築中に `exclude_names` のディレクトリ名と `exclude_exts` のファイル拡張子をスキップし（拡張子の比較では大文字/小文字を区別しない）、除外項目を集約ノードの形で記録します。
  - 引数:
    - `root_path` (`Path | str`): ルートディレクトリのパス。
    - `exclude_names` (`set[str] | None`): 除外するディレクトリ名の集合。
    - `exclude_exts` (`set[str] | None`): 除外するファイル拡張子の集合。
  - 戻り値: 構築された `FileTree` オブジェクト。
  - 例外: `ValueError` - パスがディレクトリでないときに送出されます。

  #### `save(self)`
  - シグネチャ: `save(self) -> Path`
  - 説明: ファイルツリーを JSON にシリアライズし、`<root>/.file_tree/<root_name>.json` に保存します。JSON には `update` 時の比較用に `root_mtime` も追加で保存されます。
  - 戻り値: 書き込まれた JSON ファイルのパス。

  #### `load(cls, root_path)`（クラスメソッド）
  - シグネチャ: `load(cls, root_path: str | Path) -> FileTree`
  - 説明: `<root_path>/.file_tree/<dir_name>.json` からファイルツリーを復元します。
  - 引数:
    - `root_path` (`str | Path`): ルートディレクトリのパス。
  - 戻り値: 復元された `FileTree` オブジェクト。
  - 例外: `FileNotFoundError` - キャッシュファイルが存在しないときに送出されます。

  #### `update(self)`
  - シグネチャ: `update(self) -> bool`
  - 説明: ディレクトリの mtime が変化したかを確認し、変化していれば再構築して保存します。比較方法は、root の mtime を再計算し、キャッシュ JSON に記録された `root_mtime` と比較します。
  - 戻り値: `True` は更新済み、`False` は変化なしを表します。

  #### `print_tree(self, max_depth=3, show_files=True)`
  - シグネチャ: `print_tree(self, max_depth: int = 3, show_files: bool = True) -> None`
  - 説明: ファイルツリー全体を再帰的に出力します。ディレクトリが先、ファイルが後です。最大深度を超えた空でないディレクトリは折りたたみ状態で表示されます。`show_files=False` のときはディレクトリ構造のみを出力します。
  - 引数:
    - `max_depth` (`int`): 最大出力深度。既定値は `3`。
    - `show_files` (`bool`): ファイルノードを表示するかどうか。既定値は `True`。

  #### `_node_to_dict(self, node)`（内部メソッド）
  - 説明: ノードを再帰的に JSON シリアライズ可能な辞書へ変換します。

  #### `_dict_to_node(d)`（静的メソッド）
  - 説明: 辞書を再帰的にノードへ復元します。

  #### `_cache_path(self)`（内部メソッド）
  - 説明: キャッシュ JSON のパス `<root>/.file_tree/<root_name>.json` を返します。

- 使用例:

```python
from pathlib import Path
from celestialvault.instances.inst_file.file_tree import FileTree

# 从路径构建文件树，排除 .git 和 node_modules，以及 .pyc/.log 文件
tree = FileTree.build_from_path(
    Path("/path/to/directory"),
    exclude_names={".git", "node_modules"},
    exclude_exts={".pyc", ".log"},
)

# 打印文件树（最大深度 4，显示文件）
tree.print_tree(max_depth=4, show_files=True)

# 保存到 JSON 缓存
tree.save()

# 从缓存加载
tree = FileTree.load("/path/to/directory")

# 增量更新（目录变化时重建）
updated = tree.update()
if updated:
    print("文件树已更新")

# 仅打印目录结构
tree.print_tree(show_files=False)
```

- 関連: `file_node.FileNode`、`file_node.DirNode`、`file_node.ExcludedDirsNode`、`file_node.ExcludedFilesNode` を使用してノードツリーを構築し、`file_diff.compare_trees` からディレクトリ比較に使用され、`inst_units.HumanBytes` と `HumanTimestamp` を使用してファイル属性を表現します。
