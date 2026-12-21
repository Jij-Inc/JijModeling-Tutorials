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

### 機能 1：インディケーター制約と条件付き制約フィルタリング（`when` / `unless`）

{py:meth}`Problem.Constraint <jijmodeling.Problem.Constraint>` に、キーワード専用引数 `when` と `unless` が追加されました（Plain API と Decorator API の両方に対応しています）。
これらを使うことで、バイナリ決定変数による **インディケーター制約** と、インスタンスデータに基づく **静的な真偽値による制約フィルタリング** を記述できます。
`when` と `unless` は排他的であり、同じ制約に両方指定すると {external+api_reference:doc}`E-MD0010 <error_codes/error/E-MD0010>` エラーが発生します。

#### インディケーター制約

スカラーのバイナリ決定変数（`when=b`、`unless=b`）や、バイナリ決定変数とリテラルの `0` または `1` との等値比較（`when=(b == 1)`、`when=(b == 0)`、`unless=(b == 1)`、`unless=(b == 0)`）を渡すと、制約が OMMX のインディケーター制約としてコンパイルされます。
添字付き制約では、添字ごとの条件関数（たとえば `when=lambda i: open_[i]`）や、全体に共通のスカラー条件を指定できます。
$\LaTeX$ 出力では、条件付き制約は $\implies$ を用いて表示されます。

```{code-cell} ipython3
import jijmodeling as jm


@jm.Problem.define("Indicator constraint example")
def problem(problem: jm.DecoratedProblem):
    N = problem.Length("N")
    cap = problem.Float("cap", shape=(N,))
    open_ = problem.BinaryVar("open", shape=(N,))
    flow = problem.ContinuousVar("flow", shape=(N,), lower_bound=0, upper_bound=100)

    problem += problem.Constraint(
        "capacity",
        lambda i: flow[i] <= cap[i],
        domain=N,
        when=lambda i: open_[i],
    )
    problem += problem.Constraint(
        "closed_zero",
        lambda i: flow[i] == 0,
        domain=N,
        unless=lambda i: open_[i],
    )


problem
```

```{code-cell} ipython3
instance = problem.eval({"N": 2, "cap": [30.0, 50.0]})
print("active_constraints:", instance.active_constraints)
```

リテラルの `0` または `1` と明示的に比較する形式も指定できます（それ以外の値と比較すると {external+api_reference:doc}`E-MD0012 <error_codes/error/E-MD0012>` エラーが発生します）。

```{code-cell} ipython3
p2 = jm.Problem("Activation value example")
b = p2.BinaryVar("b")
x = p2.ContinuousVar("x", lower_bound=0, upper_bound=10)

p2 += p2.Constraint("active_when_zero", x <= 2, when=(b == 0))
p2 += p2.Constraint("active_when_one", x >= 5, when=(b == 1))

inst2 = p2.eval({})
print("active_constraints:", inst2.active_constraints)
```

インディケーターのトリガー変数が `fixed_variables` で固定された場合、インディケーター制約は自動的に単純化されます。有効化値に固定された制約は通常の有効な制約になり、もう一方の値に固定された制約は `skip_feasibility_check=True` が付いた無効な制約（`inactive_constraints`）に移され、実行可能性の判定には影響しません。

```{code-cell} ipython3
inst_fixed = p2.eval({}, fixed_variables={"b": 1})
print("active_constraints:", inst_fixed.active_constraints)
print("inactive_constraints:", inst_fixed.inactive_constraints)
```

なお、バイナリ決定変数によるインディケーター制約には OMMX Python SDK 3 が必要です。OMMX Python SDK 2.9 の環境でインディケーター制約を含むモデルを評価すると、{external+api_reference:doc}`E-OM0003 <error_codes/error/E-OM0003>` エラーが発生します。
{py:meth}`Compiler.eval_constraints <jijmodeling.Compiler.eval_constraints>` で制約を個別に評価する場合も、OMMX Python SDK 3 では各行の種類に応じた型（`ommx.Constraint`、`ommx.IndicatorConstraint`、または `skip_feasibility_check=True` の付いた `ommx.InactiveConstraint`）のリストが返されます。SDK 2.9 では静的条件で無効になった行は結果から省かれ、バイナリ決定変数によるインディケーター制約では {external+api_reference:doc}`E-OM0003 <error_codes/error/E-OM0003>` エラーが発生します。

