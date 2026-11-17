# src/celestialvault/constants/constant.py

> 📅 Last Updated: 2026/11/17

## Source File

[src/celestialvault/constants/constant.py](../../src/celestialvault/constants/constant.py)

## Module Description
A general-purpose constants module containing a User-Agent list, an example HTTP request header, RGB color constants, Chinese city coordinate data, and Kangxi radical / CJK radical mapping dictionaries. Version 1.0.1, author: Xiaotian.

## Imports
- None

## Module Constants

### `user_agent_list`
- **Type**: `list[str]`
- **Value**: Contains 10 commonly used browser User-Agent strings (Chrome, Firefox, etc.)
- **Description**: Used for HTTP request spoofing to simulate access from different browsers

### `zh_headers_test`
- **Type**: `str`
- **Value**: A multi-line string containing a complete example of Chinese website (Zhihu) HTTP request headers
- **Description**: Includes fields such as accept, cookie, and x-api-version, intended for testing or reference

### RGB Color Constants
| Constant Name | Type | Value |
|--------|------|------|
| `GRAY` | `tuple[int, int, int]` | `(100, 100, 100)` |
| `NAVYBLUE` | `tuple[int, int, int]` | `(60, 60, 100)` |
| `WHITE` | `tuple[int, int, int]` | `(240, 240, 240)` |
| `RED` | `tuple[int, int, int]` | `(255, 0, 0)` |
| `GREEN` | `tuple[int, int, int]` | `(0, 255, 0)` |
| `BLUE` | `tuple[int, int, int]` | `(0, 0, 255)` |
| `YELLOW` | `tuple[int, int, int]` | `(255, 255, 0)` |
| `ORANGE` | `tuple[int, int, int]` | `(255, 128, 0)` |
| `PURPLE` | `tuple[int, int, int]` | `(255, 0, 255)` |
| `CYAN` | `tuple[int, int, int]` | `(0, 255, 255)` |
| `BLACK` | `tuple[int, int, int]` | `(0, 0, 0)` |
| `DARKGREEN` | `tuple[int, int, int]` | `(0, 155, 0)` |
| `DARKGRAY` | `tuple[int, int, int]` | `(40, 40, 40)` |

### `COLOR_LIST`
- **Type**: `list[tuple[int, int, int]]`
- **Value**: `[GRAY, NAVYBLUE, WHITE, RED, GREEN, BLUE, YELLOW, ORANGE, PURPLE, CYAN, BLACK]`
- **Description**: A list collection of commonly used color constants (excluding DARKGREEN and DARKGRAY)

### `city_coordinate`
- **Type**: `dict[str, list[float]]`
- **Value**: A mapping from 349 Chinese city names to coordinates, in the format `"CityName": [latitude, longitude]`
- **Description**: The coordinate order is `[lat, lng]`

### `new_city_coordinate`
- **Type**: `dict[str, list[float]]`
- **Value**: The same 349 city keys as `city_coordinate`, but with the coordinate order `[longitude, latitude]`
- **Description**: The coordinate order is `[lng, lat]`, the transpose of `city_coordinate`

### `KangxiRadicalsDict`
- **Type**: `dict[str, str]`
- **Value**: A mapping from Kangxi radical characters (U+2F00 - U+2FDF, 224 keys in total) to the corresponding Chinese characters
- **Description**: Used to convert Kangxi radical Unicode characters into the corresponding modern Chinese characters. Not every key has a corresponding Chinese character: about 152 keys map to non-empty characters (Chinese characters or symbols such as `|` and the ideographic comma U+3001), while the remaining keys hold an empty string `""` as a placeholder

### `CJKRadicalsSupplementDict`
- **Type**: `dict[str, str]`
- **Value**: A mapping from CJK Radicals Supplement characters (U+2E80 - U+2EFF, 128 keys in total) to the corresponding Chinese characters
- **Description**: Used to convert Unicode characters in the CJK Radicals Supplement block into the corresponding modern Chinese characters. Only about 32 keys have non-empty mapping values; the rest hold an empty string `""` as a placeholder (the data is incomplete)

## Usage Example

```python
from celestialvault.constants.constant import user_agent_list, RED, city_coordinate

# 随机选择一个 User-Agent
import random
headers = {"User-Agent": random.choice(user_agent_list)}

# 使用颜色常量
print(RED)  # (255, 0, 0)

# 查询城市坐标
print(city_coordinate["北京"])  # [39.9299857781, 116.395645038]
```

## Related
- `user_agent_list` can be used for request spoofing in web scraping modules
- RGB color constants and `COLOR_LIST` can be used in image processing, visualization, and similar modules
- `city_coordinate` / `new_city_coordinate` can be used in map visualization tools
- `KangxiRadicalsDict` / `CJKRadicalsSupplementDict` can be used for Unicode normalization in text processing tools

## Top-level Functions
- None

## Classes
- None
