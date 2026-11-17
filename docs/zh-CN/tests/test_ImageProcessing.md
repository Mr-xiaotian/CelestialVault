# tests/test_ImageProcessing.py

> 📅 最后更新日期: 2026/11/17

## 作用

验证 `celestialvault.tools.ImageProcessing` 对 PNG tEXt 文本块的写入与读取：把字典写入图像元数据，再从磁盘读回。

## 被测模块

| 模块 | 文件 | 说明 |
|------|------|------|
| `create_image_with_text_chunk` | `src/celestialvault/tools/ImageProcessing.py` | 使用 `PngImagePlugin.PngInfo` 将字典写入 PNG 的 tEXt chunk |
| `read_text_chunks` | `src/celestialvault/tools/ImageProcessing.py` | 读取 PNG 中全部 tEXt chunk，返回 `dict[str, str]` |

## 测试重点

### `test_create_image_with_text_chunk`

- 用 Pillow 创建一张 `100x100` 的白色 `RGB` 图像。
- 准备元数据字典 `{"Author": "Vault", "Comment": "Hello from CelestialVault!"}`。
- 调用 `create_image_with_text_chunk(img, r"Q:\Project\test\test_meta.png", messages)` 写入图像并落盘。
- 调用 `read_text_chunks(r"Q:\Project\test\test_meta.png")` 读回元数据并打印。
- 测试没有断言，需人工确认读回的键值是否与写入一致。

## 注意事项

- 写入路径是硬编码的绝对路径 `Q:\Project\test\test_meta.png`，运行前需保证该目录存在且有写权限，否则会抛文件系统异常。
- `create_image_with_text_chunk` 固定以 `PNG` 格式保存，传入非 `.png` 后缀不会改变编码格式。

## 运行方式

```bash
uv run pytest tests/test_ImageProcessing.py -s
```
