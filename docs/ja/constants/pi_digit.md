# src/celestialvault/constants/pi_digit.py

> 📅 最終更新日: 2026/11/17

## ソースファイル

[src/celestialvault/constants/pi_digit.py](../../src/celestialvault/constants/pi_digit.py)

## モジュール説明
円周率 Pi の高精度な文字列表現を保持し、100 万桁の小数を含みます。

## 依存関係
- なし

## モジュール定数

### `PI_STR_1E6`
- **型**: `str`
- **値**: 円周率 Pi の文字列表現で、`"3."` で始まり、1,000,000 桁の小数を含みます
- **説明**: 高精度の数学計算、Pi 関連アルゴリズムの検証、デジタルアート生成などの場面で使用できます

## 使用例

```python
from celestialvault.constants.pi_digit import PI_STR_1E6

# 获取前 10 位小数
print(PI_STR_1E6[:12])  # "3.1415926535"

# 获取总长度（含 "3." 前缀）
print(len(PI_STR_1E6))  # 1000002

# 统计某个数字出现的次数
print(PI_STR_1E6.count("0"))
```

## 関連
- 数学計算ツールやデジタルアート生成モジュールにおいて、Pi 値のデータソースとして使用できます

## トップレベル関数
- なし

## クラス
- なし
