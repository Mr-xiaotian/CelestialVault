# src/celestialvault/instances/inst_fetch.py

> 📅 最終更新日: 2026/11/17

## ソースファイル - `src/celestialvault/instances/inst_fetch.py`

## モジュール説明

HTTP リクエストのラッパークラス `Fetcher` を提供し、自動リトライ、Clash プロキシの切り替え、テキスト/バイナリ内容の取得をサポートします。`httpx` を基盤としています。

## 依存関係

- `html.unescape` - HTML エンティティのデコード
- `typing.Any` - 型アノテーション
- `urllib.parse.unquote` - URL デコード
- `time` - スリープ/遅延
- `random` - ランダムなプロキシ選択
- `requests` - Clash API の呼び出し
- `httpx` - HTTP クライアント
- `httpx` の例外クラス: `ConnectError`, `ConnectTimeout`, `PoolTimeout`, `ProtocolError`, `ReadError`, `ReadTimeout`, `ProxyError`, `RequestError`

## クラス

### `Fetcher`

- 継承: なし
- 説明: HTTP リクエストのラッパーで、自動リトライ、プロキシ切り替え、テキスト/バイナリ内容の取得をサポートします。

- コンストラクタ: `__init__(self, headers=None, sleep_time=0, wait_time=5, max_repeat=3, text_encoding='utf-8', verify=True, clash_api='http://127.0.0.1:9097', clash_proxy_port=7899, use_proxy=False)`
  - 引数:
    - `headers` (`dict | None`): カスタムリクエストヘッダー。
    - `sleep_time` (`int`): 各リクエスト間のスリープ時間（秒）。既定値は `0`。現在の実装では `self._sleep_time` に保存されるだけで、まだどのリクエスト経路でも使用されていません。
    - `wait_time` (`int`): リクエストのタイムアウト時間（秒）。既定値は `5`。
    - `max_repeat` (`int`): 最大リトライ回数。既定値は `3`。
    - `text_encoding` (`str`): テキスト応答のエンコーディング。既定値は `'utf-8'`。
    - `verify` (`bool`): SSL 証明書を検証するかどうか。既定値は `True`。
    - `clash_api` (`str`): Clash API のアドレス。既定値は `'http://127.0.0.1:9097'`。
    - `clash_proxy_port` (`int`): Clash プロキシポート。既定値は `7899`。
    - `use_proxy` (`bool`): プロキシを使用するかどうか。既定値は `False`。

