# src/celestialvault/constants/__init__.py

> 📅 Last Updated: 2026/11/17

## Source File

[src/celestialvault/constants/__init__.py](../../src/celestialvault/constants/__init__.py)

## Module Description
The entry file of the `celestialvault.constants` subpackage. It imports symbols in bulk from the various constant modules via `from .constant import *` and similar statements, and explicitly maintains an `__all__` list to control the public exports of wildcard imports. The first line of the file uses `# ruff: noqa: F403, F405` to silence lint warnings related to wildcard imports.

## Imports
- `from .constant import *`
- `from .image_format import *`
- `from .pi_digit import *`
- `from .regex_patterns import *`
- `from .style_parameters import *`
- `from .suffix import *`

## `__all__` Export List

The following symbols (57 in total) can be imported via the wildcard import `from celestialvault.constants import *`. Since `__init__.py` uses `*` imports, the actual origin of each symbol is determined by its submodule; they are regrouped by submodule here.

### From `constant.py`
- `user_agent_list`
- `zh_headers_test`
- Color constants: `BLACK`, `BLUE`, `CYAN`, `DARKGRAY`, `DARKGREEN`, `GRAY`, `GREEN`, `NAVYBLUE`, `ORANGE`, `PURPLE`, `RED`, `WHITE`, `YELLOW`
- `COLOR_LIST`
- `city_coordinate`, `new_city_coordinate`
- `KangxiRadicalsDict`, `CJKRadicalsSupplementDict`

### From `image_format.py`
- `IMAGE_SUFFIX_TO_FORMAT`

### From `pi_digit.py`
- `PI_STR_1E6`

### From `regex_patterns.py`
- `ALPHABET_REGEX`, `ALPHANUMERIC_REGEX`
- `BANK_CARD_REGEX`
- `CHINESE_NAME_REGEX`, `CHINESE_REGEX`
- `DATETIME_REGEX`, `DATE_REGEX`
- `DOUBLE_BYTE_REGEX`
- `EMAIL_REGEX_0`, `EMAIL_REGEX_1`, `EMAIL_REGEX_2`
- `HEX_REGEX`
- `ID_CARD_REGEX`
- `IP_REGEX`
- `MAC_REGEX`
- `NUMBER_REGEX`
- `PASSWORD_STRENGTH_REGEX`
- `PHONE_REGEX_0`, `PHONE_REGEX_1`, `PHONE_REGEX_2`
- `POSTCODE_REGEX`
- `QQ_REGEX`
- `REGEX_PATTERNS`
- `TIME_REGEX`
- `URL_REGEX_0`, `URL_REGEX_1`
- `WHITESPACE_REGEX`

### From `style_parameters.py`
- `image_mode_params`
- `style_params`

### From `suffix.py`
- `AUDIO_SUFFIXES`
- `IMG_SUFFIXES`
- `TEXT_SUFFIXES`
- `VIDEO_SUFFIXES`
- `ZIP_SUFFIXES`
- `FILE_ICONS`

## Usage Example

```python
from celestialvault.constants import (
    RED,
    IMAGE_SUFFIX_TO_FORMAT,
    EMAIL_REGEX_0,
    IMG_SUFFIXES,
    style_params,
)

# 颜色常量
print(RED)  # (255, 0, 0)

# 图片后缀映射
print(IMAGE_SUFFIX_TO_FORMAT[".png"])  # "PNG"

# 正则表达式
print(EMAIL_REGEX_0.search("test@example.com").group())

# 图片后缀
print(".gif" in IMG_SUFFIXES)  # True

# 风格参数
print(list(style_params.keys()))
```

## Top-level Functions
- None

## Classes
- None
