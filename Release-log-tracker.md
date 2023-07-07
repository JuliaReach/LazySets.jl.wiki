Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Frederik Baymler Mathiesen ([@Zinoex](https://github.com/Zinoex))
- Peng Yu ([@yupbank](https://github.com/yupbank))

#### Breaking changes

- 

#### Features

- Add `linear_map` and `affine_map` for `Ellipsoid` ([#3323](https://github.com/JuliaReach/LazySets.jl/pull/3323))
- Add support vector and support function for `Polygon` ([#3325](https://github.com/JuliaReach/LazySets.jl/pull/3325))
- Add some `scale` and `scale!` methods ([#3326](https://github.com/JuliaReach/LazySets.jl/pull/3326))
- Add inclusion check for nonconvex sets and zonotopic sets in a polyhedron ([#3328](https://github.com/JuliaReach/LazySets.jl/pull/3328))
- Add `tohrep`/`tovrep` for general polyhedral sets ([#3329](https://github.com/JuliaReach/LazySets.jl/pull/3329))
- Add `isfeasible` check for a list of linear constraints ([#3338](https://github.com/JuliaReach/LazySets.jl/pull/3338))

#### Enhancements

- Do not use `GLPK`'s presolver for removing redundant vertices (printed expected warnings about infeasibility) ([#3333](https://github.com/JuliaReach/LazySets.jl/pull/3333))
- Faster disjointness check between zonotopic sets and polyhedra ([#3334](https://github.com/JuliaReach/LazySets.jl/pull/3334))
- Added generic `overapproximate` by falling back to `convert` ([#3335](https://github.com/JuliaReach/LazySets.jl/pull/3335))
- Overhaul usage of LP solver (cache default LP model, allow to pass a `JuMP` model directly, faster constraint generation) ([#3340](https://github.com/JuliaReach/LazySets.jl/pull/3340))
- Support additional LP-solver status and throw `ArgumentError` for infeasible LP ([#3344](https://github.com/JuliaReach/LazySets.jl/pull/3344))

#### Bug fixes

- Fix special cases in `linear_map_inverse` ([#3348](https://github.com/JuliaReach/LazySets.jl/pull/3348))

#### Internal changes

- Simplify code in 2D `minkowski_sum` ([#3327](https://github.com/JuliaReach/LazySets.jl/pull/3327))
- 2D zonotope vertex enumeration with linear complexity (currently unused) ([#2288](https://github.com/JuliaReach/LazySets.jl/pull/2288))
- Example for `ExponentialProjectionMap` docs ([#3330](https://github.com/JuliaReach/LazySets.jl/pull/3330))
- Code polishing related to `one`/`ones` ([#3339](https://github.com/JuliaReach/LazySets.jl/pull/3339))