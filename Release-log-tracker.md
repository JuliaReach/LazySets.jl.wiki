Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Note: this release is fully compatible with Julia v1.0/v1.1.

#### Breaking changes

* Added `Project.toml` and removed the REQUIRE file ([#1322](https://github.com/JuliaReach/LazySets.jl/pull/1322)) and dropped support for Julia versions earlier than v1.0
* Plot recipes now use iterative refinement by default ([#1303](https://github.com/JuliaReach/LazySets.jl/pull/1303))
* Changed (increased) the default absolute zero tolerance for Floats ([#1341](https://github.com/JuliaReach/LazySets.jl/pull/1341))

#### Features

* Conversion of hyperrectangles to cartesian products of intervals ([#1336](https://github.com/JuliaReach/LazySets.jl/pull/1336))
* Set difference between intervals ([#1330](https://github.com/JuliaReach/LazySets.jl/pull/1330))
* Set membership for lazy translation ([#1363](https://github.com/JuliaReach/LazySets.jl/pull/1363))
* Concrete `intersection` between an `Interval` and general `LazySet`s ([#1345](https://github.com/JuliaReach/LazySets.jl/pull/1345))
* Added `PolynomialZonotope` set representation ([#1370](https://github.com/JuliaReach/LazySets.jl/pull/1370))
* Concrete `minkowski_sum` for `VPolygon`s ([#1377](https://github.com/JuliaReach/LazySets.jl/pull/1377))

#### Bug fixes

* Fix diagonal matrix times `UnitVector` ([#1362](https://github.com/JuliaReach/LazySets.jl/pull/1362))
* `tohrep` of an empty `VPolytope`/`VPolygon` now returns an `EmptySet` ([#1371](https://github.com/JuliaReach/LazySets.jl/pull/1371))
* The convex hull of empty `VPolytope`'s is an empty `VPolytope` ([#1369](https://github.com/JuliaReach/LazySets.jl/pull/1369))
* Conversion to `polyhedron` now doesn't break with an empty `VPolytope` ([#1373](https://github.com/JuliaReach/LazySets.jl/pull/1373))

#### Enhancements

* Faster disjointness check for intervals ([#1323](https://github.com/JuliaReach/LazySets.jl/pull/1323))
* Added a `generators` getter for `Zonotope`s ([#1313](https://github.com/JuliaReach/LazySets.jl/pull/1313))
* Robust point-in-polygon check ([#1340](https://github.com/JuliaReach/LazySets.jl/pull/1340))
* In conversion from HPolytope to HPolygon, set the `prune` option such that it removes redundant constraints by default ([#1342](https://github.com/JuliaReach/LazySets.jl/pull/1342))
* We revised plot recipes defaults, letting `alpha < 1` and `aspectratio=1`, and properly used the no-alias version of the argument names ([#1304](https://github.com/JuliaReach/LazySets.jl/pull/1304)) 
* Compute vertices of `HPolytope` in two-dimensions using the algorithm for convex polygons ([#1338](https://github.com/JuliaReach/LazySets.jl/pull/1338))
* Added `_isapprox` for general `Real`s ([#1367](https://github.com/JuliaReach/LazySets.jl/pull/1367))
* Faster concrete `intersection` between an `Interval` and a polyhedron ([#1345](https://github.com/JuliaReach/LazySets.jl/pull/1345))
* Improve binary convex hull of `VPolytope`, using specializations for dimensions 1 and 2 ([#1369](https://github.com/JuliaReach/LazySets.jl/pull/1369))
