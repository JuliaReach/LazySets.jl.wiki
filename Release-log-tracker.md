Here we collect the new features, bugfixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- Make `witness` argument of `isuniversal` for `Line` a positional argument; while this is technically breaking, it fixes an inconsistency with the API ([#4416](https://github.com/JuliaReach/LazySets.jl/pull/4416))
- Fix type of `constraints` for `Universe` ([#4431](https://github.com/JuliaReach/LazySets.jl/pull/4431))
- `dim` now consistently returns `-1` when the dimension cannot be determined ([#4434](https://github.com/JuliaReach/LazySets.jl/pull/4434))
- The `use_type_assumption` argument of `isbounded` for `HPolygon` and `HPolytope` is now a kwarg for API consistency ([#4438](https://github.com/JuliaReach/LazySets.jl/pull/4438))
- The `ispolyhedral` method for `UnionSet` that just threw an error has been removed; the result is now `false` via the fallback implementation ([#4445](https://github.com/JuliaReach/LazySets.jl/pull/4445))
- The `concrete_intersection` argument of `rectify` is now a kwarg for API consistency ([#4455](https://github.com/JuliaReach/LazySets.jl/pull/4455))
- The `failfast` argument of `in` is now a kwarg for API consistency ([#4463](https://github.com/JuliaReach/LazySets.jl/pull/4463))
- `high`/`low` of `EmptySet` is now consistent with other set types and returns ±`Inf` ([#4470](https://github.com/JuliaReach/LazySets.jl/pull/4470))
- Make `ρ` and `σ` of empty sets consistent ([#4471](https://github.com/JuliaReach/LazySets.jl/pull/4471))
- Remove redundant argument of `tohrep` for `VPolygon` ([#4472](https://github.com/JuliaReach/LazySets.jl/pull/4472))
- Move `extrema` for `AbstractSparsePolynomialZonotope` to `overapproximate` ([#4474](https://github.com/JuliaReach/LazySets.jl/pull/4474))

#### Features

- Add fallback `permute` method ([#4466](https://github.com/JuliaReach/LazySets.jl/pull/4466))

#### Enhancements

- Make `isempty` with witness option type-stable ([#4415](https://github.com/JuliaReach/LazySets.jl/pull/4415))
- Better `constraints_list` of `Line` ([#4424](https://github.com/JuliaReach/LazySets.jl/pull/4424))
- Make `isuniversal` with witness option type-stable ([#4416](https://github.com/JuliaReach/LazySets.jl/pull/4416))
- Make `isdisjoint` with witness option type-stable ([#4417](https://github.com/JuliaReach/LazySets.jl/pull/4417))
- Make `issubset` with witness option type-stable ([#4418](https://github.com/JuliaReach/LazySets.jl/pull/4418))
- Make `isstrictsubset` with witness option type-stable ([#4419](https://github.com/JuliaReach/LazySets.jl/pull/4419))
- Extend `isequivalent` with witness option everywhere and make it type-stable ([#4420](https://github.com/JuliaReach/LazySets.jl/pull/4420))
- Implement witness production for `isfeasible` ([#4421](https://github.com/JuliaReach/LazySets.jl/pull/4421))
- Revise methods and docs for
  - `an_element` ([#4427](https://github.com/JuliaReach/LazySets.jl/pull/4427))
  - `area` ([#4428](https://github.com/JuliaReach/LazySets.jl/pull/4428))
  - `constraints_list` ([#4432](https://github.com/JuliaReach/LazySets.jl/pull/4432))
  - `dim` ([#4434](https://github.com/JuliaReach/LazySets.jl/pull/4434))
  - `isbounded` ([#4438](https://github.com/JuliaReach/LazySets.jl/pull/4438))
  - `isboundedtype` ([#4439](https://github.com/JuliaReach/LazySets.jl/pull/4439))
  - `isconvextype` ([#4441](https://github.com/JuliaReach/LazySets.jl/pull/4441))
  - `isempty` ([#4442](https://github.com/JuliaReach/LazySets.jl/pull/4442))
  - `ispolyhedral` ([#4445](https://github.com/JuliaReach/LazySets.jl/pull/4445))
  - `ispolytopic` ([#4447](https://github.com/JuliaReach/LazySets.jl/pull/4447))
  - `isuniversal` ([#4450](https://github.com/JuliaReach/LazySets.jl/pull/4450))
  - `radius` ([#4453](https://github.com/JuliaReach/LazySets.jl/pull/4453))
  - `rand` ([#4454](https://github.com/JuliaReach/LazySets.jl/pull/4454))
  - `rectify` ([#4455](https://github.com/JuliaReach/LazySets.jl/pull/4455))
  - `affine_map` ([#4460](https://github.com/JuliaReach/LazySets.jl/pull/4460))
  - `in` ([#4463](https://github.com/JuliaReach/LazySets.jl/pull/4463))
  - `is_interior_point` ([#4464](https://github.com/JuliaReach/LazySets.jl/pull/4464))
  - `linear_map` ([#4465](https://github.com/JuliaReach/LazySets.jl/pull/4465))
  - `project` ([#4467](https://github.com/JuliaReach/LazySets.jl/pull/4467))
  - `sample` ([#4468](https://github.com/JuliaReach/LazySets.jl/pull/4468))
  - `difference` ([#4483](https://github.com/JuliaReach/LazySets.jl/pull/4483))
  - `distance` ([#4484](https://github.com/JuliaReach/LazySets.jl/pull/4484))
  - `intersection` ([#4486](https://github.com/JuliaReach/LazySets.jl/pull/4486))
  - `isdisjoint` ([#4488](https://github.com/JuliaReach/LazySets.jl/pull/4488))
  - `isequivalent` ([#4490](https://github.com/JuliaReach/LazySets.jl/pull/4490))
  - `isstrictsubset` ([#4491](https://github.com/JuliaReach/LazySets.jl/pull/4491))
  - `issubset` ([#4492](https://github.com/JuliaReach/LazySets.jl/pull/4492))
  - `minkowski_difference` ([#4494](https://github.com/JuliaReach/LazySets.jl/pull/4494))
  - `minkowski_sum` ([#4495](https://github.com/JuliaReach/LazySets.jl/pull/4495))
- Allow SumOfSquares v0.9 ([#4469](https://github.com/JuliaReach/LazySets.jl/pull/4469))
- Revise `EmptySet` functions, in particular for mixed numeric types ([#4497](https://github.com/JuliaReach/LazySets.jl/pull/4497))

#### Bugfixes

- Fix `scale` and `scale!` with 0 factor for `Line2D` ([#4475](https://github.com/JuliaReach/LazySets.jl/pull/4475))
- Fix `isdisjoint` witness production for two `HalfSpace`s ([#4488](https://github.com/JuliaReach/LazySets.jl/pull/4488))
- Fix `isdisjoint` argument passing for `AbstractPolyhedron`/`AbstractPolyhedron` ([#4488](https://github.com/JuliaReach/LazySets.jl/pull/4488))
- Fix witness production for `issubset` of `Interval` in `UnionSet(Array)` ([#4492](https://github.com/JuliaReach/LazySets.jl/pull/4492))
- Fix witness production for `issubset` between `Ball2`s ([#4492](https://github.com/JuliaReach/LazySets.jl/pull/4492))
- Add witness production for `issubset` of `AbstractZonotope` in `UnionSet(Array)` ([#4492](https://github.com/JuliaReach/LazySets.jl/pull/4492))
- Fix `minkowski_difference` for empty second argument ([#4494](https://github.com/JuliaReach/LazySets.jl/pull/4494))

#### Internal changes

- gitignore `CLAUDE.md` ([#4422](https://github.com/JuliaReach/LazySets.jl/pull/4422))
- Make tests executable without loading optional dependencies ([#4423](https://github.com/JuliaReach/LazySets.jl/pull/4423))
- Bring back IntervalConstraintProgramming tests ([#4425](https://github.com/JuliaReach/LazySets.jl/pull/4425))
- Revise docs for
  - `center` ([#4429](https://github.com/JuliaReach/LazySets.jl/pull/4429))
  - `concretize` ([#4430](https://github.com/JuliaReach/LazySets.jl/pull/4430))
  - `convex_hull` ([#4433](https://github.com/JuliaReach/LazySets.jl/pull/4433))
  - `eltype` ([#4435](https://github.com/JuliaReach/LazySets.jl/pull/4435))
  - `extrema` ([#4436](https://github.com/JuliaReach/LazySets.jl/pull/4436))
  - `high` ([#4437](https://github.com/JuliaReach/LazySets.jl/pull/4437))
  - `isconvex` ([#4440](https://github.com/JuliaReach/LazySets.jl/pull/4440))
  - `isoperation` ([#4443](https://github.com/JuliaReach/LazySets.jl/pull/4443))
  - `isoperationtype` ([#4444](https://github.com/JuliaReach/LazySets.jl/pull/4444))
  - `ispolyhedraltype` ([#4446](https://github.com/JuliaReach/LazySets.jl/pull/4446))
  - `ispolytopictype` ([#4449](https://github.com/JuliaReach/LazySets.jl/pull/4449))
  - `low` ([#4451](https://github.com/JuliaReach/LazySets.jl/pull/4451))
  - `norm` ([#4452](https://github.com/JuliaReach/LazySets.jl/pull/4452))
  - `reflect` ([#4456](https://github.com/JuliaReach/LazySets.jl/pull/4456))
  - `vertices` ([#4457](https://github.com/JuliaReach/LazySets.jl/pull/4457))
  - `vertices_list` ([#4458](https://github.com/JuliaReach/LazySets.jl/pull/4458))
  - `volume` ([#4459](https://github.com/JuliaReach/LazySets.jl/pull/4459))
  - `distance` ([#4461](https://github.com/JuliaReach/LazySets.jl/pull/4461))
  - `exponential_map` ([#4462](https://github.com/JuliaReach/LazySets.jl/pull/4462))
  - `scale!` ([#4476](https://github.com/JuliaReach/LazySets.jl/pull/4476))
  - `support_function` ([#4477](https://github.com/JuliaReach/LazySets.jl/pull/4477))
  - `support_vector` ([#4478](https://github.com/JuliaReach/LazySets.jl/pull/4478))
  - `translate` ([#4479](https://github.com/JuliaReach/LazySets.jl/pull/4479))
  - `translate!` ([#4480](https://github.com/JuliaReach/LazySets.jl/pull/4480))
  - `cartesian_product` ([#4481](https://github.com/JuliaReach/LazySets.jl/pull/4481))
  - `convex_hull` ([#4482](https://github.com/JuliaReach/LazySets.jl/pull/4482))
  - `isapprox` ([#4487](https://github.com/JuliaReach/LazySets.jl/pull/4487))
  - `isequal` ([#4489](https://github.com/JuliaReach/LazySets.jl/pull/4489))
  - `linear_combination` ([#4493](https://github.com/JuliaReach/LazySets.jl/pull/4493))
- Remove `HPOLYGON` leftover code ([#4472](https://github.com/JuliaReach/LazySets.jl/pull/4472))
- Fix references to `ext/LazySets/` ([#4473](https://github.com/JuliaReach/LazySets.jl/pull/4473))
- Add some accidentally removed methods to docs again ([#4485](https://github.com/JuliaReach/LazySets.jl/pull/4485))
- Add note about empty sets to docstrings ([#4496](https://github.com/JuliaReach/LazySets.jl/pull/4496))