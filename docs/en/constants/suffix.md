# src/celestialvault/constants/suffix.py

> 📅 Last Updated: 2026/11/17

## Source File

[src/celestialvault/constants/suffix.py](../../src/celestialvault/constants/suffix.py)

## Module Description
Defines lists of file extensions for various file categories and a dictionary mapping file extensions to icon emojis, used for file classification and icon display in file browsers.

## Imports
- None

## Module Constants

### `IMG_SUFFIXES`
- **Type**: `list[str]`
- **Value**: `[".jpg", ".png", ".jpeg", ".heic", ".bmp", ".tiff", ".webp", ".svg", ".gif"]`
- **Description**: A list of common image file extensions, 9 items in total

### `VIDEO_SUFFIXES`
- **Type**: `list[str]`
- **Value**: `[".mp4", ".avi", ".mov", ".mkv", ".divx", ".mpg", ".flv", ".rm", ".rmvb", ".mpeg", ".wmv", ".3gp", ".vob", ".ogm", ".ogv", ".asf", ".ts", ".webm", ".mts", ".m2t", ".f4v", ".m4a", ".ogg", ".skm", ".mpe", ".asx", ".vdat"]`
- **Description**: A list of common video file extensions, 27 items in total

### `AUDIO_SUFFIXES`
- **Type**: `list[str]`
- **Value**: `[".mp3", ".wav", ".aac", ".flac", ".ogg", ".wma", ".m4a", ".alac", ".aiff", ".opus"]`
- **Description**: A list of common audio file extensions, 10 items in total

### `ZIP_SUFFIXES`
- **Type**: `list[str]`
- **Value**: `[".zip", ".rar", ".tar", ".7z", ".gz", ".bz2", ".xz", ".zipx", ".tar.gz"]`
- **Description**: A list of common compressed archive file extensions, 9 items in total

### `TEXT_SUFFIXES`
- **Type**: `list[str]`
- **Value**: `[".txt", ".md", ".json", ".xml", ".csv", ".tsv", ".yaml", ".yml", ".ini", ".conf", ".config", ".properties", ".prop", ".props"]`
- **Description**: A list of common text/configuration file extensions, 14 items in total

### `FILE_ICONS`
- **Type**: `dict[str, str]`
- **Value**: A dictionary mapping file extensions to emoji icons, 136 keys in total (including the `"default"` fallback key)
- **Description**: First, all entries in the five suffix lists above are mapped in bulk to their category icon (image: 📷, video: 🎬, audio: 🎧, archive: 📦, text: 📝); then finer-grained mappings override some of them (for example, `.gif` is overridden to 🎞️, and `.ts` is overridden to 📘 instead of the video icon):

| Category | Extension | Icon |
|------|------|------|
| Image (`IMG_SUFFIXES`) | `.jpg`/`.png`/`.jpeg`/`.heic`/`.bmp`/`.tiff`/`.webp`/`.svg` | 📷 |
| Video (`VIDEO_SUFFIXES`) | `.mp4`/`.avi`/`.mov`/`.mkv`/`.divx`/`.mpg`/`.flv`/`.rm`/`.rmvb`/`.mpeg`/`.wmv`/`.3gp`/`.vob`/`.ogm`/`.ogv`/`.asf`/`.webm`/`.mts`/`.m2t`/`.f4v`/`.skm`/`.mpe`/`.asx`/`.vdat` | 🎬 |
| Archive (`ZIP_SUFFIXES`) | `.zip`/`.rar`/`.tar`/`.7z`/`.gz`/`.bz2`/`.xz`/`.zipx`/`.tar.gz` | 📦 |
| Document files | `.doc`/`.docx` | 📄 |
| Spreadsheet files | `.xls`/`.xlsx` | 📊 |
| Presentation files | `.ppt`/`.pptx` | 📽️ |
| PDF | `.pdf` | 📚 |
| Web page files | `.html` | 🌐 |
| CSS | `.css` | 🎨 |
| JavaScript | `.js` | 📜 |
| JSON | `.json` | 🗄️ |
| XML | `.xml` | 🗂️ |
| Configuration files | `.ini`/`.toml`/`.cfg`/`.editorconfig` | ⚙️ |
| Log/lock/environment | `.log` → 📋, `.lock` → 🔒, `.env` → 🔐 | See left |
| Ignore files | `.gitignore`/`.dockerignore` | 🙈 |
| High-quality audio | `.flac`/`.alac` | 🎧 |
| Regular audio | `.mp3`/`.aac` | 🎵 |
| Sound effects | `.wav`/`.wma`/`.ogg` | 🔊 |
| GIF | `.gif` | 🎞️ |
| Backup files | `.bak` | 🛡️ |
| Disc images | `.iso` | 💿 |
| Python | `.py`/`.pyw` | 🐍 |
| Python bytecode | `.pyc` | ⚡ |
| Java | `.java` | ☕ |
| C++ | `.cpp`/`.hpp` | 🖥️ |
| C | `.c`/`.h` | 📟 |
| C# | `.cs` | 🔷 |
| Ruby | `.rb` | 💎 |
| PHP | `.php` | 🐘 |
| Shell | `.sh` | 📜 |
| Batch | `.bat` | ⚙️ |
| Build scripts | `.makefile`/`.cmake`/`Makefile` | 🔨 |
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
| Executable files | `.exe` | ⚙️ |
| Dynamic libraries | `.dll`/`.so`/`.dylib` | 🔗 |
| Jupyter | `.ipynb` | 📓 |
| SQL | `.sql` | 🗃️ |
| Databases | `.db`/`.sqlite`/`.sqlite3` | 🗄️ |
| Access | `.mdb`/`.accdb` | 🗃️ |
| PSD | `.psd` | 🎨 |
| AI | `.ai` | 🖌️ |
| XCF | `.xcf` | 🖼️ |
| Markdown | `.md` | 📝 |
| Text/configuration text | `.txt`/`.csv`/`.tsv`/`.yaml`/`.yml`/`.conf`/`.config`/`.properties`/`.prop`/`.props` | 📝 |
| Default | `"default"` | ❓ |

## Usage Example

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

## Related
- `IMG_SUFFIXES` can work together with `IMAGE_SUFFIX_TO_FORMAT` in `celestialvault.constants.image_format`
- `FILE_ICONS` can be used for icon display in file browsers and file management tools
- The various suffix lists can be used in tool modules for file classification, filtering, and similar tasks

## Top-level Functions
- None

## Classes
- None
