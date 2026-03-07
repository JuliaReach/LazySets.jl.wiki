Here we collect the new features, bugfixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Alessandro Carraro ([@alecarraro](https://github.com/alecarraro))

#### Breaking changes

- 

#### Features

- Add `==` for `MatrixZonotope` ([#4209](https://github.com/JuliaReach/LazySets.jl/pull/4209))
- Add lazy `ExactSum` ([#4210](https://github.com/JuliaReach/LazySets.jl/pull/4210))

#### Enhancements

- Revise `minkowski_sum` of `MatrixZonotope`s ([#4213](https://github.com/JuliaReach/LazySets.jl/pull/4213))

#### Bugfixes

- 

#### Internal changes

- Remove outdated condition in test ([#4204](https://github.com/JuliaReach/LazySets.jl/pull/4204))
- Test that most `EmptySet` methods are type-stable ([#4205](https://github.com/JuliaReach/LazySets.jl/pull/4205), [#4207](https://github.com/JuliaReach/LazySets.jl/pull/4207))
- Test that most `Universe` methods are type-stable ([#4206](https://github.com/JuliaReach/LazySets.jl/pull/4206))
- Move `minkowski_sum` of `IntervalMatrix` and `MatrixZonotope` from `MatrixSets` module ([#4208](https://github.com/JuliaReach/LazySets.jl/pull/4208))
- Test that most `Interval` methods are type-stable ([#4211](https://github.com/JuliaReach/LazySets.jl/pull/4211))
- Full test coverage for `MatrixSets` ([#4214](https://github.com/JuliaReach/LazySets.jl/pull/4214))