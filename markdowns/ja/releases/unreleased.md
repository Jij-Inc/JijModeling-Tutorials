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

### 機能 1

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


## その他の変更

- Python 3.15 をサポート済バージョンに追加し、併せてフリースレッド版の Python 3.15 以降をサポートしました。
