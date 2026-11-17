# src/celestialvault/constants/style_parameters.py

> 📅 Last Updated: 2026/11/17

## Source File

[src/celestialvault/constants/style_parameters.py](../../src/celestialvault/constants/style_parameters.py)

## Module Description
Defines color style parameters and image mode parameters for image generation. The color styles are based on the HSV color space, where each style defines its color scheme through ranges of hue, saturation, and value. The docstring at the top of the module describes in detail how the full hue circle varies from 0 to 1:

- Red: hue 0 ~ 0.05 (0 ~ 18 degrees)
- Orange: hue 0.05 ~ 0.1 (18 ~ 36 degrees)
- Yellow: hue 0.1 ~ 0.17 (36 ~ 61 degrees)
- Yellow-Green: hue 0.17 ~ 0.25 (61 ~ 90 degrees)
- Green: hue 0.25 ~ 0.42 (90 ~ 150 degrees)
- Cyan: hue 0.42 ~ 0.5 (150 ~ 180 degrees)
- Blue: hue 0.5 ~ 0.67 (180 ~ 240 degrees)
- Purple: hue 0.67 ~ 0.83 (240 ~ 300 degrees)
- Pink: hue 0.83 ~ 0.95 (300 ~ 342 degrees)
- Red: hue 0.95 ~ 1 (342 ~ 360 degrees)

## Imports
- None

## Module Constants

### `style_params`
- **Type**: `dict[str, list[dict]]`
- **Value**: A mapping from style names to lists of HSV parameters, 17 styles in total
- **Description**: Each style contains one or more color gamut dictionaries, whose keys include:
  - `hue_range`: `tuple[float, float]` -- hue range (0-1)
  - `saturation_range`: `tuple[float, float]` -- saturation range (0-1)
  - `value_range`: `tuple[float, float]` -- value range (0-1)
  - `weight`: `int` (optional) -- the weight of this color gamut, used to control the color proportion in multi-gamut styles

#### Style List

| Style Name | Chinese Name | Gamut Count | Description |
|--------|--------|--------|------|
| `morandi` | Morandi | 1 | Soft, low-saturation colors |
| `hawaiian` | Hawaiian | 1 | Bright, passionate orange-yellow-green tones |
| `deepsea` | Deep Sea Blues | 1 | Deep blue and green tones, low brightness |
| `twilight` | Twilight Forest | 1 | Deep green and purple tones, with a sense of mystery |
| `sunrise` | Sunrise Warmth | 1 | Soft pink, orange, and pale yellow |
| `cyberpunk` | Industrial Future | 1 | Neon tones, high saturation and high brightness |
| `autumn` | Autumn Nostalgia | 1 | Orange, brown, and gold |
| `aurora` | Aurora Phantom | 1 | Green, blue, and purple, dreamlike colors |
| `desert_twilight` | Desert Twilight | 2 | Sand-colored ground (weight 4) + pale purple sky (weight 1) |
| `coral_reef` | Coral Reef | 2 | Orange-pink coral color (weight 1) + light blue seawater (weight 1) |
| `midnight_sky` | Midnight Starry Sky | 2 | Deep blue with low brightness + high-brightness starlight |
| `candyland` | Candy World | 2 | Pink-purple (weight 3) + yellow-green (weight 2) |
| `volcanic_lava` | Volcanic Lava | 2 | Deep red with low brightness (weight 3) + high-brightness lava glow (weight 1) |
| `frozen_wonderland` | Frozen Wonderland | 1 | Pale blue, low saturation, high brightness |
| `tropical_rainforest` | Tropical Rainforest | 1 | Green to yellow-green, medium-high saturation |
| `sacred_flame` | Sacred Flame | 3 | Red-orange (weight 4) + yellow (weight 2) + green-blue halo (weight 1) |
| `wave_sky` | Waves and Sky | 1 | Blue tones, custom-made for "Flowers in the Forest" |

### `image_mode_params`
- **Type**: `dict[str, dict]`
- **Value**: A mapping from image mode names to parameter dictionaries, 3 modes in total
- **Description**: Each mode dictionary contains the following keys:
  - `channels`: `int` -- number of channels
  - `mode_name`: `str` -- Pillow mode name
  - `description`: `str` -- mode description

| Mode Key | Channels | Pillow Mode | Description |
|----------|--------|-------------|------|
| `grey` | 1 | `"L"` | 8-bit pixels, black and white |
| `rgb` | 3 | `"RGB"` | 3x8-bit pixels, true color |
| `rgba` | 4 | `"RGBA"` | 4x8-bit pixels, true color with transparency mask |

## Usage Example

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

## Related
- `style_params` can be used for random color scheme selection in image generation tools
- `image_mode_params` can be used in image processing modules to determine the Pillow image mode and number of channels
- Works together with the format mapping in `celestialvault.constants.image_format`

## Top-level Functions
- None

## Classes
- None
