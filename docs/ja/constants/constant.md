# src/celestialvault/constants/constant.py

> 📅 最終更新日: 2026/11/17

## ソースファイル

[src/celestialvault/constants/constant.py](../../src/celestialvault/constants/constant.py)

## モジュール説明
汎用定数モジュールです。User-Agent リスト、HTTP リクエストヘッダーのサンプル、RGB 色定数、中国の都市座標データ、および康熙部首／CJK 部首のマッピング辞書を含みます。バージョン 1.0.1、作者：暁天。

## 依存関係
- なし

## モジュール定数

### `user_agent_list`
- **型**: `list[str]`
- **値**: 一般的なブラウザの User-Agent 文字列を 10 個含みます（Chrome、Firefox など）
- **説明**: HTTP リクエストの偽装に使用し、さまざまなブラウザからのアクセスを模擬します

### `zh_headers_test`
- **型**: `str`
- **値**: 複数行の文字列で、中国語サイト（知乎）向けの HTTP リクエストヘッダーの完全なサンプルを含みます
- **説明**: accept、cookie、x-api-version などのフィールドを含み、テストや参照に使用します

### RGB 色定数
| 定数名 | 型 | 値 |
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
- **型**: `list[tuple[int, int, int]]`
- **値**: `[GRAY, NAVYBLUE, WHITE, RED, GREEN, BLUE, YELLOW, ORANGE, PURPLE, CYAN, BLACK]`
- **説明**: よく使われる色定数のリスト集合です（DARKGREEN と DARKGRAY は含みません）

### `city_coordinate`
- **型**: `dict[str, list[float]]`
- **値**: 349 の中国都市名から座標へのマッピングで、形式は `"都市名": [緯度, 経度]` です
- **説明**: 座標の順序は `[lat, lng]` です

### `new_city_coordinate`
- **型**: `dict[str, list[float]]`
- **値**: `city_coordinate` と完全に同じ 349 の都市キーを持ちますが、座標の順序は `[経度, 緯度]` です
- **説明**: 座標の順序は `[lng, lat]` で、`city_coordinate` とは互いに転置の関係にあります

### `KangxiRadicalsDict`
- **型**: `dict[str, str]`
- **値**: 康熙部首文字（U+2F00 - U+2FDF、全 224 キー）から対応する漢字へのマッピングです
- **説明**: 康熙部首の Unicode 文字を対応する現代漢字に変換するために使用します。すべてのキーに対応する漢字があるわけではなく、約 152 のキーが空でない文字（漢字、または `|`、`、` などの記号）にマッピングされ、残りのキーの値は空文字列 `""` のプレースホルダーです

### `CJKRadicalsSupplementDict`
- **型**: `dict[str, str]`
- **値**: CJK 部首補助文字（U+2E80 - U+2EFF、全 128 キー）から対応する漢字へのマッピングです
- **説明**: CJK 部首補助区の Unicode 文字を対応する現代漢字に変換するために使用します。空でないマッピング値を持つキーは約 32 個のみで、残りは空文字列 `""` のプレースホルダーです（データ未補完）

## 使用例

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

## 関連
- `user_agent_list` はウェブクローリングモジュールでのリクエスト偽装に使用できます
- RGB 色定数と `COLOR_LIST` は画像処理や可視化などのモジュールに使用できます
- `city_coordinate` / `new_city_coordinate` は地図可視化ツールに使用できます
- `KangxiRadicalsDict` / `CJKRadicalsSupplementDict` はテキスト処理ツールにおける Unicode 正規化に使用できます

## トップレベル関数
- なし

## クラス
- なし
