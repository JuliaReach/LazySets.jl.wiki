Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Note: this release is fully compatible with Julia v0.6/v0.7/v1.0/v1.1.

#### Features

* the unary function `convex_hull(::Vector{AbstractVector})` now accepts points of arbitrary dimension >= 1, using specific algorithms for the uni-dimensional, two-dimensional and higher dimensional cases ([#1168](https://github.com/JuliaReach/LazySets.jl/pull/1168))
* use promotion for the concrete linear map of polyhedra, allowing to use mixed numeric types ([#1153](https://github.com/JuliaReach/LazySets.jl/pull/1156))

#### Bug fixes

* fixed an index problem in `constraints_list` of `Zonotope` ([#1153](https://github.com/JuliaReach/LazySets.jl/pull/1153))
* fixed a crash in `linear_map` for polyhedra if the matrix was non-square ([#1164](https://github.com/JuliaReach/LazySets.jl/pull/1164))
* fixed return type for rectangular linear maps ([#1167](https://github.com/JuliaReach/LazySets.jl/pull/1167))

#### Enhancements

* `×` is now exported correctly ([#1149](https://github.com/JuliaReach/LazySets.jl/pull/1149))
* conversion from polytopic types to `HPolytope` now call the `constraints_list` method (required by the interface), see  ([#1155](https://github.com/JuliaReach/LazySets.jl/pull/1155))
* conversion from one-dimensional hyperrectangular sets to interval ([#1157](https://github.com/JuliaReach/LazySets.jl/pull/1157))
* overapproximation of hyperrectangular sets with intervals is faster, now falling back to a specific `convert` method ([#1157](https://github.com/JuliaReach/LazySets.jl/pull/1157))
* faster overapproximation of CartesianProductArray of hyperrectangular sets ([#1162](https://github.com/JuliaReach/LazySets.jl/pull/1162))
* faster hyperrectangular approximation of the lazy linear map of a hyperrectangular set ([#1172](https://github.com/JuliaReach/LazySets.jl/pull/1172))
* faster `overapproximate` with `HPolygon` and box directions ([#1180](https://github.com/JuliaReach/LazySets.jl/pull/1180))

#### Breaking changes

* 