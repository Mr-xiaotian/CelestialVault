# src/celestialvault/constants/__init__.py

> 📅 最終更新日: 2026/11/17

## ソースファイル

[src/celestialvault/constants/__init__.py](../../src/celestialvault/constants/__init__.py)

## モジュール説明
`celestialvault.constants` サブパッケージのエントリーファイルです。`from .constant import *` などの方法で各定数モジュールからシンボルを一括インポートし、`__all__` リストを明示的に維持することで、ワイルドカードインポートにおける公開エクスポート内容を制御します。ファイルの先頭行では `# ruff: noqa: F403, F405` により、ワイルドカードインポートに関連する lint 警告を無効化しています。

## 依存関係
- `from .constant import *`
- `from .image_format import *`
- `from .pi_digit import *`
- `from .regex_patterns import *`
- `from .style_parameters import *`
- `from .suffix import *`

## `__all__` エクスポートリスト

以下のシンボル（合計 57 個）は `from celestialvault.constants import *` でワイルドカードインポートできます。`__init__.py` が `*` インポートを使用しているため、実際の定義元は各サブモジュールに準じます。ここではサブモジュールごとに再グループ化して示します。

### `constant.py` 由来
- `user_agent_list`
- `zh_headers_test`
- 色定数：`BLACK`、`BLUE`、`CYAN`、`DARKGRAY`、`DARKGREEN`、`GRAY`、`GREEN`、`NAVYBLUE`、`ORANGE`、`PURPLE`、`RED`、`WHITE`、`YELLOW`
- `COLOR_LIST`
- `city_coordinate`、`new_city_coordinate`
- `KangxiRadicalsDict`、`CJKRadicalsSupplementDict`

### `image_format.py` 由来
- `IMAGE_SUFFIX_TO_FORMAT`

### `pi_digit.py` 由来
- `PI_STR_1E6`

### `regex_patterns.py` 由来
- `ALPHABET_REGEX`、`ALPHANUMERIC_REGEX`
- `BANK_CARD_REGEX`
- `CHINESE_NAME_REGEX`、`CHINESE_REGEX`
- `DATETIME_REGEX`、`DATE_REGEX`
- `DOUBLE_BYTE_REGEX`
- `EMAIL_REGEX_0`、`EMAIL_REGEX_1`、`EMAIL_REGEX_2`
- `HEX_REGEX`
- `ID_CARD_REGEX`
- `IP_REGEX`
- `MAC_REGEX`
- `NUMBER_REGEX`
- `PASSWORD_STRENGTH_REGEX`
- `PHONE_REGEX_0`、`PHONE_REGEX_1`、`PHONE_REGEX_2`
- `POSTCODE_REGEX`
- `QQ_REGEX`
- `REGEX_PATTERNS`
- `TIME_REGEX`
- `URL_REGEX_0`、`URL_REGEX_1`
- `WHITESPACE_REGEX`

### `style_parameters.py` 由来
- `image_mode_params`
- `style_params`

### `suffix.py` 由来
- `AUDIO_SUFFIXES`
- `IMG_SUFFIXES`
- `TEXT_SUFFIXES`
- `VIDEO_SUFFIXES`
- `ZIP_SUFFIXES`
- `FILE_ICONS`

## 使用例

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

## トップレベル関数
- なし

## クラス
- なし
