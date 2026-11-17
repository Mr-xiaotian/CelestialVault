# src/celestialvault/instances/inst_imgcodecs.py

> 📅 最終更新日: 2026/11/17

## ソースファイル - `src/celestialvault/instances/inst_imgcodecs.py`

## モジュール説明

各種の画像コーデックを提供し、テキストやバイナリデータを画像にエンコードしたり、画像からデータをデコードして復元したりします。すべてのコーデックは `BaseCodec` 基底クラスを継承し、テキスト、バイナリ、ファイルレベルのエンコード/デコード操作をサポートします。モジュール末尾で `CODEC_REGISTRY` 辞書を通じて利用可能なすべてのコーデックを登録します。

## 依存関係

- `math` - 数学計算
- `numpy` - 配列操作
- `itertools.product` - 直積
- `pathlib.Path` - パス操作
- `PIL.Image` - 画像処理
- `tqdm` - プログレスバー
- `celestialvault.constants.image_mode_params` - 画像モードのパラメータ
- `celestialvault.constants.style_params` - パレットスタイルのパラメータ
- `celestialvault.tools.ImageProcessing.generate_palette` - パレットの生成
- `celestialvault.tools.ImageProcessing.ensure_capacity` - 容量のチェック
- `celestialvault.tools.TextTools` - CRC エンコード/デコード、圧縮/展開、Base64、RS 誤り訂正、パディングなど
- `celestialvault.tools.NumberUtils.choose_square_container` - 正方形容器の選択
- `celestialvault.tools.NumberUtils.redundancy_from_container` - 冗長性の計算

## クラス

### `BaseCodec`

- 継承: なし
- 説明: すべてのエンコーダの基底クラスで、テキスト/バイナリ/ファイルレベルのエンコード・デコードの共通インターフェースを提供します。サブクラスは `_encode_text_core`、`_decode_text_core`、`_encode_bytes_core`、`_decode_bytes_core` の 4 つのメソッドを実装する必要があります。
- クラス属性:
  - `mode_name` (`str`): エンコードモード名。既定値は `""`。
  - `show_progress` (`bool`): プログレスバーを表示するかどうか。既定値は `True`。

- メソッド:

  #### `encode_text(self, text)`
  - シグネチャ: `encode_text(self, text: str) -> Image.Image`
  - 説明: テキストに CRC を付加したうえで、サブクラスが実装するピクセルエンコードを呼び出します。
  - 引数: `text` (`str`): エンコードするテキスト。
  - 戻り値: エンコード後の `Image` オブジェクト。

  #### `decode_text(self, img)`
  - シグネチャ: `decode_text(self, img: Image.Image) -> str`
  - 説明: ピクセルデータをデコードした後、CRC 検証を行います。
  - 引数: `img` (`Image.Image`): エンコードされた画像。
  - 戻り値: デコード後のテキスト文字列。

  #### `encode_bytes(self, data)`
  - シグネチャ: `encode_bytes(self, data: bytes) -> Image.Image`
  - 説明: バイナリデータに CRC と長さヘッダーを付加したうえで画像にエンコードします。
  - 引数: `data` (`bytes`): エンコードするバイナリデータ。
  - 戻り値: エンコード後の `Image` オブジェクト。

  #### `decode_bytes(self, img)`
  - シグネチャ: `decode_bytes(self, img: Image.Image) -> bytes`
  - 説明: 画像からデコードし、CRC 検証済みのバイナリデータを復元します。
  - 引数: `img` (`Image.Image`): エンコードされた画像。
  - 戻り値: デコード後のバイナリデータ。

  #### `encode_txt_file(self, file_path, save_img=False)`
  - シグネチャ: `encode_txt_file(self, file_path: str | Path, save_img: bool = False) -> Image.Image`
  - 説明: テキストファイルを読み込み、画像にエンコードします。出力ファイル名の形式: `<元のファイル名>(<mode_name>)(<元の拡張子>).png`。
  - 引数:
    - `file_path` (`str | Path`): テキストファイルのパス。
    - `save_img` (`bool`): エンコード後の画像をディスクに保存するかどうか。
  - 戻り値: エンコード後の `Image` オブジェクト。

  #### `decode_txt_file(self, img_path, save_text=False)`
  - シグネチャ: `decode_txt_file(self, img_path: str, save_text: bool = False) -> str`
  - 説明: 画像ファイルからテキスト内容をデコードして復元します。元の拡張子はファイル名から解析します。
  - 引数:
    - `img_path` (`str`): エンコードされた画像のファイルパス。
    - `save_text` (`bool`): デコード後のテキストをディスクに保存するかどうか。
  - 戻り値: デコード後のテキスト文字列。

  #### `encode_binary_file(self, file_path, save_img=False)`
  - シグネチャ: `encode_binary_file(self, file_path: str | Path, save_img: bool = False) -> Image.Image`
  - 説明: 任意のバイナリファイルを読み込み、画像にエンコードします。出力ファイル名の形式: `<元のファイル名>(<mode_name>)(<元の拡張子>).png`。
  - 引数:
    - `file_path` (`str | Path`): バイナリファイルのパス。
    - `save_img` (`bool`): エンコード後の画像をディスクに保存するかどうか。
  - 戻り値: エンコード後の `Image` オブジェクト。

  #### `decode_binary_file(self, img_path, save_file=False)`
  - シグネチャ: `decode_binary_file(self, img_path: str | Path, save_file: bool = False) -> bytes`
  - 説明: 画像ファイルからバイナリデータを復元します。元の拡張子はファイル名から解析します。
  - 引数:
    - `img_path` (`str | Path`): エンコードされた画像のファイルパス。
    - `save_file` (`bool`): デコード後のバイナリデータをディスクに保存するかどうか。
  - 戻り値: デコード後のバイナリデータ。

  #### `get_new_xy(old_x, old_y, width)`（静的メソッド）
  - シグネチャ: `get_new_xy(old_x, old_y, width) -> tuple[int, int]`
  - 説明: 次のピクセル座標を計算し、行末に達したら改行します。
  - 引数:
    - `old_x` (`int`): 現在の x 座標。
    - `old_y` (`int`): 現在の y 座標。
    - `width` (`int`): 画像の幅。
  - 戻り値: `(新しい x 座標, 新しい y 座標)` のタプル。

