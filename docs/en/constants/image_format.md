# src/celestialvault/constants/image_format.py

> 📅 Last Updated: 2026/11/17

## Source File

[src/celestialvault/constants/image_format.py](../../src/celestialvault/constants/image_format.py)

## Module Description
Defines a dictionary mapping image file extensions to Pillow image format names, used to determine the corresponding image format from a file extension.

## Imports
- None

## Module Constants

### `IMAGE_SUFFIX_TO_FORMAT`
- **Type**: `dict[str, str]`
- **Value**: A mapping from file extensions (including the dot) to Pillow image format names, 40 entries in total
- **Description**: Supports the following formats:

| Extension | Format | Extension | Format |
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

## Usage Example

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

## Related
- Can be used in image processing modules to automatically determine the Pillow save format based on the file extension
- Works together with `IMG_SUFFIXES` in `celestialvault.constants.suffix`

## Top-level Functions
- None

## Classes
- None
