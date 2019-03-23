Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Note: this release is fully compatible with Julia v0.6/v0.7/v1.0/v1.1.

#### Features

* added `convert` from hyperrectangular sets to `Hyperrectangle` ([#1224](https://github.com/JuliaReach/LazySets.jl/pull/1224)) and `CartesianProduct` of hyperrectangles to `Hyperrectangle` or to `Zonotope` [#1221](https://github.com/JuliaReach/LazySets.jl/pull/1221))
* added `⊆` for `CartesianProductArray`s ([#1225](https://github.com/JuliaReach/LazySets.jl/pull/1225))
* added `convert` from `CartesianProduct` of `Zonotope`s to a new `Zonotope` ([#1228](https://github.com/JuliaReach/LazySets.jl/pull/1228))
* added `convert` of the lazy `LinearMap` of a hyperrectangular set to a `Zonotope` ([#1232](https://github.com/JuliaReach/LazySets.jl/pull/1232)), and `LinearMap` of a `CartesianProduct` to a `Zonotope` ([#1237](https://github.com/JuliaReach/LazySets.jl/pull/1237))
* added `constraints_list` for `Zonotope`s of order < 1 (just falls back to vertex representation) ([#1241](https://github.com/JuliaReach/LazySets.jl/pull/1241))

#### Bug fixes

* fixed crash in `reduce_order` for `Zonotope`s with order smaller than one ([#1247](https://github.com/JuliaReach/LazySets.jl/pull/1247))
* fixed `overapproximate` of a `ConvexHull` of two `Zonotope`s for order smaller than one ([#1248](https://github.com/JuliaReach/LazySets.jl/pull/1248))

#### Enhancements

* revised usage of `import` and `using` (and hence fewer conflicts with other packages) ([#1218](https://github.com/JuliaReach/LazySets.jl/pull/1218))
* added faster `constraints_list` for `ResetMap` of a hyperrectangular set ([#1217](https://github.com/JuliaReach/LazySets.jl/pull/1217))
* `Zonotope`s now automatically remove zero generators ([#1246](https://github.com/JuliaReach/LazySets.jl/pull/1246))

#### Breaking changes

* 
