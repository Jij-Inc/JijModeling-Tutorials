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
