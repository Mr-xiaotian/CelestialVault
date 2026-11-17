# tests/test_imgcodecs.py

> 📅 Last Updated: 2026/11/17

## Purpose

Iterate over all codecs registered in `celestialvault.instances.inst_imgcodecs.CODEC_REGISTRY` and check whether four data forms — plain text, raw bytes, text files, and binary files — can complete the round trip of "encode into image → decode from image".

## Modules Under Test

| Module | File | Description |
|------|------|------|
| `CODEC_REGISTRY` | `src/celestialvault/instances/inst_imgcodecs.py` | Codec registry keyed by `mode_name`, including Grey/RGB/RGBA/1bit, channel, redundancy, and palette implementations |
| `BaseCodec` and its subclasses | `src/celestialvault/instances/inst_imgcodecs.py` | Provide `encode_text` / `decode_text` / `encode_bytes` / `decode_bytes` and file-level interfaces |

## Test Focus

### `test_codecs_text`

- The sample text contains Chinese characters, digits, newlines, tabs, and various punctuation marks.
- For each codec, executes `encode_text(sample_text)` then `decode_text(img)`, printing the image size and mode.
- Collects any exception into `exist_error`, and finally asserts that no codec raised an exception.

### `test_codecs_bytes`

- The sample is `bytes` containing non-printable bytes such as `\x00` and `\xff`.
- For each codec, executes `encode_bytes(sample_data)` then `decode_bytes(img)`.
- The assertion likewise only checks that "no exception occurred" and does not compare the decoded result with the original bytes.

### `test_codecs_txt_file`

- Uses the fixed-path text file `Q:\Project\test\text\text_txt.txt`.
- Calls `encode_txt_file(sample_text_path, True)` to encode and save using the rule `<stem>(<mode_name>)(<original extension>).png`.
- Builds the image path using the same naming rule and calls `decode_txt_image_file(image_path)` to decode and print the text length.
- Asserts that no codec raised an exception.

### `test_codecs_binary_file`

- Uses the fixed-path binary file `Q:\Project\test\binary\test_pdf.pdf`.
- Calls `encode_binary_file(sample_bin_path, True)` to encode and save using the rule `<stem>(<mode_name>)(<original extension>).png`.
- Uses `pathlib.Path` to build the output image path (`p.stem + (mode_name) + (suffix[1:]) + .png`) and calls `decode_binary_image_file(image_path)` to decode.
- Asserts that no codec raised an exception.

## Current Status

> ⚠️ The `decode_txt_image_file` / `decode_binary_image_file` called in the tests no longer exist in the current `BaseCodec`; the corresponding interface names are `decode_txt_file` / `decode_binary_file`. The relevant branches are caught by `except Exception` and counted into `exist_error`, causing the assertions of these two tests to fail.

## How to Run

```bash
uv run pytest tests/test_imgcodecs.py -s
```

- Depends on Pillow and the dependencies of each codec in the registry (such as the Reed-Solomon related implementations).
- The file-level tests depend on the fixed sample files under `Q:\Project\test\...` and require write permission to save the encoded images.
