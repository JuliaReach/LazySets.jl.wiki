Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- Add `convert` between `SparsePolynomialZonotope` and Taylor model ([#3447](https://github.com/JuliaReach/LazySets.jl/pull/3447), [#3498](https://github.com/JuliaReach/LazySets.jl/pull/3498))
- Add `convert` from zonotopic set to `Hyperrectangle` ([#3484](https://github.com/JuliaReach/LazySets.jl/pull/3484))
- Add `isempty` and `convex_hull` for `Polygon` ([#3499](https://github.com/JuliaReach/LazySets.jl/pull/3499))

#### Enhancements

- Replace `Integer` by `Int` ([#3443](https://github.com/JuliaReach/LazySets.jl/pull/3443))
- Generalize order-reducing `overapproximate` method ([#3444](https://github.com/JuliaReach/LazySets.jl/pull/3444))
- Use exact LP solver for sets represented with integers ([#3486](https://github.com/JuliaReach/LazySets.jl/pull/3486))
- Let binary `convex_hull` with `EmptySet` fall back to the unary method ([#3500](https://github.com/JuliaReach/LazySets.jl/pull/3500))
- Outsource documentation to new `API` module ([#3497](https://github.com/JuliaReach/LazySets.jl/pull/3497))

#### Bug fixes

- 

#### Internal changes

- Bring back `IntervalConstraintProgramming` in tests ([#3482](https://github.com/JuliaReach/LazySets.jl/pull/3482))
- Use Unicode symbols in documentation ([#3496](https://github.com/JuliaReach/LazySets.jl/pull/3496))
- Bump compat for `Makie` v0.21 in tests ([#3508](https://github.com/JuliaReach/LazySets.jl/pull/3508))