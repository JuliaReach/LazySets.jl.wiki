Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Sebastian Guadalupe ([@sebastianguadalupe](http://github.com/sebastianguadalupe))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Ryan Birmingham ([@birm](https://github.com/birm))

#### Breaking changes

- Hyperplanes have now two parameters, `N` for the numeric type and `VN` for the type of the normal vector `Hyperplane{N, VN}`.

#### Features

- Add `center(X, i)` to the centrally symmetric polytopes interface ([#2100](https://github.com/JuliaReach/LazySets.jl/pull/2100))
- Add `convert` of affine maps of zonotopes to a `Zonotope` ([#2136](https://github.com/JuliaReach/LazySets.jl/pull/2136))
- Add intersection between a line and a line segment ([#2137](https://github.com/JuliaReach/LazySets.jl/pull/2137))

#### Enhancements

- Add robust intersection check for intervals ([#2119](https://github.com/JuliaReach/LazySets.jl/pull/2119))
- Make `is_right_turn` robust ([#2120](https://github.com/JuliaReach/LazySets.jl/pull/2120))
- Concretely type `split` function for hyperrectangular sets ([#2129](https://github.com/JuliaReach/LazySets.jl/pull/2129))
- Add a new type parameter for Hyperplane ([#2130](https://github.com/JuliaReach/LazySets.jl/pull/2130))
- Improve intersection of 2D lines ([#2123](https://github.com/JuliaReach/LazySets.jl/pull/2123))
- Bump `RecipesBase` to v1.0 ([#2140](https://github.com/JuliaReach/LazySets.jl/pull/2140))

#### Bug-fixes

- Fix some linear map corner cases; those returning a universal set ([#2107](https://github.com/JuliaReach/LazySets.jl/pull/2107))
- Fix `vertices_list` for empty `HPolygon` ([#2121](https://github.com/JuliaReach/LazySets.jl/pull/2121))

#### Internal changes

- 