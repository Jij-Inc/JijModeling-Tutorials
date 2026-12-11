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

# Using random instance generation

{py:class}`~jijmodeling.Problem` provides methods to generate randomized sets of instance data, based on the problem's schema (its placeholders). This chapter will go over all the different instance generation options.

There are two methods: 
- {py:meth}`Problem.generate_random_dataset() <jijmodeling.Problem.generate_random_dataset>` returns the data as a dictionary, like one you'd pass to {py:meth}`Problem.eval() <jijmodeling.Problem.eval>` as the instance data.
- {py:meth}`Problem.generate_random_instance() <jijmodeling.Problem.generate_random_instance>` generates data in the same way, but returns the compiled problem as an OMMX instance. It's the same as using {py:meth}`generate_random_dataset <jijmodeling.Problem.generate_random_dataset>` and then passing the returned dictionary to {py:meth}`Problem.eval() <jijmodeling.Problem.eval>`.

Both of these methods accept the same generation parameters: `default`, `options`, and `seed`. Meanwhile, {py:meth}`generate_random_instance <jijmodeling.Problem.generate_random_instance>` accepts additional options that are passed along to {py:meth}`Problem.eval <jijmodeling.Problem.eval>`: `prune_unused_dec_vars` and `constraint_detection`, etc.

`seed` is simply the seed value used to initialize the random number generator. Use it when you want the generated instance to be reproducible.

`default` and `options` specify how values should be generated for your random instance. `options` accepts a dictionary that allows you to specify value ranges for each {py:class}`~jijmodeling.Placeholder` in your problem, while `default` is the fallback parameter. Anything that is not present in `options` will refer to `default` to determine how its values should be generated.

Neither of these is _required_. You don't need to set `default` if specifying `options` for every placeholder, and just setting `default` can be enough to generate a basic instance. However, note that generated instances are not guaranteed to be feasible, that depends entirely on the problem and parameters set.

Let's go over how to specify these parameters for different kinds of problems. 

## Setting `default` and `options`

Our generation parameters `default` and `options` can be specified in several different  ways, namely:

- A fixed value (just a number).
- A Python {py:class}`range <range>`.
- The object returned by one the many functions in the {py:mod}`jijmodeling.generation` submodule.
- Ranges defined with tuples and dictionaries. Refer to the API docs for {py:meth}`~jijmodeling.Problem.generate_random_dataset` for more details on how to use these.

When using a fixed value, the placeholder will be set to that number. When using ranges (be they built-in Python {py:class}`range <range>` objects, the ones from {py:mod}`jijmodeling.generation`, or defined by tuples/dictionaries), those will serve as the boundaries for generating random values.

Let's look at a very simple problem to see how these are used.

```{code-cell} ipython3
import jijmodeling as jm

problem = jm.Problem("my problem")
x = problem.BinaryVar("x")
A = problem.Natural("A")
B = problem.Natural("B")
problem += A * x + B

problem.generate_random_dataset(default={"value": range(1, 10)})
```

In the above example, we don't use `options`, so we look to `default` when generating values for `A` and `B`. Both then get their own random value from within the default {py:class}`range <range>`.

In this case we used Python's built-in {py:class}`range(lb, ub) <range>`, which represents the interval from `lb` (**inclusive**) to `ub` (**exclusive**). For example, `range(1,4)` contains 1, 2, and 3, but not 4.
The ranges provided in {py:mod}`jijmodeling.generation` provide additional options for defining ranges, like {py:func}`jijmodeling.generation.open` (neither bound is included) or {py:func}`jijmodeling.generation.at_least` (the lower bound is included and the upper bound is infinite).
Python's built-in {py:class}`range <range>` is equivalent to {py:func}`jijmodeling.generation.closed_open`.

Generated values fall within the interval given by `value`, and only values that match the type of the corresponding placeholder are generated.
For example, even if you pass a range that includes negative numbers, like `(-10, 10)`, for a natural-number placeholder, only natural numbers from 0 up to (but not including) 10 are generated.

`options` takes a Python dictionary whose keys are placeholder names and whose values are the generation options for the corresponding placeholder.
Below, we'll go through concrete examples of how to specify `options`.

When the target placeholder is a scalar, the `value` option alone is enough:

```{code-cell} ipython3
problem.generate_random_dataset(default={"value": range(1, 10)}, options={"A": {"value": range(50, 100)}})
```

In the above example, we give `"A"` its own value range through `options`. Since we didn't specify `"B"`, `default` is still used for its values. We can also set both in `options`:

```{code-cell} ipython3
problem.generate_random_dataset(options = {"A": {"value": range(50, 100)}, "B": {"value": range(1, 10)}})
```

## Placeholder Arrays

For array placeholders, too, the value range is specified with `value`, just as for scalars.
For the shape of the array, however, the available settings depend on how much of `shape` is specified.