#### 静的な真偽値による制約フィルタリング

プレースホルダーの比較式や `True` / `False` などのスカラー真偽値式を渡すと、インスタンスデータに応じて制約の有効・無効を切り替えられます。
数値の暗黙的な真偽値変換は行われないため、たとえば整数プレースホルダーに対しては `when=enforce_total` ではなく `when=(enforce_total == 1)` のように明示的に比較式を書いてください（真偽値以外の静的式を渡すと {external+api_reference:doc}`E-TE0027 <error_codes/error/E-TE0027>` エラーが発生します）。

```{code-cell} ipython3
@jm.Problem.define("Static boolean filtering example")
def p3(problem: jm.DecoratedProblem):
    N = problem.Length("N")
    limit = problem.Float("limit", shape=(N,))
    enforce_total = problem.Integer("enforce_total")
    x = problem.ContinuousVar("x", shape=(N,), lower_bound=0, upper_bound=100)

    problem += problem.Constraint(
        "per_item_limit",
        lambda i: x[i] <= limit[i],
        domain=N,
        when=lambda i: limit[i] > 0,
    )
    problem += problem.Constraint(
        "total_limit",
        jm.sum(x[i] for i in N) <= 50,
        when=(enforce_total == 1),
    )


inst3 = p3.eval({"N": 3, "limit": [10.0, 0.0, 20.0], "enforce_total": 0})
print("active_constraints:", inst3.active_constraints)
print("inactive_constraints:", inst3.inactive_constraints)
```

静的な真偽値による制約フィルタリングは、OMMX Python SDK 3 と SDK 2.9 の両方で利用できます。

- SDK 3：無効化された制約は `skip_feasibility_check=True` の付いた `inactive_constraints` に格納され、実行可能性の判定には影響しません。
- SDK 2.9：無効化された制約はコンパイル後のインスタンスから除外されます。

## バグ修正

+++

### バグ修正 1：式に対する `sum()` の $\LaTeX$ 出力における添え字と範囲の修正

単独の変数ではなく `a * x` のような式に `sum()` や `prod()` などを適用した際の、$\LaTeX$ 出力に関する複数の問題を修正しました。
影響があったのは表示のみで、モデル自体は正しく動作していました。

これまでは、添え字が各項ではなく式全体に付くことがありました。
これは、たとえば片方の項だけが長さを明示して宣言されている場合に発生していました。
以下の目的関数は、以前は $\sum_{i=0}^{N-1}{(a\cdot x)}_{i}$ と表示されていましたが、本リリースからはそれぞれの項に添え字が付きます：

```{code-cell} ipython3
import jijmodeling as jm

problem = jm.Problem("problem")
a = problem.Float("a", ndim=1)
N = problem.NamedExpr("N", a.len_at(0))
x = problem.BinaryVar("x", shape=(N,))
problem += (a * x).sum()
problem
```

`ndim=1` で宣言した `a` と `b` に対する `(a * b).sum()` のように、どの項の長さも明示されていない場合、以前は $\sum_{\vec{\imath}}{(a\cdot b)}_{\vec{\imath}}$ のように抽象的な添え字で表示されていました。
本リリースからは具体的な範囲が表示されるようになり、その上端はいずれかの項の `len_at` で表されます。

また、`partial_dict=True` で宣言した辞書では、添え字の範囲が $\mathtt{keys}(2b)$ のように式全体のキーとして表示されていました。
本リリースからは、辞書自体のキーとして表示されます：

```{code-cell} ipython3
import jijmodeling as jm

problem = jm.Problem("problem")
N = problem.Natural("N")
K = problem.CategoryLabel("K")
b = problem.Float("b", dict_keys=(K, N), partial_dict=True)
problem.NamedExpr("E", (2 * b).sum())
```

## その他の変更

- 変更 1：
