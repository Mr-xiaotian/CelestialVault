# src/celestialvault/constants/pi_digit.py

> 📅 Last Updated: 2026/11/17

## Source File

[src/celestialvault/constants/pi_digit.py](../../src/celestialvault/constants/pi_digit.py)

## Module Description
Stores a high-precision string representation of the constant Pi, containing 1 million decimal places.

## Imports
- None

## Module Constants

### `PI_STR_1E6`
- **Type**: `str`
- **Value**: The string representation of Pi, starting with `"3."` and containing 1,000,000 decimal places
- **Description**: Can be used for high-precision mathematical computation, validation of Pi-related algorithms, digital art generation, and similar scenarios

## Usage Example

```python
from celestialvault.constants.pi_digit import PI_STR_1E6

# 获取前 10 位小数
print(PI_STR_1E6[:12])  # "3.1415926535"

# 获取总长度（含 "3." 前缀）
print(len(PI_STR_1E6))  # 1000002

# 统计某个数字出现的次数
print(PI_STR_1E6.count("0"))
```

## Related
- Can serve as a data source for the value of Pi in mathematical computation tools or digital art generation modules

## Top-level Functions
- None

## Classes
- None
