Here we collect the new features, bugfixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- Add `convert` from `EmptySet` to `HPolyhedron` ([#4251](https://github.com/JuliaReach/LazySets.jl/pull/4251))
- Make `polyhedron` work for `EmptySet` ([#4259](https://github.com/JuliaReach/LazySets.jl/pull/4259))

#### Enhancements

- Revise integration of GeometryBasics ([#4239](https://github.com/JuliaReach/LazySets.jl/pull/4239))
- Add type-stable `copy` for `Singleton` ([#4241](https://github.com/JuliaReach/LazySets.jl/pull/4241))
- Better `area` and `volume` for `AbstractSingleton` ([#4244](https://github.com/JuliaReach/LazySets.jl/pull/4244))
- Better `radius` for `AbstractSingleton` ([#4245](https://github.com/JuliaReach/LazySets.jl/pull/4245))
- Better `extrema` for `AbstractSingleton` ([#4246](https://github.com/JuliaReach/LazySets.jl/pull/4246))
- Better `_affine_map_inverse_zonotope` ([#4247](https://github.com/JuliaReach/LazySets.jl/pull/4247))
- Better error message ([#4248](https://github.com/JuliaReach/LazySets.jl/pull/4248))
- `@validate` `element` ([#4250](https://github.com/JuliaReach/LazySets.jl/pull/4250))
- Better `isflat` for `AbstractSingleton` ([#4254](https://github.com/JuliaReach/LazySets.jl/pull/4254))
- Better `norm` for `AbstractSingleton` ([#4255](https://github.com/JuliaReach/LazySets.jl/pull/4255))
- Better `distance` for `AbstractSingleton` ([#4256](https://github.com/JuliaReach/LazySets.jl/pull/4256))
- Better `copy` for `Hyperrectangle` ([#4257](https://github.com/JuliaReach/LazySets.jl/pull/4257))
- `@validate` `isflat` ([#4260](https://github.com/JuliaReach/LazySets.jl/pull/4260))
- Support TaylorSeries v0.21.0 (used by TaylorModels from v0.9.2) ([#4264](https://github.com/JuliaReach/LazySets.jl/pull/4264))

#### Bugfixes

- Fix `isequivalent` for empty polyhedral arguments ([#4252](https://github.com/JuliaReach/LazySets.jl/pull/4252))

#### Internal changes

- Revise `Singleton` tests ([#4240](https://github.com/JuliaReach/LazySets.jl/pull/4240))
- Fix documentation of `copy` ([#4242](https://github.com/JuliaReach/LazySets.jl/pull/4242))
- Update method documentation ([#4243](https://github.com/JuliaReach/LazySets.jl/pull/4243))
- Use `isequivalent` in code ([#4249](https://github.com/JuliaReach/LazySets.jl/pull/4249))
- Improve tests for `copy` ([#4258](https://github.com/JuliaReach/LazySets.jl/pull/4258))
- Change parameters to avoid warning in tests ([#4261](https://github.com/JuliaReach/LazySets.jl/pull/4261))
- Allow IntervalConstraintProgramming v0.15 in tests ([#4262](https://github.com/JuliaReach/LazySets.jl/pull/4262))