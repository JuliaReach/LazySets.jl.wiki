Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Luca Ferranti ([@lucaferranti](https://github.com/lucaferranti))

#### Breaking changes

- 

#### Features

- Add `reduce_order` for `SparsePolynomialZonotope` ([#3069](https://github.com/JuliaReach/LazySets.jl/pull/3069))
- Add `overapproximate` of a `QuadraticMap` of a `SparsePolynomialZonotope` with a `SparsePolynomialZonotope` ([#3056](https://github.com/JuliaReach/LazySets.jl/pull/3056))
- Add `translate` for `UnionSetArray` ([#3070](https://github.com/JuliaReach/LazySets.jl/pull/3070))

#### Enhancements

- Generalize `reduce_order` to `AbstractZonotope` ([#3071](https://github.com/JuliaReach/LazySets.jl/pull/3071))
- Generalize `box_approximation` to `LazySet` ([#3072](https://github.com/JuliaReach/LazySets.jl/pull/3072))
- Generalize `low`, `high`, `extrema` to `LazySet` ([#3074](https://github.com/JuliaReach/LazySets.jl/pull/3074))
- Generalize some `overapproximate` methods to `LazySet` ([#3075](https://github.com/JuliaReach/LazySets.jl/pull/3075))
- Let `box_approximation` use `extrema`, which is sometimes more efficient ([#3076](https://github.com/JuliaReach/LazySets.jl/pull/3076))
- Revise `EmptySet` code ([#3079](https://github.com/JuliaReach/LazySets.jl/pull/3079), [#3080](https://github.com/JuliaReach/LazySets.jl/pull/3080))
- Revise `HalfSpace` code ([#3081](https://github.com/JuliaReach/LazySets.jl/pull/3081))
- Revise `Interval` code ([#3084](https://github.com/JuliaReach/LazySets.jl/pull/3084), [#3087](https://github.com/JuliaReach/LazySets.jl/pull/3087))
- Revise `HParallelotope` code ([#3085](https://github.com/JuliaReach/LazySets.jl/pull/3085), [#3087](https://github.com/JuliaReach/LazySets.jl/pull/3087))
- Revise `Line2D` code ([#3088](https://github.com/JuliaReach/LazySets.jl/pull/3088))
- Revise `LineSegment` code ([#3089](https://github.com/JuliaReach/LazySets.jl/pull/3089))


#### Bug fixes

- Fix output dimension of `linear_map` for an `EmptySet` ([#3079](https://github.com/JuliaReach/LazySets.jl/pull/3079))
- Fix `project` of `Line2D` with block `[2, 1]` ([#3088](https://github.com/JuliaReach/LazySets.jl/pull/3088))

#### Internal changes

- Move docstrings for sparse polynomial zonotopes and code of `exact_sum` to files for binary operations ([#3067](https://github.com/JuliaReach/LazySets.jl/pull/3067))
- Update packages using `LazySets` ([#3066](https://github.com/JuliaReach/LazySets.jl/pull/3066))
- Reorder polynomial zonotopes in docs ([#3083](https://github.com/JuliaReach/LazySets.jl/pull/3083))