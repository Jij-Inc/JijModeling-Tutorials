---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.19.6
kernelspec:
  display_name: .venv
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

### Bugfix 1: Clear error for a name repeated in a comprehension loop target

Fixed an issue where, in the Decorator API, a comprehension whose tuple loop target uses the same name more than once, as in `for _, j, _ in ...`, failed with a type error unrelated to the cause.

For example, the following definition:

```python
@jm.Problem.define("problem")
def problem(problem: jm.DecoratedProblem):
    tasks = problem.Placeholder(dtype=int, ndim=3, jagged=True)
    problem += jm.max(j for _, j, _ in tasks.indices())
```

previously failed with an E-TE0014 error that didn't clearly explain the cause. Starting with this release, the definition is rejected with a syntax error ({external+api_reference:doc}`E-SE0014 <error_codes/error/E-SE0014>`) that names the repeated variable and points at its second occurrence:

```text
error[E-SE0014] The variable `_` appears more than once in the loop target of this comprehension.
```

Previously, the Decorator API silently merged repeated names in a loop target, such as `_`.
Starting with this release, every name, including `_`, is treated as an ordinary variable name, and repeating one is an error.
Every name in one loop target must therefore be distinct, including the names of positions you do not use:

```{code-cell} ipython3
import jijmodeling as jm


@jm.Problem.define("problem")
def problem(problem: jm.DecoratedProblem):
    tasks = problem.Placeholder(dtype=int, ndim=3, jagged=True)
    problem += jm.max(j for _1, j, _2 in tasks.indices())


instance = problem.eval({"tasks": [[[0], [1]]]})
instance.evaluate({}).objective
```

Using the same name in separate `for` clauses of one comprehension is still allowed.

### Bugfix 2: Fix lambda parameters and temporary variables of `for` clauses clashing with other variables

Fixed an issue where lambda parameters and the temporary variables of `for` clauses in comprehensions clashed with already-defined decision variables, category labels, and so on, because the display names of variables were not handled well enough in $\LaTeX$ output and elsewhere.
This issue appeared when, for example, a category label and an index had the same name, or when a model saved with Protobuf was deserialized: the model itself worked correctly, but it was displayed incorrectly in $\LaTeX$ output and in error output.

When names clash, a number is now appended to the name as shown below, so that the clash is avoided:

```{code-cell} ipython3
import jijmodeling as jm

problem = jm.Problem("problem")
L = problem.CategoryLabel("L")
x = problem.BinaryVar("x", dict_keys=L)

jm.sum(L, lambda L: x[L])
```

In addition, because the display names of temporary variables were not stored in Protobuf, the following code was previously displayed as $\sum_{x=0}^{N-1}{x}_{x}$, in which the name of the temporary variable clashed with that of the decision variable $x$.
It is now displayed with appropriate names:

```{code-cell} ipython3
import jijmodeling as jm

problem = jm.Problem("problem")
N = problem.Natural("N")
x = problem.BinaryVar("x", shape=(N,))
problem += jm.sum(N, lambda i: x[i])

deserialized = jm.from_protobuf(jm.to_protobuf(problem))
deserialized.objective
```

Note that Protobuf data serialized by earlier releases does not contain the names of temporary variables, so such a variable is displayed as, for example, $x1$ instead of $i$.

### Bugfix 3: Fix `jm.is_same` sometimes judging mathematical models with the same contents to be different

Fixed an issue where comparing two essentially identical mathematical models by `jm.is_same` could return `False`, depending on how their objective functions were set.

For example, `False` was returned in a case like the following:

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

The two mathematical models above both have the objective function `x + y`, and the rest of their contents is the same as well.
Nevertheless, `jm.is_same` previously returned `False`.

In addition, a mathematical model deserialized from its serialized form could be judged to be different from the original.
A mathematical model with no objective function set is one example:

```{code-cell} ipython3
problem = jm.Problem("problem")
x = problem.BinaryVar("x")
problem += problem.Constraint("constraint", x <= 1)

deserialized = jm.from_protobuf(jm.to_protobuf(problem))
jm.is_same(deserialized, problem)
```

Starting with this release, both comparisons return `True`.
A mathematical model with a decision variable whose shape is given as a single expression, such as `(y + 1).shape()`, was also judged to be different from the original after deserialization; starting with this release, it is judged to be the same.
The same holds for a mathematical model with a scalar placeholder declared with `shape=()`.
Note that `shape_spec` of a placeholder declared in this way now returns `None` instead of `()`.

In addition, although `jm.is_same` is documented not to compare `description`, it returned `False` when mathematical models or constraints differed only in their `description`, or when mathematical models differed only in the `description` of a category label they contain; these issues have been fixed as well.

### Bugfix 4: Fix `ndim` always being 1 for a placeholder whose `shape` is given as a single expression

Fixed an issue where declaring a placeholder (such as with `problem.Float`) by passing a single expression representing the entire shape to `shape` always resulted in `ndim` being `1`, regardless of the number of dimensions of the shape represented by the expression.

For example, in the following code, `A` is 2-dimensional, so `(A + 1).shape()` represents a 2-dimensional shape.
Previously, `B.ndim` returned `1`; starting with this release, it returns `2` (in general, the number of dimensions of the shape represented by the expression):

```{code-cell} ipython3
import jijmodeling as jm

problem = jm.Problem("problem")
A = problem.Float("A", ndim=2)
B = problem.Float("B", shape=(A + 1).shape())
B.ndim
```

In addition, in the list of placeholders shown when displaying the mathematical model, `B` was previously displayed with one index as $B_{i}$ and described as "a 1-dim array of placeholders"; starting with this release, it is displayed with two indices as $B_{i,j}$ and described as "a 2-dim array of placeholders".

When `ndim` is specified together with `shape`, `ndim` was also previously checked against `1`, so `problem.Float("C", ndim=1, shape=(A + 1).shape())` was accepted while `ndim=2` raised `ModelingError` ({external+api_reference:doc}`E-MD0000 <error_codes/error/E-MD0000>`).
Starting with this release, it is checked against the number of dimensions of the shape represented by the expression, so `ndim=2` is accepted and `ndim=1` raises `ModelingError` (E-MD0000).

## Other Changes

- Change 1
