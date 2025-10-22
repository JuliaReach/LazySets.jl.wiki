Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- Add `ispolyhedraltype` trait ([#3877](https://github.com/JuliaReach/LazySets.jl/pull/3877))
- Add `ispolytopic` function ([#4008](https://github.com/JuliaReach/LazySets.jl/pull/4008), [#4034](https://github.com/JuliaReach/LazySets.jl/pull/4034), [#4035](https://github.com/JuliaReach/LazySets.jl/pull/4035))

#### Enhancements

- Change default `convert` from `AbstractZonotope` to `SparsePolynomialZonotope` ([#4017](https://github.com/JuliaReach/LazySets.jl/pull/4017))

#### Bug fixes

- Fix numeric type of `center` and `genmat` for `HParallelotope` ([#4020](https://github.com/JuliaReach/LazySets.jl/pull/4020))

#### Internal changes

- Allow SymEngine v0.13 in tests/docs ([#4016](https://github.com/JuliaReach/LazySets.jl/pull/4016))
- Polish bibliography ([#4018](https://github.com/JuliaReach/LazySets.jl/pull/4018))
- Use dynamic RNG seed in tests ([#4013](https://github.com/JuliaReach/LazySets.jl/pull/4013), [#4022](https://github.com/JuliaReach/LazySets.jl/pull/4022))
- Fix error message ([#4021](https://github.com/JuliaReach/LazySets.jl/pull/4021))
- Revise tests ([#4032](https://github.com/JuliaReach/LazySets.jl/pull/4032), [#4033](https://github.com/JuliaReach/LazySets.jl/pull/4033), [#4037](https://github.com/JuliaReach/LazySets.jl/pull/4037))