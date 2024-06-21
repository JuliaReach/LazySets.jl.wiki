Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- Add `MatrixSets` with `MatrixZonotope` (not exported; planned to be outsourced later) ([#3510](https://github.com/JuliaReach/LazySets.jl/pull/3510))
- Add `center` to `API` module ([#3513](https://github.com/JuliaReach/LazySets.jl/pull/3513))
- Outsource `Interval` to its own module ([#3520](https://github.com/JuliaReach/LazySets.jl/pull/3520))

#### Enhancements

- Make `Interval`'s `diameter` consistent with `radius` ([#3514](https://github.com/JuliaReach/LazySets.jl/pull/3514))
- Add `radius` for `Interval` ([#3515](https://github.com/JuliaReach/LazySets.jl/pull/3515))
- Revise and test `convert` to `Interval` ([#3517](https://github.com/JuliaReach/LazySets.jl/pull/3517))
- Add space in error message ([#3523](https://github.com/JuliaReach/LazySets.jl/pull/3523))
- Revise `translate` and `translate!` ([#3525](https://github.com/JuliaReach/LazySets.jl/pull/3525))

#### Bug fixes

- Export missing function `permute` ([#3521](https://github.com/JuliaReach/LazySets.jl/pull/3521))

#### Internal changes

- Add JuliaHub and PkgEval badges ([#3512](https://github.com/JuliaReach/LazySets.jl/pull/3512))
- Remove `mince` import ([#3516](https://github.com/JuliaReach/LazySets.jl/pull/3516))
- More tests for `split` of `Interval` ([#3518](https://github.com/JuliaReach/LazySets.jl/pull/3518))
- Tests for `issubset` between `Interval`s ([#3519](https://github.com/JuliaReach/LazySets.jl/pull/3519))
- Fix `Array` package source in tests ([#3524](https://github.com/JuliaReach/LazySets.jl/pull/3524))
- Allow passing `""` argument to tests ([#3522](https://github.com/JuliaReach/LazySets.jl/pull/3522), [#3535](https://github.com/JuliaReach/LazySets.jl/pull/3535))
- Move API in docs ([#3527](https://github.com/JuliaReach/LazySets.jl/pull/3527))