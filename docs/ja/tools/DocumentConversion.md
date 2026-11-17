# src/celestialvault/tools/DocumentConversion.py

> 📅 最終更新日: 2026/11/17

## ソースファイル

[src/celestialvault/tools/DocumentConversion.py](../../src/celestialvault/tools/DocumentConversion.py)

## モジュール説明

文書変換ツールモジュールです。Markdown から PDF への変換、PDF から画像への変換、PDF の圧縮、PDF の結合、PDF のページ幅統一などの機能を提供します。

## 依存関係

```python
import shutil
import subprocess
from pathlib import Path

import fitz
import PyPDF2
from PIL import Image
from tqdm import tqdm
```

> 外部バイナリ依存：
> - `md_to_pdf` は `subprocess` 経由で **pandoc** を呼び出し、`--pdf-engine=xelatex` を指定します。そのため pandoc と XeLaTeX の両方をインストールする必要があります。`check=True` により、コマンドが非ゼロで終了した場合は `subprocess.CalledProcessError` が送出されます。
> - その他の PDF 操作は PyMuPDF（`fitz`）、`PyPDF2`、Pillow に依存しており、追加のバイナリは不要です。

## トップレベル関数

### `md_to_pdf`

- シグネチャ: `def md_to_pdf(md_file_path: str | Path, pdf_file_path: str | Path)`
- 説明: pandoc を使用して、指定した Markdown ファイルを PDF ファイルに変換します（固定引数 `--pdf-engine=xelatex`）
- 引数:
  - `md_file_path` (str | Path): 入力となる Markdown ファイルのパス
  - `pdf_file_path` (str | Path): 出力する PDF ファイルのパス
- 戻り値: なし
- 例外: `subprocess.CalledProcessError`（pandoc の実行に失敗した場合）
- 使用例:
  ```python
  from celestialvault.tools.DocumentConversion import md_to_pdf

  md_to_pdf("docs/readme.md", "output/readme.pdf")
  ```
- 関連: なし

### `transfer_pdf_to_img`

- シグネチャ: `def transfer_pdf_to_img(pdf_path: str | Path, img_path: str | Path, dpi: int = 150, quality: int = 85)`
- 説明: PDF の各ページを jpg 画像としてレンダリングし、`img_path/1.jpg`、`img_path/2.jpg`…（ページ番号は 1 から開始）として保存します。出力ディレクトリが存在しない場合は自動的に作成します
- 引数:
  - `pdf_path` (str | Path): PDF ファイルのパス
  - `img_path` (str | Path): 画像出力ディレクトリのパス
  - `dpi` (int): レンダリング解像度（一般には 72/150/300 を使用）。内部では `dpi / 72` でスケーリングします
  - `quality` (int): jpg 保存品質（一般には 75/85/95 を使用）
- 戻り値: なし
- 使用例:
  ```python
  from celestialvault.tools.DocumentConversion import transfer_pdf_to_img

  transfer_pdf_to_img("document.pdf", "images/", dpi=300, quality=95)
  ```
- 関連: `compress_pdf`

### `compress_pdf`

- シグネチャ: `def compress_pdf(old_pdf_path: str | Path, new_pdf_path: str | Path)`
- 説明: PDF を圧縮します。すなわち、PDF を jpg 画像に変換し、その画像を再び PDF に結合します。中間ディレクトリは元の PDF と同じ階層の `temp` で、処理完了後に削除されます
- 引数:
  - `old_pdf_path` (str | Path): 元の PDF のパス
  - `new_pdf_path` (str | Path): 新しい PDF のパス
- 戻り値: なし
- 使用例:
  ```python
  from celestialvault.tools.DocumentConversion import compress_pdf

  compress_pdf("large_doc.pdf", "compressed_doc.pdf")
  ```
- 関連: `transfer_pdf_to_img`, `celestialvault.tools.ImageProcessing.combine_imgs_to_pdf`

### `merge_pdfs_in_order`

