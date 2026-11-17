# tests/test_ImageProcessing.py

> 📅 Last Updated: 2026/11/17

## Purpose

Verify the writing and reading of PNG tEXt text chunks by `celestialvault.tools.ImageProcessing`: write a dictionary into image metadata, then read it back from disk.

## Modules Under Test

| Module | File | Description |
|------|------|------|
| `create_image_with_text_chunk` | `src/celestialvault/tools/ImageProcessing.py` | Uses `PngImagePlugin.PngInfo` to write a dictionary into PNG tEXt chunks |
| `read_text_chunks` | `src/celestialvault/tools/ImageProcessing.py` | Reads all tEXt chunks in a PNG, returning `dict[str, str]` |

## Test Focus

### `test_create_image_with_text_chunk`

- Uses Pillow to create a `100x100` white `RGB` image.
- Prepares the metadata dictionary `{"Author": "Vault", "Comment": "Hello from CelestialVault!"}`.
- Calls `create_image_with_text_chunk(img, r"Q:\Project\test\test_meta.png", messages)` to write the image and save it to disk.
- Calls `read_text_chunks(r"Q:\Project\test\test_meta.png")` to read the metadata back and print it.
- The test has no assertions; the key-value pairs read back must be manually confirmed to match what was written.

## Notes

- The write path is the hardcoded absolute path `Q:\Project\test\test_meta.png`; before running, ensure that directory exists and is writable, otherwise a file system exception is raised.
- `create_image_with_text_chunk` always saves as `PNG`; passing a non-`.png` extension does not change the encoding format.

## How to Run

```bash
uv run pytest tests/test_ImageProcessing.py -s
```
