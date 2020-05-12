Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Ryan Birmingham ([@birm](https://github.com/birm))

#### Breaking changes

- Add type parameter for Ballp ([#2131](https://github.com/JuliaReach/LazySets.jl/pull/2131))

#### Features

- intersection between two line segments ([#2138](https://github.com/JuliaReach/LazySets.jl/pull/2138))
- `Zonotope` overapproximation of polytope given generator directions ([#2081](https://github.com/JuliaReach/LazySets.jl/pull/2081))

#### Enhancements

- generalized `constraints_list` of 1D zonotopes ([#2146](https://github.com/JuliaReach/LazySets.jl/pull/2146))
- bump `GLPK` ([#2149](https://github.com/JuliaReach/LazySets.jl/pull/2149))
- bump `JuMP`, `Polyhedra`, `CDDLib` ([#2148](https://github.com/JuliaReach/LazySets.jl/pull/2148))
- remove zero generators in `Zonotope` operations (`project` and `vertices_list`) ([#2150](https://github.com/JuliaReach/LazySets.jl/pull/2150))

#### Bug-fixes

- 

#### Internal changes

- Make doctests independent of Julia version ([#2151](https://github.com/JuliaReach/LazySets.jl/pull/2151))
- Added Julia v1.4 to continuous integration ([#2084](https://github.com/JuliaReach/LazySets.jl/pull/2084))