---

### `GreyCodec`

- 継承: `BaseCodec`
- 説明: グレースケールモードのコーデックで、2 ピクセルを使って 1 つの Unicode 文字（上位 8 ビット + 下位 8 ビット）を格納します。
- `mode_name`: `"grey_ori"`
- バイナリのエンコード/デコードは Base64 変換を経てテキストのエンコード/デコードを再利用して実装されています。

---

### `RGBCodec`

- 継承: `BaseCodec`
- 説明: RGB モードのコーデックで、2 ピクセル（6 チャンネル）を使って 3 つの Unicode 文字を格納します。
- `mode_name`: `"rgb_ori"`
- バイナリのエンコード/デコードは Base64 変換を経てテキストのエンコード/デコードを再利用して実装されています。

---

### `RGBACodec`

- 継承: `BaseCodec`
- 説明: RGBA モードのコーデックで、1 ピクセル（4 チャンネル）を使って 2 つの Unicode 文字を格納します。
- `mode_name`: `"rgba_ori"`
- バイナリのエンコード/デコードは Base64 変換を経てテキストのエンコード/デコードを再利用して実装されています。

---

### `OneBitCodec`

- 継承: `BaseCodec`
- 説明: 1-bit 白黒モードのコーデックで、各ピクセルに 1 bit のデータを格納します。テキストは先にバイナリへ圧縮してからエンコードされます。
- `mode_name`: `"1bit"`

---

### `ChannelCodec`

- 継承: `BaseCodec`
- 説明: 汎用のマルチチャンネルコーデックで、各ピクセルの各チャンネルにそれぞれ 1 バイトのデータを格納します。テキストは先にバイナリへ圧縮してからエンコードされます。データはチャンネル数に合わせてパディングされます。

- コンストラクタ: `__init__(self, mode_name: str, channels: int)`
  - 引数:
    - `mode_name` (`str`): 画像モード名。`'RGB'`、`'RGBA'`、`'L'` など。
    - `channels` (`int`): チャンネル数。

---

### `RefRGBALSBCodec`

- 継承: `BaseCodec`
- 説明: RGBA-LSB チャンネルエンコーダで、参照画像の RGBA 各チャンネルの下位 2 bit にデータを格納し、1 ピクセルあたり 1 バイトを埋め込めます。視覚上の変化はほとんどありません（ステガノグラフィ）。

- コンストラクタ: `__init__(self, ref_image: str | Path | Image.Image)`
  - 引数:
    - `ref_image` (`str | Path | Image.Image`): 参照画像。パスまたは Image オブジェクトを指定できます。自動的に RGBA モードへ変換されます。

---

### `PaletteCodec`

- 継承: `BaseCodec`
- 説明: パレットモードのコーデックで、256 色のパレットを使用し、各ピクセルに 1 バイトのデータを格納します。

- コンストラクタ: `__init__(self, palette_style: str, palatte_mode: str = 'random')`
  - 引数:
    - `palette_style` (`str`): パレットスタイル名。
    - `palatte_mode` (`str`): 色生成モード。既定値は `'random'`。

---

### `PaletteWithRsCodec`

