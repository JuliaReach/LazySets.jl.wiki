Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- Rename `VPolygonNC` to `Polygon` ([#3138](https://github.com/JuliaReach/LazySets.jl/pull/3138))
- `Translation` of `EmptySet` and `Universe` are now simplified automatically (absorbing elements) ([#3184](https://github.com/JuliaReach/LazySets.jl/pull/3184))

#### Features

- Add some functionality for `VPolygonNC` ([#3127](https://github.com/JuliaReach/LazySets.jl/pull/3127))
- Add unary convex hull of general sets with a `vertices_list` method ([#3148](https://github.com/JuliaReach/LazySets.jl/pull/3148))
- Add `is_polyhedral` for `Bloating` ([#3154](https://github.com/JuliaReach/LazySets.jl/pull/3154))
- Add `isboundedtype` for `CachedMinkowskiSum` ([#3170](https://github.com/JuliaReach/LazySets.jl/pull/3170))

#### Enhancements

- Revise `iterative_refinement` code ([#3121](https://github.com/JuliaReach/LazySets.jl/pull/3121))
- Revise `template_directions` code ([#3122](https://github.com/JuliaReach/LazySets.jl/pull/3122))
- Generalize plotting to `LazySet` ([#3127](https://github.com/JuliaReach/LazySets.jl/pull/3127))
- Revise `decompositions` code ([#3128](https://github.com/JuliaReach/LazySets.jl/pull/3128))
- Revise `distance` code and generalize to `LazySet` ([#3129](https://github.com/JuliaReach/LazySets.jl/pull/3129))
- Revise `exact_sum` code ([#3130](https://github.com/JuliaReach/LazySets.jl/pull/3130))
- Revise `isstrictsubset` code and generalize to `LazySet` ([#3131](https://github.com/JuliaReach/LazySets.jl/pull/3131))
- Revise `linear_combination` code ([#3132](https://github.com/JuliaReach/LazySets.jl/pull/3132))
- Revise `minkowski_difference` code and generalize to `LazySet` ([#3133](https://github.com/JuliaReach/LazySets.jl/pull/3133))
- Revise `difference` code and generalize to `LazySet` ([#3134](https://github.com/JuliaReach/LazySets.jl/pull/3134))
- Revise `cartesian_product` code and generalize to `LazySet` ([#3135](https://github.com/JuliaReach/LazySets.jl/pull/3135))
- Revise plot recipes ([#3139](https://github.com/JuliaReach/LazySets.jl/pull/3139))
- Change default overapproximation of polynomial zonotopes ([#3139](https://github.com/JuliaReach/LazySets.jl/pull/3139))
- Revise `AbstractSingleton` code (in particular, the membership check is now approximate) ([#3143](https://github.com/JuliaReach/LazySets.jl/pull/3143))
- Remove unused type parameters ([#3141](https://github.com/JuliaReach/LazySets.jl/pull/3141))
- Revise `overapproximate` code and generalize to `LazySet` ([#3140](https://github.com/JuliaReach/LazySets.jl/pull/3140))
- Add some sets to unions `CompactSet` and `NonCompactSet` ([#3142](https://github.com/JuliaReach/LazySets.jl/pull/3142))
- Revise `AbstractPolytope` code ([#3144](https://github.com/JuliaReach/LazySets.jl/pull/3144))
- Revise `minkowski_sum` code and generalize to `LazySet` ([#3145](https://github.com/JuliaReach/LazySets.jl/pull/3145))
- Revise `intersection` code and generalize to `LazySet` ([#3147](https://github.com/JuliaReach/LazySets.jl/pull/3147))
- Revise `LazySet` code ([#3149](https://github.com/JuliaReach/LazySets.jl/pull/3149))
- Revise `AbstractPolygon` code ([#3151](https://github.com/JuliaReach/LazySets.jl/pull/3151))
- Revise `convex_hull` code and generalize to `LazySet` (behavioral change: vertices are sorted in 1D) ([#3148](https://github.com/JuliaReach/LazySets.jl/pull/3148))
- Revise `AbstractPolyhedron` code ([#3150](https://github.com/JuliaReach/LazySets.jl/pull/3150))
- Revise `AbstractCentrallySymmetric` code ([#3152](https://github.com/JuliaReach/LazySets.jl/pull/3152))
- Revise `AbstractCentrallySymmetricPolytopic` code ([#3153](https://github.com/JuliaReach/LazySets.jl/pull/3153))
- Revise `issubset` code and generalize to `LazySet` (behavioral change: use some approximate equality checks) ([#3154](https://github.com/JuliaReach/LazySets.jl/pull/3154))
- Revise `Bloating` code ([#3103](https://github.com/JuliaReach/LazySets.jl/pull/3103))
- Revise `isdisjoint` code and generalize to `LazySet` ([#3156](https://github.com/JuliaReach/LazySets.jl/pull/3156))
- Revise `AbstractHyperrectangle` code ([#3157](https://github.com/JuliaReach/LazySets.jl/pull/3157))
- Revise `convert` code and generalize to `LazySet` ([#3159](https://github.com/JuliaReach/LazySets.jl/pull/3159))
- Revise `AbstractPolyhedron` code ([#3161](https://github.com/JuliaReach/LazySets.jl/pull/3161))
- Revise `HPolyhedron` code ([#3162](https://github.com/JuliaReach/LazySets.jl/pull/3162))
- Revise `AbstractAffineMap` code ([#3163](https://github.com/JuliaReach/LazySets.jl/pull/3163))
- Revise `HPolygon`, `HPolygonOpt`, and `AbstractHPolygon` code ([#3164](https://github.com/JuliaReach/LazySets.jl/pull/3164))
- Revise `macros` code ([#3165](https://github.com/JuliaReach/LazySets.jl/pull/3165))
- Revise `DensePolynomialZonotope` code ([#3166](https://github.com/JuliaReach/LazySets.jl/pull/3166))
- Revise `SimpleSparsePolynomialZonotope` code ([#3167](https://github.com/JuliaReach/LazySets.jl/pull/3167))
- Revise `AffineMap` code ([#3168](https://github.com/JuliaReach/LazySets.jl/pull/3168))
- Revise `CachedMinkowskiSum` code ([#3170](https://github.com/JuliaReach/LazySets.jl/pull/3170))
- Revise `CartesianProductArray` code ([#3171](https://github.com/JuliaReach/LazySets.jl/pull/3171))
- Revise `ConvexHullArray` code and generalize to `LazySet` ([#3172](https://github.com/JuliaReach/LazySets.jl/pull/3172))
- Revise `IntersectionArray` code ([#3173](https://github.com/JuliaReach/LazySets.jl/pull/3173))
- Revise `MinkowskiSumArray` code ([#3174](https://github.com/JuliaReach/LazySets.jl/pull/3174))
- Revise `UnionSetArray` code and generalize to `LazySet` ([#3175](https://github.com/JuliaReach/LazySets.jl/pull/3175))
- Revise `CartesianProduct` code ([#3176](https://github.com/JuliaReach/LazySets.jl/pull/3176))
- Revise `ConvexHull` code and generalize to `LazySet` ([#3177](https://github.com/JuliaReach/LazySets.jl/pull/3177))
- Revise `Intersection` code ([#3178](https://github.com/JuliaReach/LazySets.jl/pull/3178))
- Revise `MinkowskiSum` code ([#3179](https://github.com/JuliaReach/LazySets.jl/pull/3179))
- Revise `UnionSet` code and generalize to `LazySet` ([#3180](https://github.com/JuliaReach/LazySets.jl/pull/3180))
- Revise `InverseLinearMap` code ([#3181](https://github.com/JuliaReach/LazySets.jl/pull/3181))
- Revise `QuadraticMap` code ([#3182](https://github.com/JuliaReach/LazySets.jl/pull/3182))
- Revise `ResetMap` code ([#3183](https://github.com/JuliaReach/LazySets.jl/pull/3183))
- Revise `Translation` code ([#3184](https://github.com/JuliaReach/LazySets.jl/pull/3184))
- Generalize `ConvexSet` methods to `LazySet` ([#3185](https://github.com/JuliaReach/LazySets.jl/pull/3185))
- Revise `SymmetricIntervalHull` code and generalize to `LazySet` ([#3187](https://github.com/JuliaReach/LazySets.jl/pull/3187))
- Revise `LinearMap` code ([#3188](https://github.com/JuliaReach/LazySets.jl/pull/3188))
- Revise `ExponentialMap` code ([#3189](https://github.com/JuliaReach/LazySets.jl/pull/3189))
- Revise `SparsePolynomialZonotope` code ([#3190](https://github.com/JuliaReach/LazySets.jl/pull/3190))
- Revise `AbstractZonotope` code ([#3191](https://github.com/JuliaReach/LazySets.jl/pull/3191))
- Revise `Rectification` code (in particular finish the `∈` implementation) and generalize to `LazySet` ([#3192](https://github.com/JuliaReach/LazySets.jl/pull/3192))

#### Bug fixes

- Fix plotting of 3D singletons via `plot` ([#3143](https://github.com/JuliaReach/LazySets.jl/pull/3143))
- Fix empty `intersection` of two `VPolygon`s/`VPolytope`s ([#3147](https://github.com/JuliaReach/LazySets.jl/pull/3147))
- Fix a crash in `⊆(::LazySet, ::UnionSetArray)` ([#3154](https://github.com/JuliaReach/LazySets.jl/pull/3154))
- Let the `InverseLinearMap` constructors from `ZeroSet` and `EmptySet` produce consistent dimensions ([#3181](https://github.com/JuliaReach/LazySets.jl/pull/3181))
- Make `dim` of `ConvexHullArray` and `UnionSetArray` consistent with other array set types ([#3172](https://github.com/JuliaReach/LazySets.jl/pull/3172), [#3175](https://github.com/JuliaReach/LazySets.jl/pull/3175))
- `LinearMap` of an `EmptySet` now correctly changes the dimension ([#3188](https://github.com/JuliaReach/LazySets.jl/pull/3188))
- `ExponentialMap` of an `EmptySet` now correctly changes the dimension ([#3189](https://github.com/JuliaReach/LazySets.jl/pull/3189))

#### Internal changes

- Outsource `ExponentialProjectionMap` to its own file ([#3189](https://github.com/JuliaReach/LazySets.jl/pull/3189))
- Outsource `FallbackGeneratorIterator` to `ReachabilityBase` (now called `ColumnIterator`)