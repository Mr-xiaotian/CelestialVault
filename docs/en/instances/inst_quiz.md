# src/celestialvault/instances/inst_quiz.py

> 📅 Last Updated: 2026/11/17

## Source File - `src/celestialvault/instances/inst_quiz.py`

## Module Description

Provides an interactive quiz framework based on Jupyter ipywidgets, including the general quiz base class `QuizBase`, the multiplication speed-calculation quiz `MultiplicationQuiz`, and the word dictation quiz `DictationQuiz`.

## Imports

- `random` - random number generation
- `re` - regular expressions (parsing mode strings)
- `ipywidgets` - Jupyter interactive widgets
- `IPython.display.clear_output`, `IPython.display.display` - Jupyter display control
- `celestialvault.instances.inst_symmetric.SymmetricMap` - bidirectional mapping (used for the word quiz)

## Classes

### `QuizBase`

- Inherits: None
- Description: General quiz UI framework, providing question display, answer checking, scoring, history, and end-of-session summary. Subclasses must implement the `question_text()` and `generate_problem()` methods.

- Constructor: `__init__(self, title='Quiz', input_type='text')`
  - Parameters:
    - `title` (`str`): Quiz title; the default value is the Chinese word for "quiz" (`'Quiz'` here is its translated form).
    - `input_type` (`str`): Input type; `'text'` uses `widgets.Text` and `'int'` uses `widgets.IntText`, defaults to `'text'`.
  - Attributes:
    - `self.score` (`int`): Current score.
    - `self.total_questions` (`int`): Number of questions answered.
    - `self.history` (`list[tuple[str, int, bool]]`): Answer history `(question text, correct answer, whether correct)`.
  - Automatically calls `generate_problem()` during construction to generate the first question, and creates and displays the UI widgets.

- Methods:

  #### `question_text(self)`
  - Signature: `question_text(self) -> str`
  - Description: Returns the display text of the current question (must be implemented by subclasses).

  #### `generate_problem(self)`
  - Signature: `generate_problem(self) -> None`
  - Description: Generates a new question and sets `self.correct_answer` (must be implemented by subclasses).

  #### `_check_answer(self, _)`
  - Description: Checks whether the user's answer is correct, updates the score and history, and displays the result.

  #### `_next_question(self, _)`
  - Description: Generates the next question and resets the input box.

  #### `_exit_quiz(self, _)`
  - Description: Ends the practice, displays the summary statistics and an HTML table of the answer history, and disables all controls.

  #### `_summary(self)`
  - Signature: `_summary(self) -> dict`
  - Description: Returns a summary dictionary containing `score`, `total`, `accuracy`, and `history`.

- Related: Inherited by `MultiplicationQuiz` and `DictationQuiz`.

---

### `MultiplicationQuiz`

- Inherits: `QuizBase`
- Description: Multiplication speed-calculation quiz supporting multiple question-generation modes.

- Constructor: `__init__(self, digit_num: int, modes: list[str] = None)`
  - Parameters:
    - `digit_num` (`int`): Number of digits in the multiplication numbers (at least 1).
    - `modes` (`list[str] | None`): List of question-generation modes, defaults to `['random']`.
  - Supported modes:
    - `'square'` - Square
    - `'square_with_5'` - Square of a number whose units digit is 5
    - `'varied_digit_sum_10'` - Units digits summing to 10
    - `'fixed_digit_sum_10'` - Tens digits summing to 10 with the same units digit
    - `'repeated_number_9'` - Repeated digits multiplied by 9
    - `'random'` - Random
    - `'multiply<N>'` - Multiply by a specified number (e.g. `'multiply11'`)
    - `'nearby<N>'` - Near a specified number (e.g. `'nearby100'`)
    - `'square_difference<N>'` - Square difference speed calculation (e.g. `'square_difference5'`)
    - `'range_<start>_<end>'` - Specified range (e.g. `'range_10_99'`)

