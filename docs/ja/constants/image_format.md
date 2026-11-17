# src/celestialvault/constants/image_format.py

> 📅 最終更新日: 2026/11/17

## ソースファイル

[src/celestialvault/constants/image_format.py](../../src/celestialvault/constants/image_format.py)

## モジュール説明
画像ファイルの拡張子から Pillow の画像フォーマット名へのマッピング辞書を定義します。ファイル拡張子に基づいて対応する画像フォーマットを特定するために使用します。

## 依存関係
- なし

## モジュール定数

### `IMAGE_SUFFIX_TO_FORMAT`
- **型**: `dict[str, str]`
- **値**: ファイル拡張子（ドットを含む）から Pillow の画像フォーマット名へのマッピングで、全 40 件です
- **説明**: 以下のフォーマットをサポートします。

| 拡張子 | フォーマット | 拡張子 | フォーマット |
|------|------|------|------|
| `.apng` | `"PNG"` | `.msp` | `"MSP"` |
| `.avif` | `"AVIF"` | `.pbm` | `"PPM"` |
| `.avifs` | `"AVIF"` | `.pcx` | `"PCX"` |
| `.bmp` | `"BMP"` | `.pgm` | `"PPM"` |
| `.dib` | `"BMP"` | `.png` | `"PNG"` |
| `.dds` | `"DDS"` | `.pnm` | `"PPM"` |
| `.gif` | `"GIF"` | `.ppm` | `"PPM"` |
| `.heic` | `"HEIF"` | `.sgi` | `"SGI"` |
| `.heif` | `"HEIF"` | `.rgb` | `"SGI"` |
| `.icb` | `"TGA"` | `.rgba` | `"SGI"` |
| `.icns` | `"ICNS"` | `.bw` | `"SGI"` |
| `.ico` | `"ICO"` | `.tga` | `"TGA"` |
| `.im` | `"IM"` | `.tif` | `"TIFF"` |
| `.jfif` | `"JPEG"` | `.tiff` | `"TIFF"` |
| `.jpe` | `"JPEG"` | `.vda` | `"TGA"` |
| `.jpeg` | `"JPEG"` | `.vst` | `"TGA"` |
| `.jpg` | `"JPEG"` | `.webp` | `"WEBP"` |
| `.j2c` | `"JPEG2000"` | `.j2k` | `"JPEG2000"` |
| `.jp2` | `"JPEG2000"` | `.jpc` | `"JPEG2000"` |
| `.jpf` | `"JPEG2000"` | `.jpx` | `"JPEG2000"` |

## 使用例

```python
from celestialvault.constants.image_format import IMAGE_SUFFIX_TO_FORMAT

# 根据文件后缀获取图片格式
suffix = ".jpg"
fmt = IMAGE_SUFFIX_TO_FORMAT.get(suffix)
print(fmt)  # "JPEG"

# 检查后缀是否为已知图片格式
if ".webp" in IMAGE_SUFFIX_TO_FORMAT:
    print("WebP is supported")
```

## 関連
- 画像処理モジュールで、ファイル拡張子に基づいて Pillow の保存フォーマットを自動的に識別するために使用できます
- `celestialvault.constants.suffix` の `IMG_SUFFIXES` と組み合わせて使用します

## トップレベル関数
- なし

## クラス
- なし
