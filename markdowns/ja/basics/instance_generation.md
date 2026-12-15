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

# インスタンスの生成

{doc}`前章 <objective_and_constraints>`までで数理モデルの一通りの定式化方法を学んできました。
本章では、いよいよ数理モデルを OMMX インスタンスへとコンパイルし、OMMX Adapter を経由して問題を解くまでの流れを説明します。

:::{figure} ../images/model-and-instance-illustrated.svg
:alt: 記号的に記述された数理モデルに「インスタンスデータ」を入力すると、ソルバーへの入力データ（＝インスタンス）が生成される
:name: modeling-workflow
:width: 75%

インスタンスデータ生成までの流れ
:::

{numref}`図%s <modeling-workflow>` にモデルからインスタンスを得るまでの流れを再掲しました。
これに沿って、インスタンスデータの用意とコンパイルの順に説明します。

以下では、次のシナジーボーナスつきのナップサック問題を例に説明します。

```{code-cell} ipython3
import jijmodeling as jm


@jm.Problem.define("Knapsack with Synergy", sense=jm.ProblemSense.MAXIMIZE)
def problem(problem: jm.DecoratedProblem):
    N = problem.Natural()
    W = problem.Float(description="Weight limit of the problem")
    v = problem.Float(shape=(N,), description="Values of the items")
    w = problem.Float(shape=(N,), description="Weights of the items")
    s = problem.PartialDict(
        dtype=float, dict_keys=(N, N), description="Synergy bonus between items"
    )
    x = problem.BinaryVar(shape=(N,), description="Item selection variables")

    problem += jm.sum(v[i] * x[i] for i in N)
    problem += jm.sum(s[i, j] * x[i] * x[j] for i, j in s.keys())

    problem += problem.Constraint("weight", jm.sum(w[i] * x[i] for i in N) <= W)


problem
```

## インスタンスデータの用意

各プレースホルダーとカテゴリーラベルに対応するデータを用意する必要があります。
現在各データの仕様は以下のようになります：

| プレースホルダーの種類 | 対応する Python のデータ型 |
| ------------------ | ----------------------- |
| 単体のプレースホルダー | 値の型に一致する Python の数値やタプル |
| プレースホルダーの配列 | 値の型に一致する Python の（多重）リストまたは{py:class}`NumPy 配列 <numpy.ndarray>` |
| プレースホルダーの辞書 | 値の型に一致する Python の{py:class}`辞書 <dict>` |
| カテゴリーラベル | 重複のない数値または文字列からなる Python のリスト |

また、配列のシェイプや辞書の全域性に関する制約を満たすようにデータを与える必要があります。
現時点においては、辞書のデータを配列として与えることはできないので注意してください。

インスタンスデータは、これらをそれぞれの変数名に対応させた Python の辞書として用意します。
それでは、`problem` に対するインスタンスデータを用意してみましょう。

```{code-cell} ipython3
import random
import numpy as np

random.seed(42)
N_data = 10
W_data = random.randint(10, 75)
v_data = [random.uniform(1, 20) for _ in range(N_data)]
w_data = np.array([random.uniform(1, 15) for _ in range(N_data)])  # NumPy 配列も可
s_data = {(1, 2): 5.0, (1, 4): 3.0, (2, 9): 5.0, (3, 5): 10}

instance_data = {"N": N_data, "W": W_data, "v": v_data, "w": w_data, "s": s_data}
```

:::{admonition} インスタンスデータのランダム生成
:class: tip

{py:meth}`Problem.generate_random_dataset <jijmodeling.Problem.generate_random_dataset>` メソッドや
{py:meth}`Problem.generate_random_instance <jijmodeling.Problem.generate_random_instance>` メソッドを使うと、ランダムなインスタンスデータを生成できます。
詳しい使い方は、発展的な話題として {doc}`../advanced/generation` で紹介しています。
:::

+++

## インスタンスへのコンパイル

モデルとインスタンスデータが用意できたら、いよいよ OMMX インスタンスへのコンパイルを行います。
一番簡単な方法は、{py:meth}`Problem.eval() <jijmodeling.Problem.eval>` メソッドを使う方法です：

```{code-cell} ipython3
from ommx import ConstraintID

instance1 = problem.eval(instance_data)
```

まず、こうして生成されたインスタンスの決定変数一覧を取得してみましょう。

