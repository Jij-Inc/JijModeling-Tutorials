---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.19.6
kernelspec:
  display_name: .venv
  language: python
  name: python3
---

# JijModeling X.XX.X リリースノート

+++

## 機能強化

+++

### OMMX Python SDK 3 への対応

JijModeling が OMMX Python SDK 3 でも動作するようになりました。OMMX Python SDK 2.9 も引き続き利用できます。

制約検出で検出された one-hot 制約と SOS1 制約の出力形式は、実行環境にインストールされている OMMX Python SDK のバージョンによって次のように異なります。

- SDK 3：OMMX の特殊制約（one-hot 制約・SOS1 制約）として出力されます。
- SDK 2.9：これまでどおり通常の制約のまま出力され、検出結果は `constraint_hints` に格納されます。

なお、必要な OMMX Python SDK のバージョンは 2.9.0 以上になりました（これまでは 2.8.0 以上）。
OMMX Python SDK 2.8 以前から 2.9 への移行に大きな障壁はないものと想定していますが、2.9 以降へ移行できない場合は、JijModeling の以前のリリースをご利用ください。

+++

### 条件付き制約（`when` / `unless`）の追加

`Problem.Constraint()`（Decorator API を含む）にキーワード引数 `when` と `unless` を追加し、条件が成り立つとき・成り立たないときにだけ課される条件付き制約を記述できるようになりました。

- `when`：指定した条件が成り立つときに制約を有効にします。
- `unless`：指定した条件が成り立たないときに制約を有効にします。

`when` と `unless` を同時に指定することはできません（両方指定するとエラー {external+api_reference:doc}`E-MD0010 <error_codes/error/E-MD0010>` が発生します）。
制約族（`domain=` 指定や Decorator API の内包表記）では、添字を受け取る関数（例：`when=lambda i: y[i]`）で要素ごとの条件を指定できるほか、制約族全体に共通のスカラー条件（例：`when=active`）も指定できます。
$\LaTeX$ 表示では、条件付き制約は $\implies$ を用いて表示されます。

`when` / `unless` に指定できる条件は、現時点では次の二種類です。

- **バイナリ決定変数による条件**：単一のバイナリ決定変数 `b`、または `b == 0` / `b == 1` の形の等値比較。
- **入力データによる条件**：プレースホルダーや添字の比較など、決定変数を含まない真偽値の式。

これら以外の式（複数の決定変数からなる式や、バイナリ以外の決定変数など）は指定できません。

#### バイナリ決定変数による条件（Indicator 制約）

`when` / `unless` には、単一のバイナリ決定変数 `b`（スカラー、添字で 1 要素を取り出した `y[i]`、またはそれらを参照する `NamedExpr`）、あるいは `b == 1` / `b == 0` のような等値比較（左右の入れ替えや、評価時に `0` または `1` になるプレースホルダーとの比較 `b == trig` も可）を指定できます。
`when=b` は $b = 1$ のとき、`unless=b` は $b = 0$ のときに制約を課す一方向の含意を表します。

たとえば、$b = 1$ のときだけ $x \le \text{cap}$ を課したい場合、これまでは十分大きな定数 `M` を用意して Big-M 法で次のように記述する必要がありました。

```python
import jijmodeling as jm

problem_big_m = jm.Problem("big-m")
cap = problem_big_m.Float("cap")
M = problem_big_m.Float("M")
x = problem_big_m.ContinuousVar("x", lower_bound=0.0, upper_bound=100.0)
b = problem_big_m.BinaryVar("b")

problem_big_m += problem_big_m.Constraint("capacity", x <= cap + M * (1 - b))
```

本リリースからは、Big-M 記法を書かずに `when=` / `unless=` で条件付き制約を直接記述できます。
以下は、スカラーのバイナリ変数 `b` に対する `when=b`・`unless=b` および `b == 1`・`b == 0` の指定例です。

```{code-cell} ipython3
import jijmodeling as jm

problem_scalar = jm.Problem("scalar-conditional")
cap = problem_scalar.Float("cap")
x = problem_scalar.ContinuousVar("x", lower_bound=0.0, upper_bound=100.0)
b = problem_scalar.BinaryVar("b")

problem_scalar += problem_scalar.Constraint("capacity", x <= cap, when=b)
problem_scalar += problem_scalar.Constraint("min_output", x >= 10, when=(b == 1))
problem_scalar += problem_scalar.Constraint("standby_max", x <= 2, unless=b)
problem_scalar += problem_scalar.Constraint("standby_min", x >= 1, when=(b == 0))

problem_scalar
```

制約族に対して要素ごとの条件を指定する場合は、次のように `lambda` で添字を受け取ります。

