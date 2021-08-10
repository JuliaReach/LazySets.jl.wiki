Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- make `p` in `distance` a keyword argument ([#2802](https://github.com/JuliaReach/LazySets.jl/pull/2802))

#### Features

- Add VTK optional dependency for visualization with Paraview ([#2801](https://github.com/JuliaReach/LazySets.jl/pull/2801))
- Add `normalize` for `Hyperplane` ([#2803](https://github.com/JuliaReach/LazySets.jl/pull/2803))
- Add more point-set `distance` methods for `HalfSpace`, `Hyperplane`, and `AbstractHyperrectangle` ([#2803](https://github.com/JuliaReach/LazySets.jl/pull/2803))
- Add set-set `distance` method where one set is an `AbstractHyperrectangle` ([#2803](https://github.com/JuliaReach/LazySets.jl/pull/2803))

#### Enhancements

- `cartesian_product` of a polyhedron `P` and a `Universe` now preserves the type of the constraints of `P`, which is more efficient if they are sparse ([#2809](https://github.com/JuliaReach/LazySets.jl/pull/2809))
- bump `IntervalArithmetic` to v0.19 ([#2810](https://github.com/JuliaReach/LazySets.jl/pull/2810))
- generators matrix (genmat) of hyperrectngle with sparse center and radius returns a sparse array ([#2812](https://github.com/JuliaReach/LazySets.jl/pull/2812))

#### Bug fixes

- 

#### Internal changes

- move `distance` to a separate file in `LazySets` module ([#2802](https://github.com/JuliaReach/LazySets.jl/pull/2802))
- Add `@commutative` macro to simplify the code (avoids symmetric definitions) ([#2807](https://github.com/JuliaReach/LazySets.jl/pull/2807)) and use it in refactoring ([#2808](https://github.com/JuliaReach/LazySets.jl/pull/2808))