```{code-cell} ipython3
instance1.decision_variables_df()
```

続いて、制約条件の一覧を確認してみましょう。
制約条件一覧を pandas の `DataFrame` として取得する {py:meth}`ommx.Instance.constraints_df` メソッドでは、一覧表示する制約の種類を必須のキーワード引数 `kind`（{py:class}`ommx.ConstraintKind`）で指定します。
これは、制約の種類により表を構成する列が異なり、1 つの表にはまとめられないためです。
`ConstraintKind.Regular` は通常の等式・不等式制約を表し、ほかに特殊制約として `ConstraintKind.OneHot` や `ConstraintKind.Sos1` などがあります（具体的な種類は {py:class}`OMMX の API Reference <ommx.ConstraintKind>` を参照してください）。
インスタンスで有効化されている制約の種類は {py:attr}`active_constraint_kinds <ommx.Instance.active_constraint_kinds>` により取得できるので、それを用いて種類別に一覧を表示してみましょう。

```{code-cell} ipython3
for kind in instance1.active_constraint_kinds:
    print(repr(kind))
    display(instance1.constraints_df(kind=kind))
```

ここでは通常の不等式制約条件のみだったことがわかります。

:::{tip}
OMMX のインスタンスから決定変数や制約の一覧を取得する方法は 2 つあり、用途に応じて使い分けます。

- Jupyter で表として表示したり pandas で加工したりしたい場合は、{py:meth}`decision_variables_df <ommx.Instance.decision_variables_df>` や {py:meth}`constraints_df <ommx.Instance.constraints_df>` で `pandas.DataFrame` として取得します。制約の場合は、上述の通り `kind` により取得したい制約の種類を指定する必要があります。
- 決定変数や制約をプログラムで処理したい場合は、{py:attr}`decision_variables <ommx.Instance.decision_variables>` や {py:attr}`constraints <ommx.Instance.constraints>` プロパティを使います。制約については、`kind` を指定せずにすべての種類の制約を辞書のような {py:class}`ommx.ConstraintCollection`（キーは制約の ID、値は種類ごとに異なるクラスのオブジェクト）として取得でき、クラスで場合分けして扱えます。

この使い分けは {py:class}`ommx.Solution` や {py:class}`ommx.SampleSet` でも同様です。
:::

最後に目的関数を確認してみましょう。

```{code-cell} ipython3
instance1.objective
```

{py:meth}`Problem.eval() <jijmodeling.Problem.eval>` は実際には {py:meth}`Compiler.from_problem() <jijmodeling.Compiler.from_problem>` メソッドと {py:meth}`Compiler.eval_problem() <jijmodeling.Compiler.eval_problem>` メソッドを内部で呼び出しており、上記の `instance1` の生成は以下のように書くのと同値です：

```{code-cell} ipython3
compiler = jm.Compiler.from_problem(problem, instance_data)
instance2 = compiler.eval_problem(problem)

assert instance1.objective.almost_equal(instance2.objective)
assert len(instance1.constraints) == 1
assert len(instance2.constraints) == 1
constraint1 = instance1.constraints[ConstraintID(0)]
constraint2 = instance2.constraints[ConstraintID(0)]
assert constraint2.equality == constraint1.equality
assert constraint2.function.almost_equal(constraint1.function)
```

:::{admonition} 何故問題を二回渡す必要があるのか？
:class: note

上の例では、{py:meth}`~jijmodeling.Compiler.from_problem` と {py:meth}`~jijmodeling.Compiler.eval_problem` の両方に `problem` 問題を渡しています。
これは一見無駄に見えますが、それぞれ以下のように別々の役割を持っています：

{py:meth}`~jijmodeling.Compiler.from_problem` の第 1 引数の {py:class}`~jijmodeling.Problem` オブジェクト
:    {py:class}`~jijmodeling.Compiler` が評価時に用いる決定変数の型の情報などを取得するのに使われています。
     こうした情報の束を JijModeling では {py:class}`~jijmodeling.Namespace` と呼びます。
     実際には {py:class}`~jijmodeling.Problem` が保持している {py:class}`~jijmodeling.Namespace` オブジェクトを {py:meth}`~jijmodeling.Problem.namespace` プロパティにより取得し、それを使って {py:meth}`Compiler の構築子 <jijmodeling.Compiler.__new__>` を呼ぶ形になっています。

