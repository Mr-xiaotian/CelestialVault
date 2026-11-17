# CelestialVault

[![Python 3.12+](https://img.shields.io/badge/python-3.12+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version 1.0.1](https://img.shields.io/badge/version-1.0.1-green.svg)](https://github.com/Mr-xiaotian/CelestialVault)

包括的な Python ツールライブラリ：ファイル／画像／動画／音声／ドキュメントの処理、定数とデータ構造、HTTP リクエストのラッパー、画像ステガノグラフィーのエンコード／デコード、ニューラルネットワークのビルディングブロック、そしてインタラクティブなクイズフレームワーク。

- **`tools/`**：関数型ツール群。10 個のモジュールで、ファイル、画像、動画、音声、PDF、テキスト、数値、テストデータ生成をカバーします。
- **`instances/`**：オブジェクト指向コンポーネント。ファイルツリーとディレクトリ差分の同期、ファイル保存と一括ダウンロード、HTTP クライアント、画像コーデックファミリーなどを含みます。
- **`constants/`**：組み込みデータテーブル。349 件の中国都市座標、π の 100 万桁、26 組のプリコンパイル済み正規表現、17 セットのパレットパラメータ、136 件のファイルアイコンマッピングを含みます。
- **`docs/`**：中国語の API ドキュメント。各ソースファイルに対応する同名の `.md` ドキュメントがあります。

## インストール

**Python >= 3.12** が必要です。

```bash
# 开发模式（可编辑安装）
pip install -e .

# 常规安装
pip install .

# 含测试依赖（pytest、loguru）
pip install -e ".[dev]"
```

[uv](https://docs.astral.sh/uv/) を使用する場合：

```bash
uv sync --extra dev
```

> 本プロジェクトは同作者の `celestialflow`（タスクチェーン／エグゼキュータ）に依存しています。現在の `pyproject.toml` では `[tool.uv.sources]` を介してローカルパスで参照しているため、クローン後は自身のディレクトリ構成に合わせてこのエントリを調整してください。

### 外部依存（オプション）

以下の機能はシステムレベルの実行ファイルに依存します。未インストールでも該当モジュールは正常にインポートできますが、関連する関数は失敗します：

| 依存関係 | 対象機能 |
|------|---------|
| `ffmpeg` / `ffprobe` | 動画圧縮、GIF から動画への変換、動画の回転、MP3 から WAV への変換 |
| `pandoc` + XeLaTeX | `DocumentConversion.md_to_pdf` |
| `unrar`（rarfile バックエンド） | `FileOperations.unzip_rar_file` |

## プロジェクト構成

```
CelestialVault/
├── src/celestialvault/
│   ├── constants/    # 静态常量与数据表
│   ├── instances/    # 面向对象的组件
│   └── tools/        # 函数式工具集
├── tests/            # pytest 用例
├── bench/            # 基准脚本
├── examples/         # 可运行示例
├── docs/             # 中文 API 文档（路径与源码镜像）
└── pyproject.toml
```

## モジュール概要

### 1. `constants` — よく使う定数

| モジュール | 内容 |
|------|------|
| `constant` | `user_agent_list`、`zh_headers_test`、名前付き色定数と `COLOR_LIST`、`city_coordinate` / `new_city_coordinate`（349 件の都市座標）、`KangxiRadicalsDict` / `CJKRadicalsSupplementDict`（部首辞書） |
| `image_format` | `IMAGE_SUFFIX_TO_FORMAT`（40 種類の画像拡張子 → Pillow 形式名） |
| `pi_digit` | `PI_STR_1E6`（π の小数第 1,000,000 位まで） |
| `regex_patterns` | 26 個のプリコンパイル済み正規表現（中国語、2 バイト文字、空白、メール、URL、携帯電話番号、QQ、郵便番号、身分証明書、日付時刻、数値、IP/MAC、銀行カードなど）およびグループ辞書 `REGEX_PATTERNS` |
| `style_parameters` | `style_params`（17 セットの芸術的パレットの HSV パラメータ）、`image_mode_params`（`grey` / `rgb` / `rgba`） |
| `suffix` | `IMG_SUFFIXES`(9)、`VIDEO_SUFFIXES`(27)、`AUDIO_SUFFIXES`(10)、`ZIP_SUFFIXES`(9)、`TEXT_SUFFIXES`(14) と `FILE_ICONS`(136) |

### 2. `instances` — コアクラスライブラリ

| モジュール | 説明 |
|------|------|
| `inst_fetch.Fetcher` | `httpx` ベースの HTTP クライアント：GET/POST のテキストとバイナリ、自動リトライ、オプションの Clash プロキシ切り替え |
| `inst_save.Saver` | 統一ファイル保存器：テキスト／バイナリ／画像／DataFrame／JSON／Pickle を拡張子で振り分け、一括ダウンロードと非同期ダウンロードに対応；`meta_get_content` はダウンロード段階のコンテンツ抽出器を生成 |
| `inst_error` | 例外型 `DownloadError`、`FFmpegError` |
| `inst_file.FileTree` | マルチスレッドによるファイルツリー構築、JSON キャッシュと読み込み、増分更新、整形出力 |
| `inst_file.FileDiff` | ディレクトリ差分比較と双方向同期（`compare_trees`、`sync_dirs(mode="->" \| "<-" \| "<->")`） |
| `inst_file.file_node` | ファイルツリーノード：`BaseNode`、`FileNode`、`DirNode`、`ExcludedFilesNode`、`ExcludedDirsNode` |
| `inst_file.file_util` | ファイルツリーの文字列化 `to_string` |
| `inst_imgcodecs` | 画像ステガノグラフィーのコーデックファミリー：チャネル／LSB、パレット、Reed-Solomon 誤り訂正、冗長格納；`CODEC_REGISTRY` に 44 個のコーデックを登録 |
| `inst_network` | フィードフォワードニューラルネットワークのビルディングブロック：`NeuralNetwork`、`Layer`、`DenseLayer`、`ActivationLayer`、`SequentialNetwork`、`MSE`（ミニバッチ SGD に対応） |
| `inst_quiz` | `ipywidgets` ベースのインタラクティブクイズフレームワーク：`QuizBase`、`MultiplicationQuiz`、`DictationQuiz` |
| `inst_symmetric.SymmetricMap` | 汎用双方向一対一マッピング（`a <-> b`） |
| `inst_units` | 人間が読みやすい数値ラッパー：`HumanBytes`、`HumanTime`、`HumanTimestamp` |
| `inst_findiff.Findiffer` | LCS ベースのテキスト／辞書差分ハイライトツール |
| `inst_parse.HTMLContentParser` | BeautifulSoup ツリー走査によりテキスト、画像、動画の情報を抽出 |
| `inst_sub.Suber` | 中国語小説のテキストクリーニングとファイル名サニタイズ用の正規表現ツール |

### 3. `tools` — 関数型ツール群

| モジュール | コア機能 |
|------|---------|
| `FileOperations` | ディレクトリの一括処理、圧縮／解凍（zip/rar/tar/7z）、重複ファイル／ディレクトリの検出、ハッシュとサイズの統計、純粋なディレクトリスキャン、ファイル名の一括再配列 |
| `ImageProcessing` | 画像圧縮と形式変換、複数画像の PDF 合成、パレット生成、SSIM 比較、PNG tEXt テキストチャンクの読み書き、ステガノグラフィー拡張と破損シミュレーション |
| `VideoProcessing` | 動画圧縮（H.264）、GIF から動画への変換、回転、結合と注釈付け、エンコード検出、DAR 補正 |
| `AudioProcessing` | MP3 → WAV の単一ファイルおよびディレクトリ一括変換 |
| `DocumentConversion` | PDF 結合（ブックマーク付き）、圧縮、ページ幅の統一、PDF から画像への変換、Markdown から PDF への変換 |
| `TextTools` | CRC32 / 長さヘッダー / Base64 / zlib / Reed-Solomon のエンコード／デコード、テキスト結合とエンコード検出、LCS と類似度、文字頻度、テーブル整形 |
| `NumberUtils` | π の桁数の照会と断片検索、魔方陣の検証と生成、Miller-Rabin 素数判定、平方コンテナ計算、階層座標 |
| `ListDictTools` | リストの一括削除／置換、型チェック、辞書キーの混合、正方行列変換と整形 |
| `Utilities` | 時間の整形、関数バイトコードの比較、再帰メモリ統計、タイミングデコレータ |
| `SampleGenerate` | テストデータファクトリ（画像ツリー、多サイズ PDF、ディレクトリペアのフィクスチャ、ランダム行列と増分シーケンスなど） |

## クイックサンプル

### ファイルツリーと差分同期

```python
from celestialvault.instances.inst_file.file_diff import compare_trees
from celestialvault.instances.inst_file.file_tree import FileTree

tree1 = FileTree.build_from_path("./dir1", exclude_names={".git"}, exclude_exts={".pyc"})
tree2 = FileTree.build_from_path("./dir2")

diff = compare_trees(tree1, tree2, compare_hash=True)
diff.print_diff_tree()
diff.sync_dirs(mode="->")   # 以 dir1 为准同步到 dir2；支持 "<-" 与 "<->"
```

### 画像ステガノグラフィーのエンコード／デコード

```python
from celestialvault.instances.inst_imgcodecs import CODEC_REGISTRY

codec = CODEC_REGISTRY["rgba_ori"]
img = codec.encode_text("Hello, World!")
img.save("encoded.png")

text = codec.decode_text(img)
print(text)  # Hello, World!
```

### HTTP リクエスト（自動リトライとプロキシ切り替え）

```python
from celestialvault.instances.inst_fetch import Fetcher

fetcher = Fetcher(use_proxy=True, wait_time=10, max_repeat=3)
text = fetcher.getText("https://example.com/api")
```

### ファイル保存と一括ダウンロード

```python
from celestialvault.instances.inst_save import Saver

saver = Saver(base_path="./output", overwrite=False)
path, size = saver.save_json({"key": "value"}, "config", file_suffix=".json")

# 批量下载：(url, 文件名, 后缀)
tasks = [
    ("https://example.com/a.jpg", "img_a", ".jpg"),
    ("https://example.com/b.jpg", "img_b", ".jpg"),
]
saver.download_urls(tasks, stage_mode="serial")  # stage_mode 亦可为 "process"
```

### テキストのエンコード／デコード

```python
from celestialvault.tools.TextTools import (
    crc_decode_text,
    crc_encode_text,
    encode_bytes_to_base64,
    decode_bytes_from_base64,
)

packed = crc_encode_text("需要校验的内容")
assert crc_decode_text(packed) == "需要校验的内容"

blob = encode_bytes_to_base64(b"hello")
assert decode_bytes_from_base64(blob) == b"hello"
```

## ドキュメント

各ソースファイルには `docs/` 配下に同名の `.md` ドキュメントがあり、ディレクトリ構成はソースコードのサブパッケージ階層に対応しています（`src/celestialvault/<サブパッケージ>/` → `docs/<サブパッケージ>/`、`tests/` → `docs/tests/`、`bench/` → `docs/bench/`）：

- [`docs/constants/`](./docs/constants/) — 定数モジュールのドキュメント
- [`docs/instances/`](./docs/instances/) — クラスライブラリのドキュメント
- [`docs/tools/`](./docs/tools/) — ツール関数のドキュメント
- [`docs/tests/`](./docs/tests/) — テストケースのドキュメント
- [`docs/bench/`](./docs/bench/) — ベンチマークスクリプトのドキュメント

## テスト

```bash
pytest
```

`pyproject.toml` では `-s`、`log_cli`（デフォルト INFO レベル）、`DeprecationWarning` の無視が設定済みです。一部のテストケースはローカルのファイルパスや外部実行ファイルに依存するため、必要に応じて調整が必要になる場合があります。

## ライセンス

本プロジェクトは [MIT](https://opensource.org/licenses/MIT) ライセンスの下で公開されています。
