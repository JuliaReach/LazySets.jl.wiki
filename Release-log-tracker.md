Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements
* We added support for the new Julia version (v0.7/v1). The previous Julia version (v0.6) is still supported.

#### Features
* added binary search option to `addconstraint!` and `σ` of `HPolygon`/`HPolygonOpt` ([#379](https://github.com/JuliaReach/LazySets.jl/pull/379))

#### Bug fixes
* fixed membership check of `ExponentialMap` ([#485](https://github.com/JuliaReach/LazySets.jl/pull/485))
* fixed inconsistent index caching of `HPolygonOpt` ([#553](https://github.com/JuliaReach/LazySets.jl/pull/553))
* fixed error tolerance for `Rational` types in *iterative refinement* ([#567](https://github.com/JuliaReach/LazySets.jl/pull/567))

#### Minor changes
* renamed `is_subset` to `⊆` ([#457](https://github.com/JuliaReach/LazySets.jl/pull/457))
* made `LineSegment` a subtype of `AbstractPointSymmetricPolytope` ([#448](https://github.com/JuliaReach/LazySets.jl/pull/448))
* made `VPolytope`'s constructor from a `VPolygon` copy the vertices (instead of sharing) ([#464](https://github.com/JuliaReach/LazySets.jl/pull/464))
* reordered and added type parameters of `LinearMap` ([#472](https://github.com/JuliaReach/LazySets.jl/pull/472))
* unified signature of `σ`, particularly by requiring the same numeric type for direction and set ([#478](https://github.com/JuliaReach/LazySets.jl/pull/478))