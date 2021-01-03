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

- Concrete projection of `BallX`, `EmptySet`, and `Universe` ([#2476](https://github.com/JuliaReach/LazySets.jl/pull/2476))
- Generalize special case for concrete projection of polyhedra ([#2478](https://github.com/JuliaReach/LazySets.jl/pull/2478))

#### Bug fixes

-  Fix bug in `isdisjoint` of two zonotopic sets ([#2479](https://github.com/JuliaReach/LazySets.jl/pull/2479))

#### Internal changes

- Test that concrete projection of a zonotope is a zonotope ([#2473](https://github.com/JuliaReach/LazySets.jl/pull/2473))
- Outsource `project` from `Approximations` ([#2475](https://github.com/JuliaReach/LazySets.jl/pull/2475))
- Add keyword argument to `range` ([#2477](https://github.com/JuliaReach/LazySets.jl/pull/2477))