- 継承: `BaseCodec`
- 説明: Reed-Solomon 誤り訂正付きのパレットコーデックで、一定割合のピクセル破損を許容できます。正方形の画像を使用し、データを RS エンコードした後に正方形へ埋め込みます。

- コンストラクタ: `__init__(self, palette_style: str, palatte_mode: str = 'random', threshold: float = 0.7)`
  - 引数:
    - `palette_style` (`str`): パレットスタイル名。
    - `palatte_mode` (`str`): 色生成モード。既定値は `'random'`。
    - `threshold` (`float`): 最大データ充填率（0〜1）。既定値は `0.7`。

---

### `RedundancyCodec`

- 継承: `BaseCodec`
- 説明: 冗長コーデックで、異なるチャンネルに異なる回転方向（0/90/180/270 度）で同じデータを格納することで耐障害性を実現します。デコード時には多数決で各チャンネルの結果を統合します。

- コンストラクタ: `__init__(self, mode_name: str, channels: int)`
  - 引数:
    - `mode_name` (`str`): 画像モード名。`'RGB'`、`'RGBA'`、`'L'` など。登録名は `mode_name.lower() + "_redundancy"`。
    - `channels` (`int`): チャンネル数。

- メソッド:
  #### `_decode_one_channel(self, img, channel_index)`
  - シグネチャ: `_decode_one_channel(self, img: Image.Image, channel_index: int) -> bytes`
  - 説明: 画像から指定チャンネルのデータをデコードします。
  - 引数:
    - `img` (`Image.Image`): デコード対象の画像オブジェクト。
    - `channel_index` (`int`): チャンネルインデックス（0=R, 1=G, 2=B, 3=A）。
  - 戻り値: そのチャンネルのバイトデータ。

## トップレベル変数

### `CODEC_REGISTRY`

- 型: `dict[str, BaseCodec]`
- 説明: コーデックのレジストリで、キーが登録名、値がコーデックのインスタンスです。次を含みます:
  - 手動登録: `GreyCodec` (`"grey_ori"`), `RGBCodec` (`"rgb_ori"`), `RGBACodec` (`"rgba_ori"`), `OneBitCodec` (`"1bit"`)
  - `image_mode_params` から動的に生成:
    - `ChannelCodec`：キーは `image_mode_params` のキー、すなわち `"grey"`、`"rgb"`、`"rgba"`（インスタンスの `mode_name` はそれぞれ `"L"`、`"RGB"`、`"RGBA"`）
    - `RedundancyCodec`：キーは `<モードキー>_redundancy`、すなわち `"grey_redundancy"`、`"rgb_redundancy"`、`"rgba_redundancy"`
  - `style_params` から動的に生成: 各スタイル名に対して `PaletteCodec`（キー `"morandi"`、`"hawaiian"`、`"deepsea"`、`"twilight"`、`"sunrise"`、`"cyberpunk"`、`"autumn"`、`"aurora"`、`"desert_twilight"`、`"coral_reef"`、`"midnight_sky"`、`"candyland"`、`"volcanic_lava"`、`"frozen_wonderland"`、`"tropical_rainforest"`、`"sacred_flame"`、`"wave_sky"`）と `PaletteWithRsCodec`（キーは `<スタイル名>_rs`）を登録
  - `RefRGBALSBCodec` は参照画像が必要なため、レジストリには**含まれず**、直接インスタンス化する必要があります。

- 使用例:

```python
from celestialvault.instances.inst_imgcodecs import CODEC_REGISTRY, RGBCodec, RefRGBALSBCodec
from PIL import Image

# 使用注册表获取编解码器
codec = CODEC_REGISTRY["rgb_ori"]

# 编码文本为图像
img = codec.encode_text("Hello, World!")
img.save("encoded.png")

# 从图像解码文本
img = Image.open("encoded.png")
text = codec.decode_text(img)
print(text)  # "Hello, World!"

# 编码二进制文件并保存图像
codec.encode_binary_file("data.bin", save_img=True)
# 输出: data(rgb_ori)(bin).png

# 从编码图像恢复二进制文件
codec.decode_binary_file("data(rgb_ori)(bin).png", save_file=True)

# LSB 隐写编码
lsb_codec = RefRGBALSBCodec("cover_image.png")
stego_img = lsb_codec.encode_text("隐藏的消息")
stego_img.save("stego.png")
decoded = lsb_codec.decode_text(Image.open("stego.png"))
```

- 関連: すべてのコーデックは `BaseCodec` を継承しています。`celestialvault.tools.TextTools` の CRC、圧縮、Base64、RS エンコード関数と、`celestialvault.tools.ImageProcessing` のパレット/容量ツールに依存します。`celestialvault.tools.NumberUtils` は RS エンコード/デコードの容器計算に使用されます。
