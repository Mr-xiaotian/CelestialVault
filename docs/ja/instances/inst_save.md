# src/celestialvault/instances/inst_save.py

> 📅 最終更新日: 2026/11/17

## ソースファイル - `src/celestialvault/instances/inst_save.py`

## モジュール説明

ファイルの保存とダウンロード機能を提供し、`Saver` 中核保存クラスと、`celestialflow.TaskStage` で使用する 2 つのラッパー関数を含みます。`Saver` はテキスト、バイナリ、画像、DataFrame、JSON、Pickle など多様な形式の保存と URL からのダウンロードをサポートします。一括ダウンロードメソッド（`download_urls`、`download_urls_async`）を除き、すべての保存/ダウンロード操作は最終的に書き込まれた `Path` とファイルサイズ（バイト）を返します。上書きポリシーによりスキップされた場合、サイズは `None` になります。

## 依存関係

- `io` - 文字列ストリーム
- `json` - JSON シリアライズ
- `pickle` - オブジェクトのシリアライズ
- `subprocess` - 外部コマンドの実行（ffmpeg）
- `collections.abc.Callable` - ダウンローダーの型アノテーション
- `pathlib.Path` - パス操作
- `typing.Any`, `typing.cast` - 型アノテーションとアサーション
- `pandas` - DataFrame 操作
- `requests` - 既定のダウンローダー（`requests.get(url).content`）
- `celestialflow.TaskChain` - タスクチェーン
- `celestialflow.TaskStage` - タスクステージ
- `celestialvault.instances.inst_error.FFmpegError` - FFmpeg のエラー
- `celestialvault.tools.ImageProcessing.binary_to_img` - バイナリから画像への変換
- `celestialvault.tools.ImageProcessing.convert_img_format` - 画像形式の変換

## トップレベル関数

### `meta_get_content(fetcher: Callable[[str], bytes])`

- シグネチャ: `meta_get_content(fetcher: Callable[[str], bytes]) -> Callable`
- 説明: 「URL → 内容」の呼び出し可能オブジェクト（`Fetcher` インスタンスそのものではない）を受け取り、`TaskStage` で使用できるクロージャを返します。クロージャは `(url, file_name, file_suffix)` のタスクタプルを受け取り、`fetcher(url)` を呼び出して内容を取得し、内容をファイル名・拡張子とともに返します。
- 戻り値: クロージャ関数 `get_content(task: tuple[str, str, str]) -> tuple[bytes, str, str]`。
- 関連: `Saver.download_urls` で `TaskStage` の処理関数として使用されます。既定で渡されるのは `Saver.fetcher`（初期値は `lambda url: requests.get(url).content`）で、`Saver.set_fetcher` を通じて `Fetcher.getContent` などのメソッドに差し替えることもできます。

### `_save_content_for_task_stage(task: tuple[bytes, str, str | None]) -> Path`

- シグネチャ: `_save_content_for_task_stage(task: tuple[bytes, str, str | None]) -> Path`
- 説明: `TaskStage` で使用するラッパー関数で、`(内容, ファイル名, 拡張子)` をディスクに保存し、保存パスを返します。
- 関連: `Saver.download_urls` で `TaskStage` の処理関数として使用されます。

## クラス

### `Saver`

- 継承: `object`
- 説明: ファイル保存器で、テキスト、バイナリ、画像、DataFrame、JSON、Pickle など多様な形式の保存とダウンロードをサポートします。上書き保護とパスの自動作成をサポートします。すべての書き込み系メソッドは `(Path, int)` を返し、上書きポリシーにより書き込みが禁止された場合は `(Path, None)` を返します。

- コンストラクタ: `__init__(self, base_path: str | Path = '.', overwrite: bool = False)`
  - 引数:
    - `base_path` (`str | Path`): ファイル保存の基底パス。既定値は `'.'`。
    - `overwrite` (`bool`): 既存ファイルの上書きを許可するかどうか。既定値は `False`。
  - 初期化の動作: `base_path`、`add_path=""` を設定し、ダウンローダー `fetcher` を既定の `lambda url: requests.get(url).content` に設定します。

