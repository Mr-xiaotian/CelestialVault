# tests/test_parse.py

> 📅 Last Updated: 2026/11/17

## Purpose

Verify the traversal and extraction behavior of `celestialvault.instances.inst_parse.HTMLContentParser` on an HTML fragment: converting body text into a Markdown list and separately collecting image and video information.

## Modules Under Test

| Module | File | Description |
|------|------|------|
| `HTMLContentParser` | `src/celestialvault/instances/inst_parse.py` | Recursively traverses the HTML tree, producing `md_list`, `img_list`, `video_list` |
| `BeautifulSoup` | Third-party dependency `beautifulsoup4` | Parses HTML text into a traversable Tag tree |

## Test Focus

### `test_html_content_parser`

- Builds an HTML fragment containing the following structure:
  - Two ordinary `<p>` text paragraphs
  - An `<img>` with `title` and `data-xkrkllgl` attributes
  - A `<div>` video container with `class="dplayer"` and a `url` inside `data-config`
- Generates the soup with `BeautifulSoup(html_content, "html.parser")`.
- Creates `HTMLContentParser()` and calls `parser.parse(soup)`; `parse` internally runs `init_list()` first to clear the three lists, then recursively calls `_traverse`.
- Prints the parsing results:
  - `md_list`: text-type content (`list[str]`)
  - `img_list`: list of `(image name, image URL)` tuples
  - `video_list`: list of `(video name, video URL)` tuples

## Notes

> This test only prints the three lists without assertions; the text order and whether the image/video URL extraction is correct must be checked manually. Image addresses come from the `data-xkrkllgl` attribute, and video addresses from the JSON `url` field inside `data-config`.

## How to Run

```bash
uv run pytest tests/test_parse.py -s
```
