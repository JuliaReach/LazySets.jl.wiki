Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Sebastián Guadalupe ([@SebastianGuadalupe](https://github.com/SebastianGuadalupe))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- Implement `HParallelotope` set representation, a parallelotope in constraint form ([#1632](https://github.com/JuliaReach/LazySets.jl/pull/1632))
- Polyhedron boundedness method using Stiemke's theorem of alternatives ([#2110](https://github.com/JuliaReach/LazySets.jl/pull/2110))
- Iterator versions `constraints` and `vertices` of `constraints_list` and `vertices_list` ([#2263](https://github.com/JuliaReach/LazySets.jl/pull/2263))
- Polyhedron constructor using symbolic variables through ModelingToolkit ([#2270](https://github.com/JuliaReach/LazySets.jl/pull/2270))
- Concrete in-place linear map of a zonotope ([#2273](https://github.com/JuliaReach/LazySets.jl/pull/2273))

#### Enhancements

- Robust comparison for intersection of a lazy set with a half-space ([#2257](https://github.com/JuliaReach/LazySets.jl/pull/2257))
- Efficient subset check between `CartesianProduct`s ([#2241](https://github.com/JuliaReach/LazySets.jl/pull/2241))
- Subset check between `CartesianProductArray`s with different block structure ([#2241](https://github.com/JuliaReach/LazySets.jl/pull/2241))
- Concrete linear map of a line returns a line ([#2259](https://github.com/JuliaReach/LazySets.jl/pull/2259))
- More efficient concrete projection of hyperrectangular sets, now returns a `Hyperrectangle` ([#2272](https://github.com/JuliaReach/LazySets.jl/pull/2272))

#### Bug-fixes

- 

#### Internal changes

- 