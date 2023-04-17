Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Luca Ferranti ([@lucaferranti](https://github.com/lucaferranti))

#### Breaking changes

- 

#### Features

- Add support function for `SparsePolynomialZonotope` ([#3073](https://github.com/JuliaReach/LazySets.jl/pull/3073))
- Add `sample` method for `DensePolynomialZonotope` ([#3268](https://github.com/JuliaReach/LazySets.jl/pull/3268))

#### Enhancements

- Faster brute-force search in support-vector computation of `VPolygon` ([#3277](https://github.com/JuliaReach/LazySets.jl/pull/3277))
- Add `Real` type restriction to `normalize` (resolves an ambiguity with Julia v1.9) ([#3298](https://github.com/JuliaReach/LazySets.jl/pull/3298))
- Fix warnings reported by VSCodium ([#3273](https://github.com/JuliaReach/LazySets.jl/pull/3273))

#### Bug fixes

- Fix error message in `split` with zero argument ([#3273](https://github.com/JuliaReach/LazySets.jl/pull/3273))
- Fix `∈` for `Tetrahedron` when point is on the boundary ([#3304](https://github.com/JuliaReach/LazySets.jl/pull/3304))

#### Internal changes

- Add dependabot ([#3285](https://github.com/JuliaReach/LazySets.jl/pull/3285)) and bump scripts ([#3286](https://github.com/JuliaReach/LazySets.jl/pull/3286), [#3287](https://github.com/JuliaReach/LazySets.jl/pull/3287))
- Also run `CompatHelper` in test folder ([#3288](https://github.com/JuliaReach/LazySets.jl/pull/3288))
- Add invalidations CI script ([#3290](https://github.com/JuliaReach/LazySets.jl/pull/3290))
- Update README and CI scripts ([#3294](https://github.com/JuliaReach/LazySets.jl/pull/3294))
- Outsource LP-solver code to separate file ([#3292](https://github.com/JuliaReach/LazySets.jl/pull/3292))