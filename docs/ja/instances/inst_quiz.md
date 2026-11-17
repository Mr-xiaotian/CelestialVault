# src/celestialvault/instances/inst_quiz.py

> 📅 最終更新日: 2026/11/17

## ソースファイル - `src/celestialvault/instances/inst_quiz.py`

## モジュール説明

Jupyter の ipywidgets に基づく対話型クイズフレームワークを提供し、汎用クイズ基底クラス `QuizBase`、掛け算の暗算クイズ `MultiplicationQuiz`、単語ディクテーションクイズ `DictationQuiz` を含みます。

## 依存関係

- `random` - 乱数生成
- `re` - 正規表現（パターン文字列の解析）
- `ipywidgets` - Jupyter の対話コンポーネント
- `IPython.display.clear_output`, `IPython.display.display` - Jupyter の表示制御
- `celestialvault.instances.inst_symmetric.SymmetricMap` - 双方向マップ（単語クイズで使用）

## クラス

### `QuizBase`

- 継承: なし
- 説明: 汎用クイズ UI フレームワークで、問題の表示、回答のチェック、採点、履歴、終了時の集計機能を提供します。サブクラスは `question_text()` と `generate_problem()` メソッドを実装する必要があります。

- コンストラクタ: `__init__(self, title='测验', input_type='text')`
  - 引数:
    - `title` (`str`): クイズのタイトル。既定値は中国語で「クイズ」を意味する文字列。
    - `input_type` (`str`): 入力タイプ。`'text'` は `widgets.Text`、`'int'` は `widgets.IntText` を使用し、既定値は `'text'`。
  - 属性:
    - `self.score` (`int`): 現在の得点。
    - `self.total_questions` (`int`): 回答済みの問題数。
    - `self.history` (`list[tuple[str, int, bool]]`): 回答履歴 `(問題文, 正解, 正誤)`。
  - 構築時に自動的に `generate_problem()` を呼び出して最初の問題を生成し、UI コンポーネントを作成して表示します。

- メソッド:

  #### `question_text(self)`
  - シグネチャ: `question_text(self) -> str`
  - 説明: 現在の問題の表示テキストを返します（サブクラスで必ず実装）。

  #### `generate_problem(self)`
  - シグネチャ: `generate_problem(self) -> None`
  - 説明: 新しい問題を 1 問生成し、`self.correct_answer` を設定します（サブクラスで必ず実装）。

  #### `_check_answer(self, _)`
  - 説明: ユーザーの回答が正しいかを確認し、得点と履歴を更新して結果を表示します。

  #### `_next_question(self, _)`
  - 説明: 次の問題を生成し、入力欄をリセットします。

  #### `_exit_quiz(self, _)`
  - 説明: 練習を終了し、集計統計と回答履歴の HTML テーブルを表示して、すべてのコントロールを無効化します。

  #### `_summary(self)`
  - シグネチャ: `_summary(self) -> dict`
  - 説明: `score`、`total`、`accuracy`、`history` を含む集計辞書を返します。

- 関連: `MultiplicationQuiz` と `DictationQuiz` に継承されます。

---

### `MultiplicationQuiz`

- 継承: `QuizBase`
- 説明: 掛け算の暗算クイズで、複数の出題モードをサポートします。

- コンストラクタ: `__init__(self, digit_num: int, modes: list[str] = None)`
  - 引数:
    - `digit_num` (`int`): 掛け算の数字の桁数（1 以上）。
    - `modes` (`list[str] | None`): 出題モードのリスト。既定値は `['random']`。
  - サポートするモード:
    - `'square'` - 二乗
    - `'square_with_5'` - 1 の位が 5 の数の二乗
    - `'varied_digit_sum_10'` - 1 の位の和が 10
    - `'fixed_digit_sum_10'` - 十の位の和が 10、1 の位が同じ
    - `'repeated_number_9'` - 同じ数字の繰り返しに 9 を掛ける
    - `'random'` - ランダム
    - `'multiply<N>'` - 指定した数を掛ける（`'multiply11'` など）
    - `'nearby<N>'` - 指定した数に近い数（`'nearby100'` など）
    - `'square_difference<N>'` - 平方差の暗算（`'square_difference5'` など）
    - `'range_<start>_<end>'` - 指定範囲（`'range_10_99'` など）

