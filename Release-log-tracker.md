Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- Remove the `check_full_rank` option from `constraints_list` for `AbstractZonotope`s ([#2642](https://github.com/JuliaReach/LazySets.jl/pull/2642))

#### Features

- Add `minkowski_sum` with `ZeroSet` ([#2712](https://github.com/JuliaReach/LazySets.jl/pull/2712))

#### Enhancements

- Add `remove_redundant_generators` for `AbstractZonotope` (as a no-op) ([#2642](https://github.com/JuliaReach/LazySets.jl/pull/2642))
- Use more efficient implementation of `constraints_list` for 1D `AbstractZonotope`s in all cases ([#2642](https://github.com/JuliaReach/LazySets.jl/pull/2642))
- More efficient `remove_redundant_generators` if only zero columns have been removed ([#2719](https://github.com/JuliaReach/LazySets.jl/pull/2719))
- Generalize `convert` from `Singleton` to `Zonotope` ([#2724](https://github.com/JuliaReach/LazySets.jl/pull/2724))

#### Bug fixes

- Fix `vertices`/`vertices_list` for `EmptySet` ([#2714](https://github.com/JuliaReach/LazySets.jl/pull/2714))
- Fix `remove_redundant_generators` for `Zonotope`s (did not remove zero columns if this was the only change) ([#2642](https://github.com/JuliaReach/LazySets.jl/pull/2642))

#### Internal changes

- Rename `_constraints_list_fallback` (for `AbstractZonotope`) to `_constraints_list_vrep` ([#2642](https://github.com/JuliaReach/LazySets.jl/pull/2642))
- Update `Documenter` and `BenchmarkTools` versions (for building the docs) ([#2722](https://github.com/JuliaReach/LazySets.jl/pull/2722))