- メソッド:

  #### `_load_proxy_list(self)`
  - シグネチャ: `_load_proxy_list(self) -> list[str]`
  - 説明: Clash API からプロキシ一覧を読み込み、遅延で並べ替えて最速の上位 40 ノードを取得します。
  - 戻り値: 遅延が最も低い 40 個のプロキシノード名のリスト。

  #### `_switch_proxy(self, tried_proxies=None)`
  - シグネチャ: `_switch_proxy(self, tried_proxies=None) -> None`
  - 説明: まだ試していないプロキシノードへランダムに切り替え、HTTP クライアントを再初期化します。
  - 引数:
    - `tried_proxies` (`set | None`): 既に試したプロキシ名の集合。

  #### `init_client(self)`
  - シグネチャ: `init_client(self) -> None`
  - 説明: httpx クライアントを初期化します（遅延ロード）。既に存在する場合はスキップします。

  #### `obtainText(self, func, *args, **kwargs)`
  - シグネチャ: `obtainText(self, func: object, *args, **kwargs) -> tuple[int, str]`
  - 説明: リクエスト関数を実行し、デコード済みのテキスト内容を返します。
  - 引数:
    - `func`: 実行する httpx リクエスト関数（`cl.get` や `cl.post` など）。
  - 戻り値: `(ステータスコード, デコード済みテキスト内容)` のタプル。

  #### `obtainContent(self, func, *args, **kwargs)`
  - シグネチャ: `obtainContent(self, func: object, *args, **kwargs) -> tuple[int, bytes]`
  - 説明: リクエスト関数を実行し、元のバイナリ内容を返します。
  - 引数:
    - `func`: 実行する httpx リクエスト関数。
  - 戻り値: `(ステータスコード, 元のバイナリ内容)` のタプル。

  #### `getText(self, url, *args, **kwargs)`
  - シグネチャ: `getText(self, url: str, *args, **kwargs) -> str`
  - 説明: GET リクエストを送信し、デコード済みのテキスト内容を返します。
  - 引数:
    - `url` (`str`): リクエスト先の URL アドレス。
  - 戻り値: デコード済みのテキスト内容。

  #### `getContent(self, url, *args, **kwargs)`
  - シグネチャ: `getContent(self, url: str, *args, **kwargs) -> bytes`
  - 説明: GET リクエストを送信し、元のバイナリ内容を返します。
  - 引数:
    - `url` (`str`): リクエスト先の URL アドレス。
  - 戻り値: 元のバイナリ内容。

  #### `postText(self, url, data=None, json=None, *args, **kwargs)`
  - シグネチャ: `postText(self, url: str, data: Any = None, json: Any = None, *args, **kwargs) -> str`
  - 説明: POST リクエストを送信し、デコード済みのテキスト内容を返します。
  - 引数:
    - `url` (`str`): リクエスト先の URL アドレス。
    - `data` (`Any`): フォームデータ。
    - `json` (`Any`): JSON データ。
  - 戻り値: デコード済みのテキスト内容。

  #### `postContent(self, url, data=None, json=None, *args, **kwargs)`
  - シグネチャ: `postContent(self, url: str, data: Any = None, json: Any = None, *args, **kwargs) -> bytes`
  - 説明: POST リクエストを送信し、元のバイナリ内容を返します。
  - 引数:
    - `url` (`str`): リクエスト先の URL アドレス。
    - `data` (`Any`): フォームデータ。
    - `json` (`Any`): JSON データ。
  - 戻り値: 元のバイナリ内容。

  #### `_auto_request(self, method, request_mode, *method_args, **method_kwargs)`
  - シグネチャ: `_auto_request(self, method, request_mode, *method_args, **method_kwargs) -> tuple[int, Any]`
  - 説明: 自動リクエストの中核メソッド。直接接続モードまたはプロキシモードをサポートし、失敗時には自動リトライとプロキシ切り替えを行います。直接接続モードではそのままリクエストし、プロキシモードでは 403/429/503/502/302 のステータスコードやネットワーク異常に遭遇したときに自動でプロキシを切り替えてリトライします。
  - 引数:
    - `method`: 応答内容を取得するメソッド（`obtainText` または `obtainContent`）。
    - `request_mode` (`str`): リクエスト方式。`'GET'` または `'POST'`。
  - 戻り値: `(ステータスコード, 応答内容)` のタプル。
  - 例外: `RuntimeError` - すべてのリトライが失敗したときに送出されます。

- 使用例:

```python
from celestialvault.instances.inst_fetch import Fetcher

# 直连模式
fetcher = Fetcher(wait_time=10, max_repeat=5)
text = fetcher.getText("https://example.com/api/data")
print(text)

# 代理模式
proxy_fetcher = Fetcher(use_proxy=True, clash_proxy_port=7899)
content = proxy_fetcher.getContent("https://example.com/image.png")

# POST 请求
response_text = fetcher.postText("https://example.com/api", json={"key": "value"})
```

- 関連: `inst_save.Saver.download_text`、`download_content`、`download_image` などのメソッドが `Saver.set_fetcher` を通じて接続して使用します（`Saver` の既定ダウンローダーは `requests.get(url).content`）。

## 注意事項

- **戻り値の注釈と実際の動作が不一致**: `obtainText` の戻り値注釈は `tuple[int, Any, str]` と書かれていますが、関数は実際には `(status_code, text)` の 2 要素タプルを返します。`obtainContent` も同様に 2 要素タプルを返します。ドキュメントは実際の動作に基づいて記述しています。
- **プロキシモードのリトライ粒度**: `_max_repeat` はステータスコードによるリトライと例外によるリトライの合計回数を制限します。プロキシを切り替えるたびに `httpx.Client` が再構築されます。
- **直接接続モードはリトライしない**: `use_proxy=False` のときは 1 回リクエストしてそのまま返し、どのような例外も上位へ送出されます。
- **直接接続モードはステータスコードを検証しない**: 4xx/5xx が返されても内容をそのまま返し、呼び出し側が自ら判断します。
- **プロキシ一覧は Clash に依存**: `_load_proxy_list` は `GET {clash_api}/proxies` を通じて GLOBAL グループのノードを読み込み、`generate_204` の遅延に基づいて上位 40 ノードを取得します。
- **`show_info`**: コンソール出力のスイッチ。既定値は `False`。
