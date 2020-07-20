Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Sebastián Guadalupe ([@SebastianGuadalupe](https://github.com/SebastianGuadalupe))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- Add `convex_hull` of an array of polytopes ([#2215](https://github.com/JuliaReach/LazySets.jl/pull/2215))
- Create half-spaces and hyperplanes symbolically using ModelingToolkit ([#2193](https://github.com/JuliaReach/LazySets.jl/pull/2193))
- Add `approximate` function for `Rectification` of a polytope ([#2233](https://github.com/JuliaReach/LazySets.jl/pull/2233))
- Add `Line`, an n-dimensional line representation ([#2210](https://github.com/JuliaReach/LazySets.jl/pull/2210))
- Improve and extend zonotope splitting methods ([#2214](https://github.com/JuliaReach/LazySets.jl/pull/2214))

#### Enhancements

- Add `rectify` for `Interval`, `Singleton`, and `ZeroSet` ([#2225](https://github.com/JuliaReach/LazySets.jl/pull/2225), [#2229](https://github.com/JuliaReach/LazySets.jl/pull/2229), [#2232](https://github.com/JuliaReach/LazySets.jl/pull/2232))
- Generalize `singleton_list` to arbitrary sets with `vertices_list` function ([#2242](https://github.com/JuliaReach/LazySets.jl/pull/2242))
- Disjointness check with the empty set ([#2235](https://github.com/JuliaReach/LazySets.jl/pull/2235))

#### Bug-fixes

-

#### Internal changes

- Add `ModelingToolkit` as an optional dependency ([#2193](https://github.com/JuliaReach/LazySets.jl/pull/2193))
- Add `StaticArrays` as an optional dependency ([#2214](https://github.com/JuliaReach/LazySets.jl/pull/2214))