Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Daniel Freire Caporale ([@schillic](https://github.com/dfcaporale))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- Generation of random `HParallelotope`s ([#2603](https://github.com/JuliaReach/LazySets.jl/pull/2603))
- Added `isboundedtype` function that determines boundedness from type information only ([#2608](https://github.com/JuliaReach/LazySets.jl/pull/2608))
- New `InverseLinearMap` type to represent `M^{-1}X` without actually computing the inverse of `M` ([#2357](https://github.com/JuliaReach/LazySets.jl/pull/2357))

#### Enhancements

- Faster membership test in `ZeroSet` and normalization check in `decompose` ([#2601](https://github.com/JuliaReach/LazySets.jl/pull/2601))
- Add `backend` argument to `LinearMapVRep` solver ([#2606](https://github.com/JuliaReach/LazySets.jl/pull/2606))
- Accept `kwargs` in `project` and pass them to `linear_map` ([#2607](https://github.com/JuliaReach/LazySets.jl/pull/2607))
- Improve coverage for operations with different numeric types ([#2616](https://github.com/JuliaReach/LazySets.jl/pull/2616))

#### Bug fixes

- 

#### Internal changes

- Add `to_matrix` helper function ([#2602](https://github.com/JuliaReach/LazySets.jl/pull/2602))
- Generalize `same_sign` helper function ([#2604](https://github.com/JuliaReach/LazySets.jl/pull/2604))
- Refactor the `tests` folder to have the same structure as the source code ([#2617](https://github.com/JuliaReach/LazySets.jl/pull/2617))