{py:meth}`~jijmodeling.Compiler.eval_problem` の第 1 引数の {py:class}`~jijmodeling.Problem` オブジェクト
:    インスタンスにコンパイルしたい {py:class}`~jijmodeling.Problem` オブジェクトを指定します。
     {py:class}`~jijmodeling.Compiler` オブジェクトは特定の {py:class}`~jijmodeling.Problem` に限定されたものではなく、決定変数やプレースホルダーが一致しているような複数の {py:class}`~jijmodeling.Problem` オブジェクトに対して使い回すことができるため、このような形になっています。
:::

単純に {py:class}`~jijmodeling.Problem` をインスタンスにコンパイルするだけであれば {py:meth}`Problem.eval() <jijmodeling.Problem.eval>` メソッドを使うのが手軽ですが、 {py:class}`~jijmodeling.Compiler` オブジェクトは {py:meth}`~jijmodeling.Compiler.get_constraint_id_by_name` や {py:meth}`~jijmodeling.Compiler.get_decision_variable_by_name` メソッドなどを使ってモデルの制約条件や決定変数の OMMX 側での ID の情報を取得することもできます。

また、{py:class}`~jijmodeling.Compiler` はインスタンスへのコンパイル以外にも、以下のように {py:meth}`~jijmodeling.Compiler.eval_function` メソッドで個別のスカラー関数式を OMMX の {py:class}`~ommx.Function` オブジェクトに評価したり、{py:meth}`~jijmodeling.Compiler.eval_constraints` により個別の制約条件を（Problem に登録せずに）OMMX の {py:class}`~ommx.Constraint` オブジェクトに評価したりすることもできます。
以下は `problem` 問題の決定変数を使った関数式を評価している例です：

```{code-cell} ipython3
x_ = problem.decision_vars["x"]
compiler.eval_function(jm.sum(x_.roll(1) * x_) - 1)
```

{py:meth}`eval_function <jijmodeling.Compiler.eval_function>` や {py:meth}`eval_constraints <jijmodeling.Compiler.eval_constraints>` メソッドはデバッグに使える他、コンパイル後の {py:class}`ommx.Instance` を変形する用途などに利用できます。

また、一度作成した Compiler は、プレースホルダーと決定変数を共有する複数のモデルに対して使い回すことができ、**決定変数や制約条件の ID の対応関係も保存**されます。
この機能は、同じパラメーターを持ちつつ制約条件や目的関数を変化させた複数のモデルを同時にコンパイルし、結果を比較する用途などに便利です。
逆に、{py:meth}`jijmodeling.Problem.eval` メソッドは毎回新しい {py:class}`~jijmodeling.Compiler` オブジェクトを作成するため、呼び出しの度に ID と決定変数や制約条件の対応関係が変わってしまう可能性があります。
ID の対応関係を保持したい場合、単一の {py:class}`~jijmodeling.Compiler` オブジェクトを作成し {py:meth}`jijmodeling.Compiler.eval_problem` メソッドを呼び出すようにしてください。

:::{admonition} OMMX SDK を用いた問題の変形
:class: tip

