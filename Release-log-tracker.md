Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Alessandro Carraro ([@alecarraro](https://github.com/alecarraro))

#### Breaking changes

- 

#### Features

- Add `isbounded` for `AbstractPolynomialZonotope` ([#4091](https://github.com/JuliaReach/LazySets.jl/pull/4091))
- Add `high`/`low` for `AbstractZonotope` ([#4093](https://github.com/JuliaReach/LazySets.jl/pull/4093))

#### Enhancements

- `remove_redundant_generators` of `MatrixZonotope` now discards small generators ([#4095](https://github.com/JuliaReach/LazySets.jl/pull/4095))

#### Bug fixes

- Better error message for `DensePolynomialZonotope` plot ([#4092](https://github.com/JuliaReach/LazySets.jl/pull/4092))
- Fix `overapproximate` of `MatrixZonotopeExp` with `MatrixZonotope` ([#4095](https://github.com/JuliaReach/LazySets.jl/pull/4095), [#4097](https://github.com/JuliaReach/LazySets.jl/pull/4097))

#### Internal changes

- 