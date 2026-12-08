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

### バグ修正 3：ラムダ式の引数や `for` 節の一時変数が他の変数と衝突する問題の修正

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

### バグ修正 4：内容が同じ数理モデルどうしを `jm.is_same` が異なると判定することがある問題の修正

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

また、`jm.is_same` は `description` を比較しないとドキュメントに記載されていますが、数理モデルや制約条件の `description` だけが異なる場合や、数理モデルに含まれるカテゴリーラベルの `description` だけが異なる場合に、`False` が返っており、こうした問題も併せて修正されています。

### バグ修正 5：`shape` を一つの式で指定したプレースホルダーの `ndim` が常に 1 になる問題の修正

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

- Python 3.15 をサポート済バージョンに追加し、併せてフリースレッド版の Python 3.15 以降をサポートしました。
