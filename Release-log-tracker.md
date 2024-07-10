Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- Add more and better operations for `Interval` ([#3533](https://github.com/JuliaReach/LazySets.jl/pull/3533))

#### Enhancements

- Allow SymEngine v0.12 ([#3541](https://github.com/JuliaReach/LazySets.jl/pull/3541))
- Make all `API` functions available in `IntervalModule` & `EmptySetModule` ([#3545](https://github.com/JuliaReach/LazySets.jl/pull/3545))
- Outsource `Ball1` to its own module ([#3547](https://github.com/JuliaReach/LazySets.jl/pull/3547))
- Outsource `Ball2` to its own module ([#3549](https://github.com/JuliaReach/LazySets.jl/pull/3549))
- Outsource `BallInf` to its own module ([#3550](https://github.com/JuliaReach/LazySets.jl/pull/3550))
- Outsource `Ballp` to its own module ([#3548](https://github.com/JuliaReach/LazySets.jl/pull/3548))
- Outsource `Ellipsoid` to its own module ([#3555](https://github.com/JuliaReach/LazySets.jl/pull/3555))
- Outsource `LineSegment` to its own module ([#3556](https://github.com/JuliaReach/LazySets.jl/pull/3556))
- Outsource `ZeroSet` to its own module ([#3557](https://github.com/JuliaReach/LazySets.jl/pull/3557))
- Outsource `Singleton` to its own module ([#3558](https://github.com/JuliaReach/LazySets.jl/pull/3558))
- Outsource `Universe` to its own module ([#3564](https://github.com/JuliaReach/LazySets.jl/pull/3564))

#### Bug fixes

- 

#### Internal changes

- Temporary fix for Symbolics doctest ([#3542](https://github.com/JuliaReach/LazySets.jl/pull/3542))
- Add space in error message ([#3544](https://github.com/JuliaReach/LazySets.jl/pull/3544))
- Define `AbstractBallp` interface functions ([#3546](https://github.com/JuliaReach/LazySets.jl/pull/3546))
- Define `AbstractSingleton` interface function ([#3560](https://github.com/JuliaReach/LazySets.jl/pull/3560))
- Update docs ([#3559](https://github.com/JuliaReach/LazySets.jl/pull/3559))
- Add option for shorter tests, used in PkgEval ([#3563](https://github.com/JuliaReach/LazySets.jl/pull/3563))
- Revise documentation of interface requirements ([#3565](https://github.com/JuliaReach/LazySets.jl/pull/3565))