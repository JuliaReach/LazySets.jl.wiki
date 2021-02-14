Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Sebastian Guadalupe ([@SebastianGuadalupe](https://github.com/SebastianGuadalupe))

#### Breaking changes

- Downgrade `ModelingToolkit` for compatibility ([#2572](https://github.com/JuliaReach/LazySets.jl/pull/2572))

#### Features

- 

#### Enhancements

- Singleton inclusion now correctly falls back to a membership check ([#2565](https://github.com/JuliaReach/LazySets.jl/pull/2565))
- Option to remove redundant vertices in `linear_map` via the new `vrep_chull` algorithm ([#2564](https://github.com/JuliaReach/LazySets.jl/pull/2564))

#### Bug fixes

- Fix ispermutation for approximate duplicates ([#2570](https://github.com/JuliaReach/LazySets.jl/pull/2570))
- Fix crash in `isequivalent` for same set types ([#2569](https://github.com/JuliaReach/LazySets.jl/pull/2569))

#### Internal changes

- 