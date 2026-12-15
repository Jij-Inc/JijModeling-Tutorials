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

# Instance Generation

Up to the {doc}`previous chapter <objective_and_constraints>`, we have learned how to formulate mathematical models.
In this chapter, we explain the workflow of compiling a model into an OMMX instance and solving it via an OMMX Adapter.

:::{figure} ../images/model-and-instance-illustrated.svg
:alt: Providing instance data to a symbolic model produces solver input data (an instance)
:name: modeling-workflow
:width: 75%

Workflow up to creating instance data
:::

{numref}`Fig.%s <modeling-workflow>` reprints the workflow from model to instance.
Following this, we explain how to prepare instance data and then compile it.

Below, we use the following knapsack problem with synergy bonuses as an example.

```{code-cell} ipython3
import jijmodeling as jm


@jm.Problem.define("Knapsack with Synergy", sense=jm.ProblemSense.MAXIMIZE)
def problem(problem: jm.DecoratedProblem):
    N = problem.Natural()
    W = problem.Float(description="Weight limit of the problem")
    v = problem.Float(shape=(N,), description="Values of the items")
    w = problem.Float(shape=(N,), description="Weights of the items")
    s = problem.PartialDict(
        dtype=float, dict_keys=(N, N), description="Synergy bonus between items"
    )
    x = problem.BinaryVar(shape=(N,), description="Item selection variables")

    problem += jm.sum(v[i] * x[i] for i in N)
    problem += jm.sum(s[i, j] * x[i] * x[j] for i, j in s.keys())

    problem += problem.Constraint("weight", jm.sum(w[i] * x[i] for i in N) <= W)


problem
```

## Preparing instance data

You need to prepare data corresponding to each placeholder and category label.
Currently, the data specifications are as follows:

| Placeholder type | Corresponding Python data type |
| ---------------- | ------------------------------ |
| Single placeholder | A Python number or tuple matching the placeholder's value type |
| Placeholder array | A Python (nested) list or {py:class}`NumPy array <numpy.ndarray>` matching the value type |
| Placeholder dictionary | A Python {py:class}`dictionary <dict>` matching the value type |
| Category label | A Python list of unique numbers or strings |

You also need to satisfy constraints on array shapes and the totality of dictionaries.
At the moment, note that dictionary data cannot be provided as arrays.

Prepare instance data as a Python dictionary that maps each variable name to its data.
Let's create instance data for `problem`.

```{code-cell} ipython3
import random
import numpy as np

random.seed(42)
N_data = 10
W_data = random.randint(10, 75)
v_data = [random.uniform(1, 20) for _ in range(N_data)]
w_data = np.array(
    [random.uniform(1, 15) for _ in range(N_data)]
)  # NumPy arrays are also allowed
s_data = {(1, 2): 5.0, (1, 4): 3.0, (2, 9): 5.0, (3, 5): 10}

instance_data = {"N": N_data, "W": W_data, "v": v_data, "w": w_data, "s": s_data}
```

:::{admonition} Random instance data generation
:class: tip

You can use the {py:meth}`Problem.generate_random_dataset <jijmodeling.Problem.generate_random_dataset>` and
{py:meth}`Problem.generate_random_instance <jijmodeling.Problem.generate_random_instance>` methods to generate random instance data.
See {doc}`../advanced/generation` in the advanced topics for details on how to use them.
:::

+++

## Compiling to an instance

Once the model and instance data are prepared, you can compile them into an OMMX instance.
The simplest way is to use the {py:meth}`Problem.eval() <jijmodeling.Problem.eval>` method:

```{code-cell} ipython3
from ommx import ConstraintID

instance1 = problem.eval(instance_data)
```

First, let's retrieve the list of decision variables in the generated instance.

```{code-cell} ipython3
instance1.decision_variables_df()
```

Next, let's check the list of constraints.
The {py:meth}`ommx.Instance.constraints_df` method, which retrieves constraints as a pandas `DataFrame`, takes a required keyword argument `kind` ({py:class}`ommx.ConstraintKind`) to select the kind of constraints to list.
This is because the table columns differ by constraint kind, so the constraints cannot be combined into a single table.
`ConstraintKind.Regular` represents ordinary equality and inequality constraints, and there are also special constraints such as `ConstraintKind.OneHot` and `ConstraintKind.Sos1` (see the {py:class}`OMMX API Reference <ommx.ConstraintKind>` for the available kinds).
You can get the kinds of active constraints in the instance from {py:attr}`active_constraint_kinds <ommx.Instance.active_constraint_kinds>`, so let's use it to display the table for each kind.

```{code-cell} ipython3
for kind in instance1.active_constraint_kinds:
    print(repr(kind))
    display(instance1.constraints_df(kind=kind))
```

