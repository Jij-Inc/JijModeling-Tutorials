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

### Feature 1: Indicator constraints and conditional constraint filtering (`when` / `unless`)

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
