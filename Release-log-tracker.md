Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

#### Features
* added `constrained_dimensions` method for `HPolyhedron` ([#933](https://github.com/JuliaReach/LazySets.jl/pull/933))
* binary concrete `convex_hull` now removes redundant vertices ([#944](https://github.com/JuliaReach/LazySets.jl/pull/944))

#### Bug fixes
* fixed `issubset` and box approximation methods for `EmptySet` ([#931](https://github.com/JuliaReach/LazySets.jl/pull/931))

#### Minor changes
* added lazy `decompose` method using `LinearMap` ([#935](https://github.com/JuliaReach/LazySets.jl/pull/935))