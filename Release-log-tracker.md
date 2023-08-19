Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- Remove confusing constructor method of a `Line2D` from a `HalfSpace` ([#3366](https://github.com/JuliaReach/LazySets.jl/pull/3366))

#### Features

- Add `intersection` of `CartesianProduct` with polyhedron ([#3361](https://github.com/JuliaReach/LazySets.jl/pull/3361))
- Add `area` for `Ball2` ([#3365](https://github.com/JuliaReach/LazySets.jl/pull/3365))
- Add `difference` of `Interval` and `HalfSpace` ([#3351](https://github.com/JuliaReach/LazySets.jl/pull/3351))
- Add `AbstractBallp` interface with internal functions `radius_ball` and `ball_norm` to share common code between p-norm balls. This also adds some new methods and improves some old methods for p-norm balls. ([#3368](https://github.com/JuliaReach/LazySets.jl/pull/3368))

#### Enhancements

- `constraints_list`: faster for `AbstractHyperrectangle` and alternative for `AbstractSingleton` ([#3363](https://github.com/JuliaReach/LazySets.jl/pull/3363))
- Better `linear_map` of `AbstractZonotope` for 1D output ([#3364](https://github.com/JuliaReach/LazySets.jl/pull/3364))
- Faster `area` for `BallInf` and `AbstractHyperrectangle` ([#3365](https://github.com/JuliaReach/LazySets.jl/pull/3365))
- Add `normalize` option to `Line` constructor ([#3367](https://github.com/JuliaReach/LazySets.jl/pull/3367))
- Simplify `intersection` result with unions ([#3352](https://github.com/JuliaReach/LazySets.jl/pull/3352))

#### Bug fixes

- Fix `issubset` of interval in union ([#3351](https://github.com/JuliaReach/LazySets.jl/pull/3351))

#### Internal changes

- Merge `Line2D` constructor docs ([#3366](https://github.com/JuliaReach/LazySets.jl/pull/3366))
- Merge `Line` constructor docs ([#3367](https://github.com/JuliaReach/LazySets.jl/pull/3367))