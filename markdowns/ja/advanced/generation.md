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

# インスタンスのランダム生成の使い方

{py:class}`~jijmodeling.Problem`には、 問題のスキーマ（つまり、プレースホルダー）に基づいたインスタンスデータのランダム生成が行えるメソッドがあります。本章では、そのランダム生成における設定などを説明します。

メソッドは$2$つあり、以下の通りになります。
- {py:meth}`Problem.generate_random_dataset <jijmodeling.Problem.generate_random_dataset>` は、{py:meth}`Problem.eval() <jijmodeling.Problem.eval>` に渡すインスタンスデータを返します。
- {py:meth}`Problem.generate_random_instance <jijmodeling.Problem.generate_random_instance>` は、同じくデータを生成しますが、OMMX インスタンスとして返します。 {py:meth}`generate_random_dataset <jijmodeling.Problem.generate_random_dataset>`で取得したインスタンスデータをそのまま{py:meth}`Problem.eval() <jijmodeling.Problem.eval>`に渡すのと同じです。

上記メソッドの生成に関する引数は共通で、`default` と `options` と `seed` の$3$つです。さらに{py:meth}`generate_random_instance <jijmodeling.Problem.generate_random_instance>`は{py:meth}`Problem.eval <jijmodeling.Problem.eval>`の引数にも対応しています（`prune_unused_dec_vars`、`constraint_detection`など）。

`seed`パラメータは、乱数生成の初期化に使われる乱数シードです。インスタンス生成に再現性を求める場合に使えます。

`default`と`options`は、インスタンスデータの値の範囲を決めるものです。`options` では、辞書で問題の各{py:class}`~jijmodeling.Placeholder` に対してそれぞれの値の範囲を指定することができます。`default`は、特定の範囲指定がない値のためのデフォルト範囲となります。いずれも必須ではありません。`options`で全プレースホルダーの範囲を指定している場合は`default`を渡す必要がありませんし、`default`だけでシンプルなデータを生成できる場合もあります。しかし、生成されたインスタンスが実行可能解を持つ保証はないので注意してください。

実際に引数の指定方法を見ていきましょう。

## `default` と `options`の指定方法

`default`と`options` は両方とも以下の指定方法に対応しています。
- 固定値
- Python 組み込みの {py:class}`range <range>`
- {py:mod}`jijmodeling.generation` 配下の関数から取得されたオブジェクト
- タプルや辞書などを使った範囲指定。詳細は{py:meth}`~jijmodeling.Problem.generate_random_dataset`の API リファレンスを参照してください

固定値が指定された場合、その数値がそのままプレースホルダーの値に使われます（ランダムな値は使いません）。 Python の {py:class}`range <range>` や {py:mod}`jijmodeling.generation` などの範囲が指定された場合、その範囲がランダム生成の境界になります。

指定方法の例を見てみましょう。

```{code-cell} ipython3
import jijmodeling as jm

problem = jm.Problem("my problem")
x = problem.BinaryVar("x")
A = problem.Natural("A")
B = problem.Natural("B")
problem += A * x + B

problem.generate_random_dataset(default={"value": range(1, 10)})
```

上記の例では、`options`がないため、 `A`と`B`の値の生成時は、`default`が参照されます。{py:class}`range <range>`の区間内でそれぞれ別の値が生成されます。

今回使った Python 組み込みの {py:class}`range(lb, ub) <range>` は、`lb` **以上**かつ `ub` **未満**の区間を表します（つまり、`range(1,4)` の場合、$1$、$2$、$3$は含まれ、$4$は含まれません）。
{py:mod}`jijmodeling.generation` では、 開区間の{py:func}`jijmodeling.generation.open`や左有界（上界が無限大）の{py:func}`jijmodeling.generation.at_least`など、違うスタイルの範囲を定義するための関数を提供しています。
Python 組み込みの {py:class}`range <range>` は {py:func}`jijmodeling.generation.closed_open`と同じになります。

生成値の範囲は `value` で与えられた区間に収まり、なおかつ対応するプレースホルダーの型に一致するものだけが生成されます。
たとえば、自然数のプレースホルダーに対して `(-10, 10)` のような負数を含む範囲を渡しても、生成されるのは $0$ 以上 $10$ 未満の自然数のみです。

`options` には、プレースホルダーの名前をキー、値の生成方法を値とする Python 辞書を渡します。
以下では、具体的な `options` の指定方法の例を見ていきます。

対象のプレースホルダーがスカラーの場合は`value`オプションのみで十分です：

```{code-cell} ipython3
problem.generate_random_dataset(default={"value": range(1, 10)}, options={"A": {"value": range(50, 100)}})
```

このコードでは、`options`を通じて`"A"`の値の範囲を指定しています。`"B"`は`options`で指定していないため、前述の通り`default`を参照しています。もちろん、次のようにどちらも`options`で指定することも可能です。

```{code-cell} ipython3
problem.generate_random_dataset(options = {"A": {"value": range(50, 100)}, "B": {"value": range(1, 10)}})
```

## プレースホルダーの配列

プレースホルダーの配列についても、値の範囲はスカラーと同様 `value` により指定しますが、配列のシェイプについては `shape` の指定状況に応じて利用できる設定項目が異なります。

プレースホルダーの`shape`が完全に定義されている場合、その`shape`に即した配列が生成されるため、要素数を指定する必要はありません：

