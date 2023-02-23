Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Frederik Baymler Mathiesen ([@Zinoex](https://github.com/Zinoex)) (**first-time contributor**)
- Lasse Peters ([@lassepe](https://github.com/lassepe))

#### Breaking changes

- 

#### Features

- Add `overapproximate` for `Intersection` of `AbstractZonotope` and `Hyperplane` ([#3201](https://github.com/JuliaReach/LazySets.jl/pull/3201))
- Add `volume` for `HParallelotope` ([#3204](https://github.com/JuliaReach/LazySets.jl/pull/3204))
- Add order-reduction method with parallelotope ([#3205](https://github.com/JuliaReach/LazySets.jl/pull/3205))
- Generalize `polyhedron` to polyhedral `LazySet`s ([#3223](https://github.com/JuliaReach/LazySets.jl/pull/3223))

#### Enhancements

- Faster support function and support vector for `CartesianProduct` and `CartesianProductArray` ([#3199](https://github.com/JuliaReach/LazySets.jl/pull/3199))
- Improved bound for line search ([#3214](https://github.com/JuliaReach/LazySets.jl/pull/3214))
- Concrete Minkowski difference for zonotopes ([#3206](https://github.com/JuliaReach/LazySets.jl/pull/3206))
- Fix compatibility with `JuMP` v1.8 ([#3239](https://github.com/JuliaReach/LazySets.jl/pull/3239))

#### Bug fixes

- Fix support vector of `Ball2` in zero direction ([#3200](https://github.com/JuliaReach/LazySets.jl/pull/3200))
- Use `rng` in all calls to `rand` etc. ([#3224](https://github.com/JuliaReach/LazySets.jl/pull/3224))
- Fix check for elimination algorithm in `minkowski_sum` ([#3227](https://github.com/JuliaReach/LazySets.jl/pull/3227), [#3230](https://github.com/JuliaReach/LazySets.jl/pull/3230))
- Fix undefined variable in `overapproximate` with `HPolyhedron` ([#3228](https://github.com/JuliaReach/LazySets.jl/pull/3228))
- Fix `CartesianProduct` constructor with `EmptySet` ([#3208](https://github.com/JuliaReach/LazySets.jl/pull/3208))
- Fix `linear_map` of polyhedra (`vrep_chull` algorithm) ([#3207](https://github.com/JuliaReach/LazySets.jl/pull/3207))
- Fix `constraints_list` of flat zonotopes ([#3210](https://github.com/JuliaReach/LazySets.jl/pull/3210))
- Fix automatic generation of template-direction instances ([#3211](https://github.com/JuliaReach/LazySets.jl/pull/3211))
- Fix support vector of unbounded `HPolyhedron` ([#3234](https://github.com/JuliaReach/LazySets.jl/pull/3234))
- Fix binary search in `addconstraint!` for (H-)polygons ([#3213](https://github.com/JuliaReach/LazySets.jl/pull/3213))

#### Internal changes

- Use newer version of `Makie` in tests ([#3220](https://github.com/JuliaReach/LazySets.jl/pull/3220))
- Add publications ([#3222](https://github.com/JuliaReach/LazySets.jl/pull/3222))
- Fix warning with `Polyhedra` in test ([#3225](https://github.com/JuliaReach/LazySets.jl/pull/3225))
- Pull out documentation from `requires` blocks ([#3217](https://github.com/JuliaReach/LazySets.jl/pull/3217))
- Add test for MiniQhull ([#3216](https://github.com/JuliaReach/LazySets.jl/pull/3216))
- Simplify `remove_redundant_constraints!` ([#3218](https://github.com/JuliaReach/LazySets.jl/pull/3218))
- Make names `dir`/`dirs` consistent ([#3229](https://github.com/JuliaReach/LazySets.jl/pull/3229))
- Update `Symbolics` in tests ([#3232](https://github.com/JuliaReach/LazySets.jl/pull/3232))
- Remove invoke calls ([#3233](https://github.com/JuliaReach/LazySets.jl/pull/3233))