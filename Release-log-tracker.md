Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Note: this release is fully compatible with Julia v0.7/1.0 and also with Julia v0.6.

#### Features

* added parallel module with box approximation implementation ([#905](https://github.com/JuliaReach/LazySets.jl/pull/905))
* added `UnionSet` type ([#922](https://github.com/JuliaReach/LazySets.jl/pull/922))
* added numeric conversion of `HalfSpace` ([#985](https://github.com/JuliaReach/LazySets.jl/pull/985))
* added binary convex hull (polygons, v-polytopes) ([#953](https://github.com/JuliaReach/LazySets.jl/pull/953))
 
#### Bug fixes

* accept arbitrary vectors in `σ` for `HPolyhedron`/`HPolytope` ([#1013](https://github.com/JuliaReach/LazySets.jl/pull/1013))

#### Enhancements

* allow abstract vector in `Singleton` ([#970](https://github.com/JuliaReach/LazySets.jl/pull/970))
* make `low`/`high` methods of `Interval` faster ([#971](https://github.com/JuliaReach/LazySets.jl/pull/971))
* added `copy` method to the `LazySet` interface ([#1002](https://github.com/JuliaReach/LazySets.jl/pull/1002))
* added comparisons in floating point with approximately-zero checks ([#929](https://github.com/JuliaReach/LazySets.jl/pull/929))
* added faster box approximation of a `Zonotope` ([#1019](https://github.com/JuliaReach/LazySets.jl/pull/1019))
* faster conversion from `Zonotope` to `HPolytope` ([#958](https://github.com/JuliaReach/LazySets.jl/pull/958))