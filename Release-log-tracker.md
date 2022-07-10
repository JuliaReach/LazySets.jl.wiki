Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Luca Ferranti ([@lucaferranti](https://github.com/lucaferranti))

#### Breaking changes

- Rename `PolynomialZonotope` to `DensePolynomialZonotope`, add `AbstractPolynomialZonotope` interface ([#2967](https://github.com/JuliaReach/LazySets.jl/pull/2967))

#### Features

- Add `SimpleSparsePolynomialZonotope` ([#2972](https://github.com/JuliaReach/LazySets.jl/pull/2972), [#2976](https://github.com/JuliaReach/LazySets.jl/pull/2976)) and operations ([#2978](https://github.com/JuliaReach/LazySets.jl/pull/2978), [#2979](https://github.com/JuliaReach/LazySets.jl/pull/2979), [#2981](https://github.com/JuliaReach/LazySets.jl/pull/2981))

#### Enhancements

- Better assertion message ([#2971](https://github.com/JuliaReach/LazySets.jl/pull/2971))
- Special sampler for singletons ([#2970](https://github.com/JuliaReach/LazySets.jl/pull/2970))
- Improved order reduction methods, [#2220](https://github.com/JuliaReach/LazySets.jl/pull/2220)

#### Bug fixes

-  Fix `constraints_list` of `CartesianProduct` and `CartesianProductArray` ([#2969](https://github.com/JuliaReach/LazySets.jl/pull/2969)) 

#### Internal changes

- Fix doctest (`StaticArrays` output changed) ([#2986](https://github.com/JuliaReach/LazySets.jl/pull/2986))