Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- 3D plot recipe with `Plots` for polytopic sets ([#3281](https://github.com/JuliaReach/LazySets.jl/pull/3281))
- `minkowski_difference` for hyperrectangular sets ([#3269](https://github.com/JuliaReach/LazySets.jl/pull/3269))
- `volume` for polygons ([#3295](https://github.com/JuliaReach/LazySets.jl/pull/3295))
- Allow scalar argument for `linear_map` (falls back to `scale`) and `affine_map` ([#3284](https://github.com/JuliaReach/LazySets.jl/pull/3284))
- Add `minkowski_difference` for zonotopes in 1D and 2D ([#3270](https://github.com/JuliaReach/LazySets.jl/pull/3270))

#### Enhancements

- Specialized support function for `VPolytope` ([#3276](https://github.com/JuliaReach/LazySets.jl/pull/3276))
- Allow to pass kwargs to `_expmv` and add method with default backend ([#3310](https://github.com/JuliaReach/LazySets.jl/pull/3310))
- Faster `concretize` of `ConvexHullArray` of polytopes ([#3307](https://github.com/JuliaReach/LazySets.jl/pull/3307))
- Faster `area` for `VPolygon` ([#3295](https://github.com/JuliaReach/LazySets.jl/pull/3295))
- Condition shortcut in `same_side` ([#3306](https://github.com/JuliaReach/LazySets.jl/pull/3306))

#### Bug fixes

- 

#### Internal changes

- Fix typos ([#3305](https://github.com/JuliaReach/LazySets.jl/pull/3305))
- Require `PkgVersion` in tests ([#3289](https://github.com/JuliaReach/LazySets.jl/pull/3289))
- Helper functions to simplify witness code ([#3279](https://github.com/JuliaReach/LazySets.jl/pull/3279))
- Change error in `SparseMatrixExp` constructor to `ArgumentError` ([#3309](https://github.com/JuliaReach/LazySets.jl/pull/3309))