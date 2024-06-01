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

#### Enhancements

- Make `Interval`'s `diameter` consistent with `radius` ([#3514](https://github.com/JuliaReach/LazySets.jl/pull/3514))
- Add `radius` for `Interval` ([#3515](https://github.com/JuliaReach/LazySets.jl/pull/3515))
- Revise and test `convert` to `Interval` ([#](https://github.com/JuliaReach/LazySets.jl/pull/))

#### Bug fixes

- 

#### Internal changes

- Add JuliaHub and PkgEval badges ([#3512](https://github.com/JuliaReach/LazySets.jl/pull/3512))
- Remove `mince` import ([#3516](https://github.com/JuliaReach/LazySets.jl/pull/3516))
- More tests for `split` of `Interval` ([#3518](https://github.com/JuliaReach/LazySets.jl/pull/3518))
- Tests for `issubset` between `Interval`s ([#3519](https://github.com/JuliaReach/LazySets.jl/pull/3519))