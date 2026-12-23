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
Each instance contains the named functions for the expressions marked to be saved, with no duplicates, and `extract_named_functions` returns the correct values.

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

In addition, starting with this release, if the expressions with `save_in_ommx=True` do not match between the `Problem` passed to `eval_problem` and the `Compiler`, `eval_problem` raises `ModelingError` ({external+api_reference:doc}`E-CE0023 <error_codes/error/E-CE0023>`) without evaluating anything.
A mismatch occurs when an expression marked to be saved exists only in the `Problem`, exists only in the `Compiler`, or has the same name with a different definition.
The error message lists the names of the affected expressions grouped into these three categories.
Even if this exception is raised, you can continue using the `Compiler` as is.

Because a `Compiler` holds the contents of the `Problem` as it was when created, adding an expression with `save_in_ommx=True` to the same `Problem` after creating the `Compiler` and then evaluating it also counts as a mismatch.
On the other hand, differences in `description` alone, or differences in expressions without `save_in_ommx=True` by themselves, do not raise this exception.
However, if an expression referenced by a saved expression changes in type or shape, the saved expression is treated as having a different definition and raises this exception.
Even when the referenced expression keeps the same type and shape and no exception is raised, the saved expression is still evaluated using the definition from when the `Compiler` was created, as in earlier releases.
Because `Problem.eval` creates a new `Compiler` on every call, this exception does not occur with `Problem.eval` either.

Previously, when the `Problem` had fewer expressions marked to be saved than the `Compiler`, evaluation succeeded without raising an exception.
When an expression had the same name with a different definition, evaluation also succeeded without raising an exception, and the definition from when the `Compiler` was created was saved as the named function instead of the definition in the passed `Problem`.
On the other hand, when the `Problem` had more expressions marked to be saved than the `Compiler` (including when an expression was added after creating the `Compiler`), `PanicException` was raised, which cannot be caught with `except Exception`.

If your code is affected by this change and you do not need IDs to match the previous `Compiler`, create a new `Compiler` from the `Problem` you want to evaluate.
If you need IDs to match across multiple `Problem`s, use the same names and definitions for expressions with `save_in_ommx=True` across all of them and reuse the same `Compiler`.

## Other Changes

- Change 1
