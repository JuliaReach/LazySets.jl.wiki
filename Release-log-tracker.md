Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- Simplification of lazy intersection of halfspaces to polyhedron ([#2482](https://github.com/JuliaReach/LazySets.jl/pull/2482)) 

#### Features

- Conversion of lazy intersection to polyhedral types ([#2481](https://github.com/JuliaReach/LazySets.jl/pull/2481/))

#### Enhancements

- Default random sampling (`sample`) uses `Random` from Julia Base instead of `Distributions.jl` (which can still be used, but it is optional) ([#2480](https://github.com/JuliaReach/LazySets.jl/pull/2480))
- Concrete projection of `BallX`, `EmptySet`, and `Universe` ([#2476](https://github.com/JuliaReach/LazySets.jl/pull/2476))
- Generalize special case for concrete projection of polyhedra ([#2478](https://github.com/JuliaReach/LazySets.jl/pull/2478))
- Use promotion in HPolyhedron's support function and support vector ([#2484](https://github.com/JuliaReach/LazySets.jl/pull/2484))
- Generalize `overapproximate` to unbounded sets ([#2405](https://github.com/JuliaReach/LazySets.jl/pull/2405))
- Rename helper method and reduce allocations in `intersection` of 2D `VPolytope`s ([#2486](https://github.com/JuliaReach/LazySets.jl/pull/2486))

#### Bug fixes

-  Fix bug in `isdisjoint` of two zonotopic sets ([#2479](https://github.com/JuliaReach/LazySets.jl/pull/2479))

#### Internal changes

- Test that concrete projection of a zonotope is a zonotope ([#2473](https://github.com/JuliaReach/LazySets.jl/pull/2473))
- Outsource `project` from `Approximations` ([#2475](https://github.com/JuliaReach/LazySets.jl/pull/2475), [#2485](https://github.com/JuliaReach/LazySets.jl/pull/2485))
- Add keyword argument to `range` ([#2477](https://github.com/JuliaReach/LazySets.jl/pull/2477))
- Faster building of docs ([#2489](https://github.com/JuliaReach/LazySets.jl/pull/2489))