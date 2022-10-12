Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Luca Ferranti ([@lucaferranti](https://github.com/lucaferranti))
- Mauricio Vanzulli ([@mvanzulli](https://github.com/mvanzulli)) **first-time contribution**

#### Breaking changes

- The `normalize` option in the `Line` constructor now defaults to `false` ([#3086](https://github.com/JuliaReach/LazySets.jl/pull/3086))
- `symmetric_interval_hull` of an `Interval` now also returns a `Hyperrectangle` (makes the function type stable) ([#3118](https://github.com/JuliaReach/LazySets.jl/pull/3118))

#### Features

- Add `reduce_order` for `SparsePolynomialZonotope` ([#3069](https://github.com/JuliaReach/LazySets.jl/pull/3069))
- Add `overapproximate` of a `QuadraticMap` of a `SparsePolynomialZonotope` with a `SparsePolynomialZonotope` ([#3056](https://github.com/JuliaReach/LazySets.jl/pull/3056))
- Add `translate` for `UnionSetArray` ([#3070](https://github.com/JuliaReach/LazySets.jl/pull/3070))
- Add non-convex polygon type `VPolygonNC` ([#3116](https://github.com/JuliaReach/LazySets.jl/pull/3116))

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
- Revise `Line` code ([#3086](https://github.com/JuliaReach/LazySets.jl/pull/3086))
- Revise `Hyperplane` code ([#3090](https://github.com/JuliaReach/LazySets.jl/pull/3090))
- Revise `RotatedHyperrectangle` code ([#3091](https://github.com/JuliaReach/LazySets.jl/pull/3091))
- Revise `Singleton` code ([#3092](https://github.com/JuliaReach/LazySets.jl/pull/3092))
- Revise `ZeroSet` code ([#3093](https://github.com/JuliaReach/LazySets.jl/pull/3093))
- Revise `Universe` code ([#3094](https://github.com/JuliaReach/LazySets.jl/pull/3094))
- Revise `Hyperrectangle` code ([#3095](https://github.com/JuliaReach/LazySets.jl/pull/3095))
- Revise `Star` code; in particular, `rand` now returns a more general set ([#3096](https://github.com/JuliaReach/LazySets.jl/pull/3096))
- Revise `Zonotope` code ([#3097](https://github.com/JuliaReach/LazySets.jl/pull/3097))
- Generalize `Javis` and `Polyhedra` interfaces to `LazySet` ([#3098](https://github.com/JuliaReach/LazySets.jl/pull/3098))
- Revise `QuadraticMap` code ([#3099](https://github.com/JuliaReach/LazySets.jl/pull/3099))
- Revise sampling code and generalize to `LazySet` ([#3100](https://github.com/JuliaReach/LazySets.jl/pull/3100))
- Revise `HPolytope` code ([#3102](https://github.com/JuliaReach/LazySets.jl/pull/3102))
- Add `isbounded` method for list of constraints ([#3102](https://github.com/JuliaReach/LazySets.jl/pull/3102))
- Revise `VPolygon` code ([#3106](https://github.com/JuliaReach/LazySets.jl/pull/3106))
- Revise `AbstractPolynomialZonotope` and `AbstractStar` code ([#3109](https://github.com/JuliaReach/LazySets.jl/pull/3109))
- Revise helper functions and generalize to `LazySet` ([#3110](https://github.com/JuliaReach/LazySets.jl/pull/3110))
- Revise `Parallel` code and generalize to `LazySet` ([#3112](https://github.com/JuliaReach/LazySets.jl/pull/3112))
- Revise `paraview` code and generalize to `LazySet` ([#3113](https://github.com/JuliaReach/LazySets.jl/pull/3113))
- Revise `plot3d` code and generalize to `LazySet` ([#3114](https://github.com/JuliaReach/LazySets.jl/pull/3114))
- Revise `Complement` code and generalize to `LazySet` ([#3104](https://github.com/JuliaReach/LazySets.jl/pull/3104))
- Revise `VPolytope` code ([#3107](https://github.com/JuliaReach/LazySets.jl/pull/3107))
- Revise `box_approximation` `ballinf_approximation` and `symmetric_interval_hull` code ([#3118](https://github.com/JuliaReach/LazySets.jl/pull/3118))
- `concretize(::SymmetricIntervalHull)` does not call `concretize` recursively anymore ([#3118](https://github.com/JuliaReach/LazySets.jl/pull/3118))
- Revise some `Approximations` code, in particular extend `underapproximate` via support-vector queries in given directions to unbounded sets (at least in principle; many sets throw an error in these cases) ([#3119](https://github.com/JuliaReach/LazySets.jl/pull/3119))

#### Bug fixes

- Fix output dimension of `linear_map` for an `EmptySet` ([#3079](https://github.com/JuliaReach/LazySets.jl/pull/3079))
- Fix `project` of `Line2D` with block `[2, 1]` ([#3088](https://github.com/JuliaReach/LazySets.jl/pull/3088))
- Fix `normalize` option in `Line` constructor ([#3086](https://github.com/JuliaReach/LazySets.jl/pull/3086))
- Fix `linear_map` for `Line` (could fail if the result was a singleton) ([#3086](https://github.com/JuliaReach/LazySets.jl/pull/3086))
- Fix `linear_map` for `ZeroSet` (always returned a `Float64` set) ([#3093](https://github.com/JuliaReach/LazySets.jl/pull/3093))
- Fix `genmat` for `Hyperrectangle`s with sparse vectors ([#3095](https://github.com/JuliaReach/LazySets.jl/pull/3095))
- Fix `project` of `VPolygon` ([#3106](https://github.com/JuliaReach/LazySets.jl/pull/3106))
- Fix `(de)activate_assertions` ([#3111](https://github.com/JuliaReach/LazySets.jl/pull/3111))
- Fix `translate!`, `project`, and `tohrep` for `VPolytope` ([#3107](https://github.com/JuliaReach/LazySets.jl/pull/3107))
- Fix `underapproximate` with a `Hyperrectangle` (sometimes crashed) ([#3119](https://github.com/JuliaReach/LazySets.jl/pull/3119))

#### Internal changes

- Move docstrings for sparse polynomial zonotopes and code of `exact_sum` to files for binary operations ([#3067](https://github.com/JuliaReach/LazySets.jl/pull/3067))
- Update packages using `LazySets` ([#3066](https://github.com/JuliaReach/LazySets.jl/pull/3066))
- Reorder polynomial zonotopes in docs ([#3083](https://github.com/JuliaReach/LazySets.jl/pull/3083))
- Remove `box_approximation_helper` ([#3118](https://github.com/JuliaReach/LazySets.jl/pull/3118))