- メソッド:

  #### `set_base_path(self, base_path)`
  - シグネチャ: `set_base_path(self, base_path: str | Path) -> None`
  - 説明: ファイル保存の基底パスを設定します。

  #### `set_add_path(self, add_path)`
  - シグネチャ: `set_add_path(self, add_path: str | Path) -> None`
  - 説明: 追加のサブパスを設定し、基底パスと連結して最終的な保存ディレクトリを形成します。

  #### `set_fetcher(self, fetcher)`
  - シグネチャ: `set_fetcher(self, fetcher: Callable[[str], bytes | str]) -> None`
  - 説明: ダウンローダーを差し替えます。ダウンロード系メソッドは一律 `self.fetcher(url)` を通じてデータを取得し、テキスト系メソッドは `str` を、バイナリ/画像/テーブル系メソッドは `bytes` を返すことを期待します。`Fetcher.getText`、`Fetcher.getContent`、カスタム関数を渡すことができます。

  #### `get_path(self, file_name, file_suffix)`
  - シグネチャ: `get_path(self, file_name: str, file_suffix: str | None) -> Path`
  - 説明: 基底パス、追加パス、ファイル名、拡張子から完全なファイルパスを生成し、ディレクトリの存在を保証します。
  - 引数:
    - `file_name`: ファイル名。
    - `file_suffix`: ファイルの拡張子（`'.txt'` など）。`None` のときは拡張子を付けません。
  - 戻り値: 完全なファイルパス。

  #### `_get_writable_path(self, file_name, file_suffix)`
  - シグネチャ: `_get_writable_path(self, file_name: str, file_suffix: str | None) -> tuple[Path, bool]`
  - 説明: 指定したパスへの書き込みが許可されているかを確認します。
  - 戻り値: `(パス, 書き込み可能か)` のタプル。上書きが禁止されていてファイルが存在する場合は `(path, False)` を返します。

  #### 中核メソッド（上書きチェックを行わない）

  | メソッド | シグネチャ | 説明 |
  |------|------|------|
  | `_text_core` | `_text_core(self, text, file_name, encoding='utf-8', file_suffix=None) -> tuple[Path, int]` | テキストをファイルに書き込む |
  | `_content_core` | `_content_core(self, content, file_name, file_suffix=None) -> tuple[Path, int]` | バイナリ内容をファイルに書き込む |
  | `_image_core` | `_image_core(self, image, file_name, file_suffix=None) -> tuple[Path, int]` | 画像をファイルに保存する（自動形式変換） |
  | `_dataframe_core` | `_dataframe_core(self, dataframe: pd.DataFrame, file_name: str, file_suffix=None) -> tuple[Path, int]` | DataFrame を CSV に書き込む |
  | `_pickle_core` | `_pickle_core(self, obj, file_name, file_suffix=None) -> tuple[Path, int]` | オブジェクトをファイルにシリアライズする |
  | `_json_core` | `_json_core(self, data, file_name, file_suffix=None, encoding=None) -> tuple[Path, int]` | データを JSON ファイルに書き込む |

  #### 保存メソッド（上書きチェック付き）

  | メソッド | シグネチャ | 説明 |
  |------|------|------|
  | `save_text` | `save_text(self, text, file_name, encoding='utf-8', file_suffix=None) -> tuple[Path, int] \| tuple[Path, None]` | テキスト内容をファイルに保存する |
  | `add_text` | `add_text(self, text, file_name, encoding='utf-8', file_suffix=None) -> tuple[Path, int] \| tuple[Path, None]` | テキスト内容をファイル末尾に追記する |
  | `save_content` | `save_content(self, content, file_name, file_suffix=None) -> tuple[Path, int] \| tuple[Path, None]` | バイナリ内容をファイルに保存する |
  | `save_image` | `save_image(self, image, file_name, file_suffix=None) -> tuple[Path, int] \| tuple[Path, None]` | 画像をファイルとして保存する |
  | `save_dataframe` | `save_dataframe(self, dataframe, file_name, file_suffix=None) -> tuple[Path, int] \| tuple[Path, None]` | DataFrame を CSV ファイルとして保存する |
  | `save_pickle` | `save_pickle(self, obj, file_name, file_suffix=None) -> tuple[Path, int] \| tuple[Path, None]` | Python オブジェクトを pickle ファイルにシリアライズする |
  | `save_json` | `save_json(self, data, file_name, file_suffix=None, encoding=None) -> tuple[Path, int] \| tuple[Path, None]` | データを整形された JSON ファイルとして保存する |

  #### `delete_file(self, file_name, file_suffix=None)`
  - シグネチャ: `delete_file(self, file_name: str, file_suffix: str | None = None) -> tuple[Path, bool]`
  - 説明: 指定したファイルを削除します。
  - 戻り値: `(ファイルパス, 削除に成功したか)` のタプル。

  #### ダウンロードメソッド

  | メソッド | シグネチャ | 説明 |
  |------|------|------|
  | `download_text` | `download_text(self, url, file_name, encoding='utf-8', file_suffix=None) -> tuple[Path, int] \| tuple[Path, None]` | URL からテキストをダウンロードして保存する |
  | `download_content` | `download_content(self, url, file_name, file_suffix=None) -> tuple[Path, int] \| tuple[Path, None]` | URL から内容をダウンロードして保存する |
  | `download_image` | `download_image(self, url, file_name, file_suffix=None) -> tuple[Path, int] \| tuple[Path, None]` | URL から画像をダウンロードして保存する |
  | `download_dataframe` | `download_dataframe(self, url, file_name, file_suffix=None, read_kwargs=None) -> tuple[Path, int] \| tuple[Path, None]` | URL から表をダウンロードして DataFrame として解析した後に保存する |
  | `download_pickle` | `download_pickle(self, url, file_name, file_suffix=None) -> tuple[Path, int] \| tuple[Path, None]` | URL から pickle をダウンロードしてデシリアライズした後に保存する |
  | `download_json` | `download_json(self, url, file_name, file_suffix=None, encoding=None) -> tuple[Path, int] \| tuple[Path, None]` | URL から JSON をダウンロードして保存する |

  #### `download_urls(self, task_list, stage_mode='serial')`
  - シグネチャ: `download_urls(self, task_list: list[tuple[str, str, str]], stage_mode: str = 'serial') -> None`
  - 説明: URL リストを一括ダウンロードします。`TaskChain` で 2 つの `TaskStage` を直列につなぎます。第 1 段階では `meta_get_content(fetcher)` を通じて `thread` モードで並列に取得し、第 2 段階では `_save_content_for_task_stage` を通じて `serial` モードで順次保存します。
  - 引数:
    - `task_list`: 各タプルは `(URL, ファイル名, ファイル拡張子)` を含みます。
    - `stage_mode` (`str`): タスクチェーンのステージ実行モード。`'serial'` または `'process'`。

  #### `download_urls_async(self, task_list)`
  - シグネチャ: `async download_urls_async(self, task_list: list[tuple[str, str, str]]) -> None`
  - 説明: URL リストを非同期で一括ダウンロードします（未実装）。

  #### `download_m3u8(self, m3u8_url, file_name, file_suffix=None, timeout=3600)`
  - シグネチャ: `download_m3u8(self, m3u8_url: str, file_name: str, file_suffix: str | None = None, timeout: int = 3600) -> tuple[Path, int] \| tuple[Path, None]`
  - 説明: ffmpeg を使用して m3u8 ストリーミングをダウンロードし、ファイルとして保存します。上書きチェックをサポートします。
  - 引数:
    - `m3u8_url` (`str`): m3u8 ストリーミングの URL アドレス。
    - `file_name` (`str`): 保存するファイル名。
    - `file_suffix` (`str | None`): ファイルの拡張子。
    - `timeout` (`int`): ダウンロードのタイムアウト時間（秒）。既定値は `3600`。
  - 戻り値: `(パス, ファイルサイズ)` のタプル。書き込み不可のときはサイズが `None`。
  - 例外: `TimeoutError` - ダウンロードのタイムアウト。`FFmpegError` - ffmpeg の実行失敗。

