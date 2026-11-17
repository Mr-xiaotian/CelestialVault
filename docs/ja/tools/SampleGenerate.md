# src/celestialvault/tools/SampleGenerate.py

> 📅 最終更新日: 2026/11/17

## ソースファイル

[src/celestialvault/tools/SampleGenerate.py](../../src/celestialvault/tools/SampleGenerate.py)

## モジュール説明

サンプル生成ツールモジュールです。テスト用のファイル構造生成（画像ディレクトリツリー、多サイズ PDF、比較用フォルダペア）と、テストデータ生成（ランダム値、昇順シーケンス、ランダム行列、固定長シーケンス、間隔付きタプル）などの機能を提供します。

## 依存関係

```python
import random
import shutil
import string
from pathlib import Path
from typing import Any

import fitz  # PyMuPDF
from PIL import Image, ImageDraw, ImageFont
```

## トップレベル関数

### `make_image_tree`

- シグネチャ: `def make_image_tree(root_dir: str | Path, num_dirs: int = 3, images_per_dir: int = 5)`
- 説明: 指定したパスの下に複数のサブフォルダを生成します。各フォルダには、サイズがランダムで色の異なるテスト画像がいくつか含まれます
- 引数:
  - `root_dir` (str | Path): ルートディレクトリのパス。その下にサブフォルダと画像が作成されます
  - `num_dirs` (int): サブフォルダの数
  - `images_per_dir` (int): 各サブフォルダに生成する画像の数
- 戻り値: なし
- 使用例:
  ```python
  from celestialvault.tools.SampleGenerate import make_image_tree

  make_image_tree("test_images/", num_dirs=5, images_per_dir=10)
  ```
- 関連: `celestialvault.tools.ImageProcessing.combine_imgs_dir`

### `make_multisize_pdf`

- シグネチャ: `def make_multisize_pdf(file_path: str | Path)`
- 説明: 異なるサイズのページ（A5、A4、A3）を含むサンプル PDF ファイルを作成します
- 引数:
  - `file_path` (str | Path): 出力する PDF ファイルのパス
- 戻り値: なし
- 使用例:
  ```python
  from celestialvault.tools.SampleGenerate import make_multisize_pdf

  make_multisize_pdf("test_multisize.pdf")
  ```
- 関連: `celestialvault.tools.DocumentConversion.resize_pdf_to_max_width`

### `make_dirpair_fixture`

- シグネチャ: `def make_dirpair_fixture(base_path: str | Path)`
- 説明: base_path の下に dirA と dirB の 2 つのフォルダを生成し、フォルダ比較機能のテストに使用します。4 つのケースを網羅します：名前・サイズ・内容がすべて異なる、名前は同じだがサイズ・内容が異なる、名前とサイズは同じだが内容が異なる、完全に同一
- 引数:
  - `base_path` (str | Path): ベースパス
- 戻り値: (dirA, dirB) のパスタプル
- 使用例:
  ```python
  from celestialvault.tools.SampleGenerate import make_dirpair_fixture

  dirA, dirB = make_dirpair_fixture("test_fixture/")
  ```
- 関連: `celestialvault.tools.FileOperations.detect_identical_files`, `celestialvault.tools.FileOperations.detect_identical_dirs`

### `random_values`

- シグネチャ: `def random_values(length: int, data_types: str | list[str] | None = None) -> list[Any]`
- 説明: テストデータを生成します。複数のデータ型に対応します
- 引数:
  - `length` (int): データの個数
  - `data_types` (str | list[str]): データ型。文字列またはリストを指定できます。'str', 'int', 'float', 'bool', 'none', 'list', 'dict', 'bytes', 'choice' に対応します。None の場合は既定ですべてを選択します
- 戻り値: ランダムデータのリスト
- 使用例:
  ```python
  from celestialvault.tools.SampleGenerate import random_values

  data = random_values(10, data_types=["int", "str"])
  print(data)

  mixed = random_values(5)  # 所有类型混合
  ```
- 関連: なし

### `rand_strict_increasing_ints`

- シグネチャ: `def rand_strict_increasing_ints(length: int, start: int = 0, max_step: int = 10) -> list[int]`
- 説明: ランダムな単調増加の整数シーケンスを生成します
- 引数:
  - `length` (int): シーケンスの長さ
  - `start` (int): 開始値
  - `max_step` (int): 1 回あたりの最大増加幅（最小 1）
- 戻り値: ランダムな単調増加整数のリスト
- 使用例:
  ```python
  from celestialvault.tools.SampleGenerate import rand_strict_increasing_ints

  seq = rand_strict_increasing_ints(5, start=0, max_step=5)
  print(seq)  # 例如 [0, 3, 7, 8, 12]
  ```
- 関連: `gapped_range_tuples`

### `rand_int_matrix`

- シグネチャ: `def rand_int_matrix(size: int, min_val: int = 1, max_val: int = 9) -> list[list[int]]`
- 説明: 要素がランダムな正整数である正方二次元配列（行列）を生成します
- 引数:
  - `size` (int): 行列のサイズ（行数 = 列数）
  - `min_val` (int): 要素の最小値
  - `max_val` (int): 要素の最大値
- 戻り値: 二次元配列
- 使用例:
  ```python
  from celestialvault.tools.SampleGenerate import rand_int_matrix

  matrix = rand_int_matrix(3, 1, 99)
  for row in matrix:
      print(row)
  ```
- 関連: なし

### `fixed_length_series`

- シグネチャ: `def fixed_length_series(n: int, digits: str = "0123456789") -> str`
- 説明: 「長さ数」シーケンスを生成します
- 引数:
  - `n` (int): 目標の長さ（1 <= n < 100）。出力される文字列の全長です
  - `digits` (str): 埋め込みに使用する文字シーケンス。既定値は "0123456789"
- 戻り値: 長さがちょうど n の文字列
- 使用例:
  ```python
  from celestialvault.tools.SampleGenerate import fixed_length_series

  s = fixed_length_series(20)
  print(s, len(s))  # 长度恰好为 20
  ```
- 関連: なし

### `gapped_range_tuples`

- シグネチャ: `def gapped_range_tuples(length: int, tuple_size: int)`
- 説明: 指定した個数とタプル長を持つ、増加数列のタプルリストを生成します
- 引数:
  - `length` (int): タプルの個数
  - `tuple_size` (int): 各タプルの長さ
- 戻り値: 増加数列タプルのリスト
- 使用例:
  ```python
  from celestialvault.tools.SampleGenerate import gapped_range_tuples

  result = gapped_range_tuples(3, 2)
  print(result)  # 例如 [(0, 5), (3, 9), (6, 14)]
  ```
- 関連: `rand_strict_increasing_ints`