- メソッド:

  #### `generate_problem(self)`
  - 説明: modes リストに基づいて出題方式を選択し、ランダムに 1 つのモードを選んで問題を生成し、`self.num1`、`self.num2`、`self.correct_answer` を設定します。

  #### `question_text(self)`
  - 戻り値: `"12 × 34 = ?"` のような問題文（乗算記号は `×` で、両側に半角スペースを 1 つずつ入れる）。

  #### `generate_nearby(self, near_num)`
  - シグネチャ: `generate_nearby(self, near_num) -> tuple[int, int]`
  - 説明: 指定した数に近い掛け算の問題を生成します。オフセットは -9 から 9 の間（0 を除く）。
  - 引数: `near_num` (`int`): 基準となる数。
  - 戻り値: `(num1, num2)` 掛け算の問題の 2 つの数。

  #### `generate_multiply_num(self, multiplicand)`
  - シグネチャ: `generate_multiply_num(self, multiplicand) -> tuple[int, int]`
  - 説明: 乗数が指定した数である掛け算の問題を生成します。
  - 引数: `multiplicand` (`int`): 指定する乗数。
  - 戻り値: `(num, multiplicand)` のタプル。

  #### `generate_square(self)`
  - シグネチャ: `generate_square(self) -> tuple[int, int]`
  - 説明: ある数の二乗の問題を生成します。
  - 戻り値: `(num, num)` 同じ数で構成されるタプル。

  #### `generate_square_with_5(self)`
  - シグネチャ: `generate_square_with_5(self) -> tuple[int, int]`
  - 説明: 1 の位が 5 の数の二乗の問題を生成します。
  - 戻り値: `(num, num)` 1 の位が 5 の同じ数。

  #### `generate_varied_digit_sum_10(self)`
  - シグネチャ: `generate_varied_digit_sum_10(self) -> tuple[int, int]`
  - 説明: 1 の位の和が 10 で、十の位が同じ 2 つの数の積の問題を生成します。
  - 戻り値: `(num1, num2)` のタプル。

  #### `generate_fixed_digit_sum_10(self)`
  - シグネチャ: `generate_fixed_digit_sum_10(self) -> tuple[int, int]`
  - 説明: 十の位の和が 10 で、1 の位が同じ 2 つの数の積の問題を生成します。
  - 戻り値: `(num1, num2)` のタプル。

  #### `generate_square_difference(self, end_num)`
  - シグネチャ: `generate_square_difference(self, end_num) -> tuple[int, int]`
  - 説明: `(a+b)(a-b)` の形の暗算掛け算の問題を生成します。
  - 引数: `end_num` (`int`): 基準となる数の 1 の位の部分。
  - 戻り値: `(a+b, a-b)` のタプル。

  #### `generate_repeated_number_times_9(self)`
  - シグネチャ: `generate_repeated_number_times_9(self) -> tuple[int, int]`
  - 説明: 同じ数字の繰り返しに 9 を掛ける掛け算の問題を生成します。
  - 戻り値: `(num1, num2)` のタプル。

  #### `generate_random_problem(self)`
  - シグネチャ: `generate_random_problem(self) -> tuple[int, int]`
  - 説明: ランダムな掛け算の問題を生成します。
  - 戻り値: `(num1, num2)` のタプル。

  #### `generate_range_problem(self, start, end)`
  - シグネチャ: `generate_range_problem(self, start: int, end: int) -> tuple[int, int]`
  - 説明: 指定範囲内のランダムな掛け算の問題を生成します。start/end の順序は自動的に補正されます。
  - 引数:
    - `start` (`int`): 範囲の開始値。
    - `end` (`int`): 範囲の終了値。
  - 戻り値: `(num1, num2)` のタプル。

- 使用例:

```python
from celestialvault.instances.inst_quiz import MultiplicationQuiz

# 两位数乘法速算（包含平方和随机模式）
quiz = MultiplicationQuiz(digit_num=2, modes=["square", "random", "nearby100"])

# 指定范围练习
quiz = MultiplicationQuiz(digit_num=2, modes=["range_10_99"])

# 乘以11的速算
quiz = MultiplicationQuiz(digit_num=3, modes=["multiply11"])
```

- 関連: `QuizBase` を継承します。

---

### `DictationQuiz`

- 継承: `QuizBase`
- 説明: 単語ディクテーションクイズで、`SymmetricMap` の双方向マップに基づいて出題します。

- コンストラクタ: `__init__(self, word_map: SymmetricMap, random_mode: str = 'any')`
  - 引数:
    - `word_map` (`SymmetricMap`): 単語のマッピングテーブル。
    - `random_mode` (`str`): ランダム出題モード。`'forward'`（順方向）、`'backward'`（逆方向）、`'any'`（ランダムな方向）から選択でき、既定値は `'any'`。

- メソッド:

  #### `generate_problem(self)`
  - 説明: `word_map` から `random_pair(self.random_mode)` を通じてランダムにペアを 1 組選び、`self.problem` と `self.correct_answer` を設定します。

  #### `question_text(self)`
  - 戻り値: `"apple -> ?"` のような問題文。

- 使用例:

```python
from celestialvault.instances.inst_symmetric import SymmetricMap
from celestialvault.instances.inst_quiz import DictationQuiz

word_map = SymmetricMap.from_dict({"apple": "苹果", "banana": "香蕉", "cat": "猫"})
quiz = DictationQuiz(word_map, random_mode="any")
```

- 関連: `inst_symmetric.SymmetricMap` を単語のマッピングテーブルとして使用し、`QuizBase` を継承します。