If the placeholder's `shape` is fully defined, an array matching that `shape` is generated, so there is no need to specify the number of elements:

```{code-cell} ipython3
problem = jm.Problem("my problem")
# here we use a literal value for simplicity, but `shape` itself could be defined with a placeholder.
x = problem.BinaryVar("x", shape=10)
A = problem.Natural("A", shape=10)
problem += jm.sum(10, lambda i: A[i] * x[i])

problem.generate_random_dataset(options={"A": {"value": range(1,10)}})
```

If the placeholder's `shape` isn't fully defined, you can specify how many elements the array should have by adding a `size` parameter to the options dictionary.
Specifying `size` is optional, and if omitted, the default `range(1, 6)` (at least 1 and less than 6) is used for any axis whose length is not determined by `shape`.
As `size` defines the length of the array, it must be a natural number, but its range can be specified in the same way as `value`.
In particular, you can also generate arrays whose length along each axis is random.
In the following example, `A` is generated as a one-dimensional array with a random length of at least 1 and less than 10:

```{code-cell} ipython3
problem = jm.Problem("my problem")
A = problem.Float("A", ndim=1)
N = A.len_at(0)
x = problem.BinaryVar("x", shape=(N,))

problem += jm.sum(N, lambda i: A[i] * x[i])

problem.generate_random_dataset(
    options={
        "A": {"value": range(-10, 10), "size": range(1,10),}
    },
)
```

When a placeholder has a partially defined `shape` (such as `(None, 10)`, etc.), `size` will be referenced to generate the number of elements for each dimension without a predefined value.
The `shape` information takes priority during random generation, so the `size` option has no effect on axes whose length is already specified.

+++

## Category Labels and Dictionaries

For a category label, you can fix its value by passing a dictionary that holds the exact list of its elements under `keys`.
The following defines the category label `C` as the set $\{ X, Y, Z \}$:

```{code-cell} ipython3
problem = jm.Problem("my problem")
C = problem.CategoryLabel("C")
A = problem.Natural("A", dict_keys=C)
x = problem.BinaryVar("x", dict_keys=C)
problem += jm.sum(C, lambda i: A[i] * x[i])

problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={"C": {"keys": ["X", "Y", "Z"]}},
)
```

As a shorthand, you can also pass the list itself:

```{code-cell} ipython3
problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={"C": ["X", "Y", "Z"]},
)
```

For dictionary placeholders that have `C` as a component of their keys, the keys are determined automatically from `C`.
If you want to restrict which elements of `C` appear, you can specify them with `keys` for each placeholder.

If you want to specify only the number of elements of a category label, without specifying the concrete elements, you can do so by passing a dictionary with a `size` key.
The `size` parameter of a category label can also be given as an interval or a constant, with the same notation as `size` for arrays.

In the following example, `C` becomes a category label with exactly 5 elements:

```{code-cell} ipython3
problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={"C": {"size": 5}},
)
```

On the other hand, if you want it to have at least 3 and fewer than 10 elements, write the following:

```{code-cell} ipython3
problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={"C": {"size": range(3, 10)}},
)
```

Note that if a problem has a category label, you must include an entry for that category label in `options`.
Omitting the entry causes an error, and you cannot use `default` as a substitute.
However, you can omit both `keys` and `size` within that entry, such as `options={"C": {}}`.
If both are omitted, the number of elements is chosen at random from the default `range(1, 6)` (at least 1 and less than 6), and the labels are generated automatically.

As said above, values will be generated for each key in each dictionary-like placeholder. This is still true for _partial_ dictionaries: by default, all keys are used. To limit the amount of keys used in a partial placeholder, we additionally pass either `keys` or `size` as part of that placeholder's entry in `options` to define a subset.

For example, let's assume we have a partial dictionary placeholder `D`, keyed by the category label `C`:

```{code-cell} ipython3
D = problem.PartialDict("D", dtype=float, dict_keys=C)

problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={
        "C": {"keys": ["X", "Y", "Z"]},
        "D": {"keys": ["X", "Y"], "value": range(10, 100)},
    },
)
```

The above only works when you've defined the category label values using `keys`, and you must guarantee that it's a valid subset.

On the other hand, using `size` in the partial dictionary's options, we can specify that a random selection must be made from the valid keys (no matter how they were specified):

```{code-cell} ipython3
# either 1 or 2 keys will be picked at random:
problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={
        "C": {"keys": ["X", "Y", "Z"]},
        "D": {"size": range(1, 3), "value": range(10, 100)},
    },
)
```

```{code-cell} ipython3
# 1, 2, 3, or 4 keys will be picked at random:
problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={
        "C": {"size": range(3, 10)},
        "D": {"size": range(1, 5), "value": range(10, 100)},
    },
)
```
