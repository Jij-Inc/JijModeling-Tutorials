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

### Feature 1

+++

## Bugfixes

+++

### Bugfix 1: Fix subscripts and index ranges in the $\LaTeX$ output of `sum()` on expressions

Fixed several issues in the $\LaTeX$ output of reductions such as `sum()` and `prod()` when they are applied to an expression like `a * x` rather than to a single variable.
Only the display was affected; the models themselves worked correctly.

Subscripts were sometimes attached to the whole expression instead of to each operand.
This happened, for example, when only one of the operands was declared with an explicit length.
The objective function below was previously displayed as $\sum_{i=0}^{N-1}{(a\cdot x)}_{i}$; starting with this release, each operand has its own subscript:

```{code-cell} ipython3
import jijmodeling as jm

problem = jm.Problem("problem")
a = problem.Float("a", ndim=1)
N = problem.NamedExpr("N", a.len_at(0))
x = problem.BinaryVar("x", shape=(N,))
problem += (a * x).sum()
problem
```

When none of the operands has an explicit length, as in `(a * b).sum()` with both declared with `ndim=1`, the sum was previously displayed with an abstract index as $\sum_{\vec{\imath}}{(a\cdot b)}_{\vec{\imath}}$.
It is now displayed with a concrete range, whose upper end is given by `len_at` of one of the operands.

For a dictionary declared with `partial_dict=True`, the index range was displayed as the keys of the whole expression, such as $\mathtt{keys}(2b)$.
It is now displayed as the keys of the dictionary itself:

```{code-cell} ipython3
import jijmodeling as jm

problem = jm.Problem("problem")
N = problem.Natural("N")
K = problem.CategoryLabel("K")
b = problem.Float("b", dict_keys=(K, N), partial_dict=True)
problem.NamedExpr("E", (2 * b).sum())
```

## Other Changes

- Change 1
