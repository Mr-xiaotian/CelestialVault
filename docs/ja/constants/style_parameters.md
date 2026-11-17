# src/celestialvault/constants/style_parameters.py

> 📅 最終更新日: 2026/11/17

## ソースファイル

[src/celestialvault/constants/style_parameters.py](../../src/celestialvault/constants/style_parameters.py)

## モジュール説明
画像生成の色彩スタイルパラメータと画像モードパラメータを定義します。色彩スタイルは HSV 色空間に基づき、各スタイルは hue（色相）、saturation（彩度）、value（明度）の範囲によって配色を定義します。モジュール冒頭のドキュメント文字列には、色相（Hue）が 0 から 1 まで変化する色環の全体が詳しく記述されています。

- 赤 (Red): hue 0 ~ 0.05 (0 ~ 18 度)
- オレンジ (Orange): hue 0.05 ~ 0.1 (18 ~ 36 度)
- 黄 (Yellow): hue 0.1 ~ 0.17 (36 ~ 61 度)
- 黄緑 (Yellow-Green): hue 0.17 ~ 0.25 (61 ~ 90 度)
- 緑 (Green): hue 0.25 ~ 0.42 (90 ~ 150 度)
- 青緑 (Cyan): hue 0.42 ~ 0.5 (150 ~ 180 度)
- 青 (Blue): hue 0.5 ~ 0.67 (180 ~ 240 度)
- 紫 (Purple): hue 0.67 ~ 0.83 (240 ~ 300 度)
- ピンク (Pink): hue 0.83 ~ 0.95 (300 ~ 342 度)
- 赤 (Red): hue 0.95 ~ 1 (342 ~ 360 度)

## 依存関係
- なし

## モジュール定数

### `style_params`
- **型**: `dict[str, list[dict]]`
- **値**: スタイル名から HSV パラメータのリストへのマッピングで、全 17 スタイルです
- **説明**: 各スタイルは 1 つまたは複数のカラーゾーン辞書を含み、辞書のキーは次のとおりです。
  - `hue_range`: `tuple[float, float]` -- 色相の範囲 (0-1)
  - `saturation_range`: `tuple[float, float]` -- 彩度の範囲 (0-1)
  - `value_range`: `tuple[float, float]` -- 明度の範囲 (0-1)
  - `weight`: `int`（任意）-- このカラーゾーンの重みで、複数カラーゾーンのスタイルで色の比率を制御するために使用します

#### スタイル一覧

| スタイル名 | 中国語名 | カラーゾーン数 | 説明 |
|--------|--------|--------|------|
| `morandi` | モランディ | 1 | 柔らかく低彩度の色 |
| `hawaiian` | ハワイ | 1 | 明るく情熱的なオレンジ・黄緑の色調 |
| `deepsea` | 深海ブルース | 1 | 深い青と緑の色調、低輝度 |
| `twilight` | トワイライトフォレスト | 1 | 深い緑と紫の色調、神秘的な雰囲気 |
| `sunrise` | 日の出の暖陽 | 1 | 柔らかなピンク、オレンジ、淡い黄色 |
| `cyberpunk` | インダストリアルフューチャー | 1 | ネオン色調、高彩度・高輝度 |
| `autumn` | 秋のノスタルジー | 1 | オレンジ、茶色、金色 |
| `aurora` | オーロラの幻影 | 1 | 緑、青、紫、幻想的な色彩 |
| `desert_twilight` | 砂漠のトワイライト | 2 | 砂色の地面（重み 4）＋淡い紫の空（重み 1） |
| `coral_reef` | サンゴ礁 | 2 | オレンジピンクのサンゴ色（重み 1）＋淡い青の海水（重み 1） |
| `midnight_sky` | 真夜中の星空 | 2 | 深い青の低輝度＋高輝度の星明かり |
| `candyland` | キャンディワールド | 2 | ピンク紫（重み 3）＋黄緑（重み 2） |
| `volcanic_lava` | 火山の溶岩 | 2 | 深紅の低輝度（重み 3）＋高輝度の溶岩の光（重み 1） |
| `frozen_wonderland` | 氷雪の世界 | 1 | 淡い青、低彩度、高輝度 |
| `tropical_rainforest` | 熱帯雨林 | 1 | 緑から黄緑、中～高彩度 |
| `sacred_flame` | 聖火 | 3 | 赤橙（重み 4）＋黄色（重み 2）＋緑青のグロー（重み 1） |
| `wave_sky` | 瀾と天 | 1 | 青系、『林中花』専用にカスタマイズ |

### `image_mode_params`
- **型**: `dict[str, dict]`
- **値**: 画像モード名からパラメータ辞書へのマッピングで、全 3 モードです
- **説明**: 各モード辞書は次のキーを含みます。
  - `channels`: `int` -- チャンネル数
  - `mode_name`: `str` -- Pillow モード名
  - `description`: `str` -- モードの説明

| モードキー名 | チャンネル数 | Pillow モード | 説明 |
|----------|--------|-------------|------|
| `grey` | 1 | `"L"` | 8-bit pixels, black and white |
| `rgb` | 3 | `"RGB"` | 3x8-bit pixels, true color |
| `rgba` | 4 | `"RGBA"` | 4x8-bit pixels, true color with transparency mask |

## 使用例

```python
from celestialvault.constants.style_parameters import style_params, image_mode_params

# 获取莫兰迪风格参数
morandi = style_params["morandi"][0]
print(morandi["hue_range"])        # (0, 1)
print(morandi["saturation_range"]) # (0.1, 0.3)

# 获取多色域风格
for zone in style_params["sacred_flame"]:
    print(zone["hue_range"], zone.get("weight", 1))

# 列出所有可用风格名称
print(list(style_params.keys()))

# 获取图片模式参数
rgb_params = image_mode_params["rgb"]
print(rgb_params["mode_name"])  # "RGB"
print(rgb_params["channels"])   # 3
```

## 関連
- `style_params` は画像生成ツールでのランダムな配色選択に使用できます
- `image_mode_params` は画像処理モジュールで Pillow の画像モードとチャンネル数を特定するために使用できます
- `celestialvault.constants.image_format` のフォーマットマッピングと組み合わせて使用します

## トップレベル関数
- なし

## クラス
- なし
