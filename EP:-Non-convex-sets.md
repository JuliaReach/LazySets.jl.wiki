LazySets enhancement proposal: Non-convex sets (DRAFT)

**Problem:** Certain set representations existing in LazySets admit non-convex instances, such as `UnionSet`. However, they do not subtype `LazySet` hence lots of functionality which makes sense mathematically is not available. Can we do something about this, to further integrate these set representations into the library?

**Related issues:**

- [LazySets#185](https://github.com/JuliaReach/LazySets.jl/issues/185): a new abstract type for non-convex sets was considered here

---

## Proposal

Define a function `isconvextype` such that:

    - it is `true` if the given type is known to admit convex instances only,

    - otherwise it is `false`

Note: one could also define an `isconvex` that works on values. However, that may be hard to decide for some types.

Make non-convex sets be `<:LazySet` as well.

## Motivations

- Doing `UnionSet <: LazySet` will automatically give more functionality to this (and other non-convex representations).
- Use it as Holy-trait like function (required reading: https://docs.julialang.org/en/v1/manual/methods/#Trait-based-dispatch-1).
    - In other words, if a given operation has been defined for any `LazySet` *and* it is a requirement that its input is convex, one can use `isconvextype` and dispatch on the intended function if the input is convex as required, otherwise give an error (or use another implementation), all this without performance penalty.
- Reachability algorithms using non-convex set representations (such as polynomial zonotopes).