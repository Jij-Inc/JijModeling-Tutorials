---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.19.8
kernelspec:
  display_name: .venv (3.12.12)
  language: python
  name: python3
---

# Debugging Methods Using Random Instance Generation

In this document, we introduce a debugging method for mathematical models written in JijModeling using {py:meth}`Problem.generate_random_instance <jijmodeling.Problem.generate_random_instance>`. Note that this method is specifically intended to find bugs in each element of a mathematical model (placeholders, decision variables, and the expressions composed of them).

## What is {py:meth}`generate_random_instance <jijmodeling.Problem.generate_random_instance>`?

{py:meth}`Problem.generate_random_instance <jijmodeling.Problem.generate_random_instance>` is a method that randomly generates instance data according to the placeholder definitions in a mathematical model, compiles the model together with the generated data, and outputs an OMMX instance. For detailed usage, see [here](./generation).

+++

## Debugging Method Using {py:meth}`generate_random_instance <jijmodeling.Problem.generate_random_instance>`

Let us see how to debug a mathematical model using the graph coloring problem as an example. For the formulation of the graph coloring problem, see [here](https://jij-inc-jijzept-tutorials-en.readthedocs-hosted.com/en/latest/src/08_graph_coloring.html). First, let us intentionally create a "bad formulation".

```{code-cell} ipython3
import jijmodeling as jm
```

```{code-cell} ipython3
@jm.Problem.define("Graph Coloring Problem (Bad Modeling)")
def gcp_bad_modeling(problem: jm.DecoratedProblem):
    V = problem.Natural(description="Number of vertices")
    E = problem.Graph(description="Edges of the graph")
    N = problem.Natural(description="Number of colors")
    x = problem.BinaryVar(shape=(V, N), description="Binary variables for vertex-color assignment")

    problem += problem.Constraint(
        "one-color",
        [jm.sum(x[v, n] for n in N) == 1 for v in V]
    )

    problem += jm.sum(x[e[0], n] * x[e[1], n] for n in N for e in E )

gcp_bad_modeling
```

What is wrong with this formulation? At first glance, the objective function and constraints in the $\LaTeX$ display look exactly as shown in the [graph coloring formulation](https://jij-inc-jijzept-tutorials-en.readthedocs-hosted.com/en/latest/src/08_graph_coloring.html#id4), so it may seem that there is no bug.
Now, let us run {py:meth}`Problem.generate_random_instance <jijmodeling.Problem.generate_random_instance>` multiple times as follows. A graph that has vertices cannot be colored with zero colors, so we use `options` to generate between 1 and 5 colors (see [here](./generation) for details).

```{code-cell} ipython3
try:
    for _ in range(25):
        _ = gcp_bad_modeling.generate_random_instance(options={"N": {"value": range(1, 6)}})
except jm.ModelingError as e:
    print(e)
```

As shown above, a {py:class}`ModelingError <jijmodeling.ModelingError>` occurs, revealing that there are cases where values outside the index range $V \times N$ of decision variable $x$ are specified. Why does this happen? Because the possible range of $e[0]$ or $e[1]$ becomes the entire set of natural numbers $\mathbb{N}$.
To fix this bug (the problematic part) in the mathematical model, you need to restrict the possible values of $e[0]$ and $e[1]$ to $V$ instead of all natural numbers. Specifically, you can remove this bug by changing the code as follows.

```{code-cell} ipython3
@jm.Problem.define("Graph Coloring Problem (Good Modeling)")
def gcp_good_modeling(problem: jm.DecoratedProblem):
    V = problem.Natural(description="Number of vertices")
    # Fix: specify dtype=V to explicitly restrict the possible value range
    E = problem.Graph(dtype=V, description="Edges of the graph")
    N = problem.Natural(description="Number of colors")
    x = problem.BinaryVar(shape=(V, N), description="Binary variables for vertex-color assignment")

    problem += problem.Constraint(
        "one-color",
        [jm.sum(x[v, n] for n in N) == 1 for v in V]
    )

    problem += jm.sum(x[e[0], n] * x[e[1], n] for n in N for e in E )

gcp_good_modeling
```

Now, let us verify again whether this fix has removed the bug.

```{code-cell} ipython3
for _ in range(25):
    _ = gcp_good_modeling.generate_random_instance(options={"N": {"value": range(1, 6)}})
```

This runs {py:meth}`Problem.generate_random_instance <jijmodeling.Problem.generate_random_instance>` without errors. This result indicates that errors are less likely to occur even when randomly injecting instance data that follows the placeholder definitions, in other words, that there are fewer bugs in the model definition.

+++

In this way, by using {py:meth}`Problem.generate_random_instance <jijmodeling.Problem.generate_random_instance>`, you can remove bugs in model definitions and improve the quality of your mathematical models.

+++

## Notes

JijModeling's expressive power is still evolving. Therefore, it is not always possible to make {py:meth}`Problem.generate_random_instance <jijmodeling.Problem.generate_random_instance>` pass only by changing the mathematical model. In such cases, we recommend adjusting the range of placeholder values generated by {py:meth}`Problem.generate_random_instance <jijmodeling.Problem.generate_random_instance>` according to the documentation [here](./generation).

+++

:::{admonition} For Those Who Need Help
:class: tip

If you are struggling with formulation or debugging of mathematical models in JijModeling, please make use of our [Discord community](https://discord.gg/34WkHwvY3Y).
:::
