Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Sebastián Guadalupe ([@SebastianGuadalupe](https://github.com/SebastianGuadalupe))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- Overapproximate the intersection of a zontope and a hyperplane using the projection method ([#2338](https://github.com/JuliaReach/LazySets.jl/issues/2338))

#### Enhancements

- Better `diameter` method for `Interval` ([#2335](https://github.com/JuliaReach/LazySets.jl/pull/2335))
- Better `split` method for `Interval` ([#2335](https://github.com/JuliaReach/LazySets.jl/pull/2335))

#### Bug-fixes

- Fix `Hyperplane`-`Hyperplane` disjointness check ([#2328](https://github.com/JuliaReach/LazySets.jl/pull/2328))
- Fix area for non-polygons ([#2336](https://github.com/JuliaReach/LazySets.jl/pull/2336))

#### Internal changes

- Fix problems with Cartesian Product Array algorithm for overapproximating with Zonotope ([#2333](https://github.com/JuliaReach/LazySets.jl/pull/2333))