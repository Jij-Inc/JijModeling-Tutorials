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

### Feature 2: Indicator constraints and conditional constraint filtering (`when` / `unless`)

{py:meth}`Problem.Constraint <jijmodeling.Problem.Constraint>` now accepts keyword-only `when` and `unless` arguments in both the Plain API and the Decorator API.
You can use them to express **indicator constraints** guarded by a binary decision variable, as well as **static Boolean constraint filtering** driven by instance data.
`when` and `unless` are mutually exclusive; passing both to the same constraint raises {external+api_reference:doc}`E-MD0010 <error_codes/error/E-MD0010>`.

#### Indicator constraints

Pass a scalar binary decision variable (`when=b`, `unless=b`) or an equality comparison against literal `0` or `1` (`when=(b == 1)`, `when=(b == 0)`, `unless=(b == 1)`, `unless=(b == 0)`) to compile a constraint into an OMMX indicator constraint.
For indexed constraint families, pass a per-index condition function (such as `when=lambda i: open_[i]`) or a uniform scalar condition.
In $\LaTeX$ output, conditional constraints are displayed with $\implies$.

```{code-cell} ipython3
import jijmodeling as jm


@jm.Problem.define("Indicator constraint example")
def problem(problem: jm.DecoratedProblem):
    N = problem.Length("N")
    cap = problem.Float("cap", shape=(N,))
    open_ = problem.BinaryVar("open", shape=(N,))
    flow = problem.ContinuousVar("flow", shape=(N,), lower_bound=0, upper_bound=100)

    problem += problem.Constraint(
        "capacity",
        lambda i: flow[i] <= cap[i],
        domain=N,
        when=lambda i: open_[i],
    )
    problem += problem.Constraint(
        "closed_zero",
        lambda i: flow[i] == 0,
        domain=N,
        unless=lambda i: open_[i],
    )


problem
```

```{code-cell} ipython3
instance = problem.eval({"N": 2, "cap": [30.0, 50.0]})
print("active_constraints:", instance.active_constraints)
```

You can also write explicit comparisons with literal `0` or `1` (comparing against other values raises {external+api_reference:doc}`E-MD0012 <error_codes/error/E-MD0012>`):

```{code-cell} ipython3
p2 = jm.Problem("Activation value example")
b = p2.BinaryVar("b")
x = p2.ContinuousVar("x", lower_bound=0, upper_bound=10)

p2 += p2.Constraint("active_when_zero", x <= 2, when=(b == 0))
p2 += p2.Constraint("active_when_one", x >= 5, when=(b == 1))

inst2 = p2.eval({})
print("active_constraints:", inst2.active_constraints)
```

When an indicator's trigger variable is fixed via `fixed_variables`, the indicator constraint is simplified automatically: if fixed to its activation value, it becomes an active regular constraint; if fixed to the other value, it is moved to `inactive_constraints` with `skip_feasibility_check=True` so it does not affect feasibility checks:

```{code-cell} ipython3
inst_fixed = p2.eval({}, fixed_variables={"b": 1})
print("active_constraints:", inst_fixed.active_constraints)
print("inactive_constraints:", inst_fixed.inactive_constraints)
```

Note that binary indicator constraints require OMMX Python SDK 3; evaluating a model containing binary indicator constraints on OMMX Python SDK 2.9 raises {external+api_reference:doc}`E-OM0003 <error_codes/error/E-OM0003>`.
In addition, conditional constraints are excluded from automatic one-hot and SOS1 constraint detection.
When evaluating individual constraints with {py:meth}`Compiler.eval_constraints <jijmodeling.Compiler.eval_constraints>`, OMMX Python SDK 3 returns each row as its corresponding type (`ommx.Constraint`, `ommx.IndicatorConstraint`, or `ommx.InactiveConstraint` with `skip_feasibility_check=True`); on SDK 2.9, disabled rows are omitted and binary indicator constraints raise {external+api_reference:doc}`E-OM0003 <error_codes/error/E-OM0003>`.

#### Static Boolean constraint filtering

Pass a scalar Boolean condition—such as a comparison on placeholders or `True` / `False`—to enable or disable constraints based on instance data.
Numeric values are not implicitly coerced to Booleans (for example, write `when=(enforce_total == 1)` rather than `when=enforce_total`; passing a non-Boolean static expression raises {external+api_reference:doc}`E-TE0027 <error_codes/error/E-TE0027>`).

```{code-cell} ipython3
@jm.Problem.define("Static boolean filtering example")
def p3(problem: jm.DecoratedProblem):
    N = problem.Length("N")
    limit = problem.Float("limit", shape=(N,))
    enforce_total = problem.Integer("enforce_total")
    x = problem.ContinuousVar("x", shape=(N,), lower_bound=0, upper_bound=100)

    problem += problem.Constraint(
        "per_item_limit",
        lambda i: x[i] <= limit[i],
        domain=N,
        when=lambda i: limit[i] > 0,
    )
    problem += problem.Constraint(
        "total_limit",
        jm.sum(x[i] for i in N) <= 50,
        when=(enforce_total == 1),
    )


inst3 = p3.eval({"N": 3, "limit": [10.0, 0.0, 20.0], "enforce_total": 0})
print("active_constraints:", inst3.active_constraints)
print("inactive_constraints:", inst3.inactive_constraints)
```

Static Boolean filtering works on both OMMX Python SDK 3 and SDK 2.9:

- SDK 3: disabled rows are placed in `inactive_constraints` with `skip_feasibility_check=True` (so they do not affect feasibility checks).
- SDK 2.9: disabled rows are omitted from the compiled instance.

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
