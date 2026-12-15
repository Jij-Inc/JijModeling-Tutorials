---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.19.8
kernelspec:
  display_name: Python 3 (ipykernel)
  language: python
  name: python3
---

# JijModeling X.XX.X リリースノート

+++

## 機能強化

+++

### 機能 1：$\LaTeX$ 出力での平方根の表示

本リリースからは指数が `0.5` のべき乗が、$\LaTeX$ 出力で{py:func}`jm.sqrt <jijmodeling.sqrt>` と同じく平方根として表示されるようになりました。

```{code-cell} ipython3
import jijmodeling as jm

problem = jm.Problem("Square root example")
N = problem.Natural("N")
a = problem.Float("a", shape=(N,))
x = problem.ContinuousVar("x", shape=(N,), lower_bound=0, upper_bound=10)
problem += jm.sum(N, lambda i: (a[i] * x[i]) ** 0.5)
problem
```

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

`when` / `unless` には、単一のバイナリ決定変数 `b`（スカラー、添字で 1 要素を取り出した `y[i]`、またはそれらを参照する `NamedExpr`）、あるいはリテラルの `0` / `1` との等値比較 `b == 1` / `b == 0`（左右の入れ替えも可）を指定できます。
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
OMMX Python SDK 3 環境で `Problem.eval()` を実行すると、次のように OMMX の Indicator 制約として出力されます。

```{code-cell} ipython3
instance = problem.eval({"N": 2, "cap": [10.0, 20.0]})
for v in instance.decision_variables:
    print(f"x{v.id}: {v.name}{v.subscripts}")
for c in instance.active_constraints.values():
    print(f"{c.name}{c.subscripts}: {c}")
```

OMMX Python SDK 2.9 環境では、モデルの定義や $\LaTeX$ 表示は可能ですが、`eval()` を実行するとエラー（{external+api_reference:doc}`E-OM0003 <error_codes/error/E-OM0003>`）になります（`fixed_variables` でそのバイナリ変数を固定している場合も同様です）。
OMMX Python SDK 3 環境で、条件に使われているバイナリ変数を `fixed_variables` で固定した場合は、制約が有効になる値に固定すると通常の有効な制約になり、無効になる値に固定すると非活性の Indicator 制約（`inactive_constraints`）になります。

なお、バイナリ以外の決定変数、複数変数の積や和（`b1 * b2` など）、`==` 以外の比較演算子（`b != 1` など）、配列全体、および `domain` を持たない単一の制約への関数（`lambda`）は条件として指定できず、定義時にエラー（{external+api_reference:doc}`E-MD0011 <error_codes/error/E-MD0011>`）になります。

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
print("active_constraints:", instance.active_constraints)
print("inactive_constraints:", instance.inactive_constraints)
```

同じ `problem_static` を OMMX Python SDK 2.9 環境で評価すると、次のように出力されます。

```python
instance = problem_static.eval(
    {"N": 2, "limit": [5.0, 5.0], "use_limit": [1, 0]}
)
print("constraints:", instance.constraints)
print("removed_constraints:", instance.removed_constraints)
```

```text
constraints: [Constraint(x0 - 5 <= 0)]
removed_constraints: []
```

#### その他の注意点

- **制約検出（one-hot 制約・SOS1 制約）**：`when` または `unless` が指定された制約は、条件が静的な `True` の場合も含め、one-hot 制約・SOS1 制約の自動検出の対象外となります。
- **`Compiler.eval_constraints`**：有効な行は `ommx.Constraint` として返されます。OMMX Python SDK >= 3.0 では、静的な `when` / `unless` 条件により無効化された行は `ommx.InactiveConstraint` として、バイナリ決定変数による条件付きの行は `ommx.IndicatorConstraint`（`fixed_variables` で固定された場合は `ommx.Constraint` または `ommx.InactiveIndicatorConstraint`）として返されます。OMMX Python SDK 2.9.x では、静的条件により無効化された行は返却リストから除外され（`Problem.eval()` と同様）、バイナリ決定変数による条件付き制約はエラー（{external+api_reference:doc}`E-OM0003 <error_codes/error/E-OM0003>`）になります。

## バグ修正

+++

### バグ修正 1：シードを指定したランダムデータ生成の再現性の改善

{py:meth}`Problem.generate_random_dataset <jijmodeling.Problem.generate_random_dataset>` と {py:meth}`Problem.generate_random_instance <jijmodeling.Problem.generate_random_instance>` で、同じシードを指定しても異なるデータが返されることがある問題を修正しました。
生成される値は、プレースホルダーやカテゴリーラベルが内部で処理される順序に依存しており、この順序はモデルを構築するたびに変わることがありました。
同じ `Problem` オブジェクトに対して繰り返し呼び出した場合は同じデータが返されていましたが、同じモデルを構築し直した場合や、同じスクリプトを別のプロセスで実行した場合には、異なる値が生成されることがありました。

本リリースからは、モデルの定義・オプション・シードが同じであれば、常に同じデータが生成されます。

```{code-cell} ipython3
import jijmodeling as jm


def build_problem():
    problem = jm.Problem("problem")
    A = problem.CategoryLabel("A")
    B = problem.CategoryLabel("B")
    problem.Float("cost_a", dict_keys=A)
    problem.Float("cost_b", dict_keys=B)
    return problem


