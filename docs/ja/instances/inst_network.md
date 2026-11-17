# src/celestialvault/instances/inst_network.py

> 📅 最終更新日: 2026/11/17

## ソースファイル - `src/celestialvault/instances/inst_network.py`

## モジュール説明

ニューラルネットワーク関連のクラスを提供し、3 層のフィードフォワードニューラルネットワーク、組み合わせ可能な層の抽象化、順次ネットワークコンテナ、損失関数を含みます。

## 依存関係

- `from __future__ import annotations`
- `random` - データのシャッフル
- `numpy` - 行列演算
- `numpy.random` - 重みの初期化
- `scipy.special` - sigmoid 関数（`expit`）
- `tqdm` - プログレスバー

## クラス

### `NeuralNetwork`

- 継承: なし
- 説明: 3 層のフィードフォワードニューラルネットワーク（入力層、隠れ層、出力層）で、sigmoid 活性化と誤差逆伝播を用いて訓練します。

- コンストラクタ: `__init__(self, inputnodes, hiddennodes, outputnodes, learningrate)`
  - 引数:
    - `inputnodes` (`int`): 入力層のノード数。
    - `hiddennodes` (`int`): 隠れ層のノード数。
    - `outputnodes` (`int`): 出力層のノード数。
    - `learningrate` (`float`): 学習率。
  - 属性:
    - `self.wih` (`ndarray`): 入力層から隠れ層への重み行列。形状は `(hiddennodes, inputnodes)`。
    - `self.who` (`ndarray`): 隠れ層から出力層への重み行列。形状は `(outputnodes, hiddennodes)`。
    - `self.activation_function`: sigmoid 活性化関数。

- メソッド:

  #### `train(self, input_list, targets_list)`
  - シグネチャ: `train(self, input_list, targets_list) -> tuple`
  - 説明: 誤差逆伝播アルゴリズムを用いてネットワークを 1 回訓練します。
  - 引数:
    - `input_list`: 入力データのリスト。
    - `targets_list`: 目標出力データのリスト。
  - 戻り値: `(最終出力, 出力層の誤差, 誤差更新行列)` のタプル。

  #### `query(self, input_list)`
  - シグネチャ: `query(self, input_list) -> int`
  - 説明: 訓練済みのネットワークで推論を行い、予測されたクラスインデックスを返します。
  - 引数:
    - `input_list`: 入力データのリスト。
  - 戻り値: 出力層で値が最大のインデックス（予測クラス）。

- 使用例:

```python
from celestialvault.instances.inst_network import NeuralNetwork
import numpy as np

nn = NeuralNetwork(784, 200, 10, 0.1)

# 训练
inputs = np.random.rand(784)
targets = np.zeros(10)
targets[3] = 1.0
nn.train(inputs, targets)

# 推理
prediction = nn.query(inputs)
print(f"预测类别: {prediction}")
```

- 関連: 独立して使用され、モジュールをまたぐ依存はありません。

---

### `Layer`

- 継承: なし
- 説明: ニューラルネットワーク層の抽象基底クラスで、順伝播と逆伝播のインターフェースを定義します。

- コンストラクタ: `__init__(self)`
  - 属性:
    - `params` (`list`): 層のパラメータリスト。
    - `previous` (`Layer | None`): 前の層への参照。
    - `next` (`Layer | None`): 次の層への参照。
    - `input_data`, `output_data`: 順伝播のデータキャッシュ。
    - `input_delta`, `output_delta`: 逆伝播の勾配キャッシュ。

- メソッド:

  #### `connect(self, next_layer)`
  - シグネチャ: `connect(self, next_layer: Layer) -> None`
  - 説明: 現在の層と次の層を接続し、双方向の参照を確立します。

  #### `forward(self)`
  - 説明: 順伝播（サブクラスで実装）。

  #### `get_forward_input(self)`
  - 説明: 順伝播の入力データを取得します。前の層の出力を優先し、なければ自身の入力データを使用します。
  - 戻り値: 順伝播の入力データ。

  #### `backward(self)`
  - 説明: 逆伝播（サブクラスで実装）。

  #### `get_backward_input(self)`
  - 説明: 逆伝播の勾配入力を取得します。後の層の出力勾配を優先し、なければ自身の入力勾配を使用します。
  - 戻り値: 逆伝播の勾配入力。

  #### `clear_deltas(self)`
  - 説明: 累積した勾配をクリアします（サブクラスで上書き可能）。

  #### `update_params(self, learning_rate)`
  - 説明: パラメータを更新します（サブクラスで上書き可能）。

  #### `describe(self)`
  - 説明: 層の説明情報を出力します（サブクラスで実装）。

- 関連: `ActivationLayer`、`DenseLayer` に継承され、`SequentialNetwork` から使用されます。

---

### `ActivationLayer`

- 継承: `Layer`
- 説明: sigmoid 関数を用いる活性化層。入力次元と出力次元は等しくなります。

- コンストラクタ: `__init__(self, input_dim)`
  - 引数:
    - `input_dim` (`int`): 入力次元（出力次元は入力と同じ）。

- メソッド: `forward()`, `backward()`, `describe()`

---

### `DenseLayer`

- 継承: `Layer`
- 説明: 全結合層で、重み行列とバイアスベクトルを含みます。

- コンストラクタ: `__init__(self, input_dim, output_dim)`
  - 引数:
    - `input_dim` (`int`): 入力次元。
    - `output_dim` (`int`): 出力次元。
  - 属性:
    - `self.weight` (`ndarray`): 重み行列。形状は `(output_dim, input_dim)`。
    - `self.bias` (`ndarray`): バイアスベクトル。形状は `(output_dim, 1)`。

