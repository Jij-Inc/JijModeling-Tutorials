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

### Bugfix 2: Repeated evaluations with the same Compiler no longer duplicate named functions or return wrong IDs

Fixed an issue where calling {py:meth}`Compiler.eval_problem <jijmodeling.Compiler.eval_problem>` repeatedly on the same {py:class}`~jijmodeling.Compiler` duplicated {py:class}`ommx.NamedFunction` entries saved via {py:meth}`~jijmodeling.Problem.NamedExpr` with `save_in_ommx=True` and could cause {py:meth}`Compiler.get_named_function_id_by_name <jijmodeling.Compiler.get_named_function_id_by_name>` to return wrong IDs.
Because {py:meth}`Problem.eval <jijmodeling.Problem.eval>` creates a new `Compiler` on every call, code that only used `Problem.eval` was not affected.

Previously, calling `eval_problem` repeatedly on the same `Compiler` added the saved named functions on every call, so instances from the second call onward contained duplicate named functions for the same expression.
On a solution evaluated from such an instance, calling `extract_named_functions` with the name of a duplicated named function raised an exception.
Evaluating a different `Problem` with the same `Compiler` could also include named functions for expressions that were not in that `Problem`.
In addition, the IDs returned by `get_named_function_id_by_name` changed on every call, and when two or more expressions were saved, it could return the named function ID of a different expression.
Because no exception was raised, you could unknowingly read the value of the wrong expression.

Starting with this release, named function IDs remain the same across calls as long as you use the same `Compiler`, just like decision variable and constraint IDs.
Each instance contains only the named functions for expressions marked to be saved in the evaluated `Problem`, with no duplicates, and `extract_named_functions` returns the correct values.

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

In earlier releases, running this code produced the following output:

```text
[(0, 'cost'), (1, 'weight')]
{(): 0}
[(0, 'cost'), (1, 'weight'), (2, 'weight')]
{(): 1}
```

On the second call, the named function for `weight` was duplicated, and the ID `1` returned for `cost` was actually the ID of `weight`.

## Other Changes

- Change 1
