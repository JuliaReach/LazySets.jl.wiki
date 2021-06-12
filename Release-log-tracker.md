Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Sebastián Guadalupe ([@SebastianGuadalupe](https://github.com/SebastianGuadalupe))

#### Breaking changes

- Rework sampling (modify how `RejectionSampler` works, which allows to pass a custom distribution and sample from unbounded sets; rename other samplers: `Sampler` → `AbstractSampler`, `PolytopeSampler` → `RandomWalkSampler`) ([#2731](https://github.com/JuliaReach/LazySets.jl/pull/2731))

#### Features

- Add `permute` for `VPolytope` ([#2738](https://github.com/JuliaReach/LazySets.jl/pull/2738))

#### Enhancements

- Add fast checks in concrete intersection between zonotope and `HalfSpace` ([#2733](https://github.com/JuliaReach/LazySets.jl/pull/2733))
- Fix `cartesian_product` with `Universe` ([#2736](https://github.com/JuliaReach/LazySets.jl/pull/2736))

#### Bug fixes

- 

#### Internal changes

- 