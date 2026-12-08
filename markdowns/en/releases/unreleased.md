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

### Support for OMMX Python SDK 3

JijModeling now works with OMMX Python SDK 3. OMMX Python SDK 2.9 remains supported.

How one-hot and SOS1 constraints found by constraint detection are returned depends on the version of the OMMX Python SDK installed in the environment:

- SDK 3: they are returned as OMMX special constraints (one-hot and SOS1 constraints).
- SDK 2.9: as before, they are returned as regular constraints, and the detection results are stored in `constraint_hints`.

Note that JijModeling now requires OMMX Python SDK 2.9.0 or later (previously 2.8.0 or later).
We expect that moving from OMMX Python SDK 2.8 or earlier to 2.9 poses no major obstacles; if you cannot move to 2.9 or later, please use an earlier release of JijModeling.

+++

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

You can pass a single binary decision variable `b` (a scalar, a single indexed element such as `y[i]`, or a `NamedExpr` referencing one) or an equality comparison such as `b == 1` or `b == 0` (the sides may be swapped, and the compared value may be a placeholder that evaluates to `0` or `1`, as in `b == trig`) to `when` / `unless`.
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

```python
instance = problem.eval({"N": 2, "cap": [10.0, 20.0]})
for v in instance.decision_variables:
    print(f"x{v.id}: {v.name}{v.subscripts}")
for c in instance.active_constraints.values():
    print(f"{c.name}{c.subscripts}: {c}")
```

```text
x0: x[0]
x1: x[1]
x2: y[0]
x3: y[1]
capacity[0]: IndicatorConstraint(x2 = 1 → x0 - 10 <= 0)
capacity[1]: IndicatorConstraint(x3 = 1 → x1 - 20 <= 0)
idle[0]: IndicatorConstraint(x2 = 0 → x0 == 0)
idle[1]: IndicatorConstraint(x3 = 0 → x1 == 0)
```

With OMMX Python SDK 2.9, you can define the model and render it in $\LaTeX$, but calling `eval()` raises error {external+api_reference:doc}`E-OM0003 <error_codes/error/E-OM0003>` (even when the binary variable is fixed via `fixed_variables`).
With OMMX Python SDK 3, if the binary variable used in the condition is fixed via `fixed_variables`, fixing it to the activating value turns the row into an active regular constraint, while fixing it to the non-activating value moves it to `inactive_constraints` as an inactive indicator constraint.

Non-binary decision variables, compound expressions such as products or sums of variables (e.g., `b1 * b2`), comparison operators other than `==` (e.g., `b != 1`), whole arrays, and function (`lambda`) conditions on a single constraint without `domain` are not accepted and raise error {external+api_reference:doc}`E-MD0011 <error_codes/error/E-MD0011>` at definition time.
When comparing against a placeholder (such as `b == trig`), if the value in the instance data evaluates to neither `0` nor `1`, evaluation fails with error {external+api_reference:doc}`E-CE0023 <error_codes/error/E-CE0023>`.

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
print("constraints:", instance.constraints)
print("removed_constraints:", instance.removed_constraints)
```

Evaluating the same `problem_static` with OMMX Python SDK 3 produces the following output:

```python
instance = problem_static.eval(
    {"N": 2, "limit": [5.0, 5.0], "use_limit": [1, 0]}
)
print("active_constraints:", instance.active_constraints)
print("inactive_constraints:", instance.inactive_constraints)
```

```text
active_constraints: {ConstraintID(0): Constraint(x0 - 5 <= 0)}
inactive_constraints: {ConstraintID(1): InactiveConstraint(x1 - 5 <= 0, reason=deactivated by static when condition, sense=when, condition=lambda (i: N): use_limit[i] == 1)}
```

#### Other notes

- **Constraint detection (one-hot and SOS1 constraints)**: constraints with `when` or `unless` are excluded from automatic one-hot and SOS1 constraint detection, even when the condition is statically `True`.
- **`Compiler.eval_constraints`**: `Compiler.eval_constraints()` cannot evaluate constraints conditioned on a binary decision variable or constraints with rows deactivated by a static condition, and raises error {external+api_reference:doc}`E-CE0024 <error_codes/error/E-CE0024>` (it still accepts constraints whose rows are all active under a static condition). Use `Problem.eval()` or `Compiler.eval_problem()` to evaluate problems containing conditional constraints.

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

First, when all variables of a one-hot constraint except one were fixed to 0, the original constraint stayed active next to the constraint that sets the remaining variable to 1, although the two had become identical.
Starting with this release, the original constraint is moved to the removed constraints.

```{code-cell} ipython3
import jijmodeling as jm

problem = jm.Problem("problem")
x = problem.BinaryVar("x", shape=(3,))
problem += problem.Constraint("one-hot", x[0] + x[1] + x[2] == 1)

instance = problem.eval({}, fixed_variables={"x": {0: 0, 1: 0}})
print("constraints:", instance.constraints)
print("removed_constraints:", instance.removed_constraints)
```

Second, for `== 1` or `<= 1` constraints in which the same variable occurs more than once, such as `x[0] + x[0] + x[1] == 1`, a constraint that could no longer be satisfied once the variables were fixed was sometimes removed as already satisfied.
Starting with this release, it stays active, like `x1 + 1 == 0` below.

```{code-cell} ipython3
problem = jm.Problem("problem")
x = problem.BinaryVar("x", shape=(2,))
problem += problem.Constraint("constraint", x[0] + x[0] + x[1] == 1)

instance = problem.eval({}, fixed_variables={"x": {0: 1}})
print("constraints:", instance.constraints)
print("removed_constraints:", instance.removed_constraints)
```

## Other Changes

- Added support for Python 3.15 and for free-threaded runtimes of Python 3.15 and later.