OMMX SDK にはコンパイル後の {py:class}`~ommx.Instance` オブジェクトを変形するための様々な機能が用意されています。
たとえば、決定変数の値を固定したり、{py:meth}`ommx.Instance.to_qubo` メソッドなどを使ってペナルティ法を用いて制約つき問題を制約なしの QUBO 問題へと変換したり、といったことが可能です。
こういった機能の詳細については [OMMX の公式ドキュメント](https://jij-inc-ommx.readthedocs-hosted.com/ja/latest/)を御覧ください。
:::

### {py:meth}`eval <jijmodeling.Problem.eval>` や {py:meth}`eval_problem <jijmodeling.Compiler.eval_problem>` のオプション

{py:meth}`Problem.eval() <jijmodeling.Problem.eval>` や {py:meth}`Compiler.eval_problem() <jijmodeling.Compiler.eval_problem>` メソッドは、どちらも以下の共通のキーワード限定引数を渡すことで挙動を制御できるようになっています：

`prune_unused_vars: bool`
:    `True` に設定すると、デフォルトでは目的関数や制約条件に現れる決定変数のみが {py:class}`~ommx.Instance` に登録されるようになります。
     デフォルト値は `False` であり、モデル中に現れない決定変数も登録されるようになっています。

`constraint_detection: Optional[ConstraintDetectionConfig | bool] = None`
:    JijModeling には制約条件の構造を検知して OMMX インスタンスに反映させることで、OMMX Adapter がより効率的にソルバーを呼び出せるようになっています。
     この検出機能はデフォルトで有効になっていますが、現状最大数秒程度のコンパイル時のオーバーヘッドがかかります。
     このオプションに {py:class}`~jijmodeling.ConstraintDetectionConfig` オブジェクトを渡してやることで、検出する制約条件の種類を指定したり、振る舞いに関するパラメーターを調整したりすることができます。
     また、`False` を渡すことで検出機能じたいを無効化できます。

:::{admonition} 制約検出の診断ログ
:class: tip

環境変数 `JIJMODELING_LOG` を設定してから `jijmodeling` を読み込むと、JijModeling の内部のログが標準エラー出力に出力されます。
値には、ログを出力するコンポーネントとそのレベルを `コンポーネント=レベル` の形で、カンマ区切りで指定します。
たとえば次のように実行すると、制約検出が見つけた制約条件の候補の数と、そのうち OMMX の特殊制約（One-hot 制約や SOS1 制約）として採用された数と採用されなかった数が出力されます。

```bash
JIJMODELING_LOG=jijmodeling_ommx_compiler=debug python my_model.py
```

レベルを `trace` にすると、候補ごとに、採用されたかどうかと、採用されなかった場合はその理由が出力されます。

`jijmodeling_constraint_detection=debug` を指定すると、制約検出の各段階にかかった時間も出力されます。
コンポーネントの代わりに、`jijmodeling_ommx_compiler::compiler::logging` のようにその中のモジュールも指定できます。
また、コンポーネントの代わりに `[constraint_detection]` や `[promotion]` を指定すると、JijModeling が制約を検出している間や、OMMX に昇格させている間に出力された、すべてのコンポーネントのログが出力されます。たとえば `JIJMODELING_LOG=[constraint_detection]=debug` のように指定します。
`JIJMODELING_LOG_FORMAT=json` を併せて設定すると、各ログが一行の JSON として出力されます。
:::

## インスタンスの求解

OMMX インスタンスが得られたら、あとは OMMX Adapter を使ってソルバーで解くだけです。
以下では、SCIP アダプターを使って解く例を示します：

```{code-cell} ipython3
from ommx_pyscipopt_adapter import OMMXPySCIPOptAdapter

# SCIPを介して問題を解き、ommx.Solutionとして解を取得
solution = OMMXPySCIPOptAdapter.solve(instance1)

print(f"目的関数の最適値: {solution.objective}")

solution.decision_variables_df()[["name", "subscripts", "value"]]
```

OMMX Adapter の詳しい利用方法については、OMMX ドキュメントの {external+ommx_doc:doc}`book/transform_and_solve` の章を参照してください。
また、SCIP だけでなく{external+ommx_doc:doc}`さまざまなソルバーに対する OMMX Adapter <api/adapters>`が用意されており、同様の手順で利用することができます。

:::{admonition} OMMX SDK の名寄せ機能は文字列キーでの参照に未対応
:class: important

OMMX SDK の {py:class}`~ommx.Solution` オブジェクトには、決定変数の値や制約の違反量を名前から名寄せする {py:meth}`~ommx.Solution.extract_decision_variables` や {py:meth}`~ommx.Solution.extract_constraints` メソッドが用意されています。
しかし、これらのメソッドが返す辞書のキーは整数のタプルであり、辞書やカテゴリーラベルを使ったモデルで指定した文字列キーではないため、モデルの文字列キーで値を参照することはできません。
モデルのキーを使って値を取得したい場合は、JijModeling の {py:meth}`Compiler.get_constraint_id_by_name() <jijmodeling.Compiler.get_constraint_id_by_name>` や {py:meth}`Compiler.get_decision_variable_by_name() <jijmodeling.Compiler.get_decision_variable_by_name>` メソッドを呼び出してコンパイラから ID との対応を取得し、その ID を {py:meth}`ommx.Solution.get_constraint_value` や {py:meth}`ommx.Solution.get_decision_variable_by_id` メソッドに渡して値を取得するようにしてください。
:::
