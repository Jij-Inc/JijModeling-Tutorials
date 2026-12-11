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

# JijModeling X.XX.X Release Notes

+++

## Feature Enhancements

+++

### Feature 1: Square roots in $\LaTeX$ output

Starting with this release, powers with an exponent of `0.5` are now displayed as square roots in $\LaTeX$ output, the same as {py:func}`jm.sqrt <jijmodeling.sqrt>`.

```{code-cell} ipython3
import jijmodeling as jm

problem = jm.Problem("Square root example")
N = problem.Natural("N")
a = problem.Float("a", shape=(N,))
x = problem.ContinuousVar("x", shape=(N,), lower_bound=0, upper_bound=10)
problem += jm.sum(N, lambda i: (a[i] * x[i]) ** 0.5)
problem
```

## Bugfixes

+++

### Bugfix 1: Random data generation is now reproducible for a given seed

Fixed an issue where {py:meth}`Problem.generate_random_dataset <jijmodeling.Problem.generate_random_dataset>` and {py:meth}`Problem.generate_random_instance <jijmodeling.Problem.generate_random_instance>` could return different data for the same seed.
The generated values depended on the order in which placeholders and category labels were processed internally, and this order could change every time the model was built.
Calling the method repeatedly on the same `Problem` object returned the same data, but building the same model again, or running the same script in a new process, could produce different values.

Starting with this release, the same model definition, options, and seed always produce the same data.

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

Note that for a given seed, this release may generate different values than earlier releases did.


## Other Changes

- Change 1