- シグネチャ: `def merge_pdfs_in_order(dir_path: str | Path, special_keywords: dict = None) -> tuple[list[Path], dict[str, int]]`
- 説明: まずディレクトリ内のすべての PDF の幅を統一し（`resize_pdfs` を呼び出し、同じ階層に `<ディレクトリ名>_resized` という一時ディレクトリを生成）、次にパスの階層とファイル名中の数字でソートして 1 つの PDF に結合し、ディレクトリ階層からブックマークを構築します。結合完了後に一時ディレクトリを削除し、出力ファイルは `<ディレクトリ名>.pdf` となります
- 引数:
  - `dir_path` (str | Path): フォルダのパス
  - `special_keywords` (dict): ソートに使用する特殊キーワードの辞書。既定値は `{}`
- 戻り値: 実際には `bookmark_dict`（`dict[str, int]`）を返します。キーは相対パス（`/` で連結）から拡張子を除いたブックマーク名、値はブックマークに対応するページ番号（1 から開始）です
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.DocumentConversion import merge_pdfs_in_order

  bookmarks = merge_pdfs_in_order(Path("pdfs/chapters"), special_keywords={"附录": 1})
  print(bookmarks)
  ```
- 関連: `resize_pdfs`, `celestialvault.tools.FileOperations.dir_to_file_path`, `celestialvault.tools.FileOperations.sort_by_number`

> 注意：この関数の型注釈は `tuple[list[Path], dict[str, int]]` ですが、関数本体は `bookmark_dict` のみを返します。呼び出し側は戻り値を単一の辞書として扱う必要があります。

### `resize_pdf_to_max_width`

- シグネチャ: `def resize_pdf_to_max_width(pdf_path: str | Path, output_path: str | Path, max_width: int = None)`
- 説明: PDF ファイル内の各ページの幅を最大幅に調整します。縦横比は変更しません（`show_pdf_page` でページを再描画します）
- 引数:
  - `pdf_path` (str | Path): 入力 PDF ファイルのパス
  - `output_path` (str | Path): 出力 PDF ファイルのパス
  - `max_width` (int): 目標とする最大幅。既定値はファイル内のすべてのページの最大幅です
- 戻り値: 実際に使用された最大幅の値
- 例外: `FileExistsError`（`output_path` がすでに存在する場合。意図しない上書きを避けるため）
- 使用例:
  ```python
  from celestialvault.tools.DocumentConversion import resize_pdf_to_max_width

  actual_width = resize_pdf_to_max_width("input.pdf", "output.pdf", max_width=800)
  ```
- 関連: `resize_pdfs`, `get_max_pdf_width`

### `get_max_pdf_width`

- シグネチャ: `def get_max_pdf_width(dir_path: str | Path) -> float`
- 説明: 指定したフォルダ内のすべての PDF ファイルの各ページを再帰的に検査し、全体の最大幅を返します。個々のファイルの処理でエラーが発生した場合は警告を出力してスキップします
- 引数:
  - `dir_path` (str | Path): 入力となるフォルダのパス
- 戻り値: すべての PDF ファイルの各ページにおける最大幅。PDF が存在しない場合は `0.0`
- 例外: `NotADirectoryError`（パスが有効なフォルダでない場合）
- 使用例:
  ```python
  from celestialvault.tools.DocumentConversion import get_max_pdf_width

  max_w = get_max_pdf_width("pdfs/")
  print(f"最大宽度: {max_w}")
  ```
- 関連: `resize_pdfs`, `resize_pdf_to_max_width`

### `resize_pdfs`

- シグネチャ: `def resize_pdfs(dir_path: Path, execution_mode: str = "serial")`
- 説明: フォルダ（サブディレクトリを含む）内のすべての PDF ファイルのページ幅を、そのバッチ内の最大幅に統一します。処理結果は同じ階層の `<ディレクトリ名>_resized` ディレクトリに出力されます
- 引数:
  - `dir_path` (Path): PDF ファイルを含むフォルダのパス
  - `execution_mode` (str): 実行モード。既定値は `"serial"`
- 戻り値: `handle_dir_files` が返すエラー辞書。キーは `(例外の型名, 例外メッセージ)`、値はエラーが発生したファイルパスのリスト
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.DocumentConversion import resize_pdfs

  resize_pdfs(Path("pdfs/mixed_sizes"))
  ```
- 関連: `resize_pdf_to_max_width`, `get_max_pdf_width`, `merge_pdfs_in_order`, `celestialvault.tools.FileOperations.handle_dir_files`
