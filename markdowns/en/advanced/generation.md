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

In this case we used Python's built-in {py:class}`range <range>`, which is `[closed, open)`: the lower boundary is included, but the upper boundary is excluded. For example, `range(1,4)` contains 1, 2, and 3, but not 4. The ranges provided in {py:mod}`jijmodeling.generation` provide additional options for defining ranges, like {py:func}`jijmodeling.generation.open` (neither bound is included) or {py:func}`jijmodeling.generation.at_least` (the lower bound is included and the upper bound is infinite). Python's built-in {py:class}`range <range>` is equivalent to {py:func}`jijmodeling.generation.closed_open`.

Generated values will conform to types. That is, if you have a Natural Placeholder, only natural numbers will be generated for it, even if you use a range parameter including a negative number like `(-10, 10)`.

Now, if we want to specify different ranges for `A` and `B`, we must pass a dictionary to `options`. Keys must match a placeholder's name, and values must be dictionaries specifying the options for that specific placeholder. In this scalar case, the only relevant option is `value`. We'll discuss other options that may go in the dictionary in future sections.

```{code-cell} ipython3
problem.generate_random_dataset(default={"value": range(1, 10)}, options={"A": {"value": range(50, 100)}})
```

In the above example, we give `"A"` its own value range through `options`. Since we didn't specify `"B"`, `default` is still used for its values. We can also set both in `options`:

```{code-cell} ipython3
problem.generate_random_dataset(options = {"A": {"value": range(50, 100)}, "B": {"value": range(1, 10)}})
```

## Placeholder Arrays

With array placeholders, values can be specified in much the same way as scalars. If the placeholder's `shape` is well defined, an array (potentially multi-dimensional) of values will be generated matching the shape, all within the `value` range (or `default`, if `value` isn't specified for this placeholder).

```{code-cell} ipython3
problem = jm.Problem("my problem")
# here we use a literal value for simplicity, but `shape` itself could be defined with a placeholder.
x = problem.BinaryVar("x", shape=10)
A = problem.Natural("A", shape=10)
problem += jm.sum(10, lambda i: A[i] * x[i])

problem.generate_random_dataset(options={"A": {"value": range(1,10)}})
```

If the placeholder's `shape` isn't fully defined, we should specify how many elements the array should have to be able to generate the instance data. To do that, we add a `size` parameter to the options dictionary. As `size` defines the length of the array, it must be a natural numbers, but like `value`, we still accept ranges -- meaning a random number of elements can be generated.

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

When a placeholder has a partially defined `shape` (such as `(None, 10)`, etc.), `size` will be referenced to generate the number of elements for each dimension without a predefined value. Specifying `size` for an array placeholder with a well-defined shape has no effect; the `shape` information takes priority.

+++

## Placeholder Dictionaries

For dictionary-like Placeholders keyed by `CategoryLabel`s, you _must_ define the keys that go in those category labels through `options`.
In this section, we use the following problem, which has a category label `C`, a total dictionary `A` and a partial dictionary (`PartialDict`) `D` both keyed by `C`, and look at what values are generated for each combination of `default` and `options`.

```{code-cell} ipython3
problem = jm.Problem("my problem")
C = problem.CategoryLabel("C")
A = problem.Natural("A", dict_keys=C)
D = problem.PartialDict("D", dtype=float, dict_keys=C)
x = problem.BinaryVar("x", dict_keys=C)
problem += jm.sum(C, lambda i: A[i] * x[i])
problem += jm.sum(D.keys(), lambda i: D[i] * x[i])
```

### Specifying the keys of a category label with `keys`

The most explicit way of defining the keys is by using a `keys` parameter. For example, this will define "X", "Y", and "Z" as the three valid keys of the category label `C`:

```{code-cell} ipython3
problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={"C": {"keys": ["X", "Y", "Z"]}},
)
```

So each dictionary placeholder keyed by `C` will generate a value for each of the "X", "Y" and "Z" keys.
This is still true for _partial_ dictionaries: by default, all keys are used. That is why both `A` and `D` have values for all of "X", "Y" and "Z" in the example above.

Value ranges work the same way as array and scalar placeholders: they can be passed through `options` for each placeholder separately, or you can use `default`. In the next example, only the value range of `A` is given through `options`:

```{code-cell} ipython3
problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={"C": {"keys": ["X", "Y", "Z"]}, "A": {"value": range(50, 100)}},
)
```

The values of `A` are drawn from the range given in `options`, while those of `D`, which has no entry in `options`, are drawn from the `default` range.

### Specifying only the number of keys of a category label with `size`

However, if the actual strings don't matter for the instance you're generating, you can also use `size` (with either a fixed value or a range). In that case, we will generate a number of arbitrary strings fitting that parameter.

```{code-cell} ipython3
problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={"C": {"size": range(3, 10)}},
)
```

### Limiting the keys of a `PartialDict` with `keys`

To limit the amount of keys used in a partial placeholder, we additionally pass either `keys` or `size` as part of that placeholder's entry in `options` to define a subset.
For example, the following limits the keys of `D` to "X" and "Y":

```{code-cell} ipython3
problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={
        "C": {"keys": ["X", "Y", "Z"]},
        "D": {"keys": ["X", "Y"], "value": range(10, 100)},
    },
)
```

The above only works when you've defined the category label values using `keys`, and you must guarantee that it's a valid subset.

### Limiting the number of keys of a `PartialDict` with `size`

On the other hand, using `size` in the partial dictionary's options, we can specify that a random selection must be made from the valid keys (no matter how they were specified).
In the next example, either 1 or 2 keys will be picked at random from "X", "Y" and "Z":

```{code-cell} ipython3
problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={
        "C": {"keys": ["X", "Y", "Z"]},
        "D": {"size": range(1, 3), "value": range(10, 100)},
    },
)
```

This also works when the keys of the category label are specified with `size`. In the next example, 1, 2, 3, or 4 keys will be picked at random:

```{code-cell} ipython3
problem.generate_random_dataset(
    default={"value": range(1, 10)},
    options={
        "C": {"size": range(3, 10)},
        "D": {"size": range(1, 5), "value": range(10, 100)},
    },
)
```
