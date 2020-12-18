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

- `an_element` for unbounded polyhedra returns only vectors with finite entries now ([#2408](https://github.com/JuliaReach/LazySets.jl/pull/2408))
- Interval constructor with type promotion ([#2410](https://github.com/JuliaReach/LazySets.jl/pull/2410))
- `linear_map_inverse` for `Universe` ([#2413](https://github.com/JuliaReach/LazySets.jl/pull/2413))
- Use tuple instead of vector in `vertices_list` for general `Zonotope`s ([#2416](https://github.com/JuliaReach/LazySets.jl/pull/2416))
- Specialize concrete minkowski sum for singleton sets ([#2418](https://github.com/JuliaReach/LazySets.jl/pull/2418))
- Add `isoperationtype` for `HParallelotope` ([#2424](https://github.com/JuliaReach/LazySets.jl/pull/2424))
- Fix `MethodError` for `overapproximate(::EmptySet, ::Real)` ([#2423](https://github.com/JuliaReach/LazySets.jl/pull/2423))
- Fix `MethodError` for `overapproximate(::EmptySet, ::L)` where `L` is a `LazySet` ([#2422](https://github.com/JuliaReach/LazySets.jl/pull/2422))
- Efficient p-norm for `SingleEntryVector` ([#2433](https://github.com/JuliaReach/LazySets.jl/pull/2433))
- Remove `N<:Real` restrictions ([#2276](https://github.com/JuliaReach/LazySets.jl/pull/2276), [#2420](https://github.com/JuliaReach/LazySets.jl/pull/2420), [#2421](https://github.com/JuliaReach/LazySets.jl/pull/2421), [#2425](https://github.com/JuliaReach/LazySets.jl/pull/2425), [#2428](https://github.com/JuliaReach/LazySets.jl/pull/2428), [#2430](https://github.com/JuliaReach/LazySets.jl/pull/2430), [#2435](https://github.com/JuliaReach/LazySets.jl/pull/2435), [#2438](https://github.com/JuliaReach/LazySets.jl/pull/2438), [#2446](https://github.com/JuliaReach/LazySets.jl/pull/2446))
- Generalize `_isapprox` to arrays ([#2439](https://github.com/JuliaReach/LazySets.jl/pull/2439))
- More efficient `box_approximation` for centrally symmetric set types ([#2443](https://github.com/JuliaReach/LazySets.jl/pull/2443))
- Generalize `Zonotope` to `AbstractZonotope` in `isdisjoint` ([#2442](https://github.com/JuliaReach/LazySets.jl/pull/2442))
- Add `constraints_list` for `Bloating` ([#2446](https://github.com/JuliaReach/LazySets.jl/pull/2446))
 
#### Bug-fixes

- Fix `HalfSpace` constructor with ModelingToolkit in 1 variable ([#2412](https://github.com/JuliaReach/LazySets.jl/pull/2412))
- Fix plotting recipe for sets with static arrays fields ([#2448](https://github.com/JuliaReach/LazySets.jl/pull/2448))

#### Internal changes

- Swap aliases: `box_approximation` instead of `overapproximate(X, Hyperrectangle)` and `ballinf_approximation` instead of `overapproximate(X, BallInf)` ([#2422](https://github.com/JuliaReach/LazySets.jl/pull/2422))
- Outsource method to other file ([#2437](https://github.com/JuliaReach/LazySets.jl/pull/2437))