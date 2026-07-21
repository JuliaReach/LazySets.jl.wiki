Here we collect the new features, bugfixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Giacomo Bais ([@giacomobais](https://github.com/giacomobais); first-time contributor)

#### Breaking changes

- 

#### Features

- Use package-extension structure for LazySets in inner modules ([#4314](https://github.com/JuliaReach/LazySets.jl/pull/4314), [#4358](https://github.com/JuliaReach/LazySets.jl/pull/4358))
- Add `UnionSampler` for sampling from a `UnionSetArray` ([#4347](https://github.com/JuliaReach/LazySets.jl/pull/4347), [#4349](https://github.com/JuliaReach/LazySets.jl/pull/4349), [#4350](https://github.com/JuliaReach/LazySets.jl/pull/4350))

#### Enhancements

- 

#### Bugfixes

- 

#### Internal changes

- Use new ExplicitImports interface ([#4308](https://github.com/JuliaReach/LazySets.jl/pull/4308))
- Remove global variables ([#4319](https://github.com/JuliaReach/LazySets.jl/pull/4319))
- Be explicit about `Polyhedra.polyhedron` ([#4325](https://github.com/JuliaReach/LazySets.jl/pull/4325))
- Use SetProg in tests again ([#4326](https://github.com/JuliaReach/LazySets.jl/pull/4326))
- Minor fixes to `HalfSpace` tests ([#4327](https://github.com/JuliaReach/LazySets.jl/pull/4327))
- Use dependency instead of internal function in test ([#4328](https://github.com/JuliaReach/LazySets.jl/pull/4328))
- Avoid `using Symbolics` in tests ([#4332](https://github.com/JuliaReach/LazySets.jl/pull/4332))
- Use `midpoint_radius` ([#4332](https://github.com/JuliaReach/LazySets.jl/pull/4332))
- Raise minimum version of StaticArrays in tests & docs ([#4344](https://github.com/JuliaReach/LazySets.jl/pull/4344))
- Avoid unnecessary qualified accesses ([#4352](https://github.com/JuliaReach/LazySets.jl/pull/4352))