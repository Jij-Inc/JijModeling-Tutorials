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


## その他の変更

- 変更 1：
