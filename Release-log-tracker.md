Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

#### Breaking changes

#### Features

#### Enhancements

#### Bug-fixes

---

# RELEASE LOG FOR LazySets v0.1.17.0

#### Announcements

First-time contributors:

- [@ueliwechsler](https://github.com/ueliwechsler)

#### Breaking changes

- removed `CartesianProduct` constructor from an array; use `CartesianProductArray` instead ([#1580](https://github.com/JuliaReach/LazySets.jl/pull/1580))
- the previous `default_lp_solver` got renamed to `default_lp_solver_polyhedra` ([#1620](https://github.com/JuliaReach/LazySets.jl/pull/1620))
- we use a new default LP solver for `Rational` numbers, which may break previously-working code; if that causes problems, consider converting to `Float64` first ([#1620](https://github.com/JuliaReach/LazySets.jl/pull/1620))

#### Features

* a new `underapproximate` function to compute underapproximations of convex sets ([#1551](https://github.com/JuliaReach/LazySets.jl/pull/1551))
* added `overapproximate` for an interval linear map of a zonotope ([#1427](https://github.com/JuliaReach/LazySets.jl/pull/1427))
* added concrete `minkowski_difference` for a polyhedron and a compact convex set ([#1614](https://github.com/JuliaReach/LazySets.jl/pull/1614))

#### Enhancements

- the function `project` is now exported from the `LazySets.Approximations` module ([#1571](https://github.com/JuliaReach/LazySets.jl/pull/1571))
- more efficient `ngens` method for `AbstractHyperrectangle` ([#1573](https://github.com/JuliaReach/LazySets.jl/pull/1573))
- robust set membership for AbstractHyperrectangle ([#1577](https://github.com/JuliaReach/LazySets.jl/pull/1577))
- make `Translation` of `LinearMap` an `AffineMap` ([#1553](https://github.com/JuliaReach/LazySets.jl/pull/1553))
- the default LP solver is now chosen centrally in `default_lp_solver`, which uses an `:Exact` solver for `Rational`s ([#1620](https://github.com/JuliaReach/LazySets.jl/pull/1620))

#### Bugfixes

- fixed the concrete minkowski sum of polygons with small number of vertices ([#1601](https://github.com/JuliaReach/LazySets.jl/pull/1601))
- fixed `CDDLib` interface for `Rational` numbers ([#1596](https://github.com/JuliaReach/LazySets.jl/pull/1596))
- fixed the `minkowski_sum` method for general `LazySets` ([#1595](https://github.com/JuliaReach/LazySets.jl/pull/1595))
- fixed a typo in `export minkowsi_sum` ([#1598](https://github.com/JuliaReach/LazySets.jl/pull/1598))
- fixed missing type parameter in `Translation` constructor (could cause an _unreachable reached_ error) ([#1553](https://github.com/JuliaReach/LazySets.jl/pull/1553))