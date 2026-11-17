# src/celestialvault/instances/inst_file/file_node.py

> 📅 最終更新日: 2026/11/17

## ソースファイル - `src/celestialvault/instances/inst_file/file_node.py`

## モジュール説明

ファイルツリーのノード種別を定義します。基底クラス `BaseNode`、ファイルノード `FileNode`、ディレクトリノード `DirNode`、および除外項目の集約ノード `ExcludedFilesNode` と `ExcludedDirsNode` です。ノードは名前、パス、サイズ、更新時刻などのメタ情報を持ち、遅延ハッシュ計算とフォーマット出力をサポートします。

## 依存関係

- `hashlib` - ハッシュ計算
- `pathlib.Path` - パス操作
- `dataclasses.dataclass` - データクラスデコレータ
- `celestialvault.instances.inst_units.HumanBytes` - 人間が読みやすいバイトサイズ
- `celestialvault.instances.inst_units.HumanTimestamp` - 人間が読みやすいタイムスタンプ
- `celestialvault.tools.FileOperations.get_file_hash` - ファイルハッシュの計算
- `celestialvault.tools.FileOperations.get_file_mtime` - ファイル更新時刻の取得
- `celestialvault.tools.FileOperations.get_dir_mtime` - ディレクトリ更新時刻の取得
- `celestialvault.instances.inst_file.file_util.to_string` - ノードの文字列フォーマット

## クラス

### `BaseNode`

- 継承: なし
- 説明: ファイルとディレクトリノードの共通基底クラス。

- コンストラクタ: `__init__(self, name: str, node_path: Path, size: HumanBytes, mtime: HumanTimestamp, icon: str, level: int)`
  - 引数:
    - `name` (`str`): ノード名。
    - `node_path` (`Path`): ノードのファイルシステム上のパス。
    - `size` (`HumanBytes`): ノードのサイズ。
    - `mtime` (`HumanTimestamp`): ノードの更新時刻。
    - `icon` (`str`): ノードの表示アイコン。
    - `level` (`int`): ファイルツリー内でのノードの深さ。
  - 属性:
    - `self._hash` (`str | None`): キャッシュされたハッシュ値。初期値は `None`。

- メソッド:

  #### `hash` (プロパティ)
  - シグネチャ: `hash(self) -> str`
  - 説明: キャッシュされたハッシュ値を返します。基底クラスは既定で `_hash` または空文字列を返し、サブクラスが遅延計算に上書きします。

  #### `is_dir(self)`
  - シグネチャ: `is_dir(self) -> bool`
  - 説明: ノードがディレクトリかどうかを返します。基底クラスは既定で `False` を返し、サブクラスが上書きします。

  #### `children` (プロパティ)
  - シグネチャ: `children(self) -> list[BaseNode]`
  - 説明: 子ノードのリストを返します。リーフノードは空のリストを返します。

  #### `print(self, level=None, prefix=None, name=None, suffix=None, max_name_len=None)`
  - シグネチャ: `print(self, level: int | None = None, prefix: str | None = None, name: str | None = None, suffix: str | None = None, max_name_len: int | None = None) -> None`
  - 説明: ノード情報を出力し、`to_string` を使用してフォーマットします。
  - 引数:
    - `level` (`int | None`): インデントレベル。既定ではノード自身の階層を使用。
    - `prefix` (`str | None`): 前置文字列。既定では空。
    - `name` (`str | None`): 表示名。既定ではノード名を使用。
    - `suffix` (`str | None`): 後置文字列。既定ではサイズ `(size)` を表示。
    - `max_name_len` (`int | None`): 名前を整列する最大長。

- 関連: `FileNode`、`DirNode`、`ExcludedFilesNode`、`ExcludedDirsNode` に継承されます。

---

### `FileNode`

- 継承: `BaseNode`（`@dataclass` 装飾）
- 説明: ファイルノード。ファイルツリー内の 1 つのファイルを表します。

- コンストラクタ: `__init__(self, name: str, suffix: str, node_path: Path, size: HumanBytes, mtime: HumanTimestamp, icon: str, level: int)`
  - 引数:
    - `name` (`str`): ファイル名。
    - `suffix` (`str`): ファイルの拡張子。
    - `node_path` (`Path`): ファイルパス。
    - `size` (`HumanBytes`): ファイルサイズ。
    - `mtime` (`HumanTimestamp`): ファイルの更新時刻。
    - `icon` (`str`): 表示アイコン。
    - `level` (`int`): ノードの深さ。

- メソッド:

  #### `hash` (プロパティ)
  - シグネチャ: `hash(self) -> str`
  - 説明: ファイルのハッシュを遅延計算します。ファイルが存在しない場合は空文字列を返し、mtime が変化していなければキャッシュ値を返し、それ以外は再計算します。

  #### `is_dir(self)`
  - シグネチャ: `is_dir(self) -> bool`
  - 説明: `False` を返し、ファイルノードであることを示します。

- 関連: `file_tree.FileTree` によって構築・使用され、`file_diff.compare_trees` によって比較されます。

---

### `DirNode`

- 継承: `BaseNode`（`@dataclass` 装飾）
- 説明: ディレクトリノード。子ノードのリストを保持します。アイコンは "📁" に固定されています。

