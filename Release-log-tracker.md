Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Luca Ferranti ([@lucaferranti](https://github.com/lucaferranti))

#### Breaking changes

- We redefined the semantics of `AbstractCentrallySymmetric` to be convex. (This is not breaking inside this library because there were no non-convex subtypes defined, but if an external package defined another subtype, this may be breaking.) ([#3054](https://github.com/JuliaReach/LazySets.jl/pull/3054))
- We renamed `chebyshev_center` to `chebyshev_center_radius`, which now always returns both the center and the radius. It is now also available for lazy polytopic sets. Furthermore, the radius for `Interval`s was fixed. ([#3055](https://github.com/JuliaReach/LazySets.jl/pull/3055)) 

#### Features

- Add `remove_redundant_generators` for `SparsePolynomialZonotope`s ([#3043](https://github.com/JuliaReach/LazySets.jl/pull/3043))
- Add `underapproximate` with a `Ball2` ([#3055](https://github.com/JuliaReach/LazySets.jl/pull/3055)) 

#### Enhancements

- We replaced the optional dependency `StaticArrays` by the hard dependency `StaticArraysCore`. The switch is because `StaticArraysCore` is more lightweight. We made it a hard dependency because it prevented `Revise` from working. ([#3045](https://github.com/JuliaReach/LazySets.jl/pull/3045))
- Remove `Pkg` dependency ([#3046](https://github.com/JuliaReach/LazySets.jl/pull/3046))
- Use updated `require` function from `ReachabilityBase` and do not modify it (avoids conflicts with other packages) ([#3049](https://github.com/JuliaReach/LazySets.jl/pull/3049))
- Add more efficient `extrema` methods for `AbstractCentrallySymmetric` and `AbstractCentrallySymmetricPolytope`([#3048](https://github.com/JuliaReach/LazySets.jl/pull/3048))
- Revise `Ball1` code ([#3050](https://github.com/JuliaReach/LazySets.jl/pull/3050))
- Revise `Ball2` code ([#3051](https://github.com/JuliaReach/LazySets.jl/pull/3051))
- Revise `Ballp` code ([#3052](https://github.com/JuliaReach/LazySets.jl/pull/3052))

#### Bug fixes

- Fix `isconvextype` to return `true` for `ConvexSet` and `AbstractCentrallySymmetric`; define a fallback implementation for `LazySet` as `false`; move some method documentations of `ConvexSet` to the right place ([#3054](https://github.com/JuliaReach/LazySets.jl/pull/3054))

#### Internal changes

- 