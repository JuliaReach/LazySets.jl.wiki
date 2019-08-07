Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

#### Breaking changes

#### Features

#### Enhancements

- the function `project` is now exported from the `LazySets.Approximations` module ([#1571](https://github.com/JuliaReach/LazySets.jl/pull/1571))
- more efficient `ngens` method for `AbstractHyperrectangle` ([#1573](https://github.com/JuliaReach/LazySets.jl/pull/1573))
- Robust set membership for AbstractHyperrectangle ([#1577](https://github.com/JuliaReach/LazySets.jl/pull/1577))

#### Bugfixes

---

# RELEASE [LOG FOR v1.16.0](https://github.com/JuliaRegistries/General/pull/2487)

This release was prepared during JuliaReachDays1, for more information see https://github.com/JuliaReach/JuliaReach-website/wiki#juliareach-days-1---ist-austria-july-29-aug-2-2019.

#### Announcements

* the functionality of the `Approximations` module is now exported (this adds the new package requirement `Reexport`) ([#1567](https://github.com/JuliaReach/LazySets.jl/pull/1567))

#### Breaking changes

* we now return a `Diagonal` matrix for `get_A(::ResetMap)`
([#1522](https://github.com/JuliaReach/LazySets.jl/pull/1522))
* added explicit requirement that `SymmetricIntervalHull` is only
applied to a bounded set
([#1525](https://github.com/JuliaReach/LazySets.jl/pull/1525))
* we now explicitly check that `low < high` in the corresponding
`Hyperrectangle` constructor
([#1520](https://github.com/JuliaReach/LazySets.jl/pull/1520))

#### Features

* optional global tolerance setting for numeric comparisons ([#1510](https://github.com/JuliaReach/LazySets.jl/pull/1510))
* concrete Minkowski sum in halfspace representation ([#1508](https://github.com/JuliaReach/LazySets.jl/pull/1508))
* added lazy `AffineMap` set type ([#1360](https://github.com/JuliaReach/LazySets.jl/pull/1360))
* support function for `Rectification` ([#1381](https://github.com/JuliaReach/LazySets.jl/pull/1381))
* added `CustomDirections` and `isbounding` methods for `AbstractDirections` ([#1293](https://github.com/JuliaReach/LazySets.jl/pull/1293))
* added concrete rectification for hyperrectangular sets ([#1552](https://github.com/JuliaReach/LazySets.jl/pull/1552))
* added `constraints_list` of a polyhedral `MinkowskiSum` ([#1569](https://github.com/JuliaReach/LazySets.jl/pull/1569))

#### Enhancements

* generalized some `is_intersection_empty` methods to
`AbstractPolyhedron`
([#1501](https://github.com/JuliaReach/LazySets.jl/pull/1501))
* added internal methods `right_turn(u, v)` and `is_right_turn(O, u, v)`
([#1514](https://github.com/JuliaReach/LazySets.jl/pull/1514))
* defined absorbing elements for map types
([#1519](https://github.com/JuliaReach/LazySets.jl/pull/1519))
* generalized `isdisjoint(::CPA, ::HPolyhedron)` to `AbstractPolyhedron` ([#1502](https://github.com/JuliaReach/LazySets.jl/pull/1502))
* declared neutral element of `UnionSet` ([#1516](https://github.com/JuliaReach/LazySets.jl/pull/1516))
* asserted compactness in some support-function methods of `Intersection` and generalized to `AbstractPolyhedron` ([#1517](https://github.com/JuliaReach/LazySets.jl/pull/1517))
* faster intersection check between `CartesianProductArray` and `AbstractHyperrectangle` ([#1458](https://github.com/JuliaReach/LazySets.jl/pull/1458))
* faster support vector/function for `BallInf` ([#1466](https://github.com/JuliaReach/LazySets.jl/pull/1466))
* use `LazySets._rtol` in the `Approximations` module instead of `TOL` ([#1554](https://github.com/JuliaReach/LazySets.jl/pull/1554))
* faster `vertices_list` for `AbstractHyperrectangle`s (particularly flat ones) ([#1467](https://github.com/JuliaReach/LazySets.jl/pull/1467))
* remove redundancies in zonotope's vertices list ([#1550](https://github.com/JuliaReach/LazySets.jl/pull/1550))
* generalized inclusion check of a `LazySet` in a polyhedral `LazySet` (previously: `LazySet` in an `AbstractPolyhedron`) ([#1566](https://github.com/JuliaReach/LazySets.jl/pull/1566))
* concrete `minkowski_sum` of two `AbstractHyperrectangle`s now returns a `Hyperrectangle` ([#1568](https://github.com/JuliaReach/LazySets.jl/pull/1568))

#### Bugfixes

* fixed `is_intersection_empty` of `Universe` and `Hyperplane`
([#1501](https://github.com/JuliaReach/LazySets.jl/pull/1501))
* conversion from a `Polyhedra.Halfspace` whose normal direction is ignored ([#1542](https://github.com/JuliaReach/LazySets.jl/pull/1542))
* fixed repeated-constraint removal from list of constraints ([#1549](https://github.com/JuliaReach/LazySets.jl/pull/1549))