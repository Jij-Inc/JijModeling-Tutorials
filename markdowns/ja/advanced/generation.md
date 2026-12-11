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

メソッドは２つあり、以下の通りになります。
- {py:meth}`Problem.generate_random_dataset <jijmodeling.Problem.generate_random_dataset>` は、{py:meth}`Problem.eval() <jijmodeling.Problem.eval>` に渡すインスタンスデータを返します。
- {py:meth}`Problem.generate_random_instance <jijmodeling.Problem.generate_random_instance>` は、 同じくデータを生成するが、 OMMX インスタンスとして返します。 {py:meth}`generate_random_dataset <jijmodeling.Problem.generate_random_dataset>`で取得したインスタンスデータをそのまま{py:meth}`Problem.eval() <jijmodeling.Problem.eval>`に渡すのと同じです。

上記メソッドの生成に関する引数は共通で、`default` と `options` と `seed` の３つです。さらに{py:meth}`generate_random_instance <jijmodeling.Problem.generate_random_instance>`は{py:meth}`Problem.eval <jijmodeling.Problem.eval>`の引数にも対応しています（`prune_unused_dec_vars`、`constraint_detection`など）。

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

今回使った Python 組み込みの {py:class}`range <range>` は左閉右開になっています（つまり、 `range(1,4)` の場合、１、２、３が入って、４は入らない）。{py:mod}`jijmodeling.generation` では、 開区間の{py:func}`jijmodeling.generation.open`や左有界（上界が無限大）の{py:func}`jijmodeling.generation.at_least`など、違うスタイルの範囲を定義するための関数を提供しています。 Python 組み込みの {py:class}`range <range>` は {py:func}`jijmodeling.generation.closed_open`と同じになります。

生成された値はプレースホルダーの型に則します。つまり、自然数のプレースホルダーがあった場合、`(-10, 10)` など負数を含む範囲を渡しても、生成されるのは自然数のみです。

それでは、`options`を使って、`A`と`B`に別々の範囲を指定したい場合をみてみましょう。プレースホルダーの名前がキー、値が該当プレースホルダーの生成オプションになります。生成オプションは複数あるので、辞書である必要があります。スカラーの場合は`value`オプションのみで十分です。他のオプションは下記で説明します。

```{code-cell} ipython3
problem.generate_random_dataset(default={"value": range(1, 10)}, options={"A": {"value": range(50, 100)}})
```

このコードでは、`options`を通じて`"A"`の値の範囲を指定しています。`"B"`は`options`で指定していないため、前述の通り`default`を参照しています。もちろん、次のようにどちらも`options`で指定することも可能です。

```{code-cell} ipython3
problem.generate_random_dataset(options = {"A": {"value": range(50, 100)}, "B": {"value": range(1, 10)}})
```

## プレースホルダーの配列

プレースホルダーの配列の値の範囲指定は基本的にスカラーと同じです。プレースホルダーの`shape`が完全に定義された場合、その`shape`に即した配列が生成されます。要素はすべて`value`範囲内となります（`value`指定がない場合、`default`が参照されます）。

```{code-cell} ipython3
problem = jm.Problem("my problem")
# この例では、数値の10にしているが、shapeをプレースホルダーにしても問題ありません。
x = problem.BinaryVar("x", shape=10)
A = problem.Natural("A", shape=10)
problem += jm.sum(10, lambda i: A[i] * x[i])

problem.generate_random_dataset(options={"A": {"value": range(1,10)}})
```

`shape`が完全に定義されていない場合は、配列の要素数を`size`キーで指定する必要があります。`size`は要素数を決めるものなので自然数でなければなりませんが、`value`と同様、範囲指定に対応しています。そのため、配列の要素数がランダムなインスタンスも生成可能です。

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

`shape`の一部が未指定のプレースホルダーの場合（たとえば`shape=(None, 10)`など）、要素数が未指定になっている次元はそれぞれ`size`を参照して要素数を決めます。`shape`の情報が優先されるので、要素数が完全に定義されているプレースホルダーに`size`オプションをつけても意味がありません。

