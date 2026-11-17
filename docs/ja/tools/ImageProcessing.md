# src/celestialvault/tools/ImageProcessing.py

> 📅 最終更新日: 2026/11/17

## ソースファイル

[src/celestialvault/tools/ImageProcessing.py](../../src/celestialvault/tools/ImageProcessing.py)

## モジュール説明

画像処理ツールモジュールです。画像の圧縮、形式変換、Base64 のエンコードとデコード、パレット生成、画像の拡大／復元、ピクセルの GIF 化、SSIM 類似度比較、画像の有効性検出、PNG テキストチャンクの読み書き、画像破損のシミュレーション、容量の自動調整、ピクセル差分分析、WebP/PNG から JPG への変換などの機能を提供します。

## 依存関係

```python
import base64
import io
import math
import random
from collections.abc import Callable
from colorsys import hsv_to_rgb
from itertools import product
from pathlib import Path
from typing import Any, cast

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from celestialflow import TaskExecutor
from PIL import Image, ImageFile, PngImagePlugin
from pillow_heif import register_heif_opener
from tqdm import tqdm

from ..constants import IMAGE_SUFFIX_TO_FORMAT
```

> モジュールレベルの副作用：インポート時に `ImageFile.LOAD_TRUNCATED_IMAGES = True` を設定し、Pillow が切り詰められた画像を読み込めるようにします。
>
> オプション依存：`compare_ssim_by_path` / `compare_images_by_ssim` は関数内部で **scikit-image**（`skimage.metrics.structural_similarity`）を遅延インポートします。HEIF 対応は `pillow_heif` が提供します。

## トップレベル関数

### `compress_img`

- シグネチャ: `def compress_img(old_img_path: str | Path, new_img_path: str | Path)`
- 説明: 画像を圧縮します。optimize と quality=75 を使用した非可逆圧縮を行います
- 引数:
  - `old_img_path` (str | Path): 元の画像ファイルのパス
  - `new_img_path` (str | Path): 圧縮後の画像ファイルのパス
- 戻り値: なし
- 使用例:
  ```python
  from celestialvault.tools.ImageProcessing import compress_img

  compress_img("photo.jpg", "photo_compressed.jpg")
  ```
- 関連: `celestialvault.tools.FileOperations.compress_dir`

### `safe_open_image`

- シグネチャ: `def safe_open_image(path: Path) -> tuple[Image.Image | None, bool]`
- 説明: 画像を安全に開いて Image オブジェクトを返します。まず検証してからメモリに読み込みます
- 引数:
  - `path` (Path): 画像ファイルのパス
