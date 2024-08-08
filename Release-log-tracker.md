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

- Update `AbstractPolynomialZonotope` interface; add `AbstractSparsePolynomialZonotope` interface ([#3570](https://github.com/JuliaReach/LazySets.jl/pull/3570), [#3574](https://github.com/JuliaReach/LazySets.jl/pull/3574))
- Outsource `Line` to its own module ([#3566](https://github.com/JuliaReach/LazySets.jl/pull/3566))
- Outsource `DensePolynomialZonotope` to its own module ([#3571](https://github.com/JuliaReach/LazySets.jl/pull/3571))
- Outsource `SimpleSparsePolynomialZonotope` to its own module ([#3573](https://github.com/JuliaReach/LazySets.jl/pull/3573), [#3578](https://github.com/JuliaReach/LazySets.jl/pull/3578))
- Outsource `SparsePolynomialZonotope` to its own module ([#3575](https://github.com/JuliaReach/LazySets.jl/pull/3575))
- Outsource `Line2D` to its own module ([#3577](https://github.com/JuliaReach/LazySets.jl/pull/3577))
- Outsource `HParallelotope` to its own module ([#3579](https://github.com/JuliaReach/LazySets.jl/pull/3579))
- Outsource `Tetrahedron` to its own module ([#3580](https://github.com/JuliaReach/LazySets.jl/pull/3580))
- Outsource `Polygon` to its own module ([#3581](https://github.com/JuliaReach/LazySets.jl/pull/3581))
- Outsource `VPolytope` to its own module ([#3582](https://github.com/JuliaReach/LazySets.jl/pull/3582))
- Outsource `HPolytope` to its own module ([#3583](https://github.com/JuliaReach/LazySets.jl/pull/3583))
- Outsource `VPolygon` to its own module ([#3584](https://github.com/JuliaReach/LazySets.jl/pull/3584))
- Outsource `Star` to its own module ([#3585](https://github.com/JuliaReach/LazySets.jl/pull/3585))
- Outsource `Hyperrectangle` to its own module ([#3587](https://github.com/JuliaReach/LazySets.jl/pull/3587))
- Outsource `HPolyhedron` to its own module ([#3589](https://github.com/JuliaReach/LazySets.jl/pull/3589))
- Outsource `Hyperplane` to its own module ([#3590](https://github.com/JuliaReach/LazySets.jl/pull/3590))
- Outsource `HalfSpace` to its own module ([#3591](https://github.com/JuliaReach/LazySets.jl/pull/3591))
- Outsource `HPolygon` to its own module ([#3593](https://github.com/JuliaReach/LazySets.jl/pull/3593))
- Outsource `Zonotope` to its own module ([#3594](https://github.com/JuliaReach/LazySets.jl/pull/3594), [#3606](https://github.com/JuliaReach/LazySets.jl/pull/3606))
- Clean-up after outsourcing:
   - Replace `StaticArrays` by `StaticArraysCore` in `BallInfModule` ([#3588](https://github.com/JuliaReach/LazySets.jl/pull/3588))
   - Some fixes for outsourced set types ([#3595](https://github.com/JuliaReach/LazySets.jl/pull/3595))
   - Resolve submodule dependencies via Requires ([#3597](https://github.com/JuliaReach/LazySets.jl/pull/3597), [#3602](https://github.com/JuliaReach/LazySets.jl/pull/3602))
   - Remove duplicate exports ([#3598](https://github.com/JuliaReach/LazySets.jl/pull/3598))
   - Outsource `convert` methods to set modules ([#3601](https://github.com/JuliaReach/LazySets.jl/pull/3601))
   - Split Require functions for set modules ([#3603](https://github.com/JuliaReach/LazySets.jl/pull/3603))
   - Outsource binary operations to set modules ([#3604](https://github.com/JuliaReach/LazySets.jl/pull/3604))
   - Do not export internal functions from set modules ([#3605](https://github.com/JuliaReach/LazySets.jl/pull/3605))
   - Rename `load_*` functions in set modules ([#3607](https://github.com/JuliaReach/LazySets.jl/pull/3607))
   - Make `StarModule` independent of `HPolytopeModule` ([#3615](https://github.com/JuliaReach/LazySets.jl/pull/3615))
   - Remove redundant `_vertices_list` methods ([#3616](https://github.com/JuliaReach/LazySets.jl/pull/3616))
   - Clean up dependencies and reorder includes ([#3619](https://github.com/JuliaReach/LazySets.jl/pull/3619))
   - Add namespaces for linter warnings ([#3622](https://github.com/JuliaReach/LazySets.jl/pull/3622))
   - Share `convert` code between `HPoly` ([#3624](https://github.com/JuliaReach/LazySets.jl/pull/3624))
   - Share common `SymEngine` code ([#3626](https://github.com/JuliaReach/LazySets.jl/pull/3626))
- Support `VPolygon` constructor from `SMatrix` ([#3632](https://github.com/JuliaReach/LazySets.jl/pull/3632))

#### Bug fixes

- Do not export internal function ([#3572](https://github.com/JuliaReach/LazySets.jl/pull/3572))
- Make `rand` of `Tetrahedron` consistent ([#3608](https://github.com/JuliaReach/LazySets.jl/pull/3608))
- Fix `convert` of `HPolyhedron` from `Polyhedra.HRep` ([#3611](https://github.com/JuliaReach/LazySets.jl/pull/3611))
- Rename and fix a pirating but unused `free_symbols` method (to `_free_symbols`) ([#3610](https://github.com/JuliaReach/LazySets.jl/pull/3610))

#### Internal changes

- Add test for non-square `linear_map` of `Interval` ([#3568](https://github.com/JuliaReach/LazySets.jl/pull/3568))
- Fix docs error ([#3569](https://github.com/JuliaReach/LazySets.jl/pull/3569))
- Add tests for SSPZ ([#3576](https://github.com/JuliaReach/LazySets.jl/pull/3576))
- Add prefix `IA.` to `interval` in tests consistently ([#3586](https://github.com/JuliaReach/LazySets.jl/pull/3586))
- Fix namespace warnings in linter ([#3596](https://github.com/JuliaReach/LazySets.jl/pull/3596))
- Add tests for `SymEngine` code ([#3610](https://github.com/JuliaReach/LazySets.jl/pull/3610))