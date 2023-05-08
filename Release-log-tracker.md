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
- Maximum volume `Ellipsoid` in a polyhedral set ([#3293](https://github.com/JuliaReach/LazySets.jl/pull/3293))
- Add `□` and `○` convenience functions ([#3314](https://github.com/JuliaReach/LazySets.jl/pull/3314))
- Convenience constructor of `ExponentialMap` from sparse matrix ([#3296](https://github.com/JuliaReach/LazySets.jl/pull/3296))
- Convenience constructors for some n-ary lazy operations ([#3316](https://github.com/JuliaReach/LazySets.jl/pull/3316))

#### Enhancements

- Specialized support function for `VPolytope` ([#3276](https://github.com/JuliaReach/LazySets.jl/pull/3276))
- Allow to pass kwargs to `_expmv` and add method with default backend ([#3310](https://github.com/JuliaReach/LazySets.jl/pull/3310))
- Faster `concretize` of `ConvexHullArray` of polytopes ([#3307](https://github.com/JuliaReach/LazySets.jl/pull/3307))
- Faster `area` for `VPolygon` ([#3295](https://github.com/JuliaReach/LazySets.jl/pull/3295))
- Condition shortcut in `same_side` ([#3306](https://github.com/JuliaReach/LazySets.jl/pull/3306))
- Specialized support function for `Ball1` and `Ball1` ([#3274](https://github.com/JuliaReach/LazySets.jl/pull/3274))
- Specialized support function for `LineSegment` ([#3275](https://github.com/JuliaReach/LazySets.jl/pull/3275))
- Specialized support function for `ExponentialProjectionMap` ([#3280](https://github.com/JuliaReach/LazySets.jl/pull/3280))
- Define `convert` methods to `HPolygon` in eval loop ([#3291](https://github.com/JuliaReach/LazySets.jl/pull/3291))
- More efficient support vector for `UnionSet` and `UnionSetArray` ([#3308](https://github.com/JuliaReach/LazySets.jl/pull/3308))
- Define `==` for `Intersection` to ignore the cache ([#3316](https://github.com/JuliaReach/LazySets.jl/pull/3316))
- Quick sufficient `isdisjoint` check ([#3283](https://github.com/JuliaReach/LazySets.jl/pull/3283))
- Make membership check in `AbstractZonotope` more efficient ([#3321](https://github.com/JuliaReach/LazySets.jl/pull/3321))

#### Bug fixes

- Fix `intersection` of `UnionSetArray` and `Interval` ([#3313](https://github.com/JuliaReach/LazySets.jl/pull/3313))
- Fix kwargs in `default_lp_solver_polyhedra` ([#3320](https://github.com/JuliaReach/LazySets.jl/pull/3320))

#### Internal changes

- Fix typos ([#3305](https://github.com/JuliaReach/LazySets.jl/pull/3305))
- Require `PkgVersion` in tests ([#3289](https://github.com/JuliaReach/LazySets.jl/pull/3289))
- Helper functions to simplify witness code ([#3279](https://github.com/JuliaReach/LazySets.jl/pull/3279))
- Change error in `SparseMatrixExp` constructor to `ArgumentError` ([#3309](https://github.com/JuliaReach/LazySets.jl/pull/3309))
- Format code ([#3320](https://github.com/JuliaReach/LazySets.jl/pull/3320))