options = {"A": {"size": range(1, 5)}, "B": {"size": range(1, 5)}}
datasets = [
    build_problem().generate_random_dataset(seed=42, options=options)
    for _ in range(10)
]
all(dataset == datasets[0] for dataset in datasets)
```

なお、同じシードであっても、以前のリリースとは異なる値が生成される場合があります。


### バグ修正 2：ラムダ式の引数や `for` 節の一時変数が他の変数と衝突する問題の修正

$\LaTeX$出力時等の変数の表示名の扱いが不十分だったために、ラムダ式の引数や内包表記の `for` 節の一時変数が定義済の決定変数・カテゴリーラベルなどと衝突してしまう問題を修正しました。
この不具合は、カテゴリーラベルと添え字が同じ名前であったり、Protobuf で保存されたモデルをデシリアライズした場合、モデル自体は正しく動作しますが $\LaTeX$ 出力やエラー出力での表示がおかしくなる問題として発現していました。

名前が衝突する場合は、以下のように末尾に番号が付き、衝突が回避されるようになります：

```{code-cell} ipython3
import jijmodeling as jm

problem = jm.Problem("problem")
L = problem.CategoryLabel("L")
x = problem.BinaryVar("x", dict_keys=L)

jm.sum(L, lambda L: x[L])
```

また、Protobuf には一時変数の表示名が保存されていなかったため、以下のコードでは、以前は $\sum_{x=0}^{N-1}{x}_{x}$ のように一時変数と決定変数 $x$ の名前が衝突していました。
現在では適切な名前で表示されるようになっています：

```{code-cell} ipython3
import jijmodeling as jm

problem = jm.Problem("problem")
N = problem.Natural("N")
x = problem.BinaryVar("x", shape=(N,))
problem += jm.sum(N, lambda i: x[i])

deserialized = jm.from_protobuf(jm.to_protobuf(problem))
deserialized.objective
```

なお、以前のリリースでシリアライズした Protobuf では、一時変数の名前が保存されていないため、表示上は$i$ではなく$x1$などとなります。

### バグ修正 3：内容が同じ数理モデルどうしを `jm.is_same` が異なると判定することがある問題の修正

本質的に同一な二つの数理モデルを `jm.is_same` で比較した際、目的関数の設定方法によっては `False` が返ることがある問題を修正しました。

例としては、以下のようなケースで `False` が返っていました：

```{code-cell} ipython3
import jijmodeling as jm

problem_a = jm.Problem("problem")
x = problem_a.BinaryVar("x")
y = problem_a.BinaryVar("y")
problem_a += x
problem_a += y

problem_b = jm.Problem("problem")
x = problem_b.BinaryVar("x")
y = problem_b.BinaryVar("y")
problem_b += x + y

jm.is_same(problem_a, problem_b)
```

上の二つの数理モデルは、目的関数がどちらも `x + y` で、ほかの内容も同じです。
それにもかかわらず、これまでは `jm.is_same` が `False` を返していました。

また、シリアライズした数理モデルをデシリアライズしたものが、元の数理モデルと異なると判定されることもありました。
目的関数を設定していない数理モデルがその一例です：

```{code-cell} ipython3
problem = jm.Problem("problem")
x = problem.BinaryVar("x")
problem += problem.Constraint("constraint", x <= 1)

deserialized = jm.from_protobuf(jm.to_protobuf(problem))
jm.is_same(deserialized, problem)
```

本リリースからは、どちらの比較も `True` を返します。
シェイプを `(y + 1).shape()` のように一つの式で指定した決定変数を含む数理モデルも、デシリアライズすると元の数理モデルと異なると判定されていましたが、本リリースからは同じと判定されます。
`shape=()` と指定して宣言したスカラーのプレースホルダーを含む数理モデルも同様です。
なお、このように宣言したプレースホルダーの `shape_spec` は、本リリースから `()` ではなく `None` を返します。

また、`jm.is_same` は `description` を比較しないとドキュメントに記載されていますが、数理モデルや制約条件の `description` だけが異なる場合や、数理モデルに含まれるカテゴリーラベルの `description` だけが異なる場合に、`False` が返っていました。
こうした問題も併せて修正されています。

### バグ修正 4：`shape` を一つの式で指定したプレースホルダーの `ndim` が常に 1 になる問題の修正

`problem.Float` などでプレースホルダーを宣言する際、シェイプ全体を表す一つの式を `shape` に渡すと、式が表すシェイプの次元数によらず `ndim` が常に `1` になっていた問題を修正しました。

たとえば、以下のコードでは `A` が 2 次元のため `(A + 1).shape()` は 2 次元のシェイプを表します。
これまでは `B.ndim` が `1` を返していましたが、本リリースからは `2`（一般には、式が表すシェイプの次元数）を返します：

```{code-cell} ipython3
import jijmodeling as jm

problem = jm.Problem("problem")
A = problem.Float("A", ndim=2)
B = problem.Float("B", shape=(A + 1).shape())
B.ndim
```

また、数理モデルを表示したときのプレースホルダーの一覧でも、`B` はこれまで添え字が 1 つの $B_{i}$、説明は "a 1-dim array of placeholders" と表示されていましたが、本リリースからは添え字が 2 つの $B_{i,j}$、説明は "a 2-dim array of placeholders" になります。

`shape` と同時に `ndim` を指定した場合も、これまでは `1` を基準に照合されていたため、`problem.Float("C", ndim=1, shape=(A + 1).shape())` が受理され、`ndim=2` は `ModelingError`（{external+api_reference:doc}`E-MD0000 <error_codes/error/E-MD0000>`）になっていました。
本リリースからは式が表すシェイプの次元数と照合されるようになり、`ndim=2` が受理され、`ndim=1` は `ModelingError`（E-MD0000）になります。

## その他の変更

- 変更 1：
