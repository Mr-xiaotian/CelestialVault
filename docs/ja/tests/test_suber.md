# tests/test_suber.py

> 📅 最終更新日: 2026/11/17

## 役割

`celestialvault.instances.inst_sub.Suber` のテキストクリーニング機能を検証します。Markdown の痕跡、HTML タグ、リスト記号、特殊な空白文字などのノイズを除去し、段落を正規化します。

## 対象モジュール

| モジュール | ファイル | 説明 |
|------|------|------|
| `Suber` | `src/celestialvault/instances/inst_sub.py` | `sub_text_list` 内の正規表現規則に基づく一括置換を行い、`clear_text` がすべての規則を順に実行して `strip()` する |

## テストの要点

### `test_suber`

- 2 つのテストテキストを構築します：
  - `test_text_0`：Markdown 見出し、中国語の章名、順序付き／順序なしリスト、`◆◆` の強調記号、インデントされたコードブロック、行末コメントを含む。
  - `test_text_1`：「作者／字数」のメタ情報、HTML の `<p>`/`<code>` タグ、`【摘要】`、不要な改行、および `\t\r\f\v\x1e` などの空白／制御文字を含む。
- `Suber()` インスタンスを生成し、2 つのテキストに対してそれぞれ `clear_text` を呼び出します。
- `test_text_0` のクリーニング結果のみを表示します。`test_text_1` の結果と文字リストの出力はコメントアウトされています。
- アサートはなく、以下を目視で確認する必要があります：余分な空白と特殊制御文字が削除されているか、段落が正しく統合または保持されているか、HTML タグと Markdown 記号が規則どおりに処理されているか。

## 実行方法

```bash
uv run pytest tests/test_suber.py -s
```

> ファイル末尾に `if __name__ == "__main__": test_suber()` があるため、プロジェクトルートで `uv run python tests/test_suber.py` を使って直接実行することもできます。