Here we can see that there are only ordinary inequality constraints.

:::{tip}
There are two ways to retrieve decision variables and constraints from an OMMX instance, depending on your use case:

- To display them as a table in Jupyter or manipulate them with pandas, use {py:meth}`decision_variables_df <ommx.Instance.decision_variables_df>` or {py:meth}`constraints_df <ommx.Instance.constraints_df>` to retrieve them as a `pandas.DataFrame`. For constraints, as noted above, you must specify the kind of constraints to retrieve via `kind`.
- To process decision variables or constraints programmatically, use the {py:attr}`decision_variables <ommx.Instance.decision_variables>` or {py:attr}`constraints <ommx.Instance.constraints>` property. For constraints, without specifying `kind`, you can retrieve all kinds of constraints as a dictionary-like {py:class}`ommx.ConstraintCollection` (mapping constraint IDs to objects whose class varies by kind), so you can branch on each object's class.

The same distinction applies to {py:class}`ommx.Solution` and {py:class}`ommx.SampleSet`.
:::

Finally, let's check the objective function.

```{code-cell} ipython3
instance1.objective
```

{py:meth}`Problem.eval() <jijmodeling.Problem.eval>` actually calls {py:meth}`Compiler.from_problem() <jijmodeling.Compiler.from_problem>` and {py:meth}`Compiler.eval_problem() <jijmodeling.Compiler.eval_problem>` internally, and creating `instance1` above is equivalent to:

```{code-cell} ipython3
compiler = jm.Compiler.from_problem(problem, instance_data)
instance2 = compiler.eval_problem(problem)

assert instance1.objective.almost_equal(instance2.objective)
assert len(instance1.constraints) == 1
assert len(instance2.constraints) == 1
constraint1 = instance1.constraints[ConstraintID(0)]
constraint2 = instance2.constraints[ConstraintID(0)]
assert constraint2.equality == constraint1.equality
assert constraint2.function.almost_equal(constraint1.function)
```

:::{admonition} Why do we pass the problem twice?
:class: note

In the example above, we pass the `problem` problem to both
{py:meth}`~jijmodeling.Compiler.from_problem` and {py:meth}`~jijmodeling.Compiler.eval_problem`.
This may look redundant, but they serve different purposes:

The {py:class}`~jijmodeling.Problem` argument to {py:meth}`~jijmodeling.Compiler.from_problem`
:    Used to extract information such as decision variable types that the {py:class}`~jijmodeling.Compiler`
     needs at evaluation time. In JijModeling, this bundle of information is called a
     {py:class}`~jijmodeling.Namespace`. Internally, this is obtained via the
     {py:meth}`~jijmodeling.Problem.namespace` property and passed to the
     {py:meth}`Compiler constructor <jijmodeling.Compiler.__new__>`.

The {py:class}`~jijmodeling.Problem` argument to {py:meth}`~jijmodeling.Compiler.eval_problem`
:    Specifies the {py:class}`~jijmodeling.Problem` you want to compile into an instance.
     A {py:class}`~jijmodeling.Compiler` is not tied to a single problem, and can be reused for
     multiple {py:class}`~jijmodeling.Problem` objects that share placeholders and decision variables.
:::

If you only need to compile a {py:class}`~jijmodeling.Problem` into an instance,
{py:meth}`Problem.eval() <jijmodeling.Problem.eval>` is convenient. On the other hand, a
{py:class}`~jijmodeling.Compiler` object can also provide OMMX-side IDs of constraints and decision
variables via {py:meth}`~jijmodeling.Compiler.get_constraint_id_by_name` and
{py:meth}`~jijmodeling.Compiler.get_decision_variable_by_name`.

In addition to compiling instances, {py:class}`~jijmodeling.Compiler` can evaluate individual scalar
functions into OMMX {py:class}`~ommx.Function` objects via
{py:meth}`~jijmodeling.Compiler.eval_function`, or compile individual constraints (without registering
them on a Problem) into OMMX {py:class}`~ommx.Constraint` objects via
{py:meth}`~jijmodeling.Compiler.eval_constraints`.
Below is an example that evaluates a function expression using decision variables from `problem`:

```{code-cell} ipython3
x_ = problem.decision_vars["x"]
compiler.eval_function(jm.sum(x_.roll(1) * x_) - 1)
```

These `eval_function` and `eval_constraints` methods are useful for debugging, and can also be used to
transform a compiled {py:class}`ommx.Instance`.

Once created, a Compiler can be reused across multiple models that share placeholders and decision
variables, and the **ID mappings for decision variables and constraints are preserved**. This is useful for
cases like compiling multiple models with the same parameters but different objectives or constraints
and comparing their results.
On the other hand, since each call to {py:meth}`jijmodeling.Problem.eval` creates a new Compiler, IDs for the same decision variables and constraints may differ between generated instances.
When IDs must remain consistent, create one {py:class}`~jijmodeling.Compiler` explicitly and reuse {py:meth}`jijmodeling.Compiler.eval_problem`.

