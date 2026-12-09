---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.19.8
kernelspec:
  display_name: .venv
  language: python
  name: python3
---

# JijModeling 2.13.0 リリースノート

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

## バグ修正

+++

### バグ修正 1：内包表記のループ変数宣言で同じ名前を繰り返した場合のエラーの改善

Decorator API の内包表記で、`for _, j, _ in ...` のようにタプル形式のループ変数宣言に同じ名前を複数回使うと、原因と関係のない型エラーが発生していた問題を修正しました。

たとえば、次の定義は、これまで原因が分かりにくい E-TE0014 エラーになっていました。

```python
@jm.Problem.define("problem")
def problem(problem: jm.DecoratedProblem):
    tasks = problem.Placeholder(dtype=int, ndim=3, jagged=True)
    problem += jm.max(j for _, j, _ in tasks.indices())
```

本リリースからは、繰り返された変数名とその 2 回目の出現箇所を示す、次のような構文エラー（{external+api_reference:doc}`E-SE0014 <error_codes/error/E-SE0014>`）が発生します。

```text
error[E-SE0014] The variable `_` appears more than once in the loop target of this comprehension.
```

以前の Decorator API では、`_` のようにループ変数宣言の中で繰り返された変数名は暗黙のうちに一つにまとめられていました。本リリースからは、`_` も含めてすべて通常の変数名として扱われ、同じ名前の繰り返しはエラーになります。
そのため、次の例のように、ループ変数宣言の中では（使わない成分も含めて）すべての成分に異なる名前を付けてください。

```{code-cell} ipython3
import jijmodeling as jm


@jm.Problem.define("problem")
def problem(problem: jm.DecoratedProblem):
    tasks = problem.Placeholder(dtype=int, ndim=3, jagged=True)
    problem += jm.max(j for _1, j, _2 in tasks.indices())


instance = problem.eval({"tasks": [[[0], [1]]]})
instance.evaluate({}).objective
```

一つの内包表記であっても、別々の `for` 節で同じ名前を使うことはこれまでどおり可能です。

### バグ修正 2：`fixed_variables` で変数を固定した際の one-hot 制約などの扱いの修正

制約検出が有効な場合に、`fixed_variables` で決定変数の値を固定したときの one-hot 制約などの扱いについて、二つの問題を修正しました。

以下の例は OMMX Python SDK 3 での結果を示しており、SDK 2.9 では対応する情報が `instance.constraints` と `instance.removed_constraints` に格納されます。

一つ目として、one-hot 制約の変数を一つだけ残してすべて 0 に固定すると、残った変数を 1 とする制約に加えて、それと同じ内容になった元の制約も有効なまま残っていました。
本リリースからは、元の制約は無効な制約（inactive constraint）に移されます。

```{code-cell} ipython3
import jijmodeling as jm

problem = jm.Problem("problem")
x = problem.BinaryVar("x", shape=(3,))
problem += problem.Constraint("one-hot", x[0] + x[1] + x[2] == 1)

instance = problem.eval({}, fixed_variables={"x": {0: 0, 1: 0}})
print("active_constraints:", instance.active_constraints)
print("inactive_constraints:", instance.inactive_constraints)
```

二つ目として、`x[0] + x[0] + x[1] == 1` のように同じ変数が複数回現れる `== 1` や `<= 1` の制約では、変数の固定によって満たせなくなった制約が、充足済みとして無効な制約に移されることがありました。
本リリースからは、以下の `x1 + 1 == 0` のように有効な制約として残ります。

```{code-cell} ipython3
problem = jm.Problem("problem")
x = problem.BinaryVar("x", shape=(2,))
problem += problem.Constraint("constraint", x[0] + x[0] + x[1] == 1)

instance = problem.eval({}, fixed_variables={"x": {0: 1}})
print("active_constraints:", instance.active_constraints)
print("inactive_constraints:", instance.inactive_constraints)
```

### バグ修正 3：自然数どうしの引き算の結果を整数として扱うように修正

自然数どうしの引き算は、結果が負になりうるにもかかわらず、これまで自然数として扱われていました。本リリースからは整数として扱われます。

たとえば、自然数のプレースホルダー `N` と `M` に対する `N - M` の型は、これまでは `natural` でしたが、本リリースからは `int` になります。

```{code-cell} ipython3
problem = jm.Problem("problem")
N = problem.Natural("N")
M = problem.Natural("M")
problem.infer(N - M)
```

`x[N - 1]` のような添字、`shape=(N - 1,)` のような配列のシェイプ、`for i in N - 1` のような反復には、これまでどおり自然数どうしの引き算を使えます。

```{code-cell} ipython3
@jm.Problem.define("problem")
def problem(problem: jm.DecoratedProblem):
    N = problem.Natural("N")
    x = problem.BinaryVar("x", shape=(N,))
    y = problem.BinaryVar("y", shape=(N - 1,))
    problem += jm.sum(y[i] * (x[i + 1] - x[i]) for i in N - 1) + x[N - 1]


problem.eval({"N": 3}).objective
```

これらの箇所で引き算の結果が負になった場合は、インスタンスデータを与えて評価する時点で型エラー（{external+api_reference:doc}`E-TE0500 <error_codes/error/E-TE0500>`）になります。
以前のリリースでは、配列のシェイプが負になると、JijModeling のバグとして報告を促す内部エラーになっていました。たとえば、`shape=(N - M,)` の決定変数を持つモデルを `{"N": 1, "M": 3}` で評価すると、これまでは次のエラーが発生していました。

```text
error[E-TE0022] Internal error: Must be natural, but got Function(Constant(Integer(-2))).
```

本リリースからは、次のエラーが発生します。

```text
error[E-TE0500] Could not convert value from negative integer -2 to usize
```

## その他の変更

- Python 3.15 をサポート済バージョンに追加し、併せてフリースレッド版の Python 3.15 以降をサポートしました。
