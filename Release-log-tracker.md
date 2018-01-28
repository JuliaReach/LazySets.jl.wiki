Here we collect the new features, bug fixes, etc. for the releases.

#### Features
* added `is_intersection_empty` for two `Ball2`s ([#125](https://github.com/JuliaReach/LazySets.jl/pull/125))
* added (high-dimensional) `HPolytope` type ([#137](https://github.com/JuliaReach/LazySets.jl/pull/137))
* added (partial) lazy `Intersection` type ([#140](https://github.com/JuliaReach/LazySets.jl/pull/140))
* added lazy `SymmetricIntervalHull` type ([#96](https://github.com/JuliaReach/LazySets.jl/pull/96))
* added `Ellipsoid` type ([#156](https://github.com/JuliaReach/LazySets.jl/pull/156))
* added `Hyperplane` and `HalfSpace` types ([#160](https://github.com/JuliaReach/LazySets.jl/pull/160))
* added `ConvexHullArray` type ([#158](https://github.com/JuliaReach/LazySets.jl/pull/158))
* added concrete operations on zonotopes ([#174](https://github.com/JuliaReach/LazySets.jl/pull/174))
* added external *Polyhedra* library ([#173](https://github.com/JuliaReach/LazySets.jl/pull/173))
* improved support for numeric types such as `Rational` (various PRs)

#### Bug fixes
* fixed 2D Hyperrectangle decomposition ([#124](https://github.com/JuliaReach/LazySets.jl/pull/124) and [#142](https://github.com/JuliaReach/LazySets.jl/pull/142))
* fixed inverted behavior of `is_intersection_empty` ([#128](https://github.com/JuliaReach/LazySets.jl/pull/128))
* fixed some plot recipes for numeric types ([#144](https://github.com/JuliaReach/LazySets.jl/pull/144))
* fixed partial y-axis labels in documentation plots ([#154](https://github.com/JuliaReach/LazySets.jl/pull/154))
* fixed support vector for `Ball1` ([#171](https://github.com/JuliaReach/LazySets.jl/pull/171))
* fixed method ambiguities for `is_subset` and `is_intersection_empty` ([#172](https://github.com/JuliaReach/LazySets.jl/pull/172))

#### Minor changes
* added an assertion to check congruence to the `LinearMap` constructor ([#131](https://github.com/JuliaReach/LazySets.jl/pull/131))
* added required numeric type to `LazySet` and all subtypes ([#144](https://github.com/JuliaReach/LazySets.jl/pull/144))