```{code-cell} ipython3
problem = jm.Problem("my problem")
# この例では、数値の10にしているが、shapeをプレースホルダーにしても問題ありません。
x = problem.BinaryVar("x", shape=10)
A = problem.Natural("A", shape=10)
problem += jm.sum(10, lambda i: A[i] * x[i])

problem.generate_random_dataset(options={"A": {"value": range(1,10)}})
```

`shape`が部分的にしか定義されていない場合は、配列の要素数を`size`キーで指定できます。
`size`の指定は任意であり、省略した場合は、`shape`で長さが決まっていない軸に既定の `range(1, 6)`（$1$ 以上 $6$ 未満の範囲）が使われます。
`size`は要素数を決めるものなので自然数でなければなりませんが、`value`と同様の方法でその範囲を指定できます。
特に、各軸の長さがランダムな配列も生成することができます。
以下の例では、$A$ は長さが $1$ 以上 $10$ 未満のランダムな一次元配列として生成されます：

```{code-cell} ipython3
problem = jm.Problem("my problem")
A = problem.Float("A", ndim=1)
N = A.len_at(0)
x = problem.BinaryVar("x", shape=(N,))

problem += jm.sum(N, lambda i: A[i] * x[i])

problem.generate_random_dataset(
    options={
        "A": {"value": range(-10, 10), "size": range(1,10),}
    },
)
```

`shape`の一部が未指定のプレースホルダーの場合（たとえば`shape=(None, 10)`など）、要素数が未指定になっている次元はそれぞれ`size`を参照して要素数を決めます。
ランダム生成時には `shape` の情報が優先されるため、長さが指定された軸の長さについては、`size` オプションは影響しません。

+++

## カテゴリーラベルと辞書

カテゴリーラベルに対しては、その厳密な要素のリストを `keys` に持つ辞書として与えてやることで値が固定できます。
以下は、カテゴリーラベル`C`を集合 $\{ X, Y, Z \}$ として定義しています：

```{code-cell} ipython3
problem = jm.Problem("my problem")
C = problem.CategoryLabel("C")
A = problem.Natural("A", dict_keys=C)
x = problem.BinaryVar("x", dict_keys=C)
problem += jm.sum(C, lambda i: A[i] * x[i])

problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={"C": {"keys": ["X", "Y", "Z"]}},
)
```

略記法として、単にリストそのものを渡すこともできます：

```{code-cell} ipython3
problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={"C": ["X", "Y", "Z"]},
)
```

`C` をキーの成分に持つ辞書型プレースホルダーについては、`C` から自動的にキーが定まります。
`C` のうち現れるものを制限したい場合は、各プレースホルダーの`keys`で指定することができます。

カテゴリーラベルの具体的な要素は指定せずに要素数だけを指定したい場合は、`size` をキーに持つ辞書を渡すことで指定できます。
カテゴリーラベルの `size` パラメータも、配列の `size` と同様の記法で区間や定数で指定できます。

次の例では、`C` はちょうど$5$つの要素を持つカテゴリーラベルとなります：

```{code-cell} ipython3
problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={"C": {"size": 5}},
)
```

一方、 $3$ 個以上 $10$ 個未満の要素を持つようにしたい場合は次のようにします：

```{code-cell} ipython3
problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={"C": {"size": range(3, 10)}},
)
```

なお、問題にカテゴリーラベルがある場合、`options` にそのカテゴリーラベルの項目を必ず含める必要があります。
項目がないとエラーになり、`default` 引数で代用することもできません。
ただし、その項目の中では `options={"C": {}}` のように `keys` も `size` も省略できます。
どちらも省略した場合は、要素数が既定の `range(1, 6)`（$1$ 以上 $6$ 未満の範囲）からランダムに決まり、ラベルが自動で生成されます。

`PartialDict` を含め、デフォルトではすべての辞書型プレースホルダーで全域に対して値を生成します。
`PartialDict` のキーを制限したいときは、そのプレースホルダーのオプションに追加で`keys`か`size`を渡す必要があります。
たとえば、`C`がキー集合になっているプレースホルダー `D`（`PartialDict`）のキーを制限する場合は、次のように書きます。

```{code-cell} ipython3
D = problem.PartialDict("D", dtype=float, dict_keys=C)

problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={
        "C": {"keys": ["X", "Y", "Z"]},
        "D": {"keys": ["X", "Y"], "value": range(10, 100)},
    },
)
```

上記はカテゴリーラベルに`keys`を設定している時のみ使える書き方で、`"D"`の`keys`がキー集合の部分集合になっていないとエラーになるのでご注意ください。

一方、プレースホルダーのオプションに`size`を指定すると、キー集合の中からその数だけキーが任意に選ばれます。
この方法であれば、カテゴリーラベルがどのように定義されていても構いません。

```{code-cell} ipython3
# キーが 1 個か 2 個選ばれる場合
problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={
        "C": {"keys": ["X", "Y", "Z"]},
        "D": {"size": range(1, 3), "value": range(10, 100)},
    },
)
```

```{code-cell} ipython3
# キーが 1 個から 4 個選ばれる場合
problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={
        "C": {"size": range(3, 10)},
        "D": {"size": range(1, 5), "value": range(10, 100)},
    },
)
```
