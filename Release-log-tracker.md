Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- In the `intersection` method for `AbstractHPolygon`s, the positional argument `prune` was changed to a keyword argument for consistency ([#2935](https://github.com/JuliaReach/LazySets.jl/pull/2935))

#### Features

- 

#### Enhancements

- Faster concrete `intersection` of mixed polygons ([#2935](https://github.com/JuliaReach/LazySets.jl/pull/2935))
- New versions of `GLPK` ([#2939](https://github.com/JuliaReach/LazySets.jl/pull/2939), [#2943](https://github.com/JuliaReach/LazySets.jl/pull/2943)), `Polyhedra` and `CDDLib` ([#2943](https://github.com/JuliaReach/LazySets.jl/pull/2943), [#2942](https://github.com/JuliaReach/LazySets.jl/pull/2942)), and `JuMP` ([#2942](https://github.com/JuliaReach/LazySets.jl/pull/2942))
- Faster `low` and `high` methods for `Zonotope` ([#2941](https://github.com/JuliaReach/LazySets.jl/pull/2941))

#### Bug fixes

- 

#### Internal changes

- A test that was commented out in [#2923](https://github.com/JuliaReach/LazySets.jl/pull/2923) for compatibility reasons was brought back ([#2931](https://github.com/JuliaReach/LazySets.jl/pull/2931))
- `IntervalConstraintProgramming` was excluded from the tests due to package incompatibilities ([#2942](https://github.com/JuliaReach/LazySets.jl/pull/2942))