- Methods:

  #### `generate_problem(self)`
  - Description: Selects a question-generation method based on the modes list, randomly picks one mode to generate a question, and sets `self.num1`, `self.num2`, and `self.correct_answer`.

  #### `question_text(self)`
  - Returns: The question text in the form `"12 × 34 = ?"` (the multiplication sign is `×`, with one space on each side).

  #### `generate_nearby(self, near_num)`
  - Signature: `generate_nearby(self, near_num) -> tuple[int, int]`
  - Description: Generates a multiplication question near a specified number, with an offset between -9 and 9 (excluding 0).
  - Parameters: `near_num` (`int`): The base number.
  - Returns: `(num1, num2)` the two numbers of the multiplication question.

  #### `generate_multiply_num(self, multiplicand)`
  - Signature: `generate_multiply_num(self, multiplicand) -> tuple[int, int]`
  - Description: Generates a multiplication question whose multiplier is a specified number.
  - Parameters: `multiplicand` (`int`): The specified multiplier.
  - Returns: A `(num, multiplicand)` tuple.

  #### `generate_square(self)`
  - Signature: `generate_square(self) -> tuple[int, int]`
  - Description: Generates a question for the square of a number.
  - Returns: A `(num, num)` tuple consisting of the same number.

  #### `generate_square_with_5(self)`
  - Signature: `generate_square_with_5(self) -> tuple[int, int]`
  - Description: Generates a question for the square of a number whose units digit is 5.
  - Returns: `(num, num)` the same number whose units digit is 5.

  #### `generate_varied_digit_sum_10(self)`
  - Signature: `generate_varied_digit_sum_10(self) -> tuple[int, int]`
  - Description: Generates a product question for two numbers whose units digits sum to 10 and whose tens digits are the same.
  - Returns: A `(num1, num2)` tuple.

  #### `generate_fixed_digit_sum_10(self)`
  - Signature: `generate_fixed_digit_sum_10(self) -> tuple[int, int]`
  - Description: Generates a product question for two numbers whose tens digits sum to 10 and whose units digits are the same.
  - Returns: A `(num1, num2)` tuple.

  #### `generate_square_difference(self, end_num)`
  - Signature: `generate_square_difference(self, end_num) -> tuple[int, int]`
  - Description: Generates a speed-calculation multiplication question of the form `(a+b)(a-b)`.
  - Parameters: `end_num` (`int`): The units part of the base number.
  - Returns: An `(a+b, a-b)` tuple.

  #### `generate_repeated_number_times_9(self)`
  - Signature: `generate_repeated_number_times_9(self) -> tuple[int, int]`
  - Description: Generates a multiplication question with a repeated-digit number multiplied by 9.
  - Returns: A `(num1, num2)` tuple.

  #### `generate_random_problem(self)`
  - Signature: `generate_random_problem(self) -> tuple[int, int]`
  - Description: Generates a random multiplication question.
  - Returns: A `(num1, num2)` tuple.

  #### `generate_range_problem(self, start, end)`
  - Signature: `generate_range_problem(self, start: int, end: int) -> tuple[int, int]`
  - Description: Generates a random multiplication question within the specified range. Automatically corrects the order of start/end.
  - Parameters:
    - `start` (`int`): Range start value.
    - `end` (`int`): Range end value.
  - Returns: A `(num1, num2)` tuple.

- Usage Example:

```python
from celestialvault.instances.inst_quiz import MultiplicationQuiz

# 两位数乘法速算（包含平方和随机模式）
quiz = MultiplicationQuiz(digit_num=2, modes=["square", "random", "nearby100"])

# 指定范围练习
quiz = MultiplicationQuiz(digit_num=2, modes=["range_10_99"])

# 乘以11的速算
quiz = MultiplicationQuiz(digit_num=3, modes=["multiply11"])
```

- Related: Inherits `QuizBase`.

---

### `DictationQuiz`

- Inherits: `QuizBase`
- Description: Word dictation quiz, generating questions based on the `SymmetricMap` bidirectional mapping.

- Constructor: `__init__(self, word_map: SymmetricMap, random_mode: str = 'any')`
  - Parameters:
    - `word_map` (`SymmetricMap`): Word mapping table.
    - `random_mode` (`str`): Random question mode, which can be `'forward'` (forward), `'backward'` (backward), or `'any'` (random direction), defaults to `'any'`.

- Methods:

  #### `generate_problem(self)`
  - Description: Randomly selects a pair from `word_map` via `random_pair(self.random_mode)`, and sets `self.problem` and `self.correct_answer`.

  #### `question_text(self)`
  - Returns: The question text in the form `"apple -> ?"`.

- Usage Example:

```python
from celestialvault.instances.inst_symmetric import SymmetricMap
from celestialvault.instances.inst_quiz import DictationQuiz

word_map = SymmetricMap.from_dict({"apple": "苹果", "banana": "香蕉", "cat": "猫"})
quiz = DictationQuiz(word_map, random_mode="any")
```

- Related: Uses `inst_symmetric.SymmetricMap` as the word mapping table; inherits `QuizBase`.
