Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Daniel Freire Caporale ([@dfcaporale](https://github.com/dfcaporale))
- Sebastián Guadalupe ([@SebastianGuadalupe](https://github.com/SebastianGuadalupe))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- https://github.com/JuliaReach/LazySets.jl/pull/2181

#### Features

- Approximate rectification for zonotopes ([#2177](https://github.com/JuliaReach/LazySets.jl/pull/2177))

#### Enhancements

- Add getter function `set` for obtaining the original set in a lazy `Rectification` ([#2179](https://github.com/JuliaReach/LazySets.jl/pull/2179))

#### Bug-fixes

- Fix assertion in `linear_map_inverse` ([#2175](https://github.com/JuliaReach/LazySets.jl/pull/2175))
- Add dimensional check in disjointness check with universal set ([#2181](https://github.com/JuliaReach/LazySets.jl/pull/2181))
- Fix method error for disjointness check involving a cartesian product array ([#2181](https://github.com/JuliaReach/LazySets.jl/pull/2181))

#### Internal changes

- 