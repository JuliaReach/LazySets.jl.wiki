Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

#### Features
* added `constrained_dimensions` method for `HPolyhedron` ([#933](https://github.com/JuliaReach/LazySets.jl/pull/933))
* binary concrete `convex_hull` now removes redundant vertices ([#944](https://github.com/JuliaReach/LazySets.jl/pull/944))
* added `ρ` for unbounded `Hyperplane` and `HalfSpace` ([#940](https://github.com/JuliaReach/LazySets.jl/pull/940))
* added `isbounded` methods for all set types ([#956](https://github.com/JuliaReach/LazySets.jl/pull/956))

#### Bug fixes
* fixed `issubset` and box approximation methods for `EmptySet` ([#931](https://github.com/JuliaReach/LazySets.jl/pull/931))

#### Minor changes
* added lazy `decompose` method using `LinearMap` ([#935](https://github.com/JuliaReach/LazySets.jl/pull/935))
* added dimensionality assertions in `convex_hull` ([#945](https://github.com/JuliaReach/LazySets.jl/pull/945
))
* remove redundant vertices by default in higher-dimensional convex hull with Polyhedra ([#944](https://github.com/JuliaReach/LazySets.jl/pull/944))
* update plotting recipes for polytopes ([#937](https://github.com/JuliaReach/LazySets.jl/pull/937))
* `low`/`high` for `Interval` is now consistent with corresponding methods for other `AbstractHyperrectangle` set types; use `min`/`max` for the old behavior ([#959](https://github.com/JuliaReach/LazySets.jl/pull/959))


