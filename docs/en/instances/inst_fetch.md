# src/celestialvault/instances/inst_fetch.py

> 📅 Last Updated: 2026/11/17

## Source File - `src/celestialvault/instances/inst_fetch.py`

## Module Description

Provides the HTTP request wrapper class `Fetcher`, which supports automatic retries, Clash proxy switching, and text/binary content retrieval. Built on `httpx`.

## Imports

- `html.unescape` - HTML entity decoding
- `typing.Any` - type annotations
- `urllib.parse.unquote` - URL decoding
- `time` - sleeping/delays
- `random` - random proxy selection
- `requests` - Clash API calls
- `httpx` - HTTP client
- `httpx` exception classes: `ConnectError`, `ConnectTimeout`, `PoolTimeout`, `ProtocolError`, `ReadError`, `ReadTimeout`, `ProxyError`, `RequestError`

## Classes

### `Fetcher`

- Inherits: None
- Description: HTTP request wrapper supporting automatic retries, proxy switching, and text/binary content retrieval.

- Constructor: `__init__(self, headers=None, sleep_time=0, wait_time=5, max_repeat=3, text_encoding='utf-8', verify=True, clash_api='http://127.0.0.1:9097', clash_proxy_port=7899, use_proxy=False)`
  - Parameters:
    - `headers` (`dict | None`): Custom request headers.
    - `sleep_time` (`int`): Sleep time between each request (seconds), defaults to `0`. The current implementation only stores it as `self._sleep_time`; it is not yet used in any request path.
    - `wait_time` (`int`): Request timeout (seconds), defaults to `5`.
    - `max_repeat` (`int`): Maximum number of retries, defaults to `3`.
    - `text_encoding` (`str`): Encoding for text responses, defaults to `'utf-8'`.
    - `verify` (`bool`): Whether to verify SSL certificates, defaults to `True`.
    - `clash_api` (`str`): Clash API address, defaults to `'http://127.0.0.1:9097'`.
    - `clash_proxy_port` (`int`): Clash proxy port, defaults to `7899`.
    - `use_proxy` (`bool`): Whether to use a proxy, defaults to `False`.

- Methods:

  #### `_load_proxy_list(self)`
  - Signature: `_load_proxy_list(self) -> list[str]`
  - Description: Loads the proxy list from the Clash API, sorts them by latency, and takes the 40 fastest nodes.
  - Returns: A list of the names of the 40 proxy nodes with the lowest latency.

  #### `_switch_proxy(self, tried_proxies=None)`
  - Signature: `_switch_proxy(self, tried_proxies=None) -> None`
  - Description: Randomly switches to a proxy node that has not been tried yet and reinitializes the HTTP client.
  - Parameters:
    - `tried_proxies` (`set | None`): Set of proxy names that have already been tried.

  #### `init_client(self)`
  - Signature: `init_client(self) -> None`
  - Description: Initializes the httpx client (lazy loading); skipped if one already exists.

  #### `obtainText(self, func, *args, **kwargs)`
  - Signature: `obtainText(self, func: object, *args, **kwargs) -> tuple[int, str]`
  - Description: Executes the request function and returns the decoded text content.
  - Parameters:
    - `func`: The httpx request function to execute (e.g. `cl.get` or `cl.post`).
  - Returns: A `(status code, decoded text content)` tuple.

  #### `obtainContent(self, func, *args, **kwargs)`
  - Signature: `obtainContent(self, func: object, *args, **kwargs) -> tuple[int, bytes]`
  - Description: Executes the request function and returns the raw binary content.
  - Parameters:
    - `func`: The httpx request function to execute.
  - Returns: A `(status code, raw binary content)` tuple.

  #### `getText(self, url, *args, **kwargs)`
  - Signature: `getText(self, url: str, *args, **kwargs) -> str`
  - Description: Sends a GET request and returns the decoded text content.
  - Parameters:
    - `url` (`str`): The URL to request.
  - Returns: The decoded text content.

  #### `getContent(self, url, *args, **kwargs)`
  - Signature: `getContent(self, url: str, *args, **kwargs) -> bytes`
  - Description: Sends a GET request and returns the raw binary content.
  - Parameters:
    - `url` (`str`): The URL to request.
  - Returns: The raw binary content.

  #### `postText(self, url, data=None, json=None, *args, **kwargs)`
  - Signature: `postText(self, url: str, data: Any = None, json: Any = None, *args, **kwargs) -> str`
  - Description: Sends a POST request and returns the decoded text content.
  - Parameters:
    - `url` (`str`): The URL to request.
    - `data` (`Any`): Form data.
    - `json` (`Any`): JSON data.
  - Returns: The decoded text content.

  #### `postContent(self, url, data=None, json=None, *args, **kwargs)`
  - Signature: `postContent(self, url: str, data: Any = None, json: Any = None, *args, **kwargs) -> bytes`
  - Description: Sends a POST request and returns the raw binary content.
  - Parameters:
    - `url` (`str`): The URL to request.
    - `data` (`Any`): Form data.
    - `json` (`Any`): JSON data.
  - Returns: The raw binary content.

  #### `_auto_request(self, method, request_mode, *method_args, **method_kwargs)`
  - Signature: `_auto_request(self, method, request_mode, *method_args, **method_kwargs) -> tuple[int, Any]`
  - Description: The core automatic request method: supports direct or proxy mode, and on failure automatically retries and switches proxies. In direct mode it requests directly; in proxy mode, when a 403/429/503/502/302 status code or a network exception occurs, it automatically switches proxies and retries.
  - Parameters:
    - `method`: The method used to obtain the response content (`obtainText` or `obtainContent`).
    - `request_mode` (`str`): Request method, `'GET'` or `'POST'`.
  - Returns: A `(status code, response content)` tuple.
  - Raises: `RuntimeError` - raised when all retries fail.

- Usage Example:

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

- Related: Used by `inst_save.Saver.download_text`, `download_content`, `download_image`, and other methods through `Saver.set_fetcher` (`Saver`'s default downloader is `requests.get(url).content`).

## Notes

- **Return annotation does not match the actual behavior**: The return annotation of `obtainText` is written as `tuple[int, Any, str]`, but the function actually returns a two-element `(status_code, text)` tuple; `obtainContent` likewise returns a two-element tuple. This document describes the actual behavior.
- **Retry granularity in proxy mode**: `_max_repeat` limits the total number of both status-code retries and exception retries; each proxy switch rebuilds the `httpx.Client`.
- **No retries in direct mode**: With `use_proxy=False`, the request is made once and returned directly; any exception is propagated upward.
- **No status-code validation in direct mode**: Even if a 4xx/5xx is returned, the content is returned as-is and the caller must judge it.
- **The proxy list depends on Clash**: `_load_proxy_list` reads the GLOBAL group's nodes via `GET {clash_api}/proxies` and takes the first 40 nodes by `generate_204` latency.
- **`show_info`**: Console output switch, defaults to `False`.
