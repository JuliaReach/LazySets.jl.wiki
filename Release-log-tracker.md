Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Sebastián Guadalupe ([@SebastianGuadalupe](https://github.com/SebastianGuadalupe))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

-

#### Features

- Function to `normalize` `HalfSpace`s and polyhedra in constraint representation ([#2201](https://github.com/JuliaReach/LazySets.jl/pull/2201))

#### Enhancements

- Bump `GLPKMathProgInterface` and `Optim` ([#2189](https://github.com/JuliaReach/LazySets.jl/pull/2189))
- Recursive overapproximation of `ConvexHullArray` of zonotopes with a `Zonotope` ([#2185](https://github.com/JuliaReach/LazySets.jl/pull/2185))
- Add floating-point tolerance to `is_tighter_same_dir_2D` ([#2191](https://github.com/JuliaReach/LazySets.jl/pull/2191))
- Always use constraint representation in `linear_map_cartesian_product` ([#2194](https://github.com/JuliaReach/LazySets.jl/pull/2194))
- Robust test for point-in-polyhedron using support functions ([#2197](https://github.com/JuliaReach/LazySets.jl/pull/2197))
- Return `HPolytope` in projection of polytope ([#2196](https://github.com/JuliaReach/LazySets.jl/pull/2196))

#### Bug-fixes

- Remove invalid assertion in conversion of `Polyhedra.polyhedron` to `HPolyhedron` ([#2200](https://github.com/JuliaReach/LazySets.jl/pull/2200))
- Fix disjointness check between a zonotope and a hyperplane if the zonotope has 0 generators ([#2204](https://github.com/JuliaReach/LazySets.jl/pull/2204))

#### Internal changes

- 