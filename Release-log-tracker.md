Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- Change keyword argument in `Zonotope` overapproximation of Taylor model ([#3446](https://github.com/JuliaReach/LazySets.jl/pull/3446))

#### Features

- `cartesian_product` for `SparsePolynomialZonotope` ([#3438](https://github.com/JuliaReach/LazySets.jl/pull/3438))
- `translate` for most lazy operations ([#3474](https://github.com/JuliaReach/LazySets.jl/pull/3474))
- Remove redundant generators in `Zonotope` overapproximations of Taylor model and `SparsePolynomialZonotope` ([#3446](https://github.com/JuliaReach/LazySets.jl/pull/3446))
- `reduce_order` for `Zonotope` with static matrix ([#3467](https://github.com/JuliaReach/LazySets.jl/pull/3467))

#### Enhancements

- Fix unbound args ([#3461](https://github.com/JuliaReach/LazySets.jl/pull/3461))
- Fix piracy with `<=` ([#3462](https://github.com/JuliaReach/LazySets.jl/pull/3462))
- Fix piracies with `activate_assertions` & `deactivate_assertions` ([#3463](https://github.com/JuliaReach/LazySets.jl/pull/3463))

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