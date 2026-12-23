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

### バグ修正 2：同じ Compiler で繰り返し評価したときの Named Function の重複と ID 不整合の修正

同じ {py:class}`~jijmodeling.Compiler` で {py:meth}`Compiler.eval_problem <jijmodeling.Compiler.eval_problem>` を繰り返し呼び出したときに、{py:meth}`~jijmodeling.Problem.NamedExpr` に `save_in_ommx=True` を指定して保存した {py:class}`ommx.NamedFunction` が重複し、{py:meth}`Compiler.get_named_function_id_by_name <jijmodeling.Compiler.get_named_function_id_by_name>` が誤った ID を返すことがある問題を修正しました。
{py:meth}`Problem.eval <jijmodeling.Problem.eval>` は呼び出しのたびに新しい `Compiler` を作成するため、`Problem.eval` だけを使っていたコードには影響ありませんでした。

これまでは、同じ `Compiler` で `eval_problem` を繰り返し呼び出すと、保存した Named Function が呼び出しのたびに追加され、二回目以降のインスタンスには同じ式の Named Function がいくつも含まれていました。
このインスタンスを評価した解で、重複した Named Function の名前を `extract_named_functions` に渡すと、例外が発生していました。
また、同じ `Compiler` で別の `Problem` を評価したときに、その `Problem` にはない式の Named Function までインスタンスに入ることがありました。
さらに、`get_named_function_id_by_name` が返す ID も呼び出しのたびに変わり、保存した式が二つ以上あると、別の式の Named Function の ID が返ることがありました。
例外は発生しないため、別の式の値を気づかずに読んでしまうおそれがありました。

本リリースからは、同じ `Compiler` を使う限り、決定変数や制約条件と同様に Named Function の ID も呼び出しをまたいで変わりません。
各インスタンスには、保存を指定した式の Named Function が重複なく含まれ、`extract_named_functions` も正しい値を返します。

```{code-cell} ipython3
import jijmodeling as jm

problem = jm.Problem("problem")
x = problem.BinaryVar("x", shape=(3,))
problem.NamedExpr("cost", 2 * x.sum(), save_in_ommx=True)
problem.NamedExpr("weight", 3 * x.sum(), save_in_ommx=True)

compiler = jm.Compiler.from_problem(problem, {})
for _ in range(2):
    instance = compiler.eval_problem(problem)
    print([(f.id, f.name) for f in instance.named_functions])
    print(compiler.get_named_function_id_by_name("cost"))
```

以前のリリースでは、このコードを実行すると次のように出力されていました。

```text
[(0, 'cost'), (1, 'weight')]
{(): 0}
[(0, 'cost'), (1, 'weight'), (2, 'weight')]
{(): 1}
```

二回目の呼び出しでは `weight` の Named Function が重複して追加され、`cost` の ID として返った `1` は実際には `weight` の ID でした。

また、本リリースからは、`eval_problem` に渡した `Problem` と `Compiler` の間で `save_in_ommx=True` を指定した式が一致しない場合、`eval_problem` は何も評価せずに `ModelingError`（{external+api_reference:doc}`E-CE0023 <error_codes/error/E-CE0023>`）を発生させます。
一致しないのは、保存を指定した式が `Problem` にしかない場合、`Compiler` にしかない場合、同じ名前の式の定義が異なる場合のいずれかに当てはまるときです。
例外のメッセージには、当てはまる式の名前がこの三種類に分けて並びます。
例外が発生しても、`Compiler` はそのまま使い続けられます。

`Compiler` は作成時点の `Problem` の内容を持っているため、`Compiler` を作成したあとで同じ `Problem` に `save_in_ommx=True` の式を追加して評価した場合も、一致しない場合に当たります。
一方、`description` だけが異なる場合や、`save_in_ommx=True` を指定していない式そのものが異なるだけでは、この例外は発生しません。
ただし、保存を指定した式が参照している式の型やシェイプが変わっている場合は、保存を指定した式の定義が異なるとみなされ、この例外が発生します。
型やシェイプが変わらず例外にならない場合でも、保存を指定した式は以前と同様に `Compiler` を作成したときの定義で評価されます。
`Problem.eval` は呼び出しのたびに新しい `Compiler` を作成するため、この例外も発生しません。

これまでは、保存を指定した式が `Problem` の側に少ない場合は、例外が発生せず評価できていました。
同じ名前で定義が異なる場合も例外は発生せず、渡した `Problem` の定義ではなく、`Compiler` を作成したときの定義がそのまま Named Function として保存されていました。
一方、`Problem` の側に式が多い場合（`Compiler` を作成したあとで式を追加した場合を含む）は、`except Exception` では捕捉できない `PanicException` が発生していました。

この変更の影響を受ける場合、前の `Compiler` と ID を揃える必要がなければ、評価したい `Problem` から新しい `Compiler` を作成してください。
複数の `Problem` の間で ID を揃える必要がある場合は、保存を指定した式の名前と定義をすべての `Problem` で同じにしたうえで、同じ `Compiler` を使ってください。

## その他の変更

- 変更 1：
