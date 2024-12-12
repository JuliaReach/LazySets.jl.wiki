Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- `convert` from `AbstractZonotope` to `DensePolynomialZonotope` ([#3660](https://github.com/JuliaReach/LazySets.jl/pull/3660))

#### Enhancements

- Allow plotting of general 1D sets ([#3657](https://github.com/JuliaReach/LazySets.jl/pull/3657))
- Check dimensionality in `VPolygon` constructor ([#3658](https://github.com/JuliaReach/LazySets.jl/pull/3658))
- Check dimensionality in `Tetrahedron` constructor ([#3659](https://github.com/JuliaReach/LazySets.jl/pull/3659))
- Generalize `DensePolynomialZonotope` constructor ([#3660](https://github.com/JuliaReach/LazySets.jl/pull/3660))
- Add unary `convex_hull` for `EmptySet` ([#3663](https://github.com/JuliaReach/LazySets.jl/pull/3663))
- `EmptySet` operations now throw `ArgumentError`s ([#3663](https://github.com/JuliaReach/LazySets.jl/pull/3663))

#### Bug fixes

- Fixes in plotting ([#3657](https://github.com/JuliaReach/LazySets.jl/pull/3657))

#### Internal changes

- Remove redundant API docs for `EmptySet` ([#3663](https://github.com/JuliaReach/LazySets.jl/pull/3663))