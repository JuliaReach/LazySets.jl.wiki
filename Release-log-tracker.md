Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Luca Ferranti ([@lucaferranti](https://github.com/lucaferranti))

#### Breaking changes

- Make `quadratic_map` of a `Zonotope` an `overapproximate` method ([#3002](https://github.com/JuliaReach/LazySets.jl/pull/3002))

#### Features

- Add inclusion check for box in union of boxes ([#2989](https://github.com/JuliaReach/LazySets.jl/pull/2989))
- Add `quadratic_map` for `SimpleSparsePolynomialZonotope` ([#2990](https://github.com/JuliaReach/LazySets.jl/pull/2990))
- Add simplification function (`reduce_redundant_generators`) for simple SPZ ([#3009](https://github.com/JuliaReach/LazySets.jl/pull/3009))

#### Enhancements

- Fast `symmetric_interval_hull` for V-rep and `LineSegment` ([#3001](https://github.com/JuliaReach/LazySets.jl/pull/3001))
- Numerically robust membership check for `Hyperplane` and `Line2D` ([#3003](https://github.com/JuliaReach/LazySets.jl/pull/3003))
- Remove redundant overapproximation in some function ([#3004](https://github.com/JuliaReach/LazySets.jl/pull/3004))

#### Bug fixes

- 

#### Internal changes

- Update documentation with `Makie`/`GLMakie` in `plot3d` ([#2852](https://github.com/JuliaReach/LazySets.jl/pull/2852))