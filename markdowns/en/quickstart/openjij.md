---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.19.8
kernelspec:
  display_name: jijmodeling-tutorial
  language: python
  name: python3
---

# Solving Optimization Problems with OpenJij

To understand how to use `jijmodeling`, let's solve the knapsack problem on this page. However, since `jijmodeling` is a tool for describing mathematical models, it cannot solve optimization problems on its own. Therefore, we will solve it in combination with the mathematical optimization sampler [OpenJij](https://tutorial.openjij.org/en/intro.html).

To use `jijmodeling` with OpenJij, you need to install a Python package called `ommx-openjij-adapter` ([GitHub](https://github.com/Jij-Inc/ommx/tree/main/python/ommx-openjij-adapter), [PyPI](https://pypi.org/project/ommx-openjij-adapter/)). Please install it with the following command:

```bash
pip install ommx-openjij-adapter
```

+++

## Problem Setting

The knapsack problem can be formulated as a mathematical model as follows:

$$
\begin{align*}
\mathrm{maximize} \quad & \sum_{i=0}^{N-1} v_i x_i \\
\mathrm{s.t.} \quad & \sum_{i=0}^{N-1} w_i x_i \leq W, \\
& x_{i} \in \{ 0, 1\} 
\end{align*}
$$

:::{hint}
For more details on the formulation of the knapsack problem, please refer to [here](https://jij-inc.github.io/JijZept-Tutorials/en/src/02_knapsack.html).
:::

The meaning of each parameter in this mathematical model is as follows:

| Parameter | Description |
| --- | --- |
| $N$ |	Total number of items |
| $v_{i}$ | Value of item $i$ |
| $w_{i}$ | Weight of item $i$ |
| $W$ | Weight capacity of the knapsack |

In this explanation, we will solve an [instance](what_is_instance_openjij) obtained by inputting the following values into the parameters $v_{i}, w_{i}, W$ of the above mathematical model:

| Parameter | Value |
| --- | --- |
| $v_{i}$ | `[10, 13, 18, 31, 7, 15]` |
| $w_{i}$ | `[11, 15, 20, 35, 10, 33]` |
| $W$ | `47` |

(what_is_instance_openjij)=
:::{admonition} What is an instance?
In `jijmodeling`, a dictionary that stores specific values for the parameters of a mathematical model is called "instance data", and a mathematical model with specific values assigned to its parameters is called an "instance".
:::

+++

## Procedure for Generating an Instance

Using `jijmodeling`, you can generate an instance to input into the solver in the following 3 steps:

1. Formulate the knapsack problem
2. Prepare instance data
3. Generate an instance

:::{figure} ../images/model-and-instance-illustrated.svg
:alt: Diagram of the process to generate an instance from a mathematical model
:::

+++

### Step1. Formulate the Knapsack Problem

Formulating the knapsack problem using `jijmodeling` results in the following Python code:

```{code-cell} ipython3
import jijmodeling as jm

@jm.Problem.define("Knapsack", sense=jm.ProblemSense.MAXIMIZE)
def knapsack_problem(problem: jm.DecoratedProblem):
    # Total number of items
    N = problem.Natural("N")
    # Value of items
    v = problem.Natural("v", shape=N)
    # Weight of items
    w = problem.Natural("w", shape=N)
    # Weight capacity of the knapsack
    W = problem.Natural("W")
    # Decision variable: 1 if item i is in the knapsack, 0 otherwise
    x = problem.BinaryVar("x", shape=(N,)) 

    # Objective function
    problem += jm.sum(v[i] * x[i] for i in N)
    # Constraint: Do not exceed the weight capacity of the knapsack
    problem += problem.Constraint("Weight Limit", jm.sum(w[i] * x[i] for i in N) <= W)

knapsack_problem
```

:::{hint}
For more details on how to formulate with `jijmodeling`, please refer to [Basics](../basics/overview).
:::

+++

### Step2. Prepare Instance Data

Next, prepare the instance data for the parameters $v_i, w_i, W$ of the mathematical model formulated in Step1.

```{code-cell} ipython3
instance_data = {
    "N": 6,
    "v": [10, 13, 18, 31, 7, 15],  # Data of item values
    "w": [11, 15, 20, 35, 10, 33], # Data of item weights
    "W": 47,                       # Data of the knapsack's weight capacity
}
```

### Step3. Convert to an Instance

Finally, let's generate an instance using the formulated mathematical model and the prepared instance data.

```{code-cell} ipython3
instance = knapsack_problem.eval(instance_data)
```

:::{hint}
The return value of {py:meth}`Problem.eval <jijmodeling.Problem.eval>` is an {py:class}`ommx.Instance` object. For details, see {doc}`../basics/instance_generation` and {external+ommx_doc:doc}`book/transform_and_solve`.
:::

+++

## Solving the Optimization Problem

Now, let's solve the instance obtained in Step3 with OpenJij's simulated annealing.

```{code-cell} ipython3
from ommx import FixedPenaltyPreparation
from ommx_openjij_adapter import OMMXOpenJijSAAdapter

# Choose the weight of the penalty method
policy = OMMXOpenJijSAAdapter.recommended_preparation_policy()
policy.fixed_penalty = FixedPenaltyPreparation.uniform_penalty_method_with_fixed_weight(
    weight=1.6
)

# Convert the instance into a form OpenJij accepts
instance.prepare(OMMXOpenJijSAAdapter.INPUT_CLASS, policy)

# Solve the problem via OpenJij and get the solution as ommx.Solution
solution = OMMXOpenJijSAAdapter.solve_without_preparation(
    instance,
    num_reads=100,
    num_sweeps=10,
)
```

First, {py:meth}`OMMXOpenJijSAAdapter.recommended_preparation_policy <ommx_openjij_adapter.OMMXOpenJijSAAdapter.recommended_preparation_policy>` returns the recommended {py:class}`ommx.PreparationPolicy` for converting to the QUBO/HUBO form accepted by OpenJij (`OMMXOpenJijSAAdapter.INPUT_CLASS`: binary variables, a polynomial objective to minimize, and no constraints).
Because the recommended policy leaves the penalty weight unset and this instance has a constraint, we set a uniform weight of 1.6 on `policy.fixed_penalty` with {py:meth}`FixedPenaltyPreparation.uniform_penalty_method_with_fixed_weight <ommx.FixedPenaltyPreparation.uniform_penalty_method_with_fixed_weight>`.
Next, we call {py:meth}`prepare <ommx.Instance.prepare>` to convert `instance` itself in place into QUBO/HUBO form using the penalty method and log encoding, among others.
Then, {py:meth}`OMMXOpenJijSAAdapter.solve_without_preparation <ommx_openjij_adapter.OMMXOpenJijSAAdapter.solve_without_preparation>` runs simulated annealing on the converted instance and returns the best feasible sample as an {py:class}`ommx.Solution`.
:::{tip}
Because {py:meth}`prepare <ommx.Instance.prepare>` converts `instance` in place, make a copy with `copy.copy(instance)` before calling it if you want to reuse the instance, such as with a different penalty weight.
:::

Also, the obtained solution can be displayed as a `pandas.DataFrame` object using the {py:meth}`decision_variables_df <ommx.Solution.decision_variables_df>` method:

```{code-cell} ipython3
df = solution.decision_variables_df()
df[df["name"] == "x"][["name", "subscripts", "value"]]
```

:::{note}
Converting to QUBO/HUBO format with {py:meth}`prepare <ommx.Instance.prepare>` adds decision variables to `instance` and changes its objective function.
In this example, the 6 decision variables named `x` and 1 active constraint in `instance` before conversion become 13 decision variables and no active constraints in `instance` after conversion, and the objective function changes from a linear function to maximize to a quadratic function to minimize.
Because the 7 added decision variables (1 named `ommx.slack` and 6 named `ommx.log_encode`) also appear in `solution.decision_variables_df()`, we filter for rows whose `name` is `x`, as shown above.
:::

+++

:::{hint}
The return value of `OMMXOpenJijSAAdapter.solve_without_preparation` is an `ommx.Solution` object. For more details, please refer to [here](https://jij-inc-ommx.readthedocs-hosted.com/en/latest/book/evaluate_and_interpret.html).
:::
