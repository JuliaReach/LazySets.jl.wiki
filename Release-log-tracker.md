Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Luca Ferranti ([@lucaferranti](https://github.com/lucaferranti))

#### Breaking changes

- 

#### Features

- Add `remove_redundant_generators` for `SparsePolynomialZonotope`s ([#3043](https://github.com/JuliaReach/LazySets.jl/pull/3043))

#### Enhancements

- Replace optional dependency `StaticArrays` by hard dependency `StaticArraysCore`. The switch is because `StaticArraysCore` is more lightweight. We made it a hard dependency because it prevented `Revise` from working. ([#3045](https://github.com/JuliaReach/LazySets.jl/pull/3045))
- Remove `Pkg` dependency ([#3046](https://github.com/JuliaReach/LazySets.jl/pull/3046))

#### Bug fixes

- 

#### Internal changes

- 