- メソッド: `forward()`, `backward()`, `update_params(learning_rate)`, `clear_deltas()`, `describe()`

---

### `SequentialNetwork`

- 継承: なし
- 説明: 順次ニューラルネットワークのコンテナで、追加した順に各層を接続し、ミニバッチ訓練をサポートします。

- コンストラクタ: `__init__(self, loss=None)`
  - 引数:
    - `loss`: 損失関数オブジェクト。`None` のときのみ `MSE()` が代入されます。カスタム損失を渡しても現在の実装では `self.loss` に保存されないため、以降の訓練で `loss` 属性が存在せずエラーになります。
  - 構築時にコンソールへ `Initialize Network...` と出力します。

- メソッド:

  #### `add(self, layer)`
  - シグネチャ: `add(self, layer) -> None`
  - 説明: ネットワークに層を 1 つ追加し、自動的に前の層と接続します。

  #### `train(self, train_data, epochs, mini_batch_size, learning_rate, test_data=None)`
  - シグネチャ: `train(self, train_data, epochs, mini_batch_size, learning_rate, test_data=None) -> None`
  - 説明: ミニバッチ確率的勾配降下法を用いてネットワークを訓練します。各エポックでまず訓練データをシャッフルし、`mini_batch_size` で分割して `train_batch` を順に呼び出します。
  - 引数:
    - `train_data`: 訓練データのリスト。各要素は `(入力, 目標)` のタプル。
    - `epochs` (`int`): 訓練エポック数。
    - `mini_batch_size` (`int`): 各ミニバッチのサイズ。
    - `learning_rate` (`float`): 学習率。
    - `test_data`: テストデータのリスト。既定値は `None` ですが、メソッド末尾で無条件に `self.evaluate(test_data)` を呼び出して `正解数 / 総数` を出力するため、実際に使用する際は有効なテストデータを渡す必要があります。そうでないと `None` の走査でエラーになります。
  - 注意: エポックごとの評価のコードはコメントアウトされており、評価はすべての `epochs` が終了した後に 1 回だけ実行されます。

  #### `train_batch(self, mini_batch, learning_rate)`
  - シグネチャ: `train_batch(self, mini_batch, learning_rate) -> None`
  - 説明: 単一のミニバッチに対して順伝播・逆伝播（`forward_backward`）とパラメータ更新（`update`）を実行します。

  #### `update(self, mini_batch, learning_rate)`
  - 説明: ミニバッチのサイズに応じて学習率を正規化し、すべての層のパラメータを更新して勾配をクリアします。

  #### `forward_backward(self, mini_batch)`
  - 説明: ミニバッチ内の各サンプルに対して順伝播と逆伝播を実行し、勾配を累積します。

  #### `single_forward(self, x)`
  - シグネチャ: `single_forward(self, x) -> numpy.ndarray`
  - 説明: 単一の入力に対して順伝播を実行し、最終出力を返します。

  #### `evaluate(self, test_data)`
  - シグネチャ: `evaluate(self, test_data) -> int`
  - 説明: テストデータ上でネットワークを評価し、正しく予測されたサンプル数を返します。

- 使用例:

```python
from celestialvault.instances.inst_network import SequentialNetwork, DenseLayer, ActivationLayer

net = SequentialNetwork()
net.add(DenseLayer(784, 128))
net.add(ActivationLayer(128))
net.add(DenseLayer(128, 10))
net.add(ActivationLayer(10))

# 训练（train_data 为 [(input_array, target_array), ...] 列表）
net.train(train_data, epochs=5, mini_batch_size=32, learning_rate=0.1, test_data=test_data)
```

- 関連: `DenseLayer`、`ActivationLayer`、`MSE` 損失関数を使用します。

---

### `MSE`

- 継承: なし
- 説明: 平均二乗誤差（Mean Squared Error）損失関数。

- メソッド:

  #### `loss(self, predicted, actual)`
  - シグネチャ: `loss(self, predicted, actual) -> float`
  - 説明: 予測値と実際値の間の平均二乗誤差を計算します。

  #### `loss_derivative(self, predicted, actual)`
  - シグネチャ: `loss_derivative(self, predicted, actual) -> numpy.ndarray`
  - 説明: 平均二乗誤差の予測値に対する導関数を計算します: `2 * (predicted - actual) / actual.size`。

- 関連: `SequentialNetwork` で既定として使用されます。

## トップレベル関数

### `sigmoid_double(x)`
- シグネチャ: `sigmoid_double(x) -> float`
- 説明: スカラー x の sigmoid 値、すなわち `1 / (1 + exp(-x))` を計算します。
- 引数: `x` - 入力スカラー。

### `sigmoid(x)`
- シグネチャ: `sigmoid(x) -> numpy.ndarray`
- 説明: 配列 x の各要素に対して sigmoid 活性化値を計算します（`np.vectorize` を使用）。
- 引数: `x` - 入力配列。

### `sigmoid_prime_double(x)`
- シグネチャ: `sigmoid_prime_double(x) -> float`
- 説明: スカラー x の sigmoid 導関数、すなわち `sigmoid(x) * (1 - sigmoid(x))` を計算します。
- 引数: `x` - 入力スカラー。

### `sigmoid_prime(z)`
- シグネチャ: `sigmoid_prime(z) -> numpy.ndarray`
- 説明: 配列 z の各要素に対して sigmoid 導関数を計算します（`np.vectorize` を使用）。
- 引数: `z` - 入力配列。
