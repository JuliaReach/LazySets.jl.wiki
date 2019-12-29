Here we collect the new features, bug fixes, etc. for the next release.

## LOG FOR v1.25.0

#### Announcements

Contributors for this release:

- Daniel Freire ([@dfcaporale](https://github.com/dfcaporale))
- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

#### Features

- Added the function `isconvextype` to check if a given set type is guaranteed to be convex ([#1834](https://github.com/JuliaReach/LazySets.jl/pull/1834))
- Special cases for `isconvextype` of the set complement ([#1847](https://github.com/JuliaReach/LazySets.jl/pull/1847))
- Add element type function (`eltype`) for any set type ([#1863](https://github.com/JuliaReach/LazySets.jl/pull/1863))

#### Enhancements

- Faster support vector for hyperrectangular sets if the direction is a single entry vector ([#1850](https://github.com/JuliaReach/LazySets.jl/pull/1850))
- Fallback implementation of `overapproximate` with an `HPolytope`, and better error messages ([#1854](https://github.com/JuliaReach/LazySets.jl/pull/1854))
- Methods for lazy convex hull array of singletons ([#1852](https://github.com/JuliaReach/LazySets.jl/pull/1852))
- Update documentation of iterative refinement overapproximation ([#1861](https://github.com/JuliaReach/LazySets.jl/pull/1861))
- Efficient convert methods for identity ([#1864](https://github.com/JuliaReach/LazySets.jl/pull/1864))
- Improved docs for `an_element` of a LazySet ([#1869](https://github.com/JuliaReach/LazySets.jl/pull/1869))
- Add `an_element` function for Polyhedron ([#1868](https://github.com/JuliaReach/LazySets.jl/pull/1868))
- Use `SingleEntryVector` in `an_element` function ([#1888](https://github.com/JuliaReach/LazySets.jl/pull/1888))

#### Bug-fixes

- Various fixes in `isconvextype` ([#1860](https://github.com/JuliaReach/LazySets.jl/pull/1860))
- Fixed `vertices_list` of `Zonotope` without generators ([#1882](https://github.com/JuliaReach/LazySets.jl/pull/1882))

#### Internal changes

- Move `CartesianProductArray`, `ConvexHullArray`, `MinkowskiSumArray`, `UnionSetArray` and `IntersectionArray` to their own files ([#1865](https://github.com/JuliaReach/LazySets.jl/pull/1865), [#1883](https://github.com/JuliaReach/LazySets.jl/pull/1883), [#1890](https://github.com/JuliaReach/LazySets.jl/pull/1890)))
- Move `reflect()` to `LazySet.jl` ([#1873](https://github.com/JuliaReach/LazySets.jl/pull/1873))
- Upgrade to using Julia v1.3 in docs builds ([#1877](https://github.com/JuliaReach/LazySets.jl/pull/1877))
