Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- Add `concretize` methods for `UnionSet` and `UnionSetArray` ([#3406](https://github.com/JuliaReach/LazySets.jl/pull/3406))
- Add `is_polyhedral` for `CartesianProductArray` ([#3407](https://github.com/JuliaReach/LazySets.jl/pull/3407), [#3408](https://github.com/JuliaReach/LazySets.jl/pull/3408))

#### Enhancements

- Faster infinity norm ([#3390](https://github.com/JuliaReach/LazySets.jl/pull/3390))
- Robust subset check of zonotope in polyhedron ([#3397](https://github.com/JuliaReach/LazySets.jl/pull/3397))
- Freeze version of `IntervalArithmetic` to < v0.22 due to incompatibilities ([#3404](https://github.com/JuliaReach/LazySets.jl/pull/3404))
- Better containment check in `LinearMap`/`AbstractAffineMap` ([#3395](https://github.com/JuliaReach/LazySets.jl/pull/3395))

#### Bug fixes

- 

#### Internal changes

- Support `Documenter` v1 in docs ([#3381](https://github.com/JuliaReach/LazySets.jl/pull/3381))
- Remove documentation of unexported `AbstractBallp` methods ([#3383](https://github.com/JuliaReach/LazySets.jl/pull/3383))
- Update reference to Gitter -> Zulip ([#3384](https://github.com/JuliaReach/LazySets.jl/pull/3384))
- Support `IntervalMatrices` v0.9 in tests ([#3386](https://github.com/JuliaReach/LazySets.jl/pull/3386))
- Add a spell checker and fix typos ([#3389](https://github.com/JuliaReach/LazySets.jl/pull/3389))
- Support `Makie` v0.20 and `SCS` v2 in tests ([#3396](https://github.com/JuliaReach/LazySets.jl/pull/3396))
- Set GR version in `docs/Project.toml` to v0.* ([#3403](https://github.com/JuliaReach/LazySets.jl/pull/3403))
- Add publications ([#3402](https://github.com/JuliaReach/LazySets.jl/pull/3402))