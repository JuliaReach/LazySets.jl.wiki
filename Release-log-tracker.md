Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Note: this release is fully compatible with Julia v0.6/v0.7/v1.0/v1.1.

#### Breaking changes

* the keyword argument `use_polyhedra_library` in the intersection of two `AbstractPolyhedron` was removed; instead use `intersection(P, Q, backend=...)` with an appropriate Polyhedra backend, or use `backend=GLPKSolverLP()` to run a feasibility LP ([#1253](https://github.com/JuliaReach/LazySets.jl/pull/1253))
* `Expokit`, used in `LazySets` for working with matrix exponentials, is now an optional dependency; users have to load this package manually if they want to use that functionality ([#1290](https://github.com/JuliaReach/LazySets.jl/pull/1290))

#### Features

* added new template directions: 
    * `SphericalDirections` in 3D ([#1255](https://github.com/JuliaReach/LazySets.jl/pull/1255)), 
    * `PolarDirections` in 2D ([#1259](https://github.com/JuliaReach/LazySets.jl/pull/1259))
* added a `split` method for abstract hyperrectangles ([#1264](https://github.com/JuliaReach/LazySets.jl/pull/1264))
* added support function methods for `Zonotope` and `Ellipsoid` ([#1273](https://github.com/JuliaReach/LazySets.jl/pull/1273))
* added `isdisjoint` for two `Zonotope`s ([#1269](https://github.com/JuliaReach/LazySets.jl/pull/1269))

#### Bug fixes

* fixed an ambiguity in the overapproximation of the lazy `Intersection` between two polytopes ([#1257](https://github.com/JuliaReach/LazySets.jl/pull/1257))
* fixed a `BoundsError` when trying to plot polytopes which are empty ([#1274](https://github.com/JuliaReach/LazySets.jl/pull/1274))
* a translation of a set `X` along a vector `v` can be applied from the left (`v + X`) as well as from the right (`X + v`) ([#1302](https://github.com/JuliaReach/LazySets.jl/pull/1302))

#### Enhancements

* added a plot recipe for `EmptySet` ([#1254](https://github.com/JuliaReach/LazySets.jl/pull/1254))
* improve convex hull docs and better error messages ([#1282](https://github.com/JuliaReach/LazySets.jl/pull/1282), [#1285](https://github.com/JuliaReach/LazySets.jl/pull/1285))
* better error messages for inclusion and membership that cover the common misuses ([#1299](https://github.com/JuliaReach/LazySets.jl/pull/1299))
* set inclusion between a `LazySet` and an `AbstractPolyhedron` now uses the robust comparison method `_leq` from `src/comparisons.jl` ([#1297](https://github.com/JuliaReach/LazySets.jl/pull/1297))
* made `Expokit` an optional dependency ([#1290](https://github.com/JuliaReach/LazySets.jl/pull/1290))