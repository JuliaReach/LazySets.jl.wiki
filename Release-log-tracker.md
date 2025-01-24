Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- `convert` from `AbstractZonotope` to `DensePolynomialZonotope` ([#3660](https://github.com/JuliaReach/LazySets.jl/pull/3660))
- `AbstractPolynomialZonotope`: add `center(P, i)` ([#3769](https://github.com/JuliaReach/LazySets.jl/pull/3769))
- `AbstractPolynomialZonotope`: add `isempty` and `isuniversal` ([#3770](https://github.com/JuliaReach/LazySets.jl/pull/3770))
- `Star`: add `center(S, i)` ([#3771](https://github.com/JuliaReach/LazySets.jl/pull/3771))

#### Enhancements

- Allow plotting of general 1D sets ([#3657](https://github.com/JuliaReach/LazySets.jl/pull/3657))
- Check dimensionality in `VPolygon` constructor ([#3658](https://github.com/JuliaReach/LazySets.jl/pull/3658))
- Check dimensionality in `Tetrahedron` constructor ([#3659](https://github.com/JuliaReach/LazySets.jl/pull/3659))
- Generalize `DensePolynomialZonotope` constructor ([#3660](https://github.com/JuliaReach/LazySets.jl/pull/3660))
- Small improvements for `EmptySet` ([#3663](https://github.com/JuliaReach/LazySets.jl/pull/3663), [#3664](https://github.com/JuliaReach/LazySets.jl/pull/3664), [#3665](https://github.com/JuliaReach/LazySets.jl/pull/3665), [#3666](https://github.com/JuliaReach/LazySets.jl/pull/3666), [#3668](https://github.com/JuliaReach/LazySets.jl/pull/3668), [#3672](https://github.com/JuliaReach/LazySets.jl/pull/3672), [#3685](https://github.com/JuliaReach/LazySets.jl/pull/3685), [#3718](https://github.com/JuliaReach/LazySets.jl/pull/3718), [#3719](https://github.com/JuliaReach/LazySets.jl/pull/3719), [#3723](https://github.com/JuliaReach/LazySets.jl/pull/3723), [#3724](https://github.com/JuliaReach/LazySets.jl/pull/3724))
   - add (sometimes only more efficient) implementations of `surface`, `exponential_map`, `is_interior_point`, `isapprox`, unary `convex_hull`, `convert`, `copy`, `permute`, `difference`, `distance`, `linear_combination`, `minkowski_difference`, `minkowski_sum`, `cartesian_product`, `sample`, `rationalize`
   - let operations throw `ArgumentError`s instead of `ErrorException`s
   - unify binary operations, e.g., use the same assertions, and use internal functions in main module
   - use `promote_type` in `linear_map`
   - add assertions for `in`, `area`
   - revise tests
- Default implementation for `exact_sum` ([#3670](https://github.com/JuliaReach/LazySets.jl/pull/3670))
- Type-preserving `copy` for `Universe` and `ZeroSet` ([#3674](https://github.com/JuliaReach/LazySets.jl/pull/3674))
- `HPolytope`: simplify/fix `rand` in 1D/2D or for 0/1 vertex and add `convert` from `EmptySet` ([#3677](https://github.com/JuliaReach/LazySets.jl/pull/3677), [#3679](https://github.com/JuliaReach/LazySets.jl/pull/3679))
- `VPolytope`: fix `rand` for `num_vertices=0` ([#3678](https://github.com/JuliaReach/LazySets.jl/pull/3678))
- Let `tohrep` of an empty `VPolgyon` not return an `EmptySet` anymore (which makes the method type stable) ([#3688](https://github.com/JuliaReach/LazySets.jl/pull/3688))
- Use `affine_map(M, X, v)` instead of `translate(linear_map(M, X), v)` ([#3712](https://github.com/JuliaReach/LazySets.jl/pull/3712))
- Revise `triangulate` ([#3713](https://github.com/JuliaReach/LazySets.jl/pull/3713))
- Generalize `linear_combination` to arbitrary convex sets ([#3716](https://github.com/JuliaReach/LazySets.jl/pull/3716))
- Move `isdisjoint` method to `LineSegmentModule` ([#3740](https://github.com/JuliaReach/LazySets.jl/pull/3740))
- Move methods to `HalfSpaceModule` ([#3742](https://github.com/JuliaReach/LazySets.jl/pull/3742))
- `tohrep` returns an `HPolytope` if argument is bounded; `tovrep` asserts boundedness ([#3747](https://github.com/JuliaReach/LazySets.jl/pull/3747))
- `Universe`: fix `rationalize` ([#3772](https://github.com/JuliaReach/LazySets.jl/pull/3772))

#### Bug fixes

- Fixes in plotting ([#3657](https://github.com/JuliaReach/LazySets.jl/pull/3657))
- Fix `isdisjoint` for two `HalfSpace`s ([#3696](https://github.com/JuliaReach/LazySets.jl/pull/3696))
- Fix `linear_combination` ([#3716](https://github.com/JuliaReach/LazySets.jl/pull/3716))
- Remove invalid `linewidth` argument from `plot3d` ([#3786](https://github.com/JuliaReach/LazySets.jl/pull/3786))

#### Internal changes

- Revise documentation for set types ([#3663](https://github.com/JuliaReach/LazySets.jl/pull/3663), [#3681](https://github.com/JuliaReach/LazySets.jl/pull/3681), [#3683](https://github.com/JuliaReach/LazySets.jl/pull/3683), [#3684](https://github.com/JuliaReach/LazySets.jl/pull/3684), [#3690](https://github.com/JuliaReach/LazySets.jl/pull/3690), [#3693](https://github.com/JuliaReach/LazySets.jl/pull/3693), [#3694](https://github.com/JuliaReach/LazySets.jl/pull/3694), [#3695](https://github.com/JuliaReach/LazySets.jl/pull/3695), [#3696](https://github.com/JuliaReach/LazySets.jl/pull/3696), [#3697](https://github.com/JuliaReach/LazySets.jl/pull/3697), [#3698](https://github.com/JuliaReach/LazySets.jl/pull/3698), [#3699](https://github.com/JuliaReach/LazySets.jl/pull/3699), [#3700](https://github.com/JuliaReach/LazySets.jl/pull/3700), [#3701](https://github.com/JuliaReach/LazySets.jl/pull/3701), [#3702](https://github.com/JuliaReach/LazySets.jl/pull/3702), [#3703](https://github.com/JuliaReach/LazySets.jl/pull/3703), [#3704](https://github.com/JuliaReach/LazySets.jl/pull/3704), [#3706](https://github.com/JuliaReach/LazySets.jl/pull/3706), [#3707](https://github.com/JuliaReach/LazySets.jl/pull/3707), [#3708](https://github.com/JuliaReach/LazySets.jl/pull/3708), [#3717](https://github.com/JuliaReach/LazySets.jl/pull/3717), [#3721](https://github.com/JuliaReach/LazySets.jl/pull/3721), [#3734](https://github.com/JuliaReach/LazySets.jl/pull/3734), [#3745](https://github.com/JuliaReach/LazySets.jl/pull/3745)) and set interfaces ([#3711](https://github.com/JuliaReach/LazySets.jl/pull/3711), [#3732](https://github.com/JuliaReach/LazySets.jl/pull/3732), [#3733](https://github.com/JuliaReach/LazySets.jl/pull/3733), [#3736](https://github.com/JuliaReach/LazySets.jl/pull/3736), [#3737](https://github.com/JuliaReach/LazySets.jl/pull/3737), [#3738](https://github.com/JuliaReach/LazySets.jl/pull/3738), [#3739](https://github.com/JuliaReach/LazySets.jl/pull/3739), [#3746](https://github.com/JuliaReach/LazySets.jl/pull/3746), [#3747](https://github.com/JuliaReach/LazySets.jl/pull/3747), [#3748](https://github.com/JuliaReach/LazySets.jl/pull/3748), [#3749](https://github.com/JuliaReach/LazySets.jl/pull/3749), [#3750](https://github.com/JuliaReach/LazySets.jl/pull/3750), [#3751](https://github.com/JuliaReach/LazySets.jl/pull/3751), [#3752](https://github.com/JuliaReach/LazySets.jl/pull/3752), [#3753](https://github.com/JuliaReach/LazySets.jl/pull/3753), [#3754](https://github.com/JuliaReach/LazySets.jl/pull/3754), [#3755](https://github.com/JuliaReach/LazySets.jl/pull/3755), [#3756](https://github.com/JuliaReach/LazySets.jl/pull/3756), [#3760](https://github.com/JuliaReach/LazySets.jl/pull/3760), [#3762](https://github.com/JuliaReach/LazySets.jl/pull/3762), [#3773](https://github.com/JuliaReach/LazySets.jl/pull/3773))
- Improve documentation of `exact_sum` and `linear_combination` ([#3669](https://github.com/JuliaReach/LazySets.jl/pull/3669))
- Clarify corner case in documentation of `minkowski_difference` ([#3671](https://github.com/JuliaReach/LazySets.jl/pull/3671))
- Remove type parameter from signatures ([#3675](https://github.com/JuliaReach/LazySets.jl/pull/3675), [#3680](https://github.com/JuliaReach/LazySets.jl/pull/3680), [#3682](https://github.com/JuliaReach/LazySets.jl/pull/3682), [#3684](https://github.com/JuliaReach/LazySets.jl/pull/3684), [#3690](https://github.com/JuliaReach/LazySets.jl/pull/3690), [#3693](https://github.com/JuliaReach/LazySets.jl/pull/3693), [#3695](https://github.com/JuliaReach/LazySets.jl/pull/3695), [#3696](https://github.com/JuliaReach/LazySets.jl/pull/3696), [#3698](https://github.com/JuliaReach/LazySets.jl/pull/3698), [#3700](https://github.com/JuliaReach/LazySets.jl/pull/3700), [#3701](https://github.com/JuliaReach/LazySets.jl/pull/3701), [#3703](https://github.com/JuliaReach/LazySets.jl/pull/3703), [#3705](https://github.com/JuliaReach/LazySets.jl/pull/3705), [#3707](https://github.com/JuliaReach/LazySets.jl/pull/3707), [#3728](https://github.com/JuliaReach/LazySets.jl/pull/3728))
- Clarify documentation of `chebyshev_center_radius` ([#3686](https://github.com/JuliaReach/LazySets.jl/pull/3686))
- Remove redundant `LazySets.` prefix ([#3710](https://github.com/JuliaReach/LazySets.jl/pull/3710))
- Revise interface tests ([#3727](https://github.com/JuliaReach/LazySets.jl/pull/3727))
- Remove redundanct `isconvextype` methods ([#3734](https://github.com/JuliaReach/LazySets.jl/pull/3734))
- Remove redundant requirements from `AbstractPolyhedron` interface ([#3747](https://github.com/JuliaReach/LazySets.jl/pull/3747))
- Update test dependencies (`Polyhedra`, `CDDLib`, `Makie`) ([#3780](https://github.com/JuliaReach/LazySets.jl/pull/3780), [#3789](https://github.com/JuliaReach/LazySets.jl/pull/3789))
- Use `DocumenterCitations` in documentation ([#3654](https://github.com/JuliaReach/LazySets.jl/pull/3654))