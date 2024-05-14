Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- Outsource `basetype` to ReachabilityBase (this is technically breaking but was not meant to be part of the API) ([#3503](https://github.com/JuliaReach/LazySets.jl/pull/3503))

#### Features

- Add `convert` between `SparsePolynomialZonotope` and Taylor model ([#3447](https://github.com/JuliaReach/LazySets.jl/pull/3447), [#3498](https://github.com/JuliaReach/LazySets.jl/pull/3498))
- Zonotope overapproximation of intersection between zonotope and axis-aligned half-space based on ICP ([#3457](https://github.com/JuliaReach/LazySets.jl/pull/3457))
- Add `convert` from zonotopic set to `Hyperrectangle` ([#3484](https://github.com/JuliaReach/LazySets.jl/pull/3484))
- Add `permute` for `Zonotope` ([#3485](https://github.com/JuliaReach/LazySets.jl/pull/3485))
- Add `permute` for `HalfSpace`, `HPolytope`, `HPolyhedron` ([#3487](https://github.com/JuliaReach/LazySets.jl/pull/3487))
- `minkowski_sum` for `SparsePolynomialZonotope` and zonotopic set ([#3493](https://github.com/JuliaReach/LazySets.jl/pull/3493))
- `extrema` approximation for `SparsePolynomialZonotope` ([#3494](https://github.com/JuliaReach/LazySets.jl/pull/3494))
- Add `isempty` and `convex_hull` for `Polygon` ([#3499](https://github.com/JuliaReach/LazySets.jl/pull/3499))
- Non-uniform `split` for hyperrectangles ([#3505](https://github.com/JuliaReach/LazySets.jl/pull/3505))

#### Enhancements

- Replace `Integer` by `Int` ([#3443](https://github.com/JuliaReach/LazySets.jl/pull/3443))
- Generalize order-reducing `overapproximate` method ([#3444](https://github.com/JuliaReach/LazySets.jl/pull/3444))
- Use exact LP solver for sets represented with integers ([#3486](https://github.com/JuliaReach/LazySets.jl/pull/3486))
- Better equivalence check of singleton and zonotope ([#3489](https://github.com/JuliaReach/LazySets.jl/pull/3489))
- Outsource documentation to new `API` module ([#3497](https://github.com/JuliaReach/LazySets.jl/pull/3497))
- Let binary `convex_hull` with `EmptySet` fall back to the unary method ([#3500](https://github.com/JuliaReach/LazySets.jl/pull/3500))
- Let `remove_redundant_generators` remove almost-zero columns ([#3504](https://github.com/JuliaReach/LazySets.jl/pull/3504))

#### Bug fixes

- Fix membership test in zonotope without generators ([#3488](https://github.com/JuliaReach/LazySets.jl/pull/3488))
- Fix `reduce_order` for SPZ of smaller order ([#3492](https://github.com/JuliaReach/LazySets.jl/pull/3492))
- Fix projection of polyhedron in unconstrained dimensions ([#3501](https://github.com/JuliaReach/LazySets.jl/pull/3501))

#### Internal changes

- Bring back `IntervalConstraintProgramming` in tests ([#3482](https://github.com/JuliaReach/LazySets.jl/pull/3482))
- Use Unicode symbols in documentation ([#3496](https://github.com/JuliaReach/LazySets.jl/pull/3496))
- Bump compat for `Makie` v0.21 in tests ([#3508](https://github.com/JuliaReach/LazySets.jl/pull/3508))