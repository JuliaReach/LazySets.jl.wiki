Here we collect the new features, bug fixes, etc. for the next release.

#### Breaking changes

* moved some internal helper functions to new `Arrays` module ([#1452](https://github.com/JuliaReach/LazySets.jl/pull/1452))
* renamed `delete_zero_columns` -> `delete_zero_columns!` and moved to new `Arrays` module ([#1452](https://github.com/JuliaReach/LazySets.jl/pull/1452))
* renamed `UnitVector` -> `SingleEntryVector` and moved to new `Arrays` module ([#1452](https://github.com/JuliaReach/LazySets.jl/pull/1452))
* renamed `iscounterclockwise` -> `is_cyclic_permutation` ([#1464](https://github.com/JuliaReach/LazySets.jl/pull/1464))
* delete sorting in two-points convex hull ([#1472](https://github.com/JuliaReach/LazySets.jl/pull/1472))

#### Features

* added concrete `linear_map` of a lazy `Translation` ([#1442](https://github.com/JuliaReach/LazySets.jl/pull/1442))
* added `is_intersection_empty` between two `CartesianProductArray`s and between `CartesianProductArray` and `HPolyhedron` ([#1421](https://github.com/JuliaReach/LazySets.jl/pull/1421))
* added concrete `intersection` between two `CartesianProductArray`s ([#1421](https://github.com/JuliaReach/LazySets.jl/pull/1421))
* added decomposed intersection between `CartesianProductArray` and `AbstractPolyhedron` ([#1421](https://github.com/JuliaReach/LazySets.jl/pull/1421))
* added `AbstractZonotope` interface ([#1443](https://github.com/JuliaReach/LazySets.jl/pull/1443))
* added concrete `minkowski_sum` for `AbstractZonotope` ([#1444](https://github.com/JuliaReach/LazySets.jl/pull/1444))
* approximate membership test for vectors ([#1484](https://github.com/JuliaReach/LazySets.jl/pull/1484))
* approximate `ispermutation` test for numbers in floating point ([#1484](https://github.com/JuliaReach/LazySets.jl/pull/1484))
* added concrete minkowski sum between polytopes ([#1479](https://github.com/JuliaReach/LazySets.jl/pull/1479)), see also for the `remove_redundant_constraints` function ([#1490](https://github.com/JuliaReach/LazySets.jl/pull/1490))

#### Bug fixes

* added a precondition check to `constraints_list` of `Zonotope`s ([#1451](https://github.com/JuliaReach/LazySets.jl/pull/1451)), for which we also defined `rank` for sparse matrices ([#1469](https://github.com/JuliaReach/LazySets.jl/pull/1469))
* fixed witness production in `isdisjoint` for hyperrectangles ([#1465](https://github.com/JuliaReach/LazySets.jl/pull/1465))
* fixed a bug in the concrete Minkowski sum of polygons in vertex representation ([#1474](https://github.com/JuliaReach/LazySets.jl/pull/1474))

#### Enhancements

* (internal refactoring) outsourced package-requirement messages to a central place ([#1445](https://github.com/JuliaReach/LazySets.jl/pull/1445))
* added efficient version of `convex_hull` for four vertices in 2D ([#1434](https://github.com/JuliaReach/LazySets.jl/pull/1434))
* faster support function for `AbstractHyperrectangle`, `AbstractSingleton`, `Interval`, and `ZeroSet` ([#1454](https://github.com/JuliaReach/LazySets.jl/pull/1454))
* let identity version of `overapproximate` accept additional arguments ([#1489](https://github.com/JuliaReach/LazySets.jl/pull/1489))
* removed `Pkg` requirement ([#1492](https://github.com/JuliaReach/LazySets.jl/pull/1492))
