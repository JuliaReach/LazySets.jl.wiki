Here we collect the new features, bugfixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Alessandro Carraro ([@alecarraro](https://github.com/alecarraro))

#### Breaking changes

- 

#### Features

- Add `scale!` for `SparsePolynomialZonotope` ([#4188](https://github.com/JuliaReach/LazySets.jl/pull/4188))

#### Enhancements

- Better `constraints_list` and `tohrep` of `VPolygon` ([#4183](https://github.com/JuliaReach/LazySets.jl/pull/4183))
- Better `⊂` for `EmptySet` ([#4197](https://github.com/JuliaReach/LazySets.jl/pull/4197))

#### Bugfixes

- 

#### Internal changes

- Refactor code for `MatrixZonotope` overapproximation ([#4174](https://github.com/JuliaReach/LazySets.jl/pull/4174))
- Use `ubuntu-slim` in CI ([#4192](https://github.com/JuliaReach/LazySets.jl/pull/4192), [#4194](https://github.com/JuliaReach/LazySets.jl/pull/4194))
- Read kwarg from signature ([#4193](https://github.com/JuliaReach/LazySets.jl/pull/4193))
- Replace `Base.` by explicit import ([#4195](https://github.com/JuliaReach/LazySets.jl/pull/4195))
- Remove default `eltype` method ([#4196](https://github.com/JuliaReach/LazySets.jl/pull/4196))