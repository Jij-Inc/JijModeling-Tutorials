---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.19.8
kernelspec:
  display_name: jijmodeling-tutorial
  language: python
  name: python3
---

# OpenJijで最適化問題を解く

`jijmodeling` の使い方を理解するために、このページではナップサック問題を解いてみましょう。ただし、`jijmodeling` は数理モデルを記述するためのツールであるため、単独では最適化問題を解くことはできません。なので、数理最適化サンプラー[OpenJij](https://tutorial.openjij.org/ja/intro.html)と組み合わせて解くこととします。

`jijmodeling` と OpenJij を組み合わせて使うには、 `ommx-openjij-adapter` ([GitHub](https://github.com/Jij-Inc/ommx/tree/main/python/ommx-openjij-adapter), [PyPI](https://pypi.org/project/ommx-openjij-adapter/)) という Python パッケージをインストールする必要があります。以下のコマンドでインストールしてください。

```bash
pip install ommx-openjij-adapter
```

+++

## 問題設定

ナップサック問題は以下のように数理モデルとして定式化することができます：

$$
\begin{align*}
\mathrm{maximize} \quad & \sum_{i=0}^{N-1} v_i x_i \\
\mathrm{s.t.} \quad & \sum_{i=0}^{N-1} w_i x_i \leq W, \\
& x_{i} \in \{ 0, 1\} 
\end{align*}
$$

:::{hint}
ナップサック問題の定式化について詳しく知りたい場合は [JijZeptチュートリアル](https://jij-inc.github.io/JijZept-Tutorials/ja/src/02_knapsack.html) を参照してください。
:::

この数理モデルにあるそれぞれのパラメーターの意味は以下の通りです：

| パラメーター | 説明 |
| --- | --- |
| $N$ |	アイテムの総数 |
| $v_{i}$ | アイテム $i$ の価値 |
| $w_{i}$ | アイテム $i$ の重さ |
| $W$ | ナップサックの耐荷重 |

今回の説明では、上記の数理モデルのパラメーター $v_{i}, w_{i}, W$ に、次の値を入力して得られる[インスタンス](what_is_instance_openjij)を解くことを考えます：

| パラメーター | 値 |
| --- | --- |
| $v_{i}$ | `[10, 13, 18, 31, 7, 15]` |
| $w_{i}$ | `[11, 15, 20, 35, 10, 33]` |
| $W$ | `47` |

(what_is_instance_openjij)=
:::{admonition} インスタンスとは
`jijmodeling` では、数理モデルのパラメーターの具体的な値を格納した辞書を"インスタンスデータ"と呼び、数理モデルのパラメーターに具体的な値を入れたものを”インスタンス”と呼んでいます。
:::

+++

## インスタンスの生成手順

`jijmodeling` を使うと、ソルバーに入力するためのインスタンスを次の 3 ステップで生成できます：

1. ナップサック問題を定式化する
2. インスタンスデータを用意する
3. インスタンスを生成する

:::{figure} ../images/model-and-instance-illustrated.svg
:alt: Diagram of the process to generate an instance from a mathematical model
:::

+++

### Step1. ナップサック問題を定式化する

`jijmodeling` を使用してナップサック問題を定式化すると、以下の Python コードになります：

```{code-cell} ipython3
import jijmodeling as jm

@jm.Problem.define("Knapsack", sense=jm.ProblemSense.MAXIMIZE)
def knapsack_problem(problem: jm.DecoratedProblem):
    # アイテムの総数
    N = problem.Natural("N")
    # アイテムの価値
    v = problem.Natural("v", shape=N)
    # アイテムの重さ
    w = problem.Natural("w", shape=N)
    # ナップサックの耐荷重
    W = problem.Natural("W")
    # アイテムiをナップサックに入れる場合は1, 入れない場合は0を取る決定変数
    x = problem.BinaryVar("x", shape=(N,)) 

    # 目的関数
    problem += jm.sum(v[i] * x[i] for i in N)
    # 制約条件: ナップサックの耐荷重を超えない
    problem += problem.Constraint("重量制限", jm.sum(w[i] * x[i] for i in N) <= W)

knapsack_problem
```

:::{hint}
`jijmodeling` での定式化の方法について詳しく知りたい場合は[JijModelingの基本](../basics/overview)を参照してください。
:::

+++

### Step2. インスタンスデータを用意する

次に、Step1 で定式化した数理モデルのパラメーター $v_i, w_i, W$ のインスタンスデータを用意します。

```{code-cell} ipython3
instance_data = {
    "N": 6,
    "v": [10, 13, 18, 31, 7, 15],  # アイテムの価値のデータ
    "w": [11, 15, 20, 35, 10, 33], # アイテムの重さのデータ
    "W": 47,                       # ナップサックの耐荷重のデータ
}
```

### Step3. インスタンスに変換する

最後に、定式化した数理モデルと用意したインスタンスデータを用いてインスタンスを生成しましょう。

```{code-cell} ipython3
instance = knapsack_problem.eval(instance_data)
```

:::{hint}
{py:meth}`Problem.eval <jijmodeling.Problem.eval>` の返却値は {py:class}`ommx.Instance` オブジェクトです。詳しくは{doc}`../basics/instance_generation` や {external+ommx_doc:doc}`book/transform_and_solve` を参照してください。
:::

+++

## 最適化問題を解く

では、Step3 で得られたインスタンスを OpenJij のシミュレーテッドアニーリングで解いてみましょう。

```{code-cell} ipython3
from ommx import FixedPenaltyPreparation
from ommx_openjij_adapter import OMMXOpenJijSAAdapter

# ペナルティ法の重みを指定する
policy = OMMXOpenJijSAAdapter.recommended_preparation_policy()
policy.fixed_penalty = FixedPenaltyPreparation.uniform_penalty_method_with_fixed_weight(
    weight=1.6
)

# インスタンスをOpenJijに渡せる形式へ変換する
instance.prepare(OMMXOpenJijSAAdapter.INPUT_CLASS, policy)

# OpenJijを介して問題を解き、ommx.Solutionとして解を取得
solution = OMMXOpenJijSAAdapter.solve_without_preparation(
    instance,
    num_reads=100,
    num_sweeps=10,
)
```

まず {py:meth}`OMMXOpenJijSAAdapter.recommended_preparation_policy <ommx_openjij_adapter.OMMXOpenJijSAAdapter.recommended_preparation_policy>` で、OpenJij が受け取れる QUBO/HUBO 形式（バイナリ変数・最小化する多項式の目的関数・制約なし、`OMMXOpenJijSAAdapter.INPUT_CLASS`）へ変換するための推奨 {py:class}`ommx.PreparationPolicy` を取得します。
推奨ポリシーではペナルティ法の重みが未設定のため、制約を持つこのインスタンスでは `policy.fixed_penalty` に {py:meth}`FixedPenaltyPreparation.uniform_penalty_method_with_fixed_weight <ommx.FixedPenaltyPreparation.uniform_penalty_method_with_fixed_weight>` で一律 1.6 の重みを指定しています。
次に、{py:meth}`prepare <ommx.Instance.prepare>` を呼び出し、ペナルティ法やログエンコーディングなどで `instance` 自体をその場で QUBO/HUBO 形式へ変換します。
最後に {py:meth}`OMMXOpenJijSAAdapter.solve_without_preparation <ommx_openjij_adapter.OMMXOpenJijSAAdapter.solve_without_preparation>` で変換済みのインスタンスに対してシミュレーテッドアニーリングを実行し、最良の実行可能解を {py:class}`ommx.Solution` として取得します。
:::{tip}
{py:meth}`prepare <ommx.Instance.prepare>` は `instance` 自体をその場で変換するため、ペナルティ法の重みを変えるなどしてインスタンスを使い回す場合は、変換前に `copy.copy(instance)` でコピーを取ってください。
:::

また、得られた解は {py:meth}`decision_variables_df <ommx.Solution.decision_variables_df>` メソッドを使うことで `pandas.DataFrame` オブジェクトとして確認することができます:

```{code-cell} ipython3
df = solution.decision_variables_df()
df[df["name"] == "x"][["name", "subscripts", "value"]]
```

:::{note}
{py:meth}`prepare <ommx.Instance.prepare>` による QUBO/HUBO 形式への変換では、`instance` に決定変数が追加されたり、目的関数が変化したりします。
この例では、変換前の `instance` にあった 6 個の決定変数 `x` と 1 個の有効な制約が、変換後の `instance` では 13 個の決定変数と有効な制約なしになり、目的関数も最大化する線形関数から最小化する二次関数に変化しています。
追加された 7 個の決定変数（`ommx.slack` が 1 個、`ommx.log_encode` が 6 個）も `solution.decision_variables_df()` に含まれるため、上記のように `name` が `x` の行に絞り込んでいます。
:::

+++

:::{hint}
`OMMXOpenJijSAAdapter.solve_without_preparation` の返却値は {py:class}`ommx.Solution` オブジェクトです。詳しくは {external+ommx_doc:doc}`book/evaluate_and_interpret` を参照してください。
:::