- コンストラクタ: `__init__(self, name: str, node_path: Path, size: HumanBytes, mtime: HumanTimestamp, level: int, children: list[BaseNode])`
  - 引数:
    - `name` (`str`): ディレクトリ名。
    - `node_path` (`Path`): ディレクトリパス。
    - `size` (`HumanBytes`): ディレクトリの合計サイズ。
    - `mtime` (`HumanTimestamp`): ディレクトリの更新時刻。
    - `level` (`int`): ノードの深さ。
    - `children` (`list[BaseNode]`): 子ノードのリスト。

- メソッド:

  #### `hash` (プロパティ)
  - シグネチャ: `hash(self) -> str`
  - 説明: ディレクトリのハッシュを遅延計算します。子ノードのハッシュ値を組み合わせて計算します。ディレクトリが存在しない場合は空文字列を返し、mtime が変化していなければキャッシュ値を返します。

  #### `_compute_dir_hash(self, algo='sha256')`
  - シグネチャ: `_compute_dir_hash(self, algo: str = 'sha256') -> str`
  - 説明: 子ノードの組み合わせからディレクトリのハッシュを計算します。ディレクトリ優先・名前順で子ノードを走査し、各子ノードの種別マーカー（D/F）、名前、ハッシュを連結してハッシュを計算します。子ノードがない場合は `[EMPTY]` を入力として使用します。
  - 引数: `algo` (`str`): ハッシュアルゴリズム。既定値は `'sha256'`。
  - 戻り値: ディレクトリのハッシュ文字列。

  #### `is_dir(self)`
  - シグネチャ: `is_dir(self) -> bool`
  - 説明: `True` を返し、ディレクトリノードであることを示します。

- 関連: `file_tree.FileTree` によって構築・使用され、`file_diff.compare_trees` と `file_diff.FileDiff` によって使用されます。`inst_units.HumanBytes` と `HumanTimestamp` を使用してサイズと時刻を表現し、`file_util.to_string` を使用してフォーマット出力します。

---

### `ExcludedFilesNode`

- 継承: `BaseNode`
- 説明: 除外されたファイルの集約ノードで、除外されたファイルの数と合計サイズを記録します。アイコンは "📄" に固定されています。

- コンストラクタ: `__init__(self, count: int, node_path: Path, size: HumanBytes, mtime: HumanTimestamp, level: int)`
  - 引数:
    - `count` (`int`): 除外されたファイルの数。
    - `node_path` (`Path`): 所属するディレクトリのパス。
    - `size` (`HumanBytes`): 除外されたファイルの合計サイズ。
    - `mtime` (`HumanTimestamp`): 除外されたファイルの中で最も遅い更新時刻。
    - `level` (`int`): ノードの深さ。
  - 属性:
    - `count` (`int`): 除外されたファイルの数。

- メソッド:

  #### `hash` (プロパティ)
  - シグネチャ: `hash(self) -> str`
  - 説明: 除外ノードはハッシュを計算せず、空文字列を返します。

  #### `is_dir(self)`
  - シグネチャ: `is_dir(self) -> bool`
  - 説明: `False` を返します。ファイルの集約ノードはディレクトリではありません。

- 関連: 除外ファイルが存在する場合に `file_tree.FileTree.build_from_path` によって生成されます。

---

### `ExcludedDirsNode`

- 継承: `BaseNode`
- 説明: 除外されたディレクトリの集約ノードで、除外されたディレクトリの数と合計サイズを記録します。アイコンは "📁" に固定されています。

- コンストラクタ: `__init__(self, count: int, node_path: Path, size: HumanBytes, mtime: HumanTimestamp, level: int)`
  - 引数:
    - `count` (`int`): 除外されたディレクトリの数。
    - `node_path` (`Path`): 所属するディレクトリのパス。
    - `size` (`HumanBytes`): 除外されたディレクトリの合計サイズ。
    - `mtime` (`HumanTimestamp`): 除外されたディレクトリの中で最も遅い更新時刻。
    - `level` (`int`): ノードの深さ。
  - 属性:
    - `count` (`int`): 除外されたディレクトリの数。

- メソッド:

  #### `hash` (プロパティ)
  - シグネチャ: `hash(self) -> str`
  - 説明: 除外ノードはハッシュを計算せず、空文字列を返します。

  #### `is_dir(self)`
  - シグネチャ: `is_dir(self) -> bool`
  - 説明: `True` を返します。ディレクトリの集約ノードはディレクトリです。

- 関連: 除外ディレクトリが存在する場合に `file_tree.FileTree.build_from_path` によって生成されます。

---

- 使用例:

```python
from pathlib import Path
from celestialvault.instances.inst_file.file_node import FileNode, DirNode
from celestialvault.instances.inst_units import HumanBytes, HumanTimestamp

# 创建文件节点
file_node = FileNode(
    name="readme.txt",
    suffix=".txt",
    node_path=Path("/project/readme.txt"),
    size=HumanBytes(1024),
    mtime=HumanTimestamp.now(),
    icon="📄",
    level=1,
)
file_node.print()  # 打印文件节点信息

# 创建目录节点
dir_node = DirNode(
    name="project",
    node_path=Path("/project"),
    size=HumanBytes(4096),
    mtime=HumanTimestamp.now(),
    level=0,
    children=[file_node],
)
print(dir_node.hash)  # 计算目录哈希
```

- 関連: `file_tree.FileTree` によって構築・使用され、`file_diff.compare_trees` と `file_diff.FileDiff` によって使用されます。`inst_units.HumanBytes` と `HumanTimestamp` を使用してサイズと時刻を表現し、`file_util.to_string` を使用してフォーマット出力します。
