Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- Remove `VPolytope` constructor from `VPolygon` ([#2873](https://github.com/JuliaReach/LazySets.jl/pull/2873))
- Change return value of `remove_redundant_vertices!` ([#2873](https://github.com/JuliaReach/LazySets.jl/pull/2873))

#### Features

- Add `translate!` for different set types
    - Balls ([#2866](https://github.com/JuliaReach/LazySets.jl/pull/2866)) 
    - Ellipsoid ([#2868](https://github.com/JuliaReach/LazySets.jl/pull/2868))
    - VPolygon and VPolytope ([#2871](https://github.com/JuliaReach/LazySets.jl/pull/2871))
    - Singleton, EmptySet, Universe ([#2869](https://github.com/JuliaReach/LazySets.jl/pull/2869/))
- Add `is_polyhedral` ([#2872](https://github.com/JuliaReach/LazySets.jl/pull/2872)) 

#### Enhancements

- Add option to not remove redundant constraints in some `intersection` methods ([#2863](https://github.com/JuliaReach/LazySets.jl/pull/2863))
- Remove some redundant usages of `copy` ([#2873](https://github.com/JuliaReach/LazySets.jl/pull/2873))
- `rationalize` for vectors of numeric vectors ([#2874](https://github.com/JuliaReach/LazySets.jl/pull/2874))

#### Bug fixes

- 

Review usage of copy in library code #2873

#### Internal changes

- 