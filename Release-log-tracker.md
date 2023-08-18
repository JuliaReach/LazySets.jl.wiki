Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- remove constructor method of a `Line2D` from a `HalfSpace` ([#3366](https://github.com/JuliaReach/LazySets.jl/pull/3366))

#### Features

- `intersection` of `CartesianProduct` with polyhedron ([#3361](https://github.com/JuliaReach/LazySets.jl/pull/3361))
- add `area` for `Ball2` ([#3365](https://github.com/JuliaReach/LazySets.jl/pull/3365))

#### Enhancements

- `constraints_list`: faster for `AbstractHyperrectangle` and alternative for `AbstractSingleton` ([#3363](https://github.com/JuliaReach/LazySets.jl/pull/3363))
- Better `linear_map` of `AbstractZonotope` for 1D output ([#3364](https://github.com/JuliaReach/LazySets.jl/pull/3364))
- faster `area` for `BallInf` and `AbstractHyperrectangle` ([#3365](https://github.com/JuliaReach/LazySets.jl/pull/3365))
- add `normalize` option to `Line` constructor ([#3367](https://github.com/JuliaReach/LazySets.jl/pull/3367))

#### Bug fixes

- 

#### Internal changes

- merge `Line2D` constructor docs ([#3366](https://github.com/JuliaReach/LazySets.jl/pull/3366))
- merge `Line` constructor docs ([#3367](https://github.com/JuliaReach/LazySets.jl/pull/3367))