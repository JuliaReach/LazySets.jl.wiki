Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Sebastián Guadalupe ([@SebastianGuadalupe](https://github.com/SebastianGuadalupe))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- Overapproximation of the concrete quadratic map of a zonotope ([#2218](https://github.com/JuliaReach/LazySets.jl/pull/2218))

#### Enhancements

- Concrete projection of VPolytope returns a VPolytope ([#2284](https://github.com/JuliaReach/LazySets.jl/pull/2284))
- Better, consistent plotting of flat 2D sets ([#2236](https://github.com/JuliaReach/LazySets.jl/pull/2236))
- Convert cartesian products of zonotopic sets to a zonotope ([#2300](https://github.com/JuliaReach/LazySets.jl/pull/2300))

#### Bug-fixes

- Robust membership test for half-space ([@2313](https://github.com/JuliaReach/LazySets.jl/pull/2313))

#### Internal changes

- Extend `_isapprox` for matrices ([#2295](https://github.com/JuliaReach/LazySets.jl/pull/2295))
- Pass keyword argument to concrete affine map ([#2281](https://github.com/JuliaReach/LazySets.jl/pull/2281))