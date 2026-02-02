Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Alessandro Carraro ([@alecarraro](https://github.com/alecarraro))

#### Breaking changes (all minor)

- `ispolyhedral(type)` for `ConvexHullArray` now may return `true` (may be breaking if code relied on `false`; however, since `constraints_list` was also added, most usages should still work as before) ([#4109](https://github.com/JuliaReach/LazySets.jl/pull/4109))
- `overapproximate` with `Ball2` now throws an error if the input set is empty ([#4141](https://github.com/JuliaReach/LazySets.jl/pull/4141))
- Make StaticArraysCore a soft dependency ([#4160](https://github.com/JuliaReach/LazySets.jl/pull/4160))

#### Features

- Add `isbounded` for `AbstractPolynomialZonotope` ([#4091](https://github.com/JuliaReach/LazySets.jl/pull/4091))
- Add `high`/`low` for `AbstractZonotope` ([#4093](https://github.com/JuliaReach/LazySets.jl/pull/4093))
- Add `convert` from `AbstractPolynomialZonotope` to `Zonotope` ([#4100](https://github.com/JuliaReach/LazySets.jl/pull/4100))
- Add `convert` from `AbstractZonotope` to `ZonotopeMD` ([#4108](https://github.com/JuliaReach/LazySets.jl/pull/4108))
- Add `ispolyhedral(type)` for `ConvexHullArray` ([#4109](https://github.com/JuliaReach/LazySets.jl/pull/4109))
- Add `ispolytopictype` API function ([#4117](https://github.com/JuliaReach/LazySets.jl/pull/4117))
- Add `rand` for `ZonotopeMD` ([#4120](https://github.com/JuliaReach/LazySets.jl/pull/4120))
- Add `scale!` for `Line2D`, `Polygon`, and `VPolygon` ([#4121](https://github.com/JuliaReach/LazySets.jl/pull/4121), [#4132](https://github.com/JuliaReach/LazySets.jl/pull/4132))
- Add `isconvex` API function ([#4124](https://github.com/JuliaReach/LazySets.jl/pull/4124))
- Add `isflat` method in a fixed dimension ([#4135](https://github.com/JuliaReach/LazySets.jl/pull/4135))
- Add `constraints_list` to `ConvexHull(Array)` ([#4178](https://github.com/JuliaReach/LazySets.jl/pull/4178))
- Add `difference` between polyhedra ([#4179](https://github.com/JuliaReach/LazySets.jl/pull/4179))

#### Enhancements

- `remove_redundant_generators` of `MatrixZonotope` now discards small generators ([#4095](https://github.com/JuliaReach/LazySets.jl/pull/4095))
- Better `tohrep`/`tovrep` for 1D and 2D `*Polytope`s ([#4099](https://github.com/JuliaReach/LazySets.jl/pull/4099))
- Empty `difference` of `AbstractHyperrectangle`s is now an `EmptySet` ([#4114](https://github.com/JuliaReach/LazySets.jl/pull/4114))
- Let `⊂` also produce a witness in dual case ([#4115](https://github.com/JuliaReach/LazySets.jl/pull/4115))
- Assert that radius is finite for `Hyperrectangle` and balls ([#4118](https://github.com/JuliaReach/LazySets.jl/pull/4118))
- Use new `ispolytopictype` function internally ([#4119](https://github.com/JuliaReach/LazySets.jl/pull/4119))
- Better `scale`/`scale!` methods for many set types ([#4121](https://github.com/JuliaReach/LazySets.jl/pull/4121))
- Support Symbolics v7 ([#4122](https://github.com/JuliaReach/LazySets.jl/pull/4122), [#4136](https://github.com/JuliaReach/LazySets.jl/pull/4136))
- Fix minor optimization bug in `isdisjoint` for `CartesianProductArray` and polyhedron ([#4125](https://github.com/JuliaReach/LazySets.jl/pull/4125))
- Use new `isconvex` function internally ([#4127](https://github.com/JuliaReach/LazySets.jl/pull/4127))
- Let `rand` of `Star` create `HPolyhedron` predicates ([#4128](https://github.com/JuliaReach/LazySets.jl/pull/4128), [#4129](https://github.com/JuliaReach/LazySets.jl/pull/4129))
- Remove redundant condition in `vertices_list` of `AbstractPolyhedron` ([#4130](https://github.com/JuliaReach/LazySets.jl/pull/4130))
- Faster `genmat` for `AbstractHyperrectangle`, and `Hyperrectangle` with static vectors ([#4135](https://github.com/JuliaReach/LazySets.jl/pull/4135))
- Generalize `convert` methods to `Zonotope` ([#4137](https://github.com/JuliaReach/LazySets.jl/pull/4137))
- Add `constrained_dimensions` method for `AbstractPolytope` ([#4138](https://github.com/JuliaReach/LazySets.jl/pull/4138))
- Improve type stability for `VPolygon` (`tohrep`) and `VPolytope` (`constraints_list`, `tohrep`) ([#4139](https://github.com/JuliaReach/LazySets.jl/pull/4139))
- Better `copy` for `Zonotope` ([#4140](https://github.com/JuliaReach/LazySets.jl/pull/4140))
- Make `overapproximate` with `Ball2` type stable ([#4142](https://github.com/JuliaReach/LazySets.jl/pull/4142))
- Make `ballinf_approximation` type stable by throwing an error ([#4141](https://github.com/JuliaReach/LazySets.jl/pull/4141))
- Better `support_vector` for `AbstractZonotope` ([#4146](https://github.com/JuliaReach/LazySets.jl/pull/4146))
- Better `affine_map_inverse` for `AbstractZonotope` ([#4148](https://github.com/JuliaReach/LazySets.jl/pull/4148))
- Better `affine_map` for `Zonotope` ([#4149](https://github.com/JuliaReach/LazySets.jl/pull/4149))
- Better `convert` from `CartesianProduct` of zonotopes to `Zonotope` ([#4150](https://github.com/JuliaReach/LazySets.jl/pull/4150))
- Better `translate` of `Zonotope` ([#4151](https://github.com/JuliaReach/LazySets.jl/pull/4151))
- Remove redundant line ([#4158](https://github.com/JuliaReach/LazySets.jl/pull/4158))
- More robust `an_element` and `isuniversal` witness for `HalfSpace` ([#4162](https://github.com/JuliaReach/LazySets.jl/pull/4162))
- Better `rationalize` for `Zonotope` ([#4164](https://github.com/JuliaReach/LazySets.jl/pull/4164))
- `norm`: unify code and better infinity norm for `AbstractZonotope` ([#4165](https://github.com/JuliaReach/LazySets.jl/pull/4165))
- Better `intersection` of polyhedra (`_intersection_poly`) in 1D and 2D ([#4166](https://github.com/JuliaReach/LazySets.jl/pull/4166))
- Better `project` for `AbstractZonotope` ([#4167](https://github.com/JuliaReach/LazySets.jl/pull/4167))
- Better default `radius` in infinity norm ([#4168](https://github.com/JuliaReach/LazySets.jl/pull/4168))
- Better 2-norm `radius` for `AbstractCentrallySymmetricPolytope` ([#4169](https://github.com/JuliaReach/LazySets.jl/pull/4169))
- Better `sample` for `AbstractZonotope` ([#4170](https://github.com/JuliaReach/LazySets.jl/pull/4170))
- Faster witness production for `isempty` of `Universe` ([#4171](https://github.com/JuliaReach/LazySets.jl/pull/4171))

#### Bug fixes

- Better error message for `DensePolynomialZonotope` plot ([#4092](https://github.com/JuliaReach/LazySets.jl/pull/4092))
- Fix `overapproximate` of `MatrixZonotopeExp` with `MatrixZonotope` ([#4095](https://github.com/JuliaReach/LazySets.jl/pull/4095), [#4097](https://github.com/JuliaReach/LazySets.jl/pull/4097))
- Fix `convert` from `IntervalMatrix` to `MatrixZonotope` ([#4096](https://github.com/JuliaReach/LazySets.jl/pull/4096))
- Fix assertion for `constraints_list` of `Complement` ([#4126](https://github.com/JuliaReach/LazySets.jl/pull/4126))
- Fix `_volume_1D` (scalar instead of vector) ([#4145](https://github.com/JuliaReach/LazySets.jl/pull/4145))
- Let `HPolygon(Opt)` constructor always prune when `prune==true` ([#4172](https://github.com/JuliaReach/LazySets.jl/pull/4172))

#### Internal changes

- Fix doctests in v1.12 ([#4101](https://github.com/JuliaReach/LazySets.jl/pull/4101))
- Remove redundant `LazySets.Approximations` ([#4102](https://github.com/JuliaReach/LazySets.jl/pull/4102))
- Improve witness plot in documentation ([#4103](https://github.com/JuliaReach/LazySets.jl/pull/4103))
- Add missing test for `Zonotope` ([#4111](https://github.com/JuliaReach/LazySets.jl/pull/4111))
- Improve error messages ([#4112](https://github.com/JuliaReach/LazySets.jl/pull/4112))
- Revise tests for `Hyperrectangle` ([#4113](https://github.com/JuliaReach/LazySets.jl/pull/4113))
- Do not open plots when building docs ([#4116](https://github.com/JuliaReach/LazySets.jl/pull/4116))
- Revise some tests ([#4133](https://github.com/JuliaReach/LazySets.jl/pull/4133))
- Revise tests for `Singleton` ([#4134](https://github.com/JuliaReach/LazySets.jl/pull/4134))
- Remove unexported `_genmat_2D` methods ([#4135](https://github.com/JuliaReach/LazySets.jl/pull/4135))
- Rename variable ([#4144](https://github.com/JuliaReach/LazySets.jl/pull/4144))
- Fix docstring for `minkowski_difference` of `AbstractZonotope`s ([#4147](https://github.com/JuliaReach/LazySets.jl/pull/4147))
- Revise test ([#4157](https://github.com/JuliaReach/LazySets.jl/pull/4157))
- Remove GR from test and docs ([#4159](https://github.com/JuliaReach/LazySets.jl/pull/4159))
- Combine identical metaprogramming loops ([#4161](https://github.com/JuliaReach/LazySets.jl/pull/4161))
- Remove unused imports from submodules ([#4163](https://github.com/JuliaReach/LazySets.jl/pull/4163))
- Use ExplicitImports in tests and fix import issues ([#4155](https://github.com/JuliaReach/LazySets.jl/pull/4155))
- Use IntervalArithmetic's `inf`/`sup` ([#4176](https://github.com/JuliaReach/LazySets.jl/pull/4176), [#4177](https://github.com/JuliaReach/LazySets.jl/pull/4177))