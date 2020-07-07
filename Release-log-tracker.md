Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Sebastián Guadalupe ([@SebastianGuadalupe](https://github.com/SebastianGuadalupe))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Peng Yu ([@yupbank](https://github.com/yupbank))

#### Breaking changes

- Rename `Line` to `Line2D` ([#2206](https://github.com/JuliaReach/LazySets.jl/pull/2206))

#### Features

- Add vertices list for (bounded) `HPolyhedron` ([#2128](https://github.com/JuliaReach/LazySets.jl/pull/2128))
- Vertices lists of lazy minkowski sum of zonotopic sets ([#2212](https://github.com/JuliaReach/LazySets.jl/pull/2212))

#### Enhancements

- Faster 2D zonotope vertex enumeration for the case when the generators are all in the first quadrant (or all in the third quadrant) ([#2199](https://github.com/JuliaReach/LazySets.jl/pull/2199))
- Faster inclusion check between zonotopic set and hyperrectangular set ([#2205](https://github.com/JuliaReach/LazySets.jl/pull/2205))

#### Bug-fixes

-

#### Internal changes

- 