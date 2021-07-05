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

- Only check boundedness with type information (constant time) in `project` for polyhedra ([#2760](https://github.com/JuliaReach/LazySets.jl/pull/2760))

#### Bug fixes

- Fix plotting of flat 1D sets ([#2764](https://github.com/JuliaReach/LazySets.jl/pull/2764))

#### Internal changes

- Fix `radius` conflicting name with IntervalArithmetic.jl ([#2762](https://github.com/JuliaReach/LazySets.jl/pull/2762))
- Add `check_boundedness` constructor flag in `SymmetricIntervalHull` to elide boundedness check ([#2758](https://github.com/JuliaReach/LazySets.jl/pull/2758))