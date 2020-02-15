Here we collect the new features, bug fixes, etc. for the next release.

# RELEASE LOG FOR v1.28.0

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Marten Lienen ([@cqql](https://github.com/cqql))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- Add a dimension to `EmptySet` ([#1896](https://github.com/JuliaReach/LazySets.jl/pull/1896))

#### Features

- Array function to extend a matrix by its orthogonal complement ([#1938](https://github.com/JuliaReach/LazySets.jl/pull/1938))
- New algorithm `"lift"` for the concrete linear map of a polytopic set in half-space representation, and non-invertible (rectangular) matrix `M` with `size(M, 1) > size(M, 2)` ([#1939](https://github.com/JuliaReach/LazySets.jl/pull/1939))
- `basetype` function ([#1947](https://github.com/JuliaReach/LazySets.jl/pull/1947))
- Concrete decomposition using `linear_map` ([#1956](https://github.com/JuliaReach/LazySets.jl/pull/1956))

#### Enhancements

- Extend concrete projection to arbitrary `HalfSpace`s ([#1957](https://github.com/JuliaReach/LazySets.jl/pull/1957))
- Extend projection to polyhedral sets ([#1957](https://github.com/JuliaReach/LazySets.jl/pull/1957))
- Pass constructor argument, `remove_redundant_generators`, in the concrete minkowski sum of
  zonotopes ([#1962](https://github.com/JuliaReach/LazySets.jl/pull/1962)).

#### Bug-fixes

- 

#### Internal changes

- Refactor boundness check for `HPolygon`, making `isbounded(::HPolygon, false)` more efficient ([#1931](https://github.com/JuliaReach/LazySets.jl/pull/1931))
