# src/celestialvault/constants/regex_patterns.py

> 📅 最終更新日: 2026/11/17

## ソースファイル

[src/celestialvault/constants/regex_patterns.py](../../src/celestialvault/constants/regex_patterns.py)

## モジュール説明
事前コンパイル済みの一般的な正規表現パターンの集合です。中国語のマッチング、メールアドレス、URL、電話番号、身分証明書番号、日付時刻などの一般的な場面を網羅しています。参考元：https://tool.oschina.net/regex/#

## 依存関係
- `re`（標準ライブラリ）

## モジュール定数

### テキストマッチング

| 定数名 | 型 | 正規表現 | 説明 |
|--------|------|-----------|------|
| `CHINESE_REGEX` | `re.Pattern` | `[\u4e00-\u9fa5]+` | 中国語文字にマッチ |
| `DOUBLE_BYTE_REGEX` | `re.Pattern` | `[^\x00-\xff]` | 2 バイト文字（漢字を含む）にマッチ |
| `WHITESPACE_REGEX` | `re.Pattern` | `[\s\t\r\n]+` | 空白行にマッチ |
| `CHINESE_NAME_REGEX` | `re.Pattern` | `^[\u4e00-\u9fa5]{2,}$` | 中国語の氏名にマッチ（漢字 2 文字以上） |

### メールアドレスマッチング

| 定数名 | 型 | 説明 |
|--------|------|------|
| `EMAIL_REGEX_0` | `re.Pattern` | 基本的なメールアドレスのマッチ `[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+` |
| `EMAIL_REGEX_1` | `re.Pattern` | ドメイン長の制限付きメールアドレスのマッチ `[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}` |
| `EMAIL_REGEX_2` | `re.Pattern` | RFC 互換の高度なメールアドレスのマッチ |

### URL マッチング

| 定数名 | 型 | 説明 |
|--------|------|------|
| `URL_REGEX_0` | `re.Pattern` | http/https/ftp プロトコルの URL にマッチ `(https?\|ftp)://[^\s/$.?#].[^\s]*` |
| `URL_REGEX_1` | `re.Pattern` | 任意のプロトコルの URL にマッチ `[a-zA-Z]+://\S*` |

### 電話番号マッチング

| 定数名 | 型 | 説明 |
|--------|------|------|
| `PHONE_REGEX_0` | `re.Pattern` | 国内の電話番号にマッチ（市外局番を含む）`(\(\d{3,4}\)\|\d{3,4}-\|\s)?\d{7,14}` |
| `PHONE_REGEX_1` | `re.Pattern` | 国際電話番号にマッチ `\+?1?\d{9,15}` |
| `PHONE_REGEX_2` | `re.Pattern` | 固定形式の電話番号にマッチ `\d{3}-\d{8}\|\d{4}-\d{7,8}` |

### その他の身分／住所系

| 定数名 | 型 | 正規表現 | 説明 |
|--------|------|-----------|------|
| `QQ_REGEX` | `re.Pattern` | `[1-9][0-9]{4,}` | テンセント QQ 番号にマッチ |
| `POSTCODE_REGEX` | `re.Pattern` | `[1-9]\d{5}(?!\d)` | 中国の郵便番号にマッチ |
| `ID_CARD_REGEX` | `re.Pattern` | `\d{17}([0-9]\|X)` | 18 桁の身分証明書番号にマッチ |

### 日付時刻系

| 定数名 | 型 | 正規表現 | 説明 |
|--------|------|-----------|------|
| `DATE_REGEX` | `re.Pattern` | `\d{4}-\d{2}-\d{2}` | 年-月-日 形式の日付にマッチ |
| `TIME_REGEX` | `re.Pattern` | `\d{2}:\d{2}:\d{2}` | 時:分:秒 形式の時刻にマッチ |
| `DATETIME_REGEX` | `re.Pattern` | `\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}` | 日付時刻にマッチ |

### 汎用フォーマット系

| 定数名 | 型 | 正規表現 | 説明 |
|--------|------|-----------|------|
| `NUMBER_REGEX` | `re.Pattern` | `\d+` | 数字にマッチ |
| `ALPHABET_REGEX` | `re.Pattern` | `^[a-zA-Z]+$` | 英字のみにマッチ |
| `ALPHANUMERIC_REGEX` | `re.Pattern` | `^[a-zA-Z0-9]+$` | 英数字にマッチ |

### ネットワーク／ハードウェア系

| 定数名 | 型 | 正規表現 | 説明 |
|--------|------|-----------|------|
| `IP_REGEX` | `re.Pattern` | `^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}$` | IPv4 アドレスにマッチ |
| `MAC_REGEX` | `re.Pattern` | `^([0-9A-Fa-f]{2}[:-]){5}([0-9A-Fa-f]{2})$` | MAC アドレスにマッチ |
| `HEX_REGEX` | `re.Pattern` | `^[0-9a-fA-F]+$` | 16 進数文字列にマッチ |

### その他

| 定数名 | 型 | 説明 |
|--------|------|------|
| `BANK_CARD_REGEX` | `re.Pattern` | 16 桁または 19 桁のバンクカード番号にマッチ `^\d{16}\|\d{19}$` |
| `PASSWORD_STRENGTH_REGEX` | `re.Pattern` | 強力なパスワードにマッチ（8 文字以上、大文字・小文字・数字・特殊文字を含む） |

### `REGEX_PATTERNS`
- **型**: `dict[str, re.Pattern]`
- **値**: `{"email": EMAIL_REGEX_0, "url": URL_REGEX_1, "phone": PHONE_REGEX_1}`
- **説明**: よく使われる正規表現を名前ごとに整理した辞書で、文字列のキー名からアクセスしやすくしています

## 使用例

```python
from celestialvault.constants.regex_patterns import CHINESE_REGEX, EMAIL_REGEX_0, REGEX_PATTERNS

# 提取中文字符
text = "Hello 你好 World 世界"
matches = CHINESE_REGEX.findall(text)
print(matches)  # ['你好', '世界']

# 匹配邮箱
email_text = "联系我: test@example.com"
match = EMAIL_REGEX_0.search(email_text)
print(match.group())  # "test@example.com"

# 通过字典使用
pattern = REGEX_PATTERNS["url"]
urls = pattern.findall("访问 https://example.com 获取更多信息")
```

## 関連
- テキスト処理、データクレンジング、フォーム検証などのツールモジュールに使用できます
- `CHINESE_REGEX` は `celestialvault.constants.constant` の `KangxiRadicalsDict` と組み合わせて中国語テキストの処理に使用できます

## トップレベル関数
- なし

## クラス
- なし
