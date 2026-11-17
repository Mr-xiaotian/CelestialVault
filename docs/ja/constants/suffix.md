# src/celestialvault/constants/suffix.py

> 📅 最終更新日: 2026/11/17

## ソースファイル

[src/celestialvault/constants/suffix.py](../../src/celestialvault/constants/suffix.py)

## モジュール説明
各種ファイル拡張子のリストと、ファイル拡張子からアイコン絵文字へのマッピング辞書を定義します。ファイルの分類やファイルブラウザでのアイコン表示に使用します。

## 依存関係
- なし

## モジュール定数

### `IMG_SUFFIXES`
- **型**: `list[str]`
- **値**: `[".jpg", ".png", ".jpeg", ".heic", ".bmp", ".tiff", ".webp", ".svg", ".gif"]`
- **説明**: 一般的な画像ファイル拡張子のリストで、全 9 項目です

### `VIDEO_SUFFIXES`
- **型**: `list[str]`
- **値**: `[".mp4", ".avi", ".mov", ".mkv", ".divx", ".mpg", ".flv", ".rm", ".rmvb", ".mpeg", ".wmv", ".3gp", ".vob", ".ogm", ".ogv", ".asf", ".ts", ".webm", ".mts", ".m2t", ".f4v", ".m4a", ".ogg", ".skm", ".mpe", ".asx", ".vdat"]`
- **説明**: 一般的な動画ファイル拡張子のリストで、全 27 項目です

### `AUDIO_SUFFIXES`
- **型**: `list[str]`
- **値**: `[".mp3", ".wav", ".aac", ".flac", ".ogg", ".wma", ".m4a", ".alac", ".aiff", ".opus"]`
- **説明**: 一般的な音声ファイル拡張子のリストで、全 10 項目です

### `ZIP_SUFFIXES`
- **型**: `list[str]`
- **値**: `[".zip", ".rar", ".tar", ".7z", ".gz", ".bz2", ".xz", ".zipx", ".tar.gz"]`
- **説明**: 一般的な圧縮ファイル拡張子のリストで、全 9 項目です

### `TEXT_SUFFIXES`
- **型**: `list[str]`
- **値**: `[".txt", ".md", ".json", ".xml", ".csv", ".tsv", ".yaml", ".yml", ".ini", ".conf", ".config", ".properties", ".prop", ".props"]`
- **説明**: 一般的なテキスト／設定ファイル拡張子のリストで、全 14 項目です

### `FILE_ICONS`
- **型**: `dict[str, str]`
- **値**: ファイル拡張子から絵文字アイコンへのマッピング辞書で、全 136 キー（`"default"` のフォールバックキーを含む）です
- **説明**: まず上記 5 種類の拡張子リストの各項目を対応する分類アイコン（画像: 📷、動画: 🎬、音声: 🎧、圧縮ファイル: 📦、テキスト: 📝）に一括でマッピングし、そのうえでさらに細かいマッピングで上書きします（たとえば `.gif` は 🎞️ に、`.ts` は動画アイコンではなく 📘 に上書きされます）。

