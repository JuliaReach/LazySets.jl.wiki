Here we collect the new features, bugfixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- Use package extensions for all optional dependencies and drop `Requires` dependency (this should not be breaking normal use cases) ([4315](https://github.com/JuliaReach/LazySets.jl/pull/4315), [4318](https://github.com/JuliaReach/LazySets.jl/pull/4318), [4320](https://github.com/JuliaReach/LazySets.jl/pull/4320), [4321](https://github.com/JuliaReach/LazySets.jl/pull/4321), [4322](https://github.com/JuliaReach/LazySets.jl/pull/4322), [4323](https://github.com/JuliaReach/LazySets.jl/pull/4323), [4324](https://github.com/JuliaReach/LazySets.jl/pull/4324), [4329](https://github.com/JuliaReach/LazySets.jl/pull/4329), [4330](https://github.com/JuliaReach/LazySets.jl/pull/4330), [4331](https://github.com/JuliaReach/LazySets.jl/pull/4331), [4333](https://github.com/JuliaReach/LazySets.jl/pull/4333), [4334](https://github.com/JuliaReach/LazySets.jl/pull/4334), [4335](https://github.com/JuliaReach/LazySets.jl/pull/4335), [4336](https://github.com/JuliaReach/LazySets.jl/pull/4336), [4337](https://github.com/JuliaReach/LazySets.jl/pull/4337), [4338](https://github.com/JuliaReach/LazySets.jl/pull/4338), [4339](https://github.com/JuliaReach/LazySets.jl/pull/4339), [4340](https://github.com/JuliaReach/LazySets.jl/pull/4340), [4341](https://github.com/JuliaReach/LazySets.jl/pull/4341), [4343](https://github.com/JuliaReach/LazySets.jl/pull/4343), [4345](https://github.com/JuliaReach/LazySets.jl/pull/4345), [4348](https://github.com/JuliaReach/LazySets.jl/pull/4348), [4351](https://github.com/JuliaReach/LazySets.jl/pull/4351), [4354](https://github.com/JuliaReach/LazySets.jl/pull/4354))
- Make `IntervalArithmetic` a hard dependency of `HyperrectangleModule` (this should not be breaking normal use cases) ([4346](https://github.com/JuliaReach/LazySets.jl/pull/4346))
- Remove the `SPZ` and `SSPZ` aliases ([4356](https://github.com/JuliaReach/LazySets.jl/pull/4356))
- Remove the `element` function for singletons (use the equivalent function `center` instead, which is backward-compatible) ([4356](https://github.com/JuliaReach/LazySets.jl/pull/4356))
- Remove the `singleton_list` function ([4356](https://github.com/JuliaReach/LazySets.jl/pull/4356))
- Remove the `HPolygonOpt` struct ([4356](https://github.com/JuliaReach/LazySets.jl/pull/4356))
- Rename the `min`/`max` methods for `Interval`s (use the equivalent functions `low(X, 1)`/`high(X, 1)` instead, which is backward-compatible) ([4356](https://github.com/JuliaReach/LazySets.jl/pull/4356))

#### Features

- 

#### Enhancements

- 

#### Bugfixes

- 

#### Internal changes

- 