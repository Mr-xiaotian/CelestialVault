# src/celestialvault/instances/inst_error.py

> 📅 最終更新日: 2026/11/17

## ソースファイル - `src/celestialvault/instances/inst_error.py`

## モジュール説明

プロジェクトで使用する独自の例外クラスを定義しており、主にダウンロードと FFmpeg に関連するエラー処理に用います。

## 依存関係

外部依存はなく、Python 組み込みの `Exception` のみを使用します。

## クラス

### `DownloadError`

- 継承: `Exception`
- 説明: ダウンロード処理が失敗したときに送出される例外。
- コンストラクタ: 既定の `Exception.__init__` を使用します。

- 使用例:

```python
from celestialvault.instances.inst_error import DownloadError

try:
    raise DownloadError("文件下载失败: 404 Not Found")
except DownloadError as e:
    print(f"下载错误: {e}")
```

- 関連: `FFmpegError` の基底クラスとしてのみ使用されており、ソース中で `DownloadError` を直接送出している箇所はありません。

---

### `FFmpegError`

- 継承: `DownloadError`
- 説明: FFmpeg の実行が失敗したときに送出される例外で、stderr の情報を伴います。

- コンストラクタ: `__init__(self, message, stderr=None)`
  - 引数:
    - `message` (`str`): エラーメッセージ。
    - `stderr` (`str | None`): FFmpeg の標準エラー出力。既定値は `None`。
  - 属性:
    - `self.stderr`: FFmpeg の stderr 出力を保持します。

- 使用例:

```python
from celestialvault.instances.inst_error import FFmpegError

try:
    raise FFmpegError("FFmpeg 转码失败", stderr="Error: invalid codec")
except FFmpegError as e:
    print(f"错误: {e}, stderr: {e.stderr}")
```

- 関連: `inst_save.Saver.download_m3u8` から使用され、FFmpeg コマンドの実行が失敗したときに送出されます。