:::{admonition} Transforming problems with the OMMX SDK
:class: tip

The  OMMX SDK provides various features for transforming a compiled
{py:class}`~ommx.Instance` object. For example, you can fix decision variable values or use
{py:meth}`ommx.Instance.to_qubo` to convert a constrained problem into an unconstrained QUBO
via a penalty method. For details, see the official [OMMX documentation](https://jij-inc-ommx.readthedocs-hosted.com/en/latest/).
:::

### Options for {py:meth}`eval <jijmodeling.Problem.eval>` and {py:meth}`eval_problem <jijmodeling.Compiler.eval_problem>`

Both {py:meth}`Problem.eval() <jijmodeling.Problem.eval>` and
{py:meth}`Compiler.eval_problem() <jijmodeling.Compiler.eval_problem>` accept the same keyword-only
arguments to control behavior:

`prune_unused_vars: bool`
:    When set to `True`, only decision variables that appear in the objective or constraints are registered in
     the {py:class}`~ommx.Instance`. The default is `False`, and decision variables that do not appear in the
     model are still registered.

`constraint_detection: Optional[ConstraintDetectionConfig | bool] = None`
:    JijModeling detects the structure of constraints and reflects it in the OMMX instance so that
     OMMX Adapters can call solvers more efficiently. This detection is enabled by default, but it currently
     incurs a compilation overhead of up to a few seconds.
     Passing a {py:class}`~jijmodeling.ConstraintDetectionConfig` object allows you to specify which constraint
     types to detect and to adjust behavior parameters. You can also pass `False` to disable detection entirely.

:::{admonition} Diagnostic logs for constraint detection
:class: tip

If the environment variable `JIJMODELING_LOG` is set when `jijmodeling` is imported, JijModeling writes its internal logs to standard error.
Its value lists, separated by commas, the components to log and their levels, in the form `component=level`.
For example, the following command reports how many constraint candidates the detection found, and how many of them were accepted or rejected as OMMX special constraints (a one-hot or SOS1 constraint).

```bash
JIJMODELING_LOG=jijmodeling_ommx_compiler=debug python my_model.py
```

At the `trace` level, it reports for each candidate whether it was accepted, with the reason when it was not.

With `jijmodeling_constraint_detection=debug`, the time spent in each phase of the detection is reported as well.
A component can also be a module within it, such as `jijmodeling_ommx_compiler::compiler::logging`.
Instead of a component, `[constraint_detection]` or `[promotion]` selects the logs of every component written while JijModeling detects the constraints or has OMMX promote them, for example `JIJMODELING_LOG=[constraint_detection]=debug`.
Setting `JIJMODELING_LOG_FORMAT=json` in addition writes each log entry as one line of JSON.
:::

## Solving an instance

Once you have an OMMX instance, you can solve it using an OMMX Adapter.
Below is an example using the SCIP adapter:

```{code-cell} ipython3
from ommx_pyscipopt_adapter import OMMXPySCIPOptAdapter

# Solve the problem via SCIP and get a solution as ommx.Solution
solution = OMMXPySCIPOptAdapter.solve(instance1)

print(f"Optimal objective value: {solution.objective}")

solution.decision_variables_df()[["name", "subscripts", "value"]]
```

For details on how to use OMMX Adapters, see the
{external+ommx_doc:doc}`book/transform_and_solve` chapter of the OMMX documentation.
In addition to SCIP, {external+ommx_doc:doc}`OMMX Adapters for various solvers <api/adapters>`
are available and can be used in the same manner.

:::{admonition} OMMX SDK name-based extraction does not support lookup by string keys
:class: important

The {py:class}`~ommx.Solution` object provides methods such as {py:meth}`~ommx.Solution.extract_decision_variables` and {py:meth}`~ommx.Solution.extract_constraints` to extract decision variable values and constraint violations by name.
However, the keys of the dictionaries returned by these methods are tuples of integers rather than the
string keys used in models with dictionaries or category labels, so the returned dictionary cannot be
looked up using the model's string keys.
To look up values by the model's own keys, use
{py:meth}`Compiler.get_constraint_id_by_name() <jijmodeling.Compiler.get_constraint_id_by_name>`
or {py:meth}`Compiler.get_decision_variable_by_name() <jijmodeling.Compiler.get_decision_variable_by_name>` to
retrieve IDs from the compiler, and pass those IDs to
{py:meth}`ommx.Solution.get_constraint_value` or
{py:meth}`ommx.Solution.get_decision_variable_by_id` to retrieve values.
:::