```{code-cell} ipython3
import jijmodeling as jm


@jm.Problem.define("conditional-constraints")
def problem(problem: jm.DecoratedProblem):
    N = problem.Length()
    cap = problem.Float(shape=(N,))
    x = problem.ContinuousVar(shape=(N,), lower_bound=0.0, upper_bound=100.0)
    y = problem.BinaryVar(shape=(N,))

    problem += jm.sum(x)
    problem += problem.Constraint(
        "capacity", [x[i] <= cap[i] for i in N], when=lambda i: y[i]
    )
    problem += problem.Constraint(
        "idle", [x[i] == 0 for i in N], unless=lambda i: y[i]
    )


problem
```

バイナリ決定変数による条件付き制約を含む問題を評価するには **OMMX Python SDK 3.0 以上** が必要です。
OMMX Python SDK 3 環境で `Problem.eval()` を実行すると、次のように OMMX の Indicator 制約として出力されます：

```python
instance = problem.eval({"N": 2, "cap": [10.0, 20.0]})
for v in instance.decision_variables:
    print(f"x{v.id}: {v.name}{v.subscripts}")
for c in instance.active_constraints.values():
    print(f"{c.name}{c.subscripts}: {c}")
```

```text
x0: x[0]
x1: x[1]
x2: y[0]
x3: y[1]
capacity[0]: IndicatorConstraint(x2 = 1 → x0 - 10 <= 0)
capacity[1]: IndicatorConstraint(x3 = 1 → x1 - 20 <= 0)
idle[0]: IndicatorConstraint(x2 = 0 → x0 == 0)
idle[1]: IndicatorConstraint(x3 = 0 → x1 == 0)
```

OMMX Python SDK 2.9 環境では、モデルの定義や $\LaTeX$ 表示は可能ですが、`eval()` を実行するとエラー（{external+api_reference:doc}`E-OM0003 <error_codes/error/E-OM0003>`）になります（`fixed_variables` でそのバイナリ変数を固定している場合も同様です）。
OMMX Python SDK 3 環境で、条件に使われているバイナリ変数を `fixed_variables` で固定した場合は、制約が有効になる値に固定すると通常の有効な制約になり、無効になる値に固定すると非活性の Indicator 制約（`inactive_constraints`）になります。

なお、バイナリ以外の決定変数、複数変数の積や和（`b1 * b2` など）、`==` 以外の比較演算子（`b != 1` など）、配列全体、および `domain` を持たない単一の制約への関数（`lambda`）は条件として指定できず、定義時にエラー（{external+api_reference:doc}`E-MD0011 <error_codes/error/E-MD0011>`）になります。
また、`b == trig` のようにプレースホルダーと比較した場合に、インスタンスデータでの値が `0` でも `1` でもないと評価時にエラー（{external+api_reference:doc}`E-CE0023 <error_codes/error/E-CE0023>`）になります。

#### 入力データによる静的条件

`True` / `False` や、決定変数を含まないプレースホルダー・添字の比較式など、ブール型の式も `when` / `unless` に指定できます（`when=1` のような数値の暗黙の真偽値変換は不可で、{external+api_reference:doc}`E-MD0011 <error_codes/error/E-MD0011>` となります）。
静的条件のみを使うモデルは、OMMX Python SDK 3・2.9 のいずれでも評価できます。

条件を満たす行は通常の有効な制約として出力されます。
一方、条件を満たさず無効化された行の扱いは、OMMX Python SDK のバージョンによって次のように異なります。

- SDK 3：`skip_feasibility_check=True` の非活性制約（`inactive_constraints`）として保持され、解の実行可能性判定には影響しません。
- SDK 2.9：インスタンスから取り除かれ、`removed_constraints` にも含まれません。

```{code-cell} ipython3
@jm.Problem.define("static-condition")
def problem_static(problem: jm.DecoratedProblem):
    N = problem.Length()
    limit = problem.Float(shape=(N,))
    use_limit = problem.Integer(shape=(N,))
    x = problem.ContinuousVar(shape=(N,), lower_bound=0.0, upper_bound=10.0)

    problem += jm.sum(x)
    problem += problem.Constraint(
        "limit", [x[i] <= limit[i] for i in N], when=lambda i: use_limit[i] == 1
    )


instance = problem_static.eval(
    {"N": 2, "limit": [5.0, 5.0], "use_limit": [1, 0]}
)
print("constraints:", instance.constraints)
print("removed_constraints:", instance.removed_constraints)
```

同じ `problem_static` を OMMX Python SDK 3 環境で評価すると、次のように出力されます：

```python
instance = problem_static.eval(
    {"N": 2, "limit": [5.0, 5.0], "use_limit": [1, 0]}
)
print("active_constraints:", instance.active_constraints)
print("inactive_constraints:", instance.inactive_constraints)
```

