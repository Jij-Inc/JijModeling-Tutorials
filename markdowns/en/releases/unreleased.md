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

How one-hot and SOS1 constraints found by constraint detection are returned depends on the version of the OMMX Python SDK:

- SDK 3: they are returned as OMMX special constraints (one-hot and SOS1 constraints).
- SDK 2.9: as before, they are returned as regular constraints, and the detection results are stored in `constraint_hints`.

Note that JijModeling now requires OMMX Python SDK 2.9.0 or later (previously 2.8.0 or later).
We expect that moving from OMMX Python SDK 2.8 or earlier to 2.9 poses no major obstacles; if you cannot move to 2.9 or later, please use an earlier release of JijModeling.

+++

## Bugfixes

+++

### Bugfix 1: Fix handling of one-hot and similar constraints when variables are fixed with `fixed_variables`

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

- Change 1
