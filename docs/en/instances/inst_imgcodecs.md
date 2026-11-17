# src/celestialvault/instances/inst_imgcodecs.py

> 📅 Last Updated: 2026/11/17

## Source File - `src/celestialvault/instances/inst_imgcodecs.py`

## Module Description

Provides a variety of image codecs that encode text or binary data into images, or decode and restore data from images. All codecs inherit from the `BaseCodec` base class and support text-, binary-, and file-level encoding/decoding operations. At the end of the module, all available codecs are registered through the `CODEC_REGISTRY` dictionary.

## Imports

- `math` - mathematical calculations
- `numpy` - array operations
- `itertools.product` - Cartesian product
- `pathlib.Path` - path operations
- `PIL.Image` - image processing
- `tqdm` - progress bar
- `celestialvault.constants.image_mode_params` - image mode parameters
- `celestialvault.constants.style_params` - palette style parameters
- `celestialvault.tools.ImageProcessing.generate_palette` - palette generation
- `celestialvault.tools.ImageProcessing.ensure_capacity` - capacity check
- `celestialvault.tools.TextTools` - CRC encoding/decoding, compression/decompression, Base64, RS error correction, padding, etc.
- `celestialvault.tools.NumberUtils.choose_square_container` - square container selection
- `celestialvault.tools.NumberUtils.redundancy_from_container` - redundancy calculation

## Classes

### `BaseCodec`

- Inherits: None
- Description: Base class for all encoders, providing the common interface for text/binary/file-level encoding and decoding. Subclasses must implement four methods: `_encode_text_core`, `_decode_text_core`, `_encode_bytes_core`, and `_decode_bytes_core`.
- Class Attributes:
  - `mode_name` (`str`): Encoding mode name, defaults to `""`.
  - `show_progress` (`bool`): Whether to show the progress bar, defaults to `True`.

- Methods:

  #### `encode_text(self, text)`
  - Signature: `encode_text(self, text: str) -> Image.Image`
  - Description: Appends a CRC to the text and then calls the subclass-implemented pixel encoding.
  - Parameters: `text` (`str`): The text to encode.
  - Returns: The encoded `Image` object.

  #### `decode_text(self, img)`
  - Signature: `decode_text(self, img: Image.Image) -> str`
  - Description: Decodes the pixel data and then performs a CRC check.
  - Parameters: `img` (`Image.Image`): The encoded image.
  - Returns: The decoded text string.

  #### `encode_bytes(self, data)`
  - Signature: `encode_bytes(self, data: bytes) -> Image.Image`
  - Description: Appends a CRC and a length header to the binary data and then encodes it into an image.
  - Parameters: `data` (`bytes`): The binary data to encode.
  - Returns: The encoded `Image` object.

  #### `decode_bytes(self, img)`
  - Signature: `decode_bytes(self, img: Image.Image) -> bytes`
  - Description: Decodes from the image and restores the binary data after CRC validation.
  - Parameters: `img` (`Image.Image`): The encoded image.
  - Returns: The decoded binary data.

  #### `encode_txt_file(self, file_path, save_img=False)`
  - Signature: `encode_txt_file(self, file_path: str | Path, save_img: bool = False) -> Image.Image`
  - Description: Reads a text file and encodes it into an image. Output file name format: `<original file name>(<mode_name>)(<original extension>).png`.
  - Parameters:
    - `file_path` (`str | Path`): Path of the text file.
    - `save_img` (`bool`): Whether to save the encoded image to disk.
  - Returns: The encoded `Image` object.

  #### `decode_txt_file(self, img_path, save_text=False)`
  - Signature: `decode_txt_file(self, img_path: str, save_text: bool = False) -> str`
  - Description: Decodes and restores the text content from an image file. Parses the original extension from the file name.
  - Parameters:
    - `img_path` (`str`): File path of the encoded image.
    - `save_text` (`bool`): Whether to save the decoded text to disk.
  - Returns: The decoded text string.

  #### `encode_binary_file(self, file_path, save_img=False)`
  - Signature: `encode_binary_file(self, file_path: str | Path, save_img: bool = False) -> Image.Image`
  - Description: Reads any binary file and encodes it into an image. Output file name format: `<original file name>(<mode_name>)(<original extension>).png`.
  - Parameters:
    - `file_path` (`str | Path`): Path of the binary file.
    - `save_img` (`bool`): Whether to save the encoded image to disk.
  - Returns: The encoded `Image` object.

  #### `decode_binary_file(self, img_path, save_file=False)`
  - Signature: `decode_binary_file(self, img_path: str | Path, save_file: bool = False) -> bytes`
  - Description: Restores binary data from an image file. Parses the original extension from the file name.
  - Parameters:
    - `img_path` (`str | Path`): File path of the encoded image.
    - `save_file` (`bool`): Whether to save the decoded binary data to disk.
  - Returns: The decoded binary data.

  #### `get_new_xy(old_x, old_y, width)` (static method)
  - Signature: `get_new_xy(old_x, old_y, width) -> tuple[int, int]`
  - Description: Computes the next pixel coordinate, wrapping to a new line when the end of the row is reached.
  - Parameters:
    - `old_x` (`int`): Current x coordinate.
    - `old_y` (`int`): Current y coordinate.
    - `width` (`int`): Image width.
  - Returns: A `(new x coordinate, new y coordinate)` tuple.

---

### `GreyCodec`

- Inherits: `BaseCodec`
- Description: Grayscale mode codec, using two pixels to store one Unicode character (high 8 bits + low 8 bits).
- `mode_name`: `"grey_ori"`
- Binary encoding/decoding is implemented by converting through Base64 and reusing the text codec.

---

### `RGBCodec`

