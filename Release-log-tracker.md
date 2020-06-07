Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- `distance` between two boxes ([#2160](https://github.com/JuliaReach/LazySets.jl/pull/2160))
- `vertices_list` for `UnionSet`, `UnionSetArray`, `ConvexHull`, and `ConvexHullArray` ([#2163](https://github.com/JuliaReach/LazySets.jl/pull/2163))
- (unexported) convenience function `linear_map_inverse` ([#2171](https://github.com/JuliaReach/LazySets.jl/pull/2171))

#### Enhancements

- Restore `Polyhedra` compatibility for `chebyshev_center` ([#2161](https://github.com/JuliaReach/LazySets.jl/pull/2161))
- Add missing `AbstractCentrallySymmetric` functions to `AbstractCentrallySymmetricPolytope` ([#2159](https://github.com/JuliaReach/LazySets.jl/pull/2159))
- Use `center(P, i)` method ([#2164](https://github.com/JuliaReach/LazySets.jl/pull/2164))
- Use `SingleEntryVector` in box overapproximation (note: this may degrade performance in some cases) ([#2166](https://github.com/JuliaReach/LazySets.jl/pull/2166))

#### Bug-fixes

- Fix variable name in error message ([#2167](https://github.com/JuliaReach/LazySets.jl/pull/2167))
- Use approximate zero test in `samedir` and fix `isredundant` ([#2172](https://github.com/JuliaReach/LazySets.jl/pull/2172))
- Fix rectangular `linear_map` from `HPolygon` ([#2173](https://github.com/JuliaReach/LazySets.jl/pull/2173))

#### Internal changes

- 