Here we collect the new features, bugfixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- 

#### Enhancements

- Make `distance` for `AbstractHyperrectangle` type-stable ([#4221](https://github.com/JuliaReach/LazySets.jl/pull/4221))
- Better `exponential_map` for `Universe` ([#4222](https://github.com/JuliaReach/LazySets.jl/pull/4222))
- Make `_norm_1` for `AbstractZonotope` type-stable ([#4226](https://github.com/JuliaReach/LazySets.jl/pull/4226))
- Make `base_vertex` type-stable ([#4227](https://github.com/JuliaReach/LazySets.jl/pull/4227))
- Make `_area_polytope_3D` type-stable ([#4228](https://github.com/JuliaReach/LazySets.jl/pull/4228))
- Make `minkowski_difference` type-stable ([#4223](https://github.com/JuliaReach/LazySets.jl/pull/4223))
- Make `chebyshev_center_radius` type-stable for `Float64` ([#4224](https://github.com/JuliaReach/LazySets.jl/pull/4224))
- Make `_vertices_list_2D` type-stable ([#4229](https://github.com/JuliaReach/LazySets.jl/pull/4229))
- Better boundedness check for `CustomDirections` ([#4233](https://github.com/JuliaReach/LazySets.jl/pull/4233))
- Better `support_function` for `Hyperrectangle` with `SingleEntryVector` radius ([#4235](https://github.com/JuliaReach/LazySets.jl/pull/4235))

#### Bugfixes

- 

#### Internal changes

- Full test coverage for `convert` ([#4216](https://github.com/JuliaReach/LazySets.jl/pull/4216))
- Test that most `Hyperrectangle` methods are type-stable ([#4217](https://github.com/JuliaReach/LazySets.jl/pull/4217))
- Fix binding of `@inferred` macro ([#4218](https://github.com/JuliaReach/LazySets.jl/pull/4218))
- Test that most `Zonotope` methods are type-stable ([#4219](https://github.com/JuliaReach/LazySets.jl/pull/4219))
- Revise inference tasks ([#4220](https://github.com/JuliaReach/LazySets.jl/pull/4220))
- Add default argument to helper function ([#4225](https://github.com/JuliaReach/LazySets.jl/pull/4225))
- Make tests standalone ([#4230](https://github.com/JuliaReach/LazySets.jl/pull/4230))
- Use SafeTestsets in tests ([#4231](https://github.com/JuliaReach/LazySets.jl/pull/4231))
- Simplify tests for equality with same numeric type ([#4236](https://github.com/JuliaReach/LazySets.jl/pull/4236))
- Make tests executable without optional dependencies ([#4237](https://github.com/JuliaReach/LazySets.jl/pull/4237))