```text
active_constraints: {ConstraintID(0): Constraint(x0 - 5 <= 0)}
inactive_constraints: {ConstraintID(1): InactiveConstraint(x1 - 5 <= 0, reason=deactivated by static when condition, sense=when, condition=lambda (i: N): use_limit[i] == 1)}
```

#### その他の注意点

- **制約検出（one-hot 制約・SOS1 制約）**：`when` または `unless` が指定された制約は、条件が静的な `True` の場合も含め、one-hot 制約・SOS1 制約の自動検出の対象外となります。
- **`Compiler.eval_constraints`**：バイナリ決定変数による条件付き制約や、静的条件により無効化された行を含む制約は `Compiler.eval_constraints()` では評価できずエラー（{external+api_reference:doc}`E-CE0024 <error_codes/error/E-CE0024>`）になります（すべての行が静的条件で有効になる場合は評価できます）。条件付き制約を含む問題の評価には `Problem.eval()` または `Compiler.eval_problem()` を使用してください。

+++

## バグ修正

+++

### バグ修正 1：内包表記のループ変数で同じ名前を繰り返した場合のエラーの改善

Decorator API で、`for _, j, _ in ...` のように内包表記のタプル形式のループ変数で同じ名前を複数回使うと、原因と関係のない型エラーで失敗していた問題を修正しました。

たとえば、以下の定義は：

```python
@jm.Problem.define("problem")
def problem(problem: jm.DecoratedProblem):
    tasks = problem.Placeholder(dtype=int, ndim=3, jagged=True)
    problem += jm.max(j for _, j, _ in tasks.indices())
```

これまで原因が分かりにくい E-TE0014 エラーで失敗していました。本リリースからは、繰り返された変数名を示し、その 2 回目の出現箇所を指す構文エラー（{external+api_reference:doc}`E-SE0014 <error_codes/error/E-SE0014>`）で定義が拒否されます：

```text
error[E-SE0014] The variable `_` appears more than once in the loop target of this comprehension.
```

以前の Decorator API では、`_` のようにループ変数の中で繰り返された名前は暗黙のうちに一つにまとめられていましたが、本リリースからは `_` も含めてすべて通常の変数名として扱われ、同じ名前の繰り返しはエラーになります。
そのため、一つのループ変数の中では、使わない位置も含めてすべて異なる名前を付けてください：

```{code-cell} ipython3
import jijmodeling as jm


@jm.Problem.define("problem")
def problem(problem: jm.DecoratedProblem):
    tasks = problem.Placeholder(dtype=int, ndim=3, jagged=True)
    problem += jm.max(j for _1, j, _2 in tasks.indices())


instance = problem.eval({"tasks": [[[0], [1]]]})
instance.evaluate({}).objective
```

一つの内包表記の別々の `for` 節で同じ名前を使うことは、これまでどおり可能です。

### バグ修正 2：`fixed_variables` で変数を固定した際の one-hot 制約などの扱いの修正

制約検出が有効な場合に、`fixed_variables` で決定変数の値を固定したときの one-hot 制約などの扱いについて、二つの問題を修正しました。

一つ目として、one-hot 制約の変数を一つだけ残してすべて 0 に固定すると、残った変数を 1 とする制約に加えて、それと同じ内容になった元の制約も有効なまま残っていました。
本リリースからは、元の制約は削除された制約に移されます。

```{code-cell} ipython3
import jijmodeling as jm

problem = jm.Problem("problem")
x = problem.BinaryVar("x", shape=(3,))
problem += problem.Constraint("one-hot", x[0] + x[1] + x[2] == 1)

instance = problem.eval({}, fixed_variables={"x": {0: 0, 1: 0}})
print("constraints:", instance.constraints)
print("removed_constraints:", instance.removed_constraints)
```

二つ目として、`x[0] + x[0] + x[1] == 1` のように同じ変数が複数回現れる `== 1` や `<= 1` の制約では、変数の固定によって満たせなくなった制約が、充足済みとして削除されることがありました。
本リリースからは、以下の `x1 + 1 == 0` のように有効な制約として残ります。

```{code-cell} ipython3
problem = jm.Problem("problem")
x = problem.BinaryVar("x", shape=(2,))
problem += problem.Constraint("constraint", x[0] + x[0] + x[1] == 1)

instance = problem.eval({}, fixed_variables={"x": {0: 1}})
print("constraints:", instance.constraints)
print("removed_constraints:", instance.removed_constraints)
```

## その他の変更

- Python 3.15 をサポート済バージョンに追加し、併せてフリースレッド版の Python 3.15 以降をサポートしました。
