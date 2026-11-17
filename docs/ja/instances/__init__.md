# src/celestialvault/instances/__init__.py

> 📅 最終更新日: 2026/11/17

## ソースファイル
- `src/celestialvault/instances/__init__.py`

## モジュール説明
モジュールレベルのドックストリングはありません。このファイルには、コメントアウトされた歴史的なエクスポート文が 1 つ残っているだけで、実際にはどのモジュールもインポートしておらず、`__all__`、定数、関数、クラスのいずれも定義していないため、`from celestialvault.instances import Saver` のような書き方は使用できません。

## 依存関係
すべてのインポート文がコメント状態にあり、実際の依存関係は発生しません:
- `# from .inst_fetch import Fetcher`
- `# from .inst_findiff import Findiffer`
- `# from .inst_imgEncoder import ImgEncoder, ImgDecoder`
- `# from .inst_network import NeuralNetwork, ActivationLayer, DenseLayer, SequentialNetwork`
- `# from .inst_queue import Node, Queue, Queue_bylist`
- `# from .inst_save import Saver`
- `# from .inst_sub import Suber`

各サブモジュールは完全なパスで個別にインポートする必要があります。サブパッケージ `inst_file/` もここで再エクスポートされませんが、それ自体が `FileDiff`、`FileTree`、`compare_trees` の 3 つの公開エクスポートを提供しています。

## モジュール定数
- なし（`__all__` は未定義）

## トップレベル関数
- なし

## クラス
- なし

## 公開エクスポート
このモジュールには直接インポートできるシンボルがありません。よく使うモジュールのインポート方法は次のとおりです:

```python
from celestialvault.instances.inst_fetch import Fetcher
from celestialvault.instances.inst_save import Saver
from celestialvault.instances.inst_file import FileDiff, FileTree, compare_trees
```

## 注意事項
- コメント中の `inst_imgEncoder`、`inst_queue` の対象モジュールは現在のソースツリーには既に存在せず、履歴としてのみ残されています。このとおりにインポートしないでください。
- 新しいエクスポートを追加する前に、コメントを解除するか実際のインポートを書き足し、あわせて `__all__` を維持する必要があります。