| 分類 | 拡張子 | アイコン |
|------|------|------|
| 画像（`IMG_SUFFIXES`） | `.jpg`/`.png`/`.jpeg`/`.heic`/`.bmp`/`.tiff`/`.webp`/`.svg` | 📷 |
| 動画（`VIDEO_SUFFIXES`） | `.mp4`/`.avi`/`.mov`/`.mkv`/`.divx`/`.mpg`/`.flv`/`.rm`/`.rmvb`/`.mpeg`/`.wmv`/`.3gp`/`.vob`/`.ogm`/`.ogv`/`.asf`/`.webm`/`.mts`/`.m2t`/`.f4v`/`.skm`/`.mpe`/`.asx`/`.vdat` | 🎬 |
| 圧縮ファイル（`ZIP_SUFFIXES`） | `.zip`/`.rar`/`.tar`/`.7z`/`.gz`/`.bz2`/`.xz`/`.zipx`/`.tar.gz` | 📦 |
| 文書ファイル | `.doc`/`.docx` | 📄 |
| 表計算ファイル | `.xls`/`.xlsx` | 📊 |
| プレゼンテーションファイル | `.ppt`/`.pptx` | 📽️ |
| PDF | `.pdf` | 📚 |
| ウェブページファイル | `.html` | 🌐 |
| CSS | `.css` | 🎨 |
| JavaScript | `.js` | 📜 |
| JSON | `.json` | 🗄️ |
| XML | `.xml` | 🗂️ |
| 設定ファイル | `.ini`/`.toml`/`.cfg`/`.editorconfig` | ⚙️ |
| ログ／ロック／環境 | `.log` → 📋、`.lock` → 🔒、`.env` → 🔐 | 左記参照 |
| 無視ファイル | `.gitignore`/`.dockerignore` | 🙈 |
| 高品質音声 | `.flac`/`.alac` | 🎧 |
| 通常音声 | `.mp3`/`.aac` | 🎵 |
| 効果音 | `.wav`/`.wma`/`.ogg` | 🔊 |
| GIF | `.gif` | 🎞️ |
| バックアップファイル | `.bak` | 🛡️ |
| ディスクイメージ | `.iso` | 💿 |
| Python | `.py`/`.pyw` | 🐍 |
| Python バイトコード | `.pyc` | ⚡ |
| Java | `.java` | ☕ |
| C++ | `.cpp`/`.hpp` | 🖥️ |
| C | `.c`/`.h` | 📟 |
| C# | `.cs` | 🔷 |
| Ruby | `.rb` | 💎 |
| PHP | `.php` | 🐘 |
| Shell | `.sh` | 📜 |
| Batch | `.bat` | ⚙️ |
| ビルドスクリプト | `.makefile`/`.cmake`/`Makefile` | 🔨 |
| Gradle | `.gradle` | 🐘 |
| Docker | `.dockerfile`/`Dockerfile` | 🐳 |
| Go | `.go` | 🌀 |
| Rust | `.rs` | 🦀 |
| Swift | `.swift` | 🦅 |
| Kotlin | `.kt` | 🔶 |
| TypeScript | `.ts`/`.tsx` | 📘 |
| JSX | `.jsx` | ⚛️ |
| Vue | `.vue` | 💚 |
| Svelte | `.svelte` | 🧡 |
| Zig | `.zig` | ⚡ |
| Elm | `.elm` | 🌳 |
| R | `.r` | 📊 |
| Lua | `.lua` | 🌙 |
| Scala | `.scala` | 🔴 |
| Dart | `.dart` | 🎯 |
| WebAssembly | `.wasm` | 🌐 |
| 実行ファイル | `.exe` | ⚙️ |
| ダイナミックライブラリ | `.dll`/`.so`/`.dylib` | 🔗 |
| Jupyter | `.ipynb` | 📓 |
| SQL | `.sql` | 🗃️ |
| データベース | `.db`/`.sqlite`/`.sqlite3` | 🗄️ |
| Access | `.mdb`/`.accdb` | 🗃️ |
| PSD | `.psd` | 🎨 |
| AI | `.ai` | 🖌️ |
| XCF | `.xcf` | 🖼️ |
| Markdown | `.md` | 📝 |
| テキスト／設定テキスト | `.txt`/`.csv`/`.tsv`/`.yaml`/`.yml`/`.conf`/`.config`/`.properties`/`.prop`/`.props` | 📝 |
| デフォルト | `"default"` | ❓ |

## 使用例

```python
from celestialvault.constants.suffix import IMG_SUFFIXES, VIDEO_SUFFIXES, FILE_ICONS

# 判断文件是否为图片
filename = "photo.jpg"
ext = "." + filename.rsplit(".", 1)[-1].lower()
if ext in IMG_SUFFIXES:
    print("这是一个图片文件")

# 获取文件图标
icon = FILE_ICONS.get(ext, FILE_ICONS["default"])
print(f"{icon} {filename}")  # 📷 photo.jpg

# 获取所有视频后缀
print(VIDEO_SUFFIXES)
```

## 関連
- `IMG_SUFFIXES` は `celestialvault.constants.image_format` の `IMAGE_SUFFIX_TO_FORMAT` と組み合わせて使用できます
- `FILE_ICONS` はファイルブラウザやファイル管理ツールでのアイコン表示に使用できます
- 各拡張子リストはファイル分類やフィルタリングなどのツールモジュールに使用できます

## トップレベル関数
- なし

## クラス
- なし
