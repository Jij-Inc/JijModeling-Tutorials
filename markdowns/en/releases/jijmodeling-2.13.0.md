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

# JijModeling 2.13.0 Release Notes

+++

## Feature Enhancements

+++

### Support for OMMX Python SDK 3

JijModeling now works with OMMX Python SDK 3. OMMX Python SDK 2.9 remains supported.

How one-hot and SOS1 constraints found by constraint detection are returned depends on the version of the OMMX Python SDK installed in the environment:

- SDK 3: they are returned as OMMX special constraints (one-hot and SOS1 constraints).
- SDK 2.9: as before, they are returned as regular constraints, and the detection results are stored in `constraint_hints`.

Note that JijModeling now requires OMMX Python SDK 2.9.0 or later (previously 2.8.0 or later).
We expect that moving from OMMX Python SDK 2.8 or earlier to 2.9 poses no major obstacles; if you cannot move to 2.9 or later, please use an earlier release of JijModeling.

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

### Bugfix 2: Fix handling of one-hot and similar constraints when variables are fixed with `fixed_variables`

Fixed two issues in how one-hot and similar constraints were handled when decision variables were fixed with `fixed_variables` and constraint detection was enabled.

The examples below show the results on OMMX Python SDK 3; on SDK 2.9, the corresponding information is found in `instance.constraints` and `instance.removed_constraints`.

First, when all variables of a one-hot constraint except one were fixed to 0, the original constraint stayed active next to the constraint that sets the remaining variable to 1, although the two had become identical.
Starting with this release, the original constraint is moved to the inactive constraints.

```{code-cell} ipython3
import jijmodeling as jm

problem = jm.Problem("problem")
x = problem.BinaryVar("x", shape=(3,))
problem += problem.Constraint("one-hot", x[0] + x[1] + x[2] == 1)

instance = problem.eval({}, fixed_variables={"x": {0: 0, 1: 0}})
print("active_constraints:", instance.active_constraints)
print("inactive_constraints:", instance.inactive_constraints)
```

Second, for `== 1` or `<= 1` constraints in which the same variable occurs more than once, such as `x[0] + x[0] + x[1] == 1`, a constraint that could no longer be satisfied once the variables were fixed was sometimes moved to the inactive constraints as already satisfied.
Starting with this release, it stays active, like `x1 + 1 == 0` below.

```{code-cell} ipython3
problem = jm.Problem("problem")
x = problem.BinaryVar("x", shape=(2,))
problem += problem.Constraint("constraint", x[0] + x[0] + x[1] == 1)

instance = problem.eval({}, fixed_variables={"x": {0: 1}})
print("active_constraints:", instance.active_constraints)
print("inactive_constraints:", instance.inactive_constraints)
```

### Bugfix 3: A difference of natural numbers is now an integer

A difference of two natural numbers was treated as a natural number, although it can be negative. Starting with this release, it is treated as an integer.

For example, for natural-number placeholders `N` and `M`, the type of `N - M` was `natural` and is now `int`:

```{code-cell} ipython3
problem = jm.Problem("problem")
N = problem.Natural("N")
M = problem.Natural("M")
problem.infer(N - M)
```

You can still use a difference of natural numbers as a subscript such as `x[N - 1]`, in an array shape such as `shape=(N - 1,)`, and as a number to iterate over such as `for i in N - 1`:

```{code-cell} ipython3
@jm.Problem.define("problem")
def problem(problem: jm.DecoratedProblem):
    N = problem.Natural("N")
    x = problem.BinaryVar("x", shape=(N,))
    y = problem.BinaryVar("y", shape=(N - 1,))
    problem += jm.sum(y[i] * (x[i + 1] - x[i]) for i in N - 1) + x[N - 1]


problem.eval({"N": 3}).objective
```

When the difference turns out negative in one of these positions, evaluating the model with instance data raises a type error ({external+api_reference:doc}`E-TE0500 <error_codes/error/E-TE0500>`).
In earlier releases, a negative array shape raised an internal error that asked you to report a bug in JijModeling. For example, evaluating a model with a decision variable of `shape=(N - M,)` with `{"N": 1, "M": 3}` used to raise:

```text
error[E-TE0022] Internal error: Must be natural, but got Function(Constant(Integer(-2))).
```

Starting with this release, it raises:

```text
error[E-TE0500] Could not convert value from negative integer -2 to usize
```

## Other Changes

- Added support for Python 3.15 and for free-threaded runtimes of Python 3.15 and later.
