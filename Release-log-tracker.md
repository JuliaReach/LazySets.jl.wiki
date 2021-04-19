Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- Changed argument when plotting a list of sets: the positional argument `fast` became the keyword argument `same_recipe` ([#2653](https://github.com/JuliaReach/LazySets.jl/issues/2653))

#### Features

- Add `remove_redundant_generators` function ([#2637](https://github.com/JuliaReach/LazySets.jl/issues/2637))
- Add `rectify` method for general `LazySet`s ([#2649](https://github.com/JuliaReach/LazySets.jl/issues/2649))
- Add `low` and `high` with dimension argument for arbitrary sets ([#2663](https://github.com/JuliaReach/LazySets.jl/issues/2663))

#### Enhancements

- Generalize convexity assumption in docstrings of lazy operations ([#1837](https://github.com/JuliaReach/LazySets.jl/issues/1837))
- Better plot recipe for `UnionSet`/`UnionSetArray` ([#2653](https://github.com/JuliaReach/LazySets.jl/issues/2653))
- `constraints_list` of `Bloating` now uses the implementation of the lazy `MinkowskiSum` (which is currently the same as before) ([#2664](https://github.com/JuliaReach/LazySets.jl/issues/2664))
- Remove redundant `Requires` block for `concretize(::CartesianProductArray)` ([#2664](https://github.com/JuliaReach/LazySets.jl/issues/2664))

#### Bug fixes

- Fix `_update_plot_limits!` for empty or flat sets ([#2650](https://github.com/JuliaReach/LazySets.jl/issues/2650))

#### Internal changes

- Minor enhancement by using faster `sum(abs, ...)` in some places ([#2658](https://github.com/JuliaReach/LazySets.jl/issues/2658))