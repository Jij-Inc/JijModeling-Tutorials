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

### Conditional constraints (`when` / `unless`)

`Problem.Constraint()` (including the Decorator API) now accepts keyword arguments `when` and `unless` to define conditional constraints that are enforced only when a condition holds or does not hold.

- `when`: enforces the constraint when the specified condition holds.
- `unless`: enforces the constraint when the specified condition does not hold.

You cannot pass both `when` and `unless` to the same constraint (doing so raises error {external+api_reference:doc}`E-MD0010 <error_codes/error/E-MD0010>`).
For constraint families (defined with `domain=` or a Decorator API comprehension), you can specify per-element conditions using a function of the index (for example, `when=lambda i: y[i]`), or pass a scalar condition (for example, `when=active`) that applies to the entire family.
In $\LaTeX$ output, conditional constraints are displayed using $\implies$.

`when` / `unless` currently accept two kinds of conditions:

- **Conditions on a binary decision variable**: a single binary decision variable `b`, or an equality comparison of the form `b == 0` / `b == 1`.
- **Conditions on input data**: Boolean expressions that contain no decision variables, such as comparisons over placeholders and indices.

Any other expression (for example, one involving several decision variables, or a non-binary decision variable) is not accepted.

#### Binary decision variable conditions (indicator constraints)

You can pass a single binary decision variable `b` (a scalar, a single indexed element such as `y[i]`, or a `NamedExpr` referencing one) or an equality comparison with a literal `0` or `1` (`b == 1` or `b == 0`; the sides may be swapped) to `when` / `unless`.
`when=b` enforces the constraint when $b = 1$, and `unless=b` enforces it when $b = 0$, forming a one-way implication.

For example, to enforce $x \le \text{cap}$ only when $b = 1$, you previously had to introduce a sufficiently large constant `M` and write a Big-M formulation such as the following:

```python
import jijmodeling as jm

problem_big_m = jm.Problem("big-m")
cap = problem_big_m.Float("cap")
M = problem_big_m.Float("M")
x = problem_big_m.ContinuousVar("x", lower_bound=0.0, upper_bound=100.0)
b = problem_big_m.BinaryVar("b")

problem_big_m += problem_big_m.Constraint("capacity", x <= cap + M * (1 - b))
```

Starting with this release, you can write conditional constraints directly with `when=` / `unless=` instead of writing a Big-M formulation.
The following example uses a scalar binary variable `b` with `when=b`, `unless=b`, `b == 1`, and `b == 0`:

```{code-cell} ipython3
import jijmodeling as jm

problem_scalar = jm.Problem("scalar-conditional")
cap = problem_scalar.Float("cap")
x = problem_scalar.ContinuousVar("x", lower_bound=0.0, upper_bound=100.0)
b = problem_scalar.BinaryVar("b")

problem_scalar += problem_scalar.Constraint("capacity", x <= cap, when=b)
problem_scalar += problem_scalar.Constraint("min_output", x >= 10, when=(b == 1))
problem_scalar += problem_scalar.Constraint("standby_max", x <= 2, unless=b)
problem_scalar += problem_scalar.Constraint("standby_min", x >= 1, when=(b == 0))

problem_scalar
```

For a constraint family, pass a `lambda` taking the index to specify per-element conditions:

```{code-cell} ipython3
import jijmodeling as jm


@jm.Problem.define("conditional-constraints")
def problem(problem: jm.DecoratedProblem):
    N = problem.Length()
    cap = problem.Float(shape=(N,))
    x = problem.ContinuousVar(shape=(N,), lower_bound=0.0, upper_bound=100.0)
    y = problem.BinaryVar(shape=(N,))

    problem += jm.sum(x)
    problem += problem.Constraint(
        "capacity", [x[i] <= cap[i] for i in N], when=lambda i: y[i]
    )
    problem += problem.Constraint(
        "idle", [x[i] == 0 for i in N], unless=lambda i: y[i]
    )


problem
```

Evaluating a problem that contains constraints conditioned on a binary decision variable requires **OMMX Python SDK 3.0 or later**.
When evaluated with `Problem.eval()` under OMMX Python SDK 3, they are returned as OMMX indicator constraints:

```{code-cell} ipython3
instance = problem.eval({"N": 2, "cap": [10.0, 20.0]})
for v in instance.decision_variables:
    print(f"x{v.id}: {v.name}{v.subscripts}")
for c in instance.active_constraints.values():
    print(f"{c.name}{c.subscripts}: {c}")
```

With OMMX Python SDK 2.9, you can define the model and render it in $\LaTeX$, but calling `eval()` raises error {external+api_reference:doc}`E-OM0003 <error_codes/error/E-OM0003>` (even when the binary variable is fixed via `fixed_variables`).
With OMMX Python SDK 3, if the binary variable used in the condition is fixed via `fixed_variables`, fixing it to the activating value turns the row into an active regular constraint, while fixing it to the non-activating value moves it to `inactive_constraints` as an inactive indicator constraint.

Non-binary decision variables, compound expressions such as products or sums of variables (e.g., `b1 * b2`), comparison operators other than `==` (e.g., `b != 1`), whole arrays, and function (`lambda`) conditions on a single constraint without `domain` are not accepted and raise error {external+api_reference:doc}`E-MD0011 <error_codes/error/E-MD0011>` at definition time.

#### Static conditions on input data

You can also pass Boolean expressions that do not depend on decision variables to `when` / `unless`, such as `True` / `False` or comparisons over placeholders and indices (implicit numeric truthiness such as `when=1` is not supported and raises {external+api_reference:doc}`E-MD0011 <error_codes/error/E-MD0011>`).
Models that use only static conditions can be evaluated with both OMMX Python SDK 3 and SDK 2.9.

Rows whose condition holds are returned as active regular constraints.
How deactivated rows are handled depends on the OMMX Python SDK version:

- SDK 3: they are retained in `inactive_constraints` with `skip_feasibility_check=True` and do not affect solution feasibility checks.
- SDK 2.9: they are stripped from the instance and do not appear in `removed_constraints` either.

```{code-cell} ipython3
@jm.Problem.define("static-condition")
def problem_static(problem: jm.DecoratedProblem):
    N = problem.Length()
    limit = problem.Float(shape=(N,))
    use_limit = problem.Integer(shape=(N,))
    x = problem.ContinuousVar(shape=(N,), lower_bound=0.0, upper_bound=10.0)

    problem += jm.sum(x)
    problem += problem.Constraint(
        "limit", [x[i] <= limit[i] for i in N], when=lambda i: use_limit[i] == 1
    )


instance = problem_static.eval(
    {"N": 2, "limit": [5.0, 5.0], "use_limit": [1, 0]}
)
print("active_constraints:", instance.active_constraints)
print("inactive_constraints:", instance.inactive_constraints)
```

Evaluating the same `problem_static` with OMMX Python SDK 2.9 produces the following output:

```python
instance = problem_static.eval(
    {"N": 2, "limit": [5.0, 5.0], "use_limit": [1, 0]}
)
print("constraints:", instance.constraints)
print("removed_constraints:", instance.removed_constraints)
```

```text
constraints: [Constraint(x0 - 5 <= 0)]
removed_constraints: []
```

#### Other notes

- **Constraint detection (one-hot and SOS1 constraints)**: constraints with `when` or `unless` are excluded from automatic one-hot and SOS1 constraint detection, even when the condition is statically `True`.
- **`Compiler.eval_constraints`**: `Compiler.eval_constraints()` returns active rows as `ommx.Constraint`. On OMMX Python SDK >= 3.0, rows deactivated by a static `when` / `unless` condition are returned as `ommx.InactiveConstraint`, and rows conditioned on a binary decision variable are returned as `ommx.IndicatorConstraint` (or `ommx.Constraint` / `ommx.InactiveIndicatorConstraint` when the binary variable is fixed via `fixed_variables`). On OMMX Python SDK 2.9.x, statically deactivated rows are omitted from the returned list (matching `Problem.eval()`), and binary-variable conditions raise {external+api_reference:doc}`E-OM0003 <error_codes/error/E-OM0003>`.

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
