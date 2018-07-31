Here we collect the new features, bug fixes, etc. for the next release.

#### Features
* added benchmarking capabilities ([#356](https://github.com/JuliaReach/LazySets.jl/pull/356))
* added `an_element` function for `LinearMap` ([#374](https://github.com/JuliaReach/LazySets.jl/pull/374))
* added concrete `linear_map` functions for polytopes and singletons ([#373](https://github.com/JuliaReach/LazySets.jl/pull/373))
* added lazy `IntersectionArray` type ([#390](https://github.com/JuliaReach/LazySets.jl/pull/390))
* added functions to convert into `HPolygon` from `VPolygon`, `AbstractSingleton`, and `LineSegment` ([#376](https://github.com/JuliaReach/LazySets.jl/pull/376))
* added concrete intersection of two hyperrectangles ([#399](https://github.com/JuliaReach/LazySets.jl/pull/399))

#### Bug fixes

* fixed performance regression in `LinearMap` ([#205](https://github.com/JuliaReach/LazySets.jl/pull/205))
* fixed caching issue in `CacheMinkowskiSum` ([#367](https://github.com/JuliaReach/LazySets.jl/pull/367))
* fixed crash when printin error message in `VPolygon` ([#393](https://github.com/JuliaReach/LazySets.jl/pull/393))
* fixed change of numeric type in `LinearMap` of `ZeroSet` ([#413](https://github.com/JuliaReach/LazySets.jl/pull/413))
* fixed `vertices_list` of `HPolytope` ([#425](https://github.com/JuliaReach/LazySets.jl/pull/425))
* fixed `intersect` to fall back to `Intersection` only for `LazySet` types ([#429](https://github.com/JuliaReach/LazySets.jl/pull/429))
* fixed `SymmetricIntervalHull`'s `radius_hyperrectangle` function ([#421](https://github.com/JuliaReach/LazySets.jl/pull/421))

#### Minor changes

* fixed Julia v0.7 deprecation warnings ([#358](https://github.com/JuliaReach/LazySets.jl/pull/358), [#403](https://github.com/JuliaReach/LazySets.jl/pull/403), [#404](https://github.com/JuliaReach/LazySets.jl/pull/404))
* fixed inconsistency in `VPolygon` (renamed `vertices_list` field to `vertices`) ([#385](https://github.com/JuliaReach/LazySets.jl/pull/385))
* replaced explicit error checks for function inputs by `@assert` ([#392](https://github.com/JuliaReach/LazySets.jl/pull/392))
* added fixed version numbers for package in REQUIRE ([#418](https://github.com/JuliaReach/LazySets.jl/pull/418))
* changed numeric type of `Ellipsoid` to `AbstractFloat` ([#434](https://github.com/JuliaReach/LazySets.jl/pull/434))
* changed return type of `intersection` of two `Line`s to a `Singleton` ([#408](https://github.com/JuliaReach/LazySets.jl/pull/408))