- Inherits: `BaseCodec`
- Description: RGB mode codec, using two pixels (6 channels) to store 3 Unicode characters.
- `mode_name`: `"rgb_ori"`
- Binary encoding/decoding is implemented by converting through Base64 and reusing the text codec.

---

### `RGBACodec`

- Inherits: `BaseCodec`
- Description: RGBA mode codec, using a single pixel (4 channels) to store 2 Unicode characters.
- `mode_name`: `"rgba_ori"`
- Binary encoding/decoding is implemented by converting through Base64 and reusing the text codec.

---

### `OneBitCodec`

- Inherits: `BaseCodec`
- Description: 1-bit black-and-white mode codec, with each pixel storing 1 bit of data. Text is first compressed into binary and then encoded.
- `mode_name`: `"1bit"`

---

### `ChannelCodec`

- Inherits: `BaseCodec`
- Description: General-purpose multi-channel codec, where each channel of each pixel stores 1 byte of data. Text is first compressed into binary and then encoded. Data is padded to align with the channel count.

- Constructor: `__init__(self, mode_name: str, channels: int)`
  - Parameters:
    - `mode_name` (`str`): Image mode name, such as `'RGB'`, `'RGBA'`, `'L'`.
    - `channels` (`int`): Number of channels.

---

### `RefRGBALSBCodec`

- Inherits: `BaseCodec`
- Description: RGBA-LSB channel encoder, using the low 2 bits of each RGBA channel of a reference image to store data, embedding 1 byte per pixel with almost no visible change (steganography).

- Constructor: `__init__(self, ref_image: str | Path | Image.Image)`
  - Parameters:
    - `ref_image` (`str | Path | Image.Image`): The reference image, which can be a path or an Image object. It is automatically converted to RGBA mode.

---

### `PaletteCodec`

- Inherits: `BaseCodec`
- Description: Palette mode codec, using a 256-color palette with each pixel storing 1 byte of data.

- Constructor: `__init__(self, palette_style: str, palatte_mode: str = 'random')`
  - Parameters:
    - `palette_style` (`str`): Palette style name.
    - `palatte_mode` (`str`): Color generation mode, defaults to `'random'`.

---

### `PaletteWithRsCodec`

- Inherits: `BaseCodec`
- Description: Palette codec with Reed-Solomon error correction, which can tolerate a certain proportion of pixel damage. It uses a square image, and the data is RS-encoded and then padded into the square.

- Constructor: `__init__(self, palette_style: str, palatte_mode: str = 'random', threshold: float = 0.7)`
  - Parameters:
    - `palette_style` (`str`): Palette style name.
    - `palatte_mode` (`str`): Color generation mode, defaults to `'random'`.
    - `threshold` (`float`): Maximum data fill ratio (0~1), defaults to `0.7`.

---

### `RedundancyCodec`

- Inherits: `BaseCodec`
- Description: Redundancy codec, which achieves fault tolerance by storing the same data in different channels at different rotation directions (0/90/180/270 degrees). During decoding, majority voting is used to merge the results of each channel.

- Constructor: `__init__(self, mode_name: str, channels: int)`
  - Parameters:
    - `mode_name` (`str`): Image mode name, such as `'RGB'`, `'RGBA'`, `'L'`. The registration name is `mode_name.lower() + "_redundancy"`.
    - `channels` (`int`): Number of channels.

- Methods:
  #### `_decode_one_channel(self, img, channel_index)`
  - Signature: `_decode_one_channel(self, img: Image.Image, channel_index: int) -> bytes`
  - Description: Decodes the data of the specified channel from the image.
  - Parameters:
    - `img` (`Image.Image`): The image object to decode.
    - `channel_index` (`int`): Channel index (0=R, 1=G, 2=B, 3=A).
  - Returns: The byte data of that channel.

## Top-Level Variables

### `CODEC_REGISTRY`

- Type: `dict[str, BaseCodec]`
- Description: Codec registry, where the key is the registration name and the value is the codec instance. Contains:
  - Manually registered: `GreyCodec` (`"grey_ori"`), `RGBCodec` (`"rgb_ori"`), `RGBACodec` (`"rgba_ori"`), `OneBitCodec` (`"1bit"`)
  - Dynamically generated from `image_mode_params`:
    - `ChannelCodec`: keys are the keys of `image_mode_params`, namely `"grey"`, `"rgb"`, `"rgba"` (the instances' `mode_name` values are `"L"`, `"RGB"`, `"RGBA"` respectively)
    - `RedundancyCodec`: keys are `<mode key>_redundancy`, namely `"grey_redundancy"`, `"rgb_redundancy"`, `"rgba_redundancy"`
  - Dynamically generated from `style_params`: each style name registers a `PaletteCodec` (keys `"morandi"`, `"hawaiian"`, `"deepsea"`, `"twilight"`, `"sunrise"`, `"cyberpunk"`, `"autumn"`, `"aurora"`, `"desert_twilight"`, `"coral_reef"`, `"midnight_sky"`, `"candyland"`, `"volcanic_lava"`, `"frozen_wonderland"`, `"tropical_rainforest"`, `"sacred_flame"`, `"wave_sky"`) and a `PaletteWithRsCodec` (key `<style name>_rs`)
  - `RefRGBALSBCodec` requires a reference image, so it is **not** in the registry and must be instantiated directly.

- Usage Example:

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

- Related: All codecs inherit from `BaseCodec`. Relies on the CRC, compression, Base64, and RS encoding functions of `celestialvault.tools.TextTools` and the palette/capacity utilities of `celestialvault.tools.ImageProcessing`. `celestialvault.tools.NumberUtils` is used for the container calculations of RS encoding/decoding.
