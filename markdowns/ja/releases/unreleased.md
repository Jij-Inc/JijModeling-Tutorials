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

### 機能 1

+++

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
