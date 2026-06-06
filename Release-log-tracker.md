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

- Restrict `Ball2`-related code to `AbstractFloat` and make `_radius_2` type-stable ([#4266](https://github.com/JuliaReach/LazySets.jl/pull/4266))
- Use type argument for `Taylor1` ([#4273](https://github.com/JuliaReach/LazySets.jl/pull/4273))
- Better `genmat` for static `Hyperrectangle` ([#4276](https://github.com/JuliaReach/LazySets.jl/pull/4276))
- Validate `minkowski_sum` with `ZeroSet` ([#4278](https://github.com/JuliaReach/LazySets.jl/pull/4278))
- Better `isequivalent` for `Universe` ([#4277](https://github.com/JuliaReach/LazySets.jl/pull/4277))
- Better `isapprox` for `Universe` ([#4279](https://github.com/JuliaReach/LazySets.jl/pull/4279))

#### Bugfixes

- Fix Requires API for Polyhedra in `EmptySetModule` ([#4268](https://github.com/JuliaReach/LazySets.jl/pull/4268))

#### Internal changes

- Bump julia-actions/setup-julia from 2 to 3 ([#4269](https://github.com/JuliaReach/LazySets.jl/pull/4269))
- Allow TaylorModels v0.10 in CI runs ([#4270](https://github.com/JuliaReach/LazySets.jl/pull/4270), [#4271](https://github.com/JuliaReach/LazySets.jl/pull/4271))
- Adapt tests to v1.13-rc1 ([#4274](https://github.com/JuliaReach/LazySets.jl/pull/4274))
- Adapt doctest to IntervalArithmetic change ([#4275](https://github.com/JuliaReach/LazySets.jl/pull/4275))
- Move lazy operations to subfolders ([#4280](https://github.com/JuliaReach/LazySets.jl/pull/4280))
- Outsource lazy operations operations to files:
  - `AffineMap` ([#4281](https://github.com/JuliaReach/LazySets.jl/pull/4281))
  - `Bloating` ([#4282](https://github.com/JuliaReach/LazySets.jl/pull/4282))
  - `CachedMinkowskiSumArray` ([#4283](https://github.com/JuliaReach/LazySets.jl/pull/4283))
  - `CartesianProduct` ([#4284](https://github.com/JuliaReach/LazySets.jl/pull/4284))
  - `CartesianProductArray` ([#4285](https://github.com/JuliaReach/LazySets.jl/pull/4285))
  - `Complement` ([#4286](https://github.com/JuliaReach/LazySets.jl/pull/4286))
  - `ConvexHull` ([#4287](https://github.com/JuliaReach/LazySets.jl/pull/4287))
  - `ConvexHullArray` ([#4288](https://github.com/JuliaReach/LazySets.jl/pull/4288))
  - `ExactSum` ([#4289](https://github.com/JuliaReach/LazySets.jl/pull/4289))
  - `ExponentialMap` ([#4290](https://github.com/JuliaReach/LazySets.jl/pull/4290))
  - `ExponentialProjectionMap` ([#4291](https://github.com/JuliaReach/LazySets.jl/pull/4291))
  - `Intersection` ([#4292](https://github.com/JuliaReach/LazySets.jl/pull/4292))
  - `IntersectionArray` ([#4293](https://github.com/JuliaReach/LazySets.jl/pull/4293))
  - `InverseLinearMap` ([#4294](https://github.com/JuliaReach/LazySets.jl/pull/4294))
  - `LinearMap` ([#4295](https://github.com/JuliaReach/LazySets.jl/pull/4295))
  - `MinkowskiSum` ([#4296](https://github.com/JuliaReach/LazySets.jl/pull/4296))
  - `MinkowskiSumArray` ([#4297](https://github.com/JuliaReach/LazySets.jl/pull/4297))
  - `QuadraticMap` ([#4298](https://github.com/JuliaReach/LazySets.jl/pull/4298))
  - `Rectification` ([#4299](https://github.com/JuliaReach/LazySets.jl/pull/4299))
  - `ResetMap` ([#4300](https://github.com/JuliaReach/LazySets.jl/pull/4300))
  - `SymmetricIntervalHull` ([#4301](https://github.com/JuliaReach/LazySets.jl/pull/4301))
  - `Translation` ([#4302](https://github.com/JuliaReach/LazySets.jl/pull/4302))
  - `UnionSet` ([#4303](https://github.com/JuliaReach/LazySets.jl/pull/4303))
  - `UnionSetArray` ([#4304](https://github.com/JuliaReach/LazySets.jl/pull/4304))
- Increase coverage for lazy operations ([#4305](https://github.com/JuliaReach/LazySets.jl/pull/4305))