Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- Revise `HParallelotope`: add consistency check to constructor and use cheap `isempty` method ([#3219](https://github.com/JuliaReach/LazySets.jl/pull/3219))

#### Features

- Generalize `isempty` from `HPolyhedron` to (polyhedral) `LazySet` ([#3235](https://github.com/JuliaReach/LazySets.jl/pull/3235))
- Add `is_polyhedral` for `IntersectionArray` ([#3235](https://github.com/JuliaReach/LazySets.jl/pull/3235))

#### Enhancements

- Remove remaining `N<:Real` annotations ([#3236](https://github.com/JuliaReach/LazySets.jl/pull/3236))
- Make sure `rand` of `HParallelotope` returns a nonempty set ([#3221](https://github.com/JuliaReach/LazySets.jl/pull/3221))
- Remove dependency on `JuMP.MOI` ([#3245](https://github.com/JuliaReach/LazySets.jl/pull/3245))

#### Bug fixes

- 

#### Internal changes

- Update manual ("Getting started") ([#3243](https://github.com/JuliaReach/LazySets.jl/pull/3243))
- Move some code to interface files ([#3244](https://github.com/JuliaReach/LazySets.jl/pull/3244))