Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- Extend `HPolyhedron` constructor for symbolic variables, which now accepts equality constraints, e.g. `HPolyhedron([x == 0, v <= 1], vars)` ([#2371](https://github.com/JuliaReach/LazySets.jl/pull/2371))
- In-place scale for zonotopes ([#2275](https://github.com/JuliaReach/LazySets.jl/pull/2275))
- New function, `read_gen`, that reads polygon files in generic (GEN) file format from other tools ([#2377](https://github.com/JuliaReach/LazySets.jl/pull/2377))

#### Enhancements

- Fix type of hyperrectangle vertices ([#2376](https://github.com/JuliaReach/LazySets.jl/pull/2376))
- Faster vertices list of low order zonotopes ([#2375](https://github.com/JuliaReach/LazySets.jl/pull/2375))
- Improve hyperrectangular set -> zonotope conversion for static arrays ([#2382](https://github.com/JuliaReach/LazySets.jl/pull/2382))

#### Bug-fixes

-


#### Internal changes

- Refactoring work ([#2372](https://github.com/JuliaReach/LazySets.jl/pull/2372))