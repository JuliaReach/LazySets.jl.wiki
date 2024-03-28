Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- Change keyword argument in `Zonotope` overapproximation of Taylor model ([#3446](https://github.com/JuliaReach/LazySets.jl/pull/3446))

#### Features

- Add `cartesian_product` for `SparsePolynomialZonotope` ([#3438](https://github.com/JuliaReach/LazySets.jl/pull/3438))
- Add `translate` for most lazy operations ([#3474](https://github.com/JuliaReach/LazySets.jl/pull/3474))
- Add `reduce_order` for `Zonotope` with static matrix ([#3467](https://github.com/JuliaReach/LazySets.jl/pull/3467), [#3476](https://github.com/JuliaReach/LazySets.jl/pull/3476))
- Add `overapproximate` of zonotopic unions with `Zonotope` ([#3458](https://github.com/JuliaReach/LazySets.jl/pull/3458))
- Add `convert` methods for `HPolytope`/`HPolyhedron` with fixed vector type ([#3466](https://github.com/JuliaReach/LazySets.jl/pull/3466))
- Add `decompose` for fixed target type (with overapproximation) ([#3468](https://github.com/JuliaReach/LazySets.jl/pull/3468))

#### Enhancements

- Remove redundant generators in `Zonotope` overapproximations of Taylor model and `SparsePolynomialZonotope` ([#3446](https://github.com/JuliaReach/LazySets.jl/pull/3446))
- Fix unbound args ([#3461](https://github.com/JuliaReach/LazySets.jl/pull/3461))
- Fix piracies (`<=`, `activate_assertions`, `deactivate_assertions`, `rand`) ([#3462](https://github.com/JuliaReach/LazySets.jl/pull/3462), [#3463](https://github.com/JuliaReach/LazySets.jl/pull/3463), [#3481](https://github.com/JuliaReach/LazySets.jl/pull/3481))
- Revise `rectify` of polyhedra (filter out empty sets) ([#3469](https://github.com/JuliaReach/LazySets.jl/pull/3469), [#3479](https://github.com/JuliaReach/LazySets.jl/pull/3479))

#### Bug fixes

#### Internal changes

- Split and revise documentation pages ([#3436](https://github.com/JuliaReach/LazySets.jl/pull/3436))
- Revise CI scripts ([#3437](https://github.com/JuliaReach/LazySets.jl/pull/3437))
- Replace `$` with double backticks ([#3445](https://github.com/JuliaReach/LazySets.jl/pull/3445))
- Run `Aqua` in tests and fix problems ([#3439](https://github.com/JuliaReach/LazySets.jl/pull/3439), [#3451](https://github.com/JuliaReach/LazySets.jl/pull/3451))
- Fix Codecov ([#3452](https://github.com/JuliaReach/LazySets.jl/pull/3452))
- Minor fixes ([#3454](https://github.com/JuliaReach/LazySets.jl/pull/3454))
- Fix invalid character ([#3460](https://github.com/JuliaReach/LazySets.jl/pull/3460))
- Remove `Javis` from test dependencies ([#3465](https://github.com/JuliaReach/LazySets.jl/pull/3465))
- Remove redundant calls to `uniqueID` ([#3448](https://github.com/JuliaReach/LazySets.jl/pull/3448))
- Move `PkgVersion` code to central place ([#3459](https://github.com/JuliaReach/LazySets.jl/pull/3459))
- Use `eachindex`/`axes` instead of `1:length`/`1:size` ([#3464](https://github.com/JuliaReach/LazySets.jl/pull/3464))
- Remove `precompile` statement ([#3470](https://github.com/JuliaReach/LazySets.jl/pull/3470))
- Make test conditional on `IntervalArithmetic` version ([#3477](https://github.com/JuliaReach/LazySets.jl/pull/3477))
- Run doctests when building docs instead of tests ([#3478](https://github.com/JuliaReach/LazySets.jl/pull/3478))
- Add Aqua badge ([#3453](https://github.com/JuliaReach/LazySets.jl/pull/3453))