- 使用例:

```python
from celestialvault.instances.inst_save import Saver
from celestialvault.instances.inst_fetch import Fetcher

saver = Saver(base_path="./output", overwrite=False)

# 保存文本
path, size = saver.save_text("Hello, World!", "hello", file_suffix=".txt")
print(path, size)

# 保存 JSON
path, size = saver.save_json({"key": "value"}, "config", file_suffix=".json")

# 从 URL 下载图片
path, size = saver.download_image("https://example.com/img.png", "example_img", file_suffix=".png")

# 批量下载
tasks = [
    ("https://example.com/a.jpg", "img_a", ".jpg"),
    ("https://example.com/b.jpg", "img_b", ".jpg"),
]
saver.download_urls(tasks, stage_mode="serial")

# 改用 Fetcher 作为下载器（支持重试与代理）
saver.set_fetcher(Fetcher().getContent)

# 下载 m3u8 视频
path, size = saver.download_m3u8("https://example.com/stream.m3u8", "video", file_suffix=".mp4")

# 使用附加路径
saver.set_add_path("images/2025")
path, size = saver.save_content(b"\x89PNG...", "photo", file_suffix=".png")
```

- 関連: 既定では `requests` をダウンローダーとして使用し、`set_fetcher` を通じて `inst_fetch.Fetcher` を接続できます。ffmpeg のエラー処理には `inst_error.FFmpegError` を使用し、一括ダウンロードの管理には `celestialflow.TaskChain` と `TaskStage` を使用し、画像変換には `celestialvault.tools.ImageProcessing` を使用します。
