# src/celestialvault/constants/regex_patterns.py

> 📅 Last Updated: 2026/11/17

## Source File

[src/celestialvault/constants/regex_patterns.py](../../src/celestialvault/constants/regex_patterns.py)

## Module Description
A collection of precompiled common regular expression patterns, covering typical scenarios such as Chinese text matching, email addresses, URLs, phone numbers, ID card numbers, and dates/times. Reference source: https://tool.oschina.net/regex/#

## Imports
- `re` (standard library)

## Module Constants

### Text Matching

| Constant Name | Type | Regular Expression | Description |
|--------|------|-----------|------|
| `CHINESE_REGEX` | `re.Pattern` | `[\u4e00-\u9fa5]+` | Matches Chinese characters |
| `DOUBLE_BYTE_REGEX` | `re.Pattern` | `[^\x00-\xff]` | Matches double-byte characters (including Chinese characters) |
| `WHITESPACE_REGEX` | `re.Pattern` | `[\s\t\r\n]+` | Matches whitespace lines |
| `CHINESE_NAME_REGEX` | `re.Pattern` | `^[\u4e00-\u9fa5]{2,}$` | Matches Chinese names (at least two Chinese characters) |

### Email Matching

| Constant Name | Type | Description |
|--------|------|------|
| `EMAIL_REGEX_0` | `re.Pattern` | Basic email matching `[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+` |
| `EMAIL_REGEX_1` | `re.Pattern` | Email matching with a domain length restriction `[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}` |
| `EMAIL_REGEX_2` | `re.Pattern` | RFC-compatible advanced email matching |

### URL Matching

| Constant Name | Type | Description |
|--------|------|------|
| `URL_REGEX_0` | `re.Pattern` | Matches http/https/ftp protocol URLs `(https?\|ftp)://[^\s/$.?#].[^\s]*` |
| `URL_REGEX_1` | `re.Pattern` | Matches URLs with any protocol `[a-zA-Z]+://\S*` |

### Phone Number Matching

| Constant Name | Type | Description |
|--------|------|------|
| `PHONE_REGEX_0` | `re.Pattern` | Matches domestic phone numbers (including area code) `(\(\d{3,4}\)\|\d{3,4}-\|\s)?\d{7,14}` |
| `PHONE_REGEX_1` | `re.Pattern` | Matches international phone numbers `\+?1?\d{9,15}` |
| `PHONE_REGEX_2` | `re.Pattern` | Matches phone numbers in a fixed format `\d{3}-\d{8}\|\d{4}-\d{7,8}` |

### Other Identity/Address Patterns

| Constant Name | Type | Regular Expression | Description |
|--------|------|-----------|------|
| `QQ_REGEX` | `re.Pattern` | `[1-9][0-9]{4,}` | Matches Tencent QQ numbers |
| `POSTCODE_REGEX` | `re.Pattern` | `[1-9]\d{5}(?!\d)` | Matches Chinese postal codes |
| `ID_CARD_REGEX` | `re.Pattern` | `\d{17}([0-9]\|X)` | Matches 18-digit ID card numbers |

### Date and Time

| Constant Name | Type | Regular Expression | Description |
|--------|------|-----------|------|
| `DATE_REGEX` | `re.Pattern` | `\d{4}-\d{2}-\d{2}` | Matches dates in the year-month-day format |
| `TIME_REGEX` | `re.Pattern` | `\d{2}:\d{2}:\d{2}` | Matches times in the hour:minute:second format |
| `DATETIME_REGEX` | `re.Pattern` | `\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}` | Matches date-times |

### General Formats

| Constant Name | Type | Regular Expression | Description |
|--------|------|-----------|------|
| `NUMBER_REGEX` | `re.Pattern` | `\d+` | Matches numbers |
| `ALPHABET_REGEX` | `re.Pattern` | `^[a-zA-Z]+$` | Matches letters only |
| `ALPHANUMERIC_REGEX` | `re.Pattern` | `^[a-zA-Z0-9]+$` | Matches letters and digits |

### Network/Hardware

| Constant Name | Type | Regular Expression | Description |
|--------|------|-----------|------|
| `IP_REGEX` | `re.Pattern` | `^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}$` | Matches IPv4 addresses |
| `MAC_REGEX` | `re.Pattern` | `^([0-9A-Fa-f]{2}[:-]){5}([0-9A-Fa-f]{2})$` | Matches MAC addresses |
| `HEX_REGEX` | `re.Pattern` | `^[0-9a-fA-F]+$` | Matches hexadecimal strings |

### Other

| Constant Name | Type | Description |
|--------|------|------|
| `BANK_CARD_REGEX` | `re.Pattern` | Matches 16-digit or 19-digit bank card numbers `^\d{16}\|\d{19}$` |
| `PASSWORD_STRENGTH_REGEX` | `re.Pattern` | Matches strong passwords (at least 8 characters, containing uppercase and lowercase letters, digits, and special characters) |

### `REGEX_PATTERNS`
- **Type**: `dict[str, re.Pattern]`
- **Value**: `{"email": EMAIL_REGEX_0, "url": URL_REGEX_1, "phone": PHONE_REGEX_1}`
- **Description**: A dictionary organizing common regular expressions by name, making them easy to access via string keys

## Usage Example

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

## Related
- Can be used in tool modules for text processing, data cleaning, form validation, and similar tasks
- `CHINESE_REGEX` can work together with `KangxiRadicalsDict` in `celestialvault.constants.constant` for Chinese text processing

## Top-level Functions
- None

## Classes
- None
