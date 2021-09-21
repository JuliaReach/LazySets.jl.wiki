Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- Change order of type parameters for `Translation` ([#2854](https://github.com/JuliaReach/LazySets.jl/pull/2854))
- Redefine `copy(::LazySet)` to return a shallow copy as in Julia `Base` ([#2322](https://github.com/JuliaReach/LazySets.jl/pull/2322)) 

#### Features

- Add `convex_hull` of a `Union` ([#2848](https://github.com/JuliaReach/LazySets.jl/pull/2848))
- Add strict inclusion check `⊂` ([#2853](https://github.com/JuliaReach/LazySets.jl/pull/2853), [#2857](https://github.com/JuliaReach/LazySets.jl/pull/2857), [#2860](https://github.com/JuliaReach/LazySets.jl/pull/2860))
- Inclusion check of `Interval` in union of one-dimensional convex sets ([#2849](https://github.com/JuliaReach/LazySets.jl/pull/2849))
- Add `getindex` for array-based sets ([#2858](https://github.com/JuliaReach/LazySets.jl/pull/2858))
- Add `FaceSampler` to sample from the faces of a hyperrectangle ([#2821](https://github.com/JuliaReach/LazySets.jl/pull/2821))

#### Enhancements

- Show error message when sampling fails ([#2846](https://github.com/JuliaReach/LazySets.jl/pull/2846))
- Add more interfaces to `underapproximate` ([#2306](https://github.com/JuliaReach/LazySets.jl/pull/2306))
- More efficient `box_approximation` of `ConvexHull` and `MinkowskiSum` ([#2847](https://github.com/JuliaReach/LazySets.jl/pull/2847))
- Bump compat for `GLPK` to v0.15 ([#2856](https://github.com/JuliaReach/LazySets.jl/pull/2856))
- Add `isboundedtype` for lazy operations ([#2842](https://github.com/JuliaReach/LazySets.jl/pull/2842), [#2859](https://github.com/JuliaReach/LazySets.jl/pull/2859))
- Make `convex_hull` for `EmptySet` a no-op ([#2861](https://github.com/JuliaReach/LazySets.jl/pull/2861))

#### Bug fixes

- Fix `_nonlinear_polynomial` for constant polynomials ([#2817](https://github.com/JuliaReach/LazySets.jl/pull/2817)) 

#### Internal changes

- Remove identical specializations ([#2855](https://github.com/JuliaReach/LazySets.jl/pull/2855))
- Refactor `overapproximate(::TM, ::Zonotope)` ([#2816](https://github.com/JuliaReach/LazySets.jl/pull/2816))