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

- Generalize `rectify` from vectors to arrays ([#2843](https://github.com/JuliaReach/LazySets.jl/pull/2843)) 

#### Bug fixes

- Fix `isbounded` of 1D `Hyperplane` ([#2841](https://github.com/JuliaReach/LazySets.jl/pull/2841))
- Fix `get_linear_coeffs` for `Taylor1` polynomials (a helper function used in the overapproximation with a `Zonotope`) ([#2822](https://github.com/JuliaReach/LazySets.jl/pull/2822))

#### Internal changes

- Change code examples to doctests ([#2824](https://github.com/JuliaReach/LazySets.jl/pull/2824))