Here we collect the new features, bug fixes, etc. for the next release.

#### Breaking changes

* 

#### Features

* added concrete `linear_map` of a lazy `Translation` ([#1442](https://github.com/JuliaReach/LazySets.jl/pull/1442))
* added `is_intersection_empty` between two `CartesianProductArray`s and between `CartesianProductArray` and `HPolyhedron` ([#1421](https://github.com/JuliaReach/LazySets.jl/pull/1421))
* added concrete `intersection` between two `CartesianProductArray`s ([#1421](https://github.com/JuliaReach/LazySets.jl/pull/1421))
* added decomposed intersection between `CartesianProductArray` and `AbstractPolyhedron` ([#1421](https://github.com/JuliaReach/LazySets.jl/pull/1421))
* added `AbstractZonotope` interface ([#1443](https://github.com/JuliaReach/LazySets.jl/pull/1443))
* added concrete `minkowski_sum` for `AbstractZonotope` ([#1444](https://github.com/JuliaReach/LazySets.jl/pull/1444))

#### Bug fixes

* added a precondition check to `constraints_list` of `Zonotope`s ([#1451](https://github.com/JuliaReach/LazySets.jl/pull/1451))

#### Enhancements

* (internal refactoring) outsourced package-requirement messages to a central place ([#1445](https://github.com/JuliaReach/LazySets.jl/pull/1445))
* added efficient version of `convex_hull` for four vertices in 2D ([#1434](https://github.com/JuliaReach/LazySets.jl/pull/1434))
* faster support function for `AbstractHyperrectangle`, `AbstractSingleton`, `Interval`, and `ZeroSet` ([#1454](https://github.com/JuliaReach/LazySets.jl/pull/1454))