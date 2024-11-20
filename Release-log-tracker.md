Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- Adapt to `Symbolics` v6.1 (old versions are not supported anymore) ([#3637](https://github.com/JuliaReach/LazySets.jl/pull/3637))
- Rename functions starting with `is_` consistently; in particular, rename `is_polyhedral` → `ispolyhedral` and `is_hyperplanar` → `ishyperplanar` ([#3627](https://github.com/JuliaReach/LazySets.jl/pull/3627))
- Remove `RotatedHyperrectangle` ([#3592](https://github.com/JuliaReach/LazySets.jl/pull/3592))
- Disallow `box_approximation` for unbounded sets ([#3553](https://github.com/JuliaReach/LazySets.jl/pull/3553))
- Remove `+` and `-` methods for `Interval` ([#3614](https://github.com/JuliaReach/LazySets.jl/pull/3614))
- Let `remove_redundant_constraints` return an empty list if infeasible ([#3623](https://github.com/JuliaReach/LazySets.jl/pull/3623))

#### Features

- Add general case to `linear_map` of `Hyperplane` ([#3612](https://github.com/JuliaReach/LazySets.jl/pull/3612))
- Add point in `Polygon` check ([#3628](https://github.com/JuliaReach/LazySets.jl/pull/3628))

#### Enhancements

- Add polyhedral check for `complement` method ([#3562](https://github.com/JuliaReach/LazySets.jl/pull/3562))
- Avoid repeated creation of `zero_box`/`sym_box` ([#3609](https://github.com/JuliaReach/LazySets.jl/pull/3609))
- Remove redundant `convert` methods ([#3561](https://github.com/JuliaReach/LazySets.jl/pull/3561))
- Fast `low`/`high`/`extrema` for polyhedra ([#3617](https://github.com/JuliaReach/LazySets.jl/pull/3617))

#### Bug fixes

- Fix `intersection` of `LineSegments` ([#3630](https://github.com/JuliaReach/LazySets.jl/pull/3630))
- Fix `VPolygon` constructor in pre-v1.9 versions ([#3650](https://github.com/JuliaReach/LazySets.jl/pull/3650))
- Fix `HPolytope` constructor with old `Symbolics` version ([#3651](https://github.com/JuliaReach/LazySets.jl/pull/3651))
- Fix direction in alternative `Line` constructor ([#3567](https://github.com/JuliaReach/LazySets.jl/pull/3567))

#### Internal changes

- Allow `Symbolics` v6.1 and `SetProg` v0.4 in tests ([#3637](https://github.com/JuliaReach/LazySets.jl/pull/3637))
- Add commits since last release to README ([#3639](https://github.com/JuliaReach/LazySets.jl/pull/3639))
- Merge metaprogramming loops ([#3613](https://github.com/JuliaReach/LazySets.jl/pull/3613))
- Rename and move helper function `arg_minmax` ([#3621](https://github.com/JuliaReach/LazySets.jl/pull/3621))
- Remove unused function `minmax` ([#3620](https://github.com/JuliaReach/LazySets.jl/pull/3620))
- Split `convert.jl` into smaller files ([#3618](https://github.com/JuliaReach/LazySets.jl/pull/3618))
- Allow IntervalMatrices v0.11 in tests ([#3643](https://github.com/JuliaReach/LazySets.jl/pull/3643))
- Fix invalidations CI run ([#3646](https://github.com/JuliaReach/LazySets.jl/pull/3646))
- Use `Aqua` v0.8.9 to test only for local ambiguities ([#3645](https://github.com/JuliaReach/LazySets.jl/pull/3645))
- Update doctest for Julia v1.11 ([#3647](https://github.com/JuliaReach/LazySets.jl/pull/3647))
- Bump codecov/codecov-action from 4 to 5 ([#3648](https://github.com/JuliaReach/LazySets.jl/pull/3648))
- Revise documentation of `Interval` operations ([#3551](https://github.com/JuliaReach/LazySets.jl/pull/3551))
- Make SymEngine tests robust for old Julia versions ([#3652](https://github.com/JuliaReach/LazySets.jl/pull/3652))
- Use `hcat` in tests for old Julia versions ([#3653](https://github.com/JuliaReach/LazySets.jl/pull/3653))