+++

## プレースホルダーの辞書

カテゴリーラベル型をキーとするプレースホルダーの辞書の場合、`options`でそのカテゴリーラベルに該当するキーを定義する必要があります。
以下では、カテゴリーラベル`C`と、`C`をキー集合とする全域辞書`A`および部分辞書（`PartialDict`）`D`を持つ次の問題を例に、`default`と`options`の組み合わせごとにどのような値が生成されるのかを見ていきます。

```{code-cell} ipython3
problem = jm.Problem("my problem")
C = problem.CategoryLabel("C")
A = problem.Natural("A", dict_keys=C)
D = problem.PartialDict("D", dtype=float, dict_keys=C)
x = problem.BinaryVar("x", dict_keys=C)
problem += jm.sum(C, lambda i: A[i] * x[i])
problem += jm.sum(D.keys(), lambda i: D[i] * x[i])
```

### カテゴリーラベルの`keys`でキー集合を指定する

カテゴリーラベルの`keys`オプションに文字列の配列を設定すると、キー集合を明示的に定義できます。たとえば、カテゴリーラベル`C`のキー集合をＸ、Ｙ、Ｚにするには以下のように書きます。

```{code-cell} ipython3
problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={"C": {"keys": ["X", "Y", "Z"]}},
)
```

`C` をキー集合にしている辞書型プレースホルダーは、`keys`に渡された各文字列に対して値を生成します。
`PartialDict`含め、デフォルトで全辞書型プレースホルダーで全域に対して値を生成するということになっているので、上の例では`A`と`D`のどちらもＸ、Ｙ、Ｚすべてに対する値を持っています。

範囲指定はスカラーと配列型と同じで、`default`を渡すか、各プレースホルダーの`options`で指定することができます。次の例では、`A`の値の範囲だけを`options`で指定しています。

```{code-cell} ipython3
problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={"C": {"keys": ["X", "Y", "Z"]}, "A": {"value": range(50, 100)}},
)
```

`A`の値は`options`で指定した範囲から、`options`で指定していない`D`の値は`default`の範囲から生成されます。

### カテゴリーラベルの`size`でキーの数だけを指定する

生成したいインスタンスにとってカテゴリーラベルで実際に使われる文字列がなんでもよいという場合、カテゴリーラベルのオプションに`keys`ではなく、`size`を指定することも可能です（固定値も範囲指定も可）。その場合、その数だけの文字列が適当に生成されます。

```{code-cell} ipython3
problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={"C": {"size": range(3, 10)}},
)
```

### `PartialDict`の`keys`でキーを制限する

`PartialDict`のキーを制限したいときは、そのプレースホルダーのオプションに追加で`keys`か`size`を渡す必要があります。
たとえば、`D`のキーをＸとＹだけに制限するには次のように書きます。

```{code-cell} ipython3
problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={
        "C": {"keys": ["X", "Y", "Z"]},
        "D": {"keys": ["X", "Y"], "value": range(10, 100)},
    },
)
```

上記はカテゴリーラベルに`keys`を設定している時のみ使える書き方で、`"D"`の`keys`がキー集合の部分集合になっていないとエラーになるのでご注意ください。

### `PartialDict`の`size`でキーの数を制限する

一方、プレースホルダーのオプションに`size`を使うことで、キー集合の中からその数だけ任意に選ばれます。この方法だとカテゴリーラベルがどのように定義されても構いません。
次の例では、Ｘ、Ｙ、Ｚの中からキーが１個か２個選ばれます。

```{code-cell} ipython3
problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={
        "C": {"keys": ["X", "Y", "Z"]},
        "D": {"size": range(1, 3), "value": range(10, 100)},
    },
)
```

カテゴリーラベルのキーを`size`で指定している場合も同様です。次の例では、キーが１個から４個選ばれます。

```{code-cell} ipython3
problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={
        "C": {"size": range(3, 10)},
        "D": {"size": range(1, 5), "value": range(10, 100)},
    },
)
```