- 戻り値: タプル (Image オブジェクトまたは None, 成功したかどうか)
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.ImageProcessing import safe_open_image

  img, ok = safe_open_image(Path("photo.jpg"))
  if ok:
      print(img.size)
  ```
- 関連: `combine_imgs_to_pdf`

### `combine_imgs_to_pdf`

- シグネチャ: `def combine_imgs_to_pdf(root_path: str | Path, pdf_path: str | Path | None = None, special_keywords: dict[str, Any] | None = None)`
- 説明: 指定したフォルダ内の画像を 1 つの PDF ファイルに結合します
- 引数:
  - `root_path` (str | Path): 画像を含むフォルダのパス
  - `pdf_path` (str | Path | None): 出力する PDF ファイルのパス。既定値はフォルダと同じ名前の PDF です
  - `special_keywords` (dict[str, Any] | None): ソートに使用する特殊キーワード。例：`{'番外': 1, '特典': 1, '原画': 2}`
- 戻り値: なし
- 例外: `ValueError`（`root_path` がディレクトリでない場合、開ける有効な画像がない場合、または破損した画像が存在する場合。破損した画像がある場合は、生成済みの PDF の後に例外が送出されます）
- 使用例:
  ```python
  from celestialvault.tools.ImageProcessing import combine_imgs_to_pdf

  combine_imgs_to_pdf("manga/chapter1/", special_keywords={"番外": 1})
  ```
- 関連: `safe_open_image`, `celestialvault.tools.FileOperations.dir_to_file_path`, `celestialvault.tools.FileOperations.sort_by_number`, `celestialvault.tools.DocumentConversion.compress_pdf`

### `combine_imgs_dir`

- シグネチャ: `def combine_imgs_dir(dir_path: Path, special_keywords: dict[str, Any] | None = None)`
- 説明: 複数のサブフォルダ内の画像をそれぞれ PDF ファイルに一括で結合します。出力ディレクトリは同じ階層の `<ディレクトリ名>_img2pdf` で、`"serial"` モードで `handle_subdirs` を呼び出します
- 引数:
  - `dir_path` (Path): 画像のサブフォルダを含むパス
  - `special_keywords` (dict[str, Any] | None): ソートに使用する特殊キーワード
- 戻り値: 処理結果の辞書
- 使用例:
  ```python
  from pathlib import Path
  from celestialvault.tools.ImageProcessing import combine_imgs_dir

  combine_imgs_dir(Path("manga/"), special_keywords={"番外": 1})
  ```
- 関連: `combine_imgs_to_pdf`, `celestialvault.tools.FileOperations.handle_subdirs`, `celestialvault.tools.FileOperations.dir_to_file_path`

### `img_to_binary`

- シグネチャ: `def img_to_binary(img: Image.Image) -> bytes`
- 説明: Image オブジェクトを PNG 形式のバイナリデータに変換します
- 引数:
  - `img` (Image.Image): PIL Image オブジェクト
- 戻り値: PNG 形式のバイナリデータ
- 使用例:
  ```python
  from PIL import Image
  from celestialvault.tools.ImageProcessing import img_to_binary

  img = Image.new("RGB", (100, 100), "red")
  data = img_to_binary(img)
  ```
- 関連: `binary_to_img`, `img_to_base64`

### `binary_to_img`

- シグネチャ: `def binary_to_img(binary_img: bytes) -> Image.Image`
- 説明: バイナリデータを Image オブジェクトに変換します
- 引数:
  - `binary_img` (bytes): 画像のバイナリデータ
- 戻り値: PIL Image オブジェクト
- 使用例:
  ```python
  from celestialvault.tools.ImageProcessing import binary_to_img

  img = binary_to_img(png_bytes)
  img.show()
  ```
- 関連: `img_to_binary`, `base64_to_img`

### `convert_img_format`

- シグネチャ: `def convert_img_format(img: Image.Image, img_format: str) -> Image.Image`
- 説明: Image オブジェクトを指定した形式に変換し、変換後の Image オブジェクトを返します
- 引数:
  - `img` (Image.Image): PIL Image オブジェクト
  - `img_format` (str): 変換先の画像形式または拡張子。例：PNG、JPEG、WEBP、.jpg
- 戻り値: 形式変換後の Image オブジェクト
- 使用例:
  ```python
  from PIL import Image
  from celestialvault.tools.ImageProcessing import convert_img_format

  img = Image.open("photo.png")
  jpeg_img = convert_img_format(img, "JPEG")
  ```
- 関連: なし

### `base64_to_img`

- シグネチャ: `def base64_to_img(base64_str: str) -> Image.Image`
- 説明: Base64 エンコードされた文字列をデコードし、PIL Image オブジェクトに変換します
- 引数:
  - `base64_str` (str): Base64 エンコードされた画像文字列
- 戻り値: デコード後の PIL Image オブジェクト
- 使用例:
  ```python
  from celestialvault.tools.ImageProcessing import base64_to_img

  img = base64_to_img(encoded_str)
  img.show()
  ```
- 関連: `binary_to_img`, `img_to_base64`

### `img_to_base64`

- シグネチャ: `def img_to_base64(img: Image.Image) -> str`
- 説明: PIL Image オブジェクトを Base64 エンコードされた文字列に変換します
- 引数:
  - `img` (Image.Image): PIL Image オブジェクト
- 戻り値: Base64 エンコードされた文字列
- 使用例:
  ```python
  from PIL import Image
  from celestialvault.tools.ImageProcessing import img_to_base64

  img = Image.open("photo.png")
  encoded = img_to_base64(img)
  ```
- 関連: `img_to_binary`, `base64_to_img`

### `convert_webp_to_png`

- シグネチャ: `def convert_webp_to_png(img_path: str | Path) -> str`
- 説明: webp 形式の画像を png 形式に変換し、変換結果が有効であることを検証したうえで元の画像を削除します
- 引数:
  - `img_path` (str | Path): webp 画像のパス
- 戻り値: 変換後の png 画像のパス
- 例外: `ValueError`（入力が webp 形式でない場合、または変換結果の検証に失敗した場合）。変換に成功すると元の webp ファイルは削除されます
- 使用例:
  ```python
  from celestialvault.tools.ImageProcessing import convert_webp_to_png

  png_path = convert_webp_to_png("image.webp")
  ```
- 関連: `is_image_valid`

### `convert_webp_to_jpg`

- シグネチャ: `def convert_webp_to_jpg(img_path: str | Path) -> str`
- 説明: webp 形式の画像を jpg 形式に変換し、変換結果が有効であることを検証したうえで元の画像を削除します
- 引数:
  - `img_path` (str | Path): webp 画像のパス
- 戻り値: 変換後の jpg 画像のパス
- 例外: `ValueError`（入力が webp 形式でない場合、または変換結果の検証に失敗した場合）。変換に成功すると元の webp ファイルは削除されます
- 使用例:
  ```python
  from celestialvault.tools.ImageProcessing import convert_webp_to_jpg

  jpg_path = convert_webp_to_jpg("image.webp")
  ```
- 関連: `is_image_valid`

### `convert_png_to_jpg`

- シグネチャ: `def convert_png_to_jpg(img_path: str | Path) -> str`
- 説明: png 形式の画像を jpg 形式に変換し、変換結果が有効であることを検証したうえで元の画像を削除します
- 引数:
  - `img_path` (str | Path): png 画像のパス
- 戻り値: 変換後の jpg 画像のパス
- 例外: `ValueError`（入力が png 形式でない場合、または変換結果の検証に失敗した場合）。変換に成功すると元の png ファイルは削除されます
- 使用例:
  ```python
  from celestialvault.tools.ImageProcessing import convert_png_to_jpg

  jpg_path = convert_png_to_jpg("image.png")
  ```
- 関連: `is_image_valid`

### `generate_palette`

- シグネチャ: `def generate_palette(color_num: int = 256, style: str = "morandi", mode: str = "random", random_seed: int = 0) -> list[int]`
- 説明: パレットを生成します。ランダム、均等、螺旋の 3 つのモードに対応し、色が一意になる、または規則的に分布することを保証します
- 引数:
  - `color_num` (int): 生成する色の数
  - `style` (str): パレットのスタイル。'morandi'、'grey'、'hawaiian'、'deepsea'、'twilight'、'sunrise'、'cyberpunk'、'autumn' などから選択できます
  - `mode` (str): 色の生成モード。'random'、'uniform'、'spiral' から選択できます
  - `random_seed` (int): 乱数シード。再現可能なランダム色の生成に使用します
- 戻り値: 生成された色を平坦に並べたリスト [r, g, b, r, g, b, ...]
- 例外: `ValueError`（対応していない `style` または `mode` の場合）。`TypeError`（`style` に対応する色域設定がリストでない場合）
- 使用例:
  ```python
  from celestialvault.tools.ImageProcessing import generate_palette, palette_to_image

  palette = generate_palette(64, style="cyberpunk", mode="spiral")
  img = palette_to_image(palette)
  img.show()
  ```
- 関連: `palette_to_image`

### `palette_to_image`

- シグネチャ: `def palette_to_image(palette: list[int], block_size: int = 50) -> Image.Image`
- 説明: 色のリストに基づいてパレット画像を生成します
- 引数:
  - `palette` (list[int]): RGB 色を平坦に並べたリスト。例：[r, g, b, r, g, b, ...]
  - `block_size` (int): 各色ブロックのピクセルサイズ。既定値は 50
- 戻り値: 生成されたパレット画像
- 使用例:
  ```python
  from celestialvault.tools.ImageProcessing import generate_palette, palette_to_image

  palette = generate_palette(256)
  img = palette_to_image(palette, block_size=30)
  img.save("palette.png")
  ```
- 関連: `generate_palette`, `expand_image`

### `expand_image`

- シグネチャ: `def expand_image(image: Image.Image, expand_factor: int = 50) -> Image.Image`
- 説明: 画像内の各ピクセルを n x n のブロックに拡大します
- 引数:
  - `image` (Image.Image): 処理する画像
  - `expand_factor` (int): 拡大係数。既定値は 50
- 戻り値: 拡大後の画像
- 例外: `ValueError`（`expand_factor <= 0` の場合）
- 使用例:
  ```python
  from PIL import Image
  from celestialvault.tools.ImageProcessing import expand_image

  small = Image.new("RGB", (4, 4), "blue")
  big = expand_image(small, 100)
  big.save("expanded.png")
  ```
- 関連: `restore_expanded_image`, `palette_to_image`

### `restore_expanded_image`

- シグネチャ: `def restore_expanded_image(expanded_image: Image.Image, expand_factor: int = 50) -> Image.Image`
- 説明: 拡大後の画像を元のサイズに復元します
- 引数:
  - `expanded_image` (Image.Image): 復元する拡大画像
  - `expand_factor` (int): 拡大係数。既定値は 50
- 戻り値: 復元後の元のサイズの画像
- 例外: `ValueError`（`expand_factor <= 0` の場合、または拡大画像のサイズが `expand_factor` で割り切れない場合）
- 使用例:
  ```python
  from celestialvault.tools.ImageProcessing import expand_image, restore_expanded_image

  restored = restore_expanded_image(expanded_img, 50)
  ```
- 関連: `expand_image`

### `extract_pixels_as_gif`

- シグネチャ: `def extract_pixels_as_gif(image: Image.Image, frame_size: int = 200, duration: int = 100, loop: int = 0) -> io.BytesIO`
- 説明: 各ピクセルを抽出して GIF の 1 フレームとして扱います
- 引数:
  - `image` (Image.Image): 処理する画像
  - `frame_size` (int): 各フレーム画像のサイズ
  - `duration` (int): 各フレームの表示時間（ミリ秒）
  - `loop` (int): GIF のループ回数。0 は無限ループを意味します
- 戻り値: GIF データを含む BytesIO オブジェクト
- 使用例:
  ```python
  from PIL import Image
  from celestialvault.tools.ImageProcessing import extract_pixels_as_gif

  small_img = Image.new("RGB", (4, 4), "red")
  gif_io = extract_pixels_as_gif(small_img, frame_size=100, duration=200)
  with open("pixels.gif", "wb") as f:
      f.write(gif_io.read())
  ```
- 関連: なし

### `compare_ssim_by_path`

- シグネチャ: `def compare_ssim_by_path(path1: Path | str, path2: Path | str) -> float`
- 説明: 2 つの画像の構造的類似性指数（SSIM）を比較します
- 引数:
  - `path1` (Path | str): 1 つ目の画像のパス
  - `path2` (Path | str): 2 つ目の画像のパス
- 戻り値: 2 つの画像の SSIM 値。-1 から 1 の範囲で、値が大きいほど類似していることを示します
- 使用例:
  ```python
  from celestialvault.tools.ImageProcessing import compare_ssim_by_path

  ssim = compare_ssim_by_path("img1.jpg", "img2.jpg")
  print(f"SSIM: {ssim:.4f}")
  ```
- 関連: `compare_images_by_ssim`

### `compare_images_by_ssim`

- シグネチャ: `def compare_images_by_ssim(dir1: Path | str, dir2: Path | str) -> pd.DataFrame`
- 説明: 2 つのフォルダ内の同名画像を比較し、その SSIM 値を計算します。`dir1` 配下の `.jpg`/`.jpeg`/`.png` のみを走査し、8 スレッドの `TaskExecutor` で並行計算します
- 引数:
  - `dir1` (Path | str): 1 つ目のフォルダのパス
  - `dir2` (Path | str): 2 つ目のフォルダのパス
- 戻り値: ファイル名と SSIM 値を含む DataFrame
- 使用例:
  ```python
  from celestialvault.tools.ImageProcessing import compare_images_by_ssim

  df = compare_images_by_ssim("original/", "compressed/")
  print(df)
  ```
- 関連: `compare_ssim_by_path`, `TaskExecutor`

### `is_image_valid`

- シグネチャ: `def is_image_valid(data: str | Path | io.BytesIO) -> bool`
- 説明: 画像が有効かどうかを検出します
- 引数:
  - `data` (str | Path | io.BytesIO): 画像のパス、ファイルオブジェクト、またはバイナリデータ
- 戻り値: True は正常、False は破損または形式の不一致を示します
- 使用例:
  ```python
  from celestialvault.tools.ImageProcessing import is_image_valid

  print(is_image_valid("photo.jpg"))  # True or False
  ```
- 関連: `is_image_bytes_valid`, `convert_webp_to_png`, `convert_webp_to_jpg`, `convert_png_to_jpg`

### `is_image_bytes_valid`

- シグネチャ: `def is_image_bytes_valid(byte_data: bytes) -> bool`
- 説明: バイナリの画像データが有効かどうかを検出します
- 引数:
  - `byte_data` (bytes): 画像のバイナリ内容
- 戻り値: True は正常、False は破損または形式の不一致を示します
- 使用例:
  ```python
  from celestialvault.tools.ImageProcessing import is_image_bytes_valid

  with open("photo.jpg", "rb") as f:
      print(is_image_bytes_valid(f.read()))
  ```
- 関連: `is_image_valid`

### `create_image_with_text_chunk`

- シグネチャ: `def create_image_with_text_chunk(img: Image.Image, output_path: str, messages: dict[str, str])`
- 説明: テキストの辞書を PNG ファイルの tEXt チャンクに書き込みます
- 引数:
  - `img` (Image.Image): PIL.Image オブジェクト
  - `output_path` (str): 出力ファイルのパス
  - `messages` (dict[str, str]): キーと値のペア形式のテキスト情報
- 戻り値: なし
- 使用例:
  ```python
  from PIL import Image
  from celestialvault.tools.ImageProcessing import create_image_with_text_chunk

  img = Image.new("RGB", (100, 100), "white")
  create_image_with_text_chunk(img, "output.png", {"author": "Alice", "title": "Test"})
  ```
- 関連: `read_text_chunks`

### `read_text_chunks`

- シグネチャ: `def read_text_chunks(img_path: str) -> dict[str, str]`
- 説明: PNG ファイルからすべての tEXt チャンク情報を読み出します
- 引数:
  - `img_path` (str): PNG ファイルのパス
- 戻り値: すべてのテキストチャンクを含む辞書
- 使用例:
  ```python
  from celestialvault.tools.ImageProcessing import read_text_chunks

  chunks = read_text_chunks("output.png")
  print(chunks)  # {'author': 'Alice', 'title': 'Test'}
  ```
- 関連: `create_image_with_text_chunk`

### `simulate_rectangle_damage`

- シグネチャ: `def simulate_rectangle_damage(img: Image.Image, x0: int, y0: int, w: int, h: int) -> Image.Image`
- 説明: 画像上の指定位置に w x h の破損矩形を生成します（値をゼロにします）
- 引数:
  - `img` (Image.Image): 元の画像
  - `x0` (int): 矩形の左上隅の x 座標
  - `y0` (int): 矩形の左上隅の y 座標
  - `w` (int): 矩形の幅
  - `h` (int): 矩形の高さ
- 戻り値: 破損後の画像
- 使用例:
  ```python
  from PIL import Image
  from celestialvault.tools.ImageProcessing import simulate_rectangle_damage

  img = Image.open("photo.png")
  damaged = simulate_rectangle_damage(img, 50, 50, 100, 100)
  damaged.save("damaged.png")
  ```
- 関連: `simulate_random_damage`

### `simulate_random_damage`

- シグネチャ: `def simulate_random_damage(img: Image.Image, damage_ratio: float) -> Image.Image`
- 説明: 画像の一部のピクセルをランダムに破損させます（値をゼロにします）
- 引数:
  - `img` (Image.Image): 元の画像
  - `damage_ratio` (float): 破損の割合（0〜1）。破損させるピクセル数が全ピクセル数に占める割合を表します
- 戻り値: 破損後の画像
- 例外: `ValueError`（画像モードが RGBA/RGB/L/P のいずれでもない場合）
- 使用例:
  ```python
  from PIL import Image
  from celestialvault.tools.ImageProcessing import simulate_random_damage

  img = Image.open("photo.png")
  damaged = simulate_random_damage(img, 0.1)
  ```
- 関連: `simulate_rectangle_damage`

### `ensure_capacity`

- シグネチャ: `def ensure_capacity(ref_img: Image.Image, required_bytes: int, *, min_able: bool = True, min_size: int = 1) -> Image.Image`
- 説明: 画像のサイズを自動調整し、その容量が保存要件にちょうど合うようにします。容量が不足している場合は拡大し、容量が過剰な場合は縮小します
- 引数:
  - `ref_img` (Image.Image): 参照画像
  - `required_bytes` (int): 保存が必要なバイト数
  - `min_able` (bool): 画像の縮小を許可するかどうか。既定値は True
  - `min_size` (int): 画像の最小の幅と高さの制限
- 戻り値: 調整後の画像
- 使用例:
  ```python
  from PIL import Image
  from celestialvault.tools.ImageProcessing import ensure_capacity

  ref = Image.new("RGBA", (100, 100))
  resized = ensure_capacity(ref, 50000)
  print(resized.size)
  ```
- 関連: `compare_random_pixels`, `show_diff_heatmap`

### `compare_random_pixels`

- シグネチャ: `def compare_random_pixels(ref_img: Image.Image, enc_img: Image.Image, sample_num: int = 20)`
- 説明: ランダムな位置で 2 つの画像のピクセル差分を比較し、各位置の RGB(A) 値の差分と全体の平均差を出力します
- 引数:
  - `ref_img` (Image.Image): 参照となる元画像
  - `enc_img` (Image.Image): エンコード後の画像
  - `sample_num` (int): ランダムサンプリングするピクセル数。既定値は 20
- 戻り値: なし
- 使用例:
  ```python
  from PIL import Image
  from celestialvault.tools.ImageProcessing import compare_random_pixels

  ref = Image.open("original.png")
  enc = Image.open("encoded.png")
  compare_random_pixels(ref, enc, sample_num=10)
  ```
- 関連: `ensure_capacity`, `celestialvault.tools.TextTools.format_table`

### `show_diff_heatmap`

- シグネチャ: `def show_diff_heatmap(ref_img: Image.Image, enc_img: Image.Image, save_path: str | None = None, show: bool = True)`
- 説明: 2 つの画像のピクセル差分ヒートマップを生成します
- 引数:
  - `ref_img` (Image.Image): 元画像
  - `enc_img` (Image.Image): エンコード画像
  - `save_path` (str | None): 保存先パス（省略可能）
  - `show` (bool): 結果を表示するかどうか
- 戻り値: 差分強度の行列。各ピクセルの平均チャネル差分値です
- 使用例:
  ```python
  from PIL import Image
  from celestialvault.tools.ImageProcessing import show_diff_heatmap

  ref = Image.open("original.png")
  enc = Image.open("encoded.png")
  diff = show_diff_heatmap(ref, enc, save_path="heatmap.png", show=False)
  ```
- 関連: `ensure_capacity`
