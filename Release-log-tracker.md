Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- Add `linear_map` for `UnionSet` and `UnionSetArray` ([#2902](https://github.com/JuliaReach/LazySets.jl/pull/2902))
- Add `volume` for `UnionSet`, `Intersection`, and `EmptySet` ([#2910](https://github.com/JuliaReach/LazySets.jl/pull/2910))
- Add `reflect` of a point in a `Hyperplane` ([#2912](https://github.com/JuliaReach/LazySets.jl/pull/2912))
- Add `sample` from a `HalfSpace` ([#2912](https://github.com/JuliaReach/LazySets.jl/pull/2912))
- Add `ExponentialUtilities` as exponentiation backend (and make adding other backends easy) ([#2907](https://github.com/JuliaReach/LazySets.jl/pull/2907))

#### Enhancements

- 

#### Bug fixes

- Fix `isempty(::HParallelotope)` ([#2875](https://github.com/JuliaReach/LazySets.jl/pull/2875))

#### Internal changes

- Use Github Actions instead of Appveyor ([#2899](https://github.com/JuliaReach/LazySets.jl/pull/2899))
- Change documentation layout ([#2914](https://github.com/JuliaReach/LazySets.jl/pull/2914))