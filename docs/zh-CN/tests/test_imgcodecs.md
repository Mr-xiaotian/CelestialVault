# tests/test_imgcodecs.py

> 📅 最后更新日期: 2026/11/17

## 作用

遍历 `celestialvault.instances.inst_imgcodecs.CODEC_REGISTRY` 中注册的全部编解码器，检查纯文本、原始字节、文本文件、二进制文件四种数据形态能否完成「编码为图像 → 从图像解码」的往返流程。

## 被测模块

| 模块 | 文件 | 说明 |
|------|------|------|
| `CODEC_REGISTRY` | `src/celestialvault/instances/inst_imgcodecs.py` | 以 `mode_name` 为键的编解码器注册表，含 Grey/RGB/RGBA/1bit、通道、冗余、调色板等实现 |
| `BaseCodec` 及其子类 | `src/celestialvault/instances/inst_imgcodecs.py` | 提供 `encode_text` / `decode_text` / `encode_bytes` / `decode_bytes` 与文件级接口 |

## 测试重点

### `test_codecs_text`

- 样本文本包含中文、数字、换行、制表符与各类标点符号。
- 对每个 codec 执行 `encode_text(sample_text)` 再 `decode_text(img)`，打印图像尺寸与模式。
- 收集任意异常到 `exist_error`，最终断言所有 codec 都没有抛异常。

### `test_codecs_bytes`

- 样本为含 `\x00`、`\xff` 等不可打印字节的 `bytes`。
- 对每个 codec 执行 `encode_bytes(sample_data)` 再 `decode_bytes(img)`。
- 断言同样只检查「没有异常」，不比较解码结果与原字节是否相等。

### `test_codecs_txt_file`

- 使用固定路径文本文件 `Q:\Project\test\text\text_txt.txt`。
- 调用 `encode_txt_file(sample_text_path, True)` 编码并按 `<stem>(<mode_name>)(<原扩展名>).png` 规则落盘。
- 按同一命名规则拼出图像路径，调用 `decode_txt_image_file(image_path)` 解码并打印文本长度。
- 断言没有 codec 抛异常。

### `test_codecs_binary_file`

- 使用固定路径二进制文件 `Q:\Project\test\binary\test_pdf.pdf`。
- 调用 `encode_binary_file(sample_bin_path, True)` 编码并按 `<stem>(<mode_name>)(<原扩展名>).png` 落盘。
- 用 `pathlib.Path` 拼出输出图像路径（`p.stem + (mode_name) + (suffix[1:]) + .png`），调用 `decode_binary_image_file(image_path)` 解码。
- 断言没有 codec 抛异常。

## 当前状态

> ⚠️ 测试中调用的 `decode_txt_image_file` / `decode_binary_image_file` 在当前 `BaseCodec` 中已不存在，对应接口名分别为 `decode_txt_file` / `decode_binary_file`；相关分支会被 `except Exception` 捕获并计入 `exist_error`，导致这两个测试的断言失败。

## 运行方式

```bash
uv run pytest tests/test_imgcodecs.py -s
```

- 依赖 Pillow 与注册表内各 codec 的依赖（如 Reed-Solomon 相关实现）。
- 文件级测试依赖 `Q:\Project\test\...` 下的固定样例文件，且需要写权限以保存编码图像。
