Here we collect the new features, bugfixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- Fix SetProg extension (also requires loading SumOfSquares now; SetProg did not declare a breaking version, though) ([#4399](https://github.com/JuliaReach/LazySets.jl/pull/4399))

#### Features

- Add some common methods (`tovrep`, `vertices_list`, `translate`, `translate!`) to `Polygon` ([#4374](https://github.com/JuliaReach/LazySets.jl/pull/4374))
- Add `generators` for `ZonotopeMD` ([#4386](https://github.com/JuliaReach/LazySets.jl/pull/4386))

#### Enhancements

- Fix method stubs being callable ([#4386](https://github.com/JuliaReach/LazySets.jl/pull/4386))
- Allow Polyhedra v0.9 & JET v0.13 and require IntervalMatrices v0.13 ([#4400](https://github.com/JuliaReach/LazySets.jl/pull/4400))

#### Bugfixes

- Fix support vector of empty `HPolygon` ([#4373](https://github.com/JuliaReach/LazySets.jl/pull/4373))
- Fix problems found by JET (see list below) ([#4385](https://github.com/JuliaReach/LazySets.jl/pull/4385))
    - Fixed wrong function (`isconvex` instead of `isconvextype`) in `cartesian_product`
    - Fixed undefined variable in `intersection` of `AbstractHyperrectangle` and axis-aligned `HalfSpace`
    - Fixed `_minkowski_difference_1d` of 1D `AbstractZonotope`
    - Fixed method extension stub `_backend_solver_nd`
    - Fixed (unreachable) undefined variable in `support_function` of `CartesianProductArray`
    - Fixed `translate` of `Translation`
    - Fixed error message of `linear_map` of `MatrixZonotope` and `SparsePolynomialZonotope`
    - Removed unused validation code (`validate_element`)

#### Internal changes

- Fixes (imports, Aqua tests, doctests) ([#4375](https://github.com/JuliaReach/LazySets.jl/pull/4375))
- Temporary workarounds for Expokit in tests (later reverted again) ([#4376](https://github.com/JuliaReach/LazySets.jl/pull/4376), [#4378](https://github.com/JuliaReach/LazySets.jl/pull/4378))
- Replace CompatHelper with dependabot ([#4377](https://github.com/JuliaReach/LazySets.jl/pull/4377), [#4379](https://github.com/JuliaReach/LazySets.jl/pull/4379))
- Add compatibility bounds for standard libraries to `test/Project.toml` ([#4380](https://github.com/JuliaReach/LazySets.jl/pull/4380), [#4381](https://github.com/JuliaReach/LazySets.jl/pull/4381), [#4382](https://github.com/JuliaReach/LazySets.jl/pull/4382), [#4383](https://github.com/JuliaReach/LazySets.jl/pull/4383))
- Use `basetype` to compare two sets ([#4384](https://github.com/JuliaReach/LazySets.jl/pull/4384))
- Use JET in tests ([#4387](https://github.com/JuliaReach/LazySets.jl/pull/4387), [#4389](https://github.com/JuliaReach/LazySets.jl/pull/4389), [#4393](https://github.com/JuliaReach/LazySets.jl/pull/4393))
- Revise tests for `HalfSpace` ([#4390](https://github.com/JuliaReach/LazySets.jl/pull/4390), [#4396](https://github.com/JuliaReach/LazySets.jl/pull/4396))
- Improve docstrings ([#4391](https://github.com/JuliaReach/LazySets.jl/pull/4391))
- Format code ([#4395](https://github.com/JuliaReach/LazySets.jl/pull/4395))