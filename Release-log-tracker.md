Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Alessandro Carraro ([alecarraro](https://github.com/alecarraro))
- Prajwal ([crisiumnih](https://github.com/crisiumnih))

#### Breaking changes

- Add `@validate` macro to validate inputs; this is mildly breaking in cases where invalid inputs were previously accepted ([#3939](https://github.com/JuliaReach/LazySets.jl/pull/3939), [#3943](https://github.com/JuliaReach/LazySets.jl/pull/3943), [#3947](https://github.com/JuliaReach/LazySets.jl/pull/3947), [#3992](https://github.com/JuliaReach/LazySets.jl/pull/3992), [#3994](https://github.com/JuliaReach/LazySets.jl/pull/3994))
- Extend `ExponentialMap` to support `MatrixZonotopeExp`s and rename `spmexp` field to `expmat` (use the `matrix` getter to be unaffected by this change) ([#3970](https://github.com/JuliaReach/LazySets.jl/pull/3970))
- Extend `LinearMap` to support `AbstractMatrixZonotope`s ([#3969](https://github.com/JuliaReach/LazySets.jl/pull/3969))
- Rename `stack` fields to `directions` for some template directions ([#3921](https://github.com/JuliaReach/LazySets.jl/pull/3921))

#### Features

- Add `ZonotopeMD` including `cartesian_product` ([#3837](https://github.com/JuliaReach/LazySets.jl/pull/3837), [#3848](https://github.com/JuliaReach/LazySets.jl/pull/3848), [#3851](https://github.com/JuliaReach/LazySets.jl/pull/3851))
- Add new zonotope order reduction method ([#3827](https://github.com/JuliaReach/LazySets.jl/pull/3827), [#3849](https://github.com/JuliaReach/LazySets.jl/pull/3849))
- Add sampler for sparse polynomial zonotopes ([#3847](https://github.com/JuliaReach/LazySets.jl/pull/3847), [#3854](https://github.com/JuliaReach/LazySets.jl/pull/3854))
- Add `area` for 3D sets (interpreted as the [surface area](https://en.wikipedia.org/wiki/Surface_area)) ([#3852](https://github.com/JuliaReach/LazySets.jl/pull/3852), [#3898](https://github.com/JuliaReach/LazySets.jl/pull/3898))
- Add `scale` for `SparsePolynomialZonotope` ([#3908](https://github.com/JuliaReach/LazySets.jl/pull/3908), [#3911](https://github.com/JuliaReach/LazySets.jl/pull/3911))
- Add `distance` to point for `Universe` ([#3881](https://github.com/JuliaReach/LazySets.jl/pull/3881))
- Add `merge_id` and generalize `exact_sum` for `SparsePolynomialZonotope` ([#3905](https://github.com/JuliaReach/LazySets.jl/pull/3905))
- Generalize `SparsePolynomialZonotope` methods to `AbstractSparsePolynomialZonotope` ([#3859](https://github.com/JuliaReach/LazySets.jl/pull/3859))
- Add `linear_combination` for `AbstractSparsePolynomialZonotope` ([#3929](https://github.com/JuliaReach/LazySets.jl/pull/3929))
- Add `overapproximate` of the l1 norm for `AbstractZonotope` ([#3925](https://github.com/JuliaReach/LazySets.jl/pull/3925), [#3938](https://github.com/JuliaReach/LazySets.jl/pull/3938))
- Refactor and extend `MatrixSets` module ([#3933](https://github.com/JuliaReach/LazySets.jl/pull/3933), [#3940](https://github.com/JuliaReach/LazySets.jl/pull/3940), [#3967](https://github.com/JuliaReach/LazySets.jl/pull/3967), [#3966](https://github.com/JuliaReach/LazySets.jl/pull/3966), [#3985](https://github.com/JuliaReach/LazySets.jl/pull/3985))
- Add `rationalize` for `Interval` ([#3890](https://github.com/JuliaReach/LazySets.jl/pull/3890))
- Add `overapproximate` of `ConvexHull(::AbstractSparsePolynomialZonotope,::AbstractSparsePolynomialZonotope)` with `SparsePolynomialZonotope` ([#3777](https://github.com/JuliaReach/LazySets.jl/pull/3777))
- Add `an_element` for `Polygon` ([#3882](https://github.com/JuliaReach/LazySets.jl/pull/3882))
- Add `translate!` for `AbstractSparsePolynomialZonotope`s ([#3935](https://github.com/JuliaReach/LazySets.jl/pull/3935))
- Add `norm` and `overapproximate_norm` for `MatrixZonotope` ([#3941](https://github.com/JuliaReach/LazySets.jl/pull/3941), [#3948](https://github.com/JuliaReach/LazySets.jl/pull/3948))
- Add `linear_map` for `AbstractMatrixZonotope` and  `SparsePolynomialZonotope` ([#3969](https://github.com/JuliaReach/LazySets.jl/pull/3969))
- Add `overapproximate` for `LinearMap` between `AbstractMatrixZonotope` and `SparsePolynomialZonotope` ([#3975](https://github.com/JuliaReach/LazySets.jl/pull/3975))
- Add `linear_map_inverse` for `EmptySet` ([#3887](https://github.com/JuliaReach/LazySets.jl/pull/3887))
- Add `isuniversal` for `AbstractAffineMap` ([#3744](https://github.com/JuliaReach/LazySets.jl/pull/3744))
- Add `witness` option to `isempty` for `EmptySet` ([#3884](https://github.com/JuliaReach/LazySets.jl/pull/3884))
- Add `linear_combination` and `convex_hull` for `AbstractPolynomialZonotope` ([#3778](https://github.com/JuliaReach/LazySets.jl/pull/3778))
- Add `overapproximate` for `ExponentialMap` of `AbstractMatrixZonotope` with `SparsePolynomialZonotope` and `AbstractZonotope` ([#3979](https://github.com/JuliaReach/LazySets.jl/pull/3979), [#3982](https://github.com/JuliaReach/LazySets.jl/pull/3982))
- Add `overapproximate` for `ExponentialMap` of `AbstractMatrix` with `SparsePolynomialZonotope` ([#3984](https://github.com/JuliaReach/LazySets.jl/pull/3984))

#### Enhancements

- Add and improve some assertions ([#3865](https://github.com/JuliaReach/LazySets.jl/pull/3865))
- Improve error message for `Ball*`s ([#3868](https://github.com/JuliaReach/LazySets.jl/pull/3868))
- Simplify `affine_map_inverse` ([#3873](https://github.com/JuliaReach/LazySets.jl/pull/3873))
- Faster `support_vector` for `Universe` ([#3902](https://github.com/JuliaReach/LazySets.jl/pull/3902))
- Better `intersection` with `Interval` and other set ([#3913](https://github.com/JuliaReach/LazySets.jl/pull/3913))
- Use `RejectionSampler` for `AbstractHyperrectangle`s ([#3916](https://github.com/JuliaReach/LazySets.jl/pull/3916))
- Add assertion about `SparsePolynomialZonotope.idx` length ([#3931](https://github.com/JuliaReach/LazySets.jl/pull/3931))
- Faster 1-`norm` for `AbstractZonotope` ([#3924](https://github.com/JuliaReach/LazySets.jl/pull/3924))
- Generalize `overapproximate` to `AbstractSparsePolynomialZonotope` ([#3934](https://github.com/JuliaReach/LazySets.jl/pull/3934))
- Allow to construct H-rep from mixed numeric types ([#3776](https://github.com/JuliaReach/LazySets.jl/pull/3776), [#3944](https://github.com/JuliaReach/LazySets.jl/pull/3944))
- Let 1D `linear_map` of zonotopic set remove redundant generator ([#3764](https://github.com/JuliaReach/LazySets.jl/pull/3764))
- Split `translate` for `AbstractSparsePolynomialZonotope`s ([#3935](https://github.com/JuliaReach/LazySets.jl/pull/3935))
- Throw error in `an_element` of negative `Bloating` ([#3957](https://github.com/JuliaReach/LazySets.jl/pull/3957))
- Faster `overapproximate` of `SparsePolynomialZonotope` with `UnionSetArray{<:Zonotope}` ([#3855](https://github.com/JuliaReach/LazySets.jl/pull/3855))
- Support `witness` option of `isuniversal` for `Polygon` ([#3978](https://github.com/JuliaReach/LazySets.jl/pull/3978))

#### Bug fixes

- Fix missing import for `radius` of `Interval` ([#3862](https://github.com/JuliaReach/LazySets.jl/pull/3862))
- Fix `area` for `Universe` ([#3898](https://github.com/JuliaReach/LazySets.jl/pull/3898))
- Fix `rectify` for `Universe` ([#3901](https://github.com/JuliaReach/LazySets.jl/pull/3901))
- Fix `SparsePolynomialZonotope.idx` in `convert` ([#3931](https://github.com/JuliaReach/LazySets.jl/pull/3931))
- Fix `ispolyhedral` for `UnionSet` ([#3878](https://github.com/JuliaReach/LazySets.jl/pull/3878))
- Fix error message in `convert` to `HPolygon*` ([#3776](https://github.com/JuliaReach/LazySets.jl/pull/3776))
- Fix `overapproximate` of `AbstractSparsePolynomialZonotope` with `UnionSetArray{Zonotope}` if there are no dependent generators ([#3971](https://github.com/JuliaReach/LazySets.jl/pull/3971))
- Fix IDs in `minkowski_sum` and `cartesian_product` between `SparsePolynomialZonotope` and `AbstractZonotope` ([#3977](https://github.com/JuliaReach/LazySets.jl/pull/3977))
- Fix IDs in `linear_map` for `SparsePolynomialZonotope` ([#3980](https://github.com/JuliaReach/LazySets.jl/pull/3980))
- Fix IDs in `remove_redundant_generators` for `SparsePolynomialZonotope` ([#3979](https://github.com/JuliaReach/LazySets.jl/pull/3979))
- Fix `remove_redundant_generators` for `SparsePolynomialZonotope` not removing all redundancies ([#3986](https://github.com/JuliaReach/LazySets.jl/pull/3986))

#### Internal changes

- Move `isfeasible` to `Utils` folder ([#3759](https://github.com/JuliaReach/LazySets.jl/pull/3759))
- Add missing binary `convex_hull` entries in docs ([#3850](https://github.com/JuliaReach/LazySets.jl/pull/3850))
- Revise tests for `Interval` ([#3860](https://github.com/JuliaReach/LazySets.jl/pull/3860), [#3870](https://github.com/JuliaReach/LazySets.jl/pull/3870), [#3891](https://github.com/JuliaReach/LazySets.jl/pull/3891), [#3912](https://github.com/JuliaReach/LazySets.jl/pull/3912), [#3915](https://github.com/JuliaReach/LazySets.jl/pull/3915), [#3956](https://github.com/JuliaReach/LazySets.jl/pull/3956))
- Revise tests for `EmptySet` and `Universe` ([#3861](https://github.com/JuliaReach/LazySets.jl/pull/3861), [#3870](https://github.com/JuliaReach/LazySets.jl/pull/3870), [#3880](https://github.com/JuliaReach/LazySets.jl/pull/3880), [#3914](https://github.com/JuliaReach/LazySets.jl/pull/3914), [#3956](https://github.com/JuliaReach/LazySets.jl/pull/3956))
- Turn some one-liners into long functions ([#3863](https://github.com/JuliaReach/LazySets.jl/pull/3863))
- Add some tests for `Line2D`, `Star`, `ZeroSet`, and `Ball*`s ([#3864](https://github.com/JuliaReach/LazySets.jl/pull/3864))
- Rename variable to avoid warning ([#3866](https://github.com/JuliaReach/LazySets.jl/pull/3866))
- Fix documentation of `AbstractHPolygon` ([#3867](https://github.com/JuliaReach/LazySets.jl/pull/3867))
- Use `eachcol` ([#3871](https://github.com/JuliaReach/LazySets.jl/pull/3871))
- Use witness helper functions ([#3872](https://github.com/JuliaReach/LazySets.jl/pull/3872))
- Use capital letters for `Interval`s ([#3874](https://github.com/JuliaReach/LazySets.jl/pull/3874))
- Bump compat for Makie to v0.24 in tests ([#3886](https://github.com/JuliaReach/LazySets.jl/pull/3886))
- Add missing documentation ([#3768](https://github.com/JuliaReach/LazySets.jl/pull/3768))
- Make set tests standalone executable ([#3903](https://github.com/JuliaReach/LazySets.jl/pull/3903), [#3983](https://github.com/JuliaReach/LazySets.jl/pull/3983), [#3987](https://github.com/JuliaReach/LazySets.jl/pull/3987), [#3990](https://github.com/JuliaReach/LazySets.jl/pull/3990))
- Remove `Makie` test dependency ([#3894](https://github.com/JuliaReach/LazySets.jl/pull/3894))
- Fix documentation of `CombinedSampler` ([#3918](https://github.com/JuliaReach/LazySets.jl/pull/3918))
- Add note to documentation of `==` and `≈` ([#3919](https://github.com/JuliaReach/LazySets.jl/pull/3919))
- Remove direct dependency of `IntervalModule` on `UnionSet` ([#3920](https://github.com/JuliaReach/LazySets.jl/pull/3920))
- Fix test ([#3927](https://github.com/JuliaReach/LazySets.jl/pull/3927))
- Inline one-line helper functions ([#3758](https://github.com/JuliaReach/LazySets.jl/pull/3758))
- Remove unused internal `PolynomialZonotope` alias ([#3922](https://github.com/JuliaReach/LazySets.jl/pull/3922))
- Unify order of `N` in tests ([#3937](https://github.com/JuliaReach/LazySets.jl/pull/3937))
- Test `rand` with `Float32` ([#3936](https://github.com/JuliaReach/LazySets.jl/pull/3936))
- Add macro to only run `Float64` tests ([#3949](https://github.com/JuliaReach/LazySets.jl/pull/3949))
- Revise docs of `is_interior_point` ([#3951](https://github.com/JuliaReach/LazySets.jl/pull/3951))
- Revise tests for `SimpleSparsePolynomialZonotope` ([#3952](https://github.com/JuliaReach/LazySets.jl/pull/3952))
- Remove documentation for aliases ([#3926](https://github.com/JuliaReach/LazySets.jl/pull/3926))
- Deactivate Windows CI run ([#3993](https://github.com/JuliaReach/LazySets.jl/pull/3993))
- Fix creation of tagged docs versions ([#3995](https://github.com/JuliaReach/LazySets.jl/pull/3995))