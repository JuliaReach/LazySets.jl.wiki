Here we collect the new features, bugfixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- Replace `ErrorException`s with `ArgumentError`s etc. ([#4107](https://github.com/JuliaReach/LazySets.jl/pull/4107))
- Let `@validate` check `ispolytopic` for `vertices(_list)` ([#4110](https://github.com/JuliaReach/LazySets.jl/pull/4110))
- Do not export `ReachabilityBase.Arrays` module ([#4156](https://github.com/JuliaReach/LazySets.jl/pull/4156))
- Rename `ball_norm` to `norm_ball` (not exported) ([#4181](https://github.com/JuliaReach/LazySets.jl/pull/4181))
- Bump IntervalArithmetic to v0.22+ ([#4068](https://github.com/JuliaReach/LazySets.jl/pull/4068))

#### Features

- 

#### Enhancements

- 

#### Bugfixes

- 

#### Internal changes

- Allow IntervalBoxes v0.3 in tests ([#4202](https://github.com/JuliaReach/LazySets.jl/pull/4202))