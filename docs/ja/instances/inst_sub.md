# src/celestialvault/instances/inst_sub.py

> 📅 最終更新日: 2026/11/17

## ソースファイル - `src/celestialvault/instances/inst_sub.py`

## モジュール説明

テキストのクリーニングとファイル名の整形を行うツールクラス `Suber` を提供し、特殊文字の除去、改行の処理、HTML/Markdown タグの置換などに用いる複数の定義済み正規表現置換ルールを含みます。

## 依存関係

- `regex` (as `re`) - 正規表現（標準の `re` の代わりに `regex` ライブラリを使用し、より高度な正規表現構文をサポート）
- `html.unescape` - HTML エンティティのデコード
- `pathlib.Path` - パス操作
- `urllib.parse.unquote` - URL デコード
- `celestialvault.tools.FileOperations.handle_dir_files` - ファイルの一括処理
- `celestialvault.tools.TextTools.pro_slash` - スラッシュの処理
- `celestialvault.tools.TextTools.safe_open_txt` - テキストファイルを安全に開く（エンコーディングを自動判定）

## クラス

### `Suber`

- 継承: なし
- 説明: テキストのクリーニングとファイル名の整形を行うツール。複数組の正規表現置換ルールを内蔵し、テキストに対して特殊文字の除去、改行の正規化、HTML/Markdown タグの処理などを行えるほか、ファイル名中の不正な文字もクリーニングできます。

- コンストラクタ: `__init__(self)` - 引数なし。
  - 以下の置換ルールのリストを初期化します:
    - `self.both_check_chars` (`str`): 前後両方のチェックが必要な特殊文字のパターン。
    - `self.lookahead_only_chars` (`str`): 前方向のチェックのみ必要な文字パターン。
    - `self.lookbehind_only_chars` (`str`): 後方向のチェックのみ必要な文字パターン。
    - `self.regex_remove_unwanted_newlines` (`list`): 前後のルックアラウンドに基づいて不要な改行を除去する。
    - `self.special_character_removal` (`list`): タブ、復帰文字、改ページ、全角スペースなどの特殊文字を除去する。
    - `self.newline_handling` (`list`): 単独の改行を二重改行に補い、連続する改行を 2 つ以下に制限する。
    - `self.html_md_handling` (`list`): `<br>`、`<p>`、`<code>` などの HTML タグを Markdown 形式に置換する。
    - `self.sub_text_list` (`list`): テキスト置換ルールの集合（`special_character_removal` + `regex_remove_unwanted_newlines` + `newline_handling`）。
    - `self.sub_name_list` (`list`): ファイル名の置換ルールのリスト（コロン、スラッシュ、アスタリスクなどの不正な文字を置換）。

- メソッド:

  #### `clear_book_dir(self, dir_path, execution_mode='thread')`
  - シグネチャ: `clear_book_dir(self, dir_path: Path | str, execution_mode: str = 'thread') -> dict[tuple[str, str], list[Path]]`
  - 説明: `handle_dir_files` を呼び出して、フォルダ内のすべての `.txt` ファイルのテキスト内容を一括でクリーニングします。クリーニング結果は `dir_path` の兄弟ディレクトリ `<ディレクトリ名>_re/` に書き込まれ、元のディレクトリ構造が維持されます。その他の拡張子のファイルはそのままコピーされます。
  - 引数:
    - `dir_path` (`Path | str`): 対象フォルダのパス。
    - `execution_mode` (`str`): 実行モード。`'thread'`、`'process'`、`'serial'` のいずれかで、既定値は `'thread'`。
  - 戻り値: エラー辞書。キーは `(例外型名, 例外情報)`、値は処理に失敗したファイルパスのリスト。すべて成功した場合は空の辞書。

  #### `clear_book(self, book_path, new_path)`
  - シグネチャ: `clear_book(self, book_path: Path, new_path: Path) -> None`
  - 説明: 単一の txt ファイルのテキスト内容を読み込んでクリーニングし、新しいパスに保存します。`safe_open_txt` を使用してエンコーディングを自動判定してファイルを読み込みます。
  - 引数:
    - `book_path` (`Path`): 元のファイルパス。
    - `new_path` (`Path`): クリーニング後に保存する対象パス。
  - 例外: `ValueError` - 検出されたエンコーディングでファイルをデコードできないときに送出されます。

  #### `clear_text(self, text)`
  - シグネチャ: `clear_text(self, text) -> str`
  - 説明: テキストに対してすべての定義済み置換ルール（`sub_text_list`）を適用し、まずスラッシュ処理と HTML/URL デコードを行ってから、クリーニング後のテキストを返します。
  - 引数:
    - `text` (`str`): クリーニング対象の元のテキスト。
  - 戻り値: クリーニング後のテキスト文字列（strip 済み）。

  #### `sub_name(self, name, max_len=100)`
  - シグネチャ: `sub_name(self, name: str, max_len: int = 100) -> str`
  - 説明: ファイル名中の不正な文字をクリーニングし、長すぎる場合は切り詰めます。`max_len` を超える場合は前の 2/4 と後ろの 1/4 を取り出して連結し、中間に `(省略)` を挿入します。
  - 引数:
    - `name` (`str`): 元のファイル名。
    - `max_len` (`int`): ファイル名の最大長の制限。既定値は `100`。
  - 戻り値: クリーニング後のファイル名。

- 使用例:

```python
from celestialvault.instances.inst_sub import Suber

suber = Suber()

# 清理文本
raw_text = "Hello\t\tWorld\n\n\n\n这是一段<br>测试文本"
clean_text = suber.clear_text(raw_text)
print(clean_text)

# 清理文件名
raw_name = '文件名：包含/非法*字符?.txt'
safe_name = suber.sub_name(raw_name)
print(safe_name)  # "文件名_包含_非法_字符_txt"

# 批量清理文件夹中的所有 txt 文件
suber.clear_book_dir("./books", execution_mode="thread")
```

- 関連: `celestialvault.tools.TextTools` の `pro_slash` と `safe_open_txt` 関数に依存し、`celestialvault.tools.FileOperations` の一括ファイル処理関数 `handle_dir_files` に依存します。
