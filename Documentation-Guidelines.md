**Contents:**

- [Generating the documentation](#Generating-the-documentation)
- [Mathematical notation](#Mathematical-notation)
- [Writing docstrings](#Writing-docstrings)

## Generating the documentation <a name="Generating-the-documentation"></a> 

To generate the HTML documentation we rely on the `docs/make.jl` script that is interpreted using Julia's documentation generator package [Documenter.jl](https://juliadocs.github.io/Documenter.jl/stable/). You can build the documentation locally and verify the changes, with the commands:

```
$ julia --color=yes docs/make.jl
``` 
This will deploy the docs in `docs/build/index.html`. Observe that the `docs/build` folder is and should not be included in the `master` branch: in fact, Documenter automatically pushes this folder to the `gh-pages` branch after each commit. This means that each time that a commit is merged into the `master` branch in github, the updated documentation will be available as soon as the continuous integration finishes (this often takes between 3 and 10 minutes).

## Mathematical notation <a name="Mathematical-notation"></a> 

The mathematical formulas are written in LaTeX. If possible you should use Unicode, otherwise remember that the backslash character should be written twice. For example, write

```
``\delta[TAB]A``
```
(notice that it is inside double back-ticks, and that we use the TAB key to transform into Unicode). In those cases where is no Unicode character (or we don't know it), you can use *two* backslash characters, for example:

```
``\\mathcal{X}_0``
``` 

Finally, let's note that Documenter can also parse usual LaTeX dollar signs notation for the Markdown files. In that case, only one backslash is needed. For more examples consult [Documenter.jl](https://juliadocs.github.io/Documenter.jl/stable/) or check the various examples in our project's source code.

## Writing docstrings <a name="Writing-docstrings"></a> 

In this section we give the guidelines for writing docstrings of function and types. We give two concrete examples. You can find more examples by searching in the source files.

### Documenting functions

The docstring of a function should have the following parts:

|Part|Category|Description|
|-----|-----|-----|
|Excerpt of the function's signature | Mandatory|Describe the interface of the functions and the optional arguments, if any|
|Brief function's description | Mandatory|One-line purpose of the function|
|Input|Mandatory|All input arguments, optional or not, and valid keyword arguments|
|Output|Optional|The return value(s) of the function and its description|
|Notes|Optional|Additional details about the function|
|Algorithm|Optional but recommended|Details on the inner workings on the function, and how it's related to other functions|
|Examples|Optional but recomended|Give concrete, self-contained applications of this function|

Below we provide a complete example:

```julia
"""
    monotone_chain!(points)

Compute the convex hull of points in the plane using Andrew's monotone chain method.

### Input

- `points` -- array of vectors containing the 2D coordinates of the points

### Algorithm

This function implements Andrew's monotone chain convex hull algorithm
to construct the convex hull of a set of ``n`` points in the plane
in ``O(n \\log n)`` time.
For further details see the wikipedia page:
[Monotone chain](https://en.wikibooks.org/wiki/Algorithm_Implementation/Geometry/Convex_hull/Monotone_chain)
"""
function monotone_chain!(points::Vector{S}) where{S<:AbstractVector{T}} where{T<:Real}
...
end
```

### Documenting types

The docstring of a function should have the following parts:

|Part|Category|Description|
|-----|-----|-----|
|Excerpt of the type's signature |Mandatory|Describe the interface of this type|
|Brief types's description | Mandatory |One-line purpose of the type|
|Fields|Mandatory|Describe each field|
|Notes|Optional|Additional details about the type|
|Examples|Optional but recomended|Construct an instance of this type, recommended when it admits different constructors|

Below we provide a concrete example:

```julia
"""
Type that represents a system of discrete-time affine ODEs with nondeterministic inputs,

``x_{k+1} = A x_{k} + u_{k}``

where:

- ``A`` is a square matrix
- ``x(0) ∈ \\mathcal{X}_0`` and ``\\mathcal{X}_0`` is a convex set
- ``u_{k} ∈ \\mathcal{U}_{k}``, where ``\\{\\mathcal{U}_{k}\\}_k`` is a
  set-valued sequence defined over ``[0, δ], ..., [(N-1)δ, N δ]`` for some ``δ>0``

### Fields

- `A`  -- square matrix
- `X0` -- set of initial states
- `U`  -- nondeterministic inputs
- `δ`  -- discretization step
"""
struct DiscreteSystem <: AbstractSystem
...
end
```



