Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Marten Lienen ([@cqql](https://github.com/cqql))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- The default algorithms in the concrete `linear_map` function for polyhedral sets have been revised and updated, and also their keyword names; the available options are `"inverse"` (or `"inv"`), `"inverse_right"` (or `"inv_right`"), `"elimination"` (or `"elim"`), `"lift"` and `"vrep"` see the documentation of `linear_map` for algorithmic details
([#1950](https://github.com/JuliaReach/LazySets.jl/pull/1950))

#### Features

- Concrete projection for unbounded sets ([#1959](https://github.com/JuliaReach/LazySets.jl/pull/1959))
- Concrete linear map using variable elimination ([#1935](https://github.com/JuliaReach/LazySets.jl/issues/1935))

#### Enhancements

- Support `RecipesBase` v0.8 ([#1972](https://github.com/JuliaReach/LazySets.jl/pull/1972))
- Bump bounds on dependencies ([#1974](https://github.com/JuliaReach/LazySets.jl/pull/1974))

#### Bug-fixes

- 

#### Internal changes

- Minor type-annotation changes in functions ([#1971](https://github.com/JuliaReach/LazySets.jl/pull/1971))
- Simplify usage of `all`/`any` for simple unary predicates ([#1980](https://github.com/JuliaReach/LazySets.jl/pull/1980))