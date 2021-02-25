Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Sebastian Guadalupe ([@SebastianGuadalupe](https://github.com/SebastianGuadalupe))

#### Breaking changes

- 
#### Features

- Make `Star` set with polyhedral predicate be an alias for a specific `AffineMap` ([#2578](https://github.com/JuliaReach/LazySets.jl/pull/2578))

#### Enhancements

- Add option (activated by default) to remove redundant constraints after iterative refinement ([#2589](https://github.com/JuliaReach/LazySets.jl/pull/2589))

#### Bug fixes

- Sort constraints in concrete `intersection` of `HPolygon`s ([#2577](https://github.com/JuliaReach/LazySets.jl/pull/2577))
- Fix method ambiguities ([#2587](https://github.com/JuliaReach/LazySets.jl/pull/2587))
- Assert boundedness in `plot3d` ([#2590](https://github.com/JuliaReach/LazySets.jl/pull/2590))

#### Internal changes

- Fix invalid links in documentation ([#2591](https://github.com/JuliaReach/LazySets.jl/pull/2591))
- Use Julia's built-in ambiguity test ([#2587](https://github.com/JuliaReach/LazySets.jl/pull/2587))