Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- 

#### Enhancements

- Allow for new versions of optional dependency packages ([#2699](https://github.com/JuliaReach/LazySets.jl/pull/2699))
- Improve `InverseLinearMap`'s `vertices_list` ([#2689](https://github.com/JuliaReach/LazySets.jl/pull/2689))
- Remove convexity requirement in the docstrings of:
  - `LinearMap` ([#2690](https://github.com/JuliaReach/LazySets.jl/pull/2690))
  - `UnionSetArray` ([#2691](https://github.com/JuliaReach/LazySets.jl/pull/2691))
  - `UnionSet` ([#2692](https://github.com/JuliaReach/LazySets.jl/pull/2692))
  - `Translation` ([#2693](https://github.com/JuliaReach/LazySets.jl/pull/2693))
  - `SymmetricIntervalHull` ([#2694](https://github.com/JuliaReach/LazySets.jl/pull/2694))
  - `ResetMap` ([#2695](https://github.com/JuliaReach/LazySets.jl/pull/2695))
  - `Rectification` ([#2696](https://github.com/JuliaReach/LazySets.jl/pull/2696))
  - `MinkowskiSum` & `MinkowskiSumArray` ([#2697](https://github.com/JuliaReach/LazySets.jl/pull/2697))
  - add information about preserving convexity ([#2698](https://github.com/JuliaReach/LazySets.jl/pull/2698))
- Improvements for `UnionSetArray` (fix case in `an_element` and faster `ρ`) ([#2691](https://github.com/JuliaReach/LazySets.jl/pull/2691))

#### Bug fixes

- Respect `xlims`/`ylims` when plotting unbounded sets ([#2701](https://github.com/JuliaReach/LazySets.jl/pull/2701))

#### Internal changes

- 
