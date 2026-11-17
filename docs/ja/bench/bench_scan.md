# bench/bench_scan.py

> 📅 最終更新日: 2026/11/17

## ベンチマークの目的

`celestialvault.tools.FileOperations.get_file_info` が固定ディレクトリ上で、スレッド並列度を変えたときにどれだけの走査時間を要するかを評価します。`max_workers = 1, 2, 4, 8, 16` の 5 段階で比較し、スレッドを増やすことが実際の効果をもたらすか、またその効果が逓減するかを判断します。

## 測定対象

| 対象 | 説明 |
|------|------|
| `celestialvault.tools.FileOperations.get_file_info` | 測定対象の関数。デフォルトは `include_hash=False` で、ファイルサイズと更新時刻のみを収集するため、ベンチマークが測るのはメタデータ収集の I/O と並列化のオーバーヘッドであり、ハッシュ計算は含みません。 |
| `celestialflow.TaskExecutor` | エグゼキュータ。コンストラクタ引数は `TaskExecutor(name, func, execution_mode=..., max_workers=...)`。 |
| `TaskProgress` | ソース中ではコメントとしてのみ登場し（`# scan_info_executor.add_observer(TaskProgress())`）、現在はインポートも登録もされておらず、その依存関係も存在しません。 |

## コアコード構造

```python
def scan(dir_path: Path, max_workers) -> dict:
    scan_info_executor = TaskExecutor(
        "Scanning files",
        get_file_info,
        "thread",
        max_workers=max_workers,
    )
    # scan_info_executor.add_observer(TaskProgress())

    file_path_list = [
        file_path for file_path in dir_path.glob("**/*") if file_path.is_file()
    ]
    start_time = time.perf_counter()
    scan_info_executor.start(file_path_list)
    end_time = time.perf_counter()
    print(f"Scanning completed in {end_time - start_time:.2f} seconds")
```

`main()` は 2 つのことだけを行います。パスを `Path(r"Q:\Project\CelestialFlow")` に設定し、5 段階の並列度を順に回して `scan` を呼び出します。

## 主要指標

| 指標 | 意味 | 収集方法 |
|------|------|----------|
| 走査の総所要時間 | タスクを投入してからすべてのファイルの処理が完了するまでの時間 | `time.perf_counter()` の前後の差 |
| 並列度 | `get_file_info` を同時に実行するスレッド数 | `max_workers` 引数 |
| 走査ファイル数 | 対象ディレクトリ下のすべての通常ファイル数 | `dir_path.glob("**/*")` + `is_file()` |

> `scan` の戻り値アノテーションは `-> dict` ですが、関数本体には `return` がないため、実際には `None` を返します。唯一の出力は所要時間の表示です。

## 現在の状態

> ⚠️ スクリプトは現在の `celestialflow.TaskExecutor` の API と一致しておらず、そのまま実行すると構築段階で失敗します：
>
> - `TaskExecutor.__init__` の `execution_mode` は**キーワード専用引数**になっているため、`TaskExecutor("Scanning files", get_file_info, "thread", ...)` は `TypeError: ... takes 3 positional arguments but 4 ... were given` を報告します。
> - `start()` の現在のシグネチャは `start(self) -> None` であり、タスクリストを受け取りません。エグゼキュータにデータを渡すには `run(task_source)` を使用すべきです。
> - さらに、`scan` が宣言する `-> dict` は実装と一致しません。
>
> ベンチマークを再び実行可能にするには、構築を `execution_mode="thread"` に変更し、`start(file_path_list)` を `run(file_path_list)` に変更する必要があります。

## 実行方法

1. `celestialflow` と `celestialvault` がインストールされている（またはプロジェクトルートを `PYTHONPATH` に追加している）ことを確認し、`from celestialvault.tools.FileOperations import get_file_info` をインポートできるようにします。
2. `main()` 内の `dir_path = Path(r"Q:\Project\CelestialFlow")` をローカルに実在するディレクトリに変更します。
3. プロジェクトルートで実行します：

```bash
python bench/bench_scan.py
```

### 出力例

```text
Scanning with max_workers=1...
Scanning completed in 12.34 seconds
Scanning with max_workers=2...
Scanning completed in 6.78 seconds
Scanning with max_workers=4...
Scanning completed in 4.56 seconds
Scanning with max_workers=8...
Scanning completed in 3.89 seconds
Scanning with max_workers=16...
Scanning completed in 3.92 seconds
```

## 結果の読み方

- **所要時間が 1 スレッドの数分の一になる**：ファイルメタデータの収集には明らかな待ち時間があり（小ファイルが多く、I/O 集約的）、スレッドの重なりが有効に働いています。
- **スレッドをさらに増やすと短縮効果が頭打ちになり、逆に所要時間が増えることもある**：スケジューリングのオーバーヘッド、GIL の競合、またはディスクのランダムアクセスがボトルネックになっています。
- **シングルスレッドの所要時間**：今後の最適化（一括 `os.scandir`、非同期 I/O など）のベースラインとして利用できます。

## 注意事項

1. ハードコードされたパス `Q:\Project\CelestialFlow` はほとんどのマシンに存在しないため、まず変更する必要があります。
2. `include_hash=False` の軽量な経路のみを測定しています。ハッシュを含む完全なファイル情報を評価するには、`get_file_info(path, include_hash=True)` に変更して別途比較する必要があります。
3. 結果はファイルシステムの種類（SSD/HDD/ネットワークドライブ）、ファイル数とサイズ、システムキャッシュや負荷の影響を受けるため、マシン間の比較には限界があります。
4. `scan` のたびに新しい `TaskExecutor` を生成します。これはこのエグゼキュータの `start()`/`run()` が使い捨てで、再利用できないという制約に適合しています。
