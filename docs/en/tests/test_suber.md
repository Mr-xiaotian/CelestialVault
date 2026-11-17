# tests/test_suber.py

> 📅 Last Updated: 2026/11/17

## Purpose

Verify the text cleaning capability of `celestialvault.instances.inst_sub.Suber`: removing noise such as Markdown traces, HTML tags, list markers, and special whitespace characters, and normalizing paragraphs.

## Modules Under Test

| Module | File | Description |
|------|------|------|
| `Suber` | `src/celestialvault/instances/inst_sub.py` | Batch replacement based on the regex rules in `sub_text_list`; `clear_text` runs all rules in sequence and then `strip()` |

## Test Focus

### `test_suber`

- Builds two test texts:
  - `test_text_0`: contains Markdown headings, Chinese chapter names, ordered/unordered lists, `◆◆` emphasis marks, indented code blocks, and end-of-line comments.
  - `test_text_1`: contains "author/word count" metadata, HTML `<p>`/`<code>` tags, the abstract marker, unnecessary line breaks, and whitespace/control characters such as `\t\r\f\v\x1e`.
- Creates a `Suber()` instance and calls `clear_text` on both texts separately.
- Only prints the cleaning result of `test_text_0`; the result for `test_text_1` and the character list output are commented out.
- No assertions; manual check is required: whether redundant whitespace and special control characters are removed, whether paragraphs are correctly merged or preserved, and whether HTML tags and Markdown symbols are handled according to the rules.

## How to Run

```bash
uv run pytest tests/test_suber.py -s
```

> The bottom of the file has `if __name__ == "__main__": test_suber()`, so it can also be executed directly from the project root with `uv run python tests/test_suber.py`.
