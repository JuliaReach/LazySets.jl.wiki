Here we collect the new features, bug fixes, etc. for the next release.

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

* optional global tolerance setting for numeric comparisons([#1510](https://github.com/JuliaReach/LazySets.jl/pull/1510))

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

#### Bugfixes

* fixed `is_intersection_empty` of `Universe` and `Hyperplane`
([#1501](https://github.com/JuliaReach/LazySets.jl/pull/1501))
* conversion from a `Polyhedra.Halfspace` whose normal direction is ignored ([#1542](https://github.com/JuliaReach/LazySets.jl/pull/1542))


----


## RELEASE LOG FOR v1.15.0

#### Breaking changes

* renamed internal `_to_minus_vector` -> `to_negative_vector` function ([#1504](https://github.com/JuliaReach/LazySets.jl/pull/1504))
* added explicit non-zero requirement to normal direction of `Line`/`Hyperplane`/`HalfSpace` (note that this was already required implicitly before) ([#1528](https://github.com/JuliaReach/LazySets.jl/pull/1528))
* removed `algorithm` argument from support-vector method of `VPolytope` ([#1530](https://github.com/JuliaReach/LazySets.jl/pull/1530))

#### Features

* added Muller's algorithm to uniformly sample balls and spheres, and application to sample a `Ball2` ([#1503](https://github.com/JuliaReach/LazySets.jl/pull/1503))
* added `isflat` method for `BallInf` and `Hyperrectangle` ([#1524](https://github.com/JuliaReach/LazySets.jl/pull/1524))
* added `swap` methods to binary lazy set operations ([#1526](https://github.com/JuliaReach/LazySets.jl/pull/1526))
* added 3D plotting with Makie and Polyhedra's `Mesh` ([#1260](https://github.com/JuliaReach/LazySets.jl/pull/1260))

#### Enhancements

* added binary search strategy for `VPolygon` support vector ([#1475](https://github.com/JuliaReach/LazySets.jl/pull/1475))
* added `Universe` to `CompactSet` interface ([#1529](https://github.com/JuliaReach/LazySets.jl/pull/1529))
* added negation (unary `-`) of `SingleEntryVector` ([#1523](https://github.com/JuliaReach/LazySets.jl/pull/1523))
* use dispatch for `isuniversal` of unbounded set types ([#1527](https://github.com/JuliaReach/LazySets.jl/pull/1527))
* faster support vector/support function for `VPolytope` ([#1530](https://github.com/JuliaReach/LazySets.jl/pull/1530))