Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- Add a variant of the `RandomWalkSampler` ([#2563](https://github.com/JuliaReach/LazySets.jl/pull/2563))
- Add new sampler that combines `RejectionSampler` and `RandomWalkSampler` (and make it the new default) ([#2826](https://github.com/JuliaReach/LazySets.jl/pull/2826))
- Add `⊡` (`\boxdot`) as alias for `SymmetricIntervalHull` ([#2836](https://github.com/JuliaReach/LazySets.jl/pull/2836))

#### Enhancements

- Generalize `rectify` from vectors to arrays ([#2843](https://github.com/JuliaReach/LazySets.jl/pull/2843))
- Add `normalize` parameter to `overapproximate(::TM, Zonotope)` ([#2820](https://github.com/JuliaReach/LazySets.jl/pull/2820))

#### Bug fixes

- Fix `isbounded` of 1D `Hyperplane` ([#2841](https://github.com/JuliaReach/LazySets.jl/pull/2841))
- Fix `get_linear_coeffs` for `Taylor1` polynomials (a helper function used in the overapproximation with a `Zonotope`) ([#2822](https://github.com/JuliaReach/LazySets.jl/pull/2822))

#### Internal changes

- Change code examples to doctests ([#2824](https://github.com/JuliaReach/LazySets.jl/pull/2824))