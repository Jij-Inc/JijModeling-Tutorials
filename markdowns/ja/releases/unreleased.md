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
