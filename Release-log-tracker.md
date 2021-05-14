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

- Generalize symbolic constructors to `AbstractVector` ([#2676](https://github.com/JuliaReach/LazySets.jl/pull/2676))
- Updates for `ConvexHullArray` (generalize docstrings, generalize membership check, faster support function/vector) ([#2677](https://github.com/JuliaReach/LazySets.jl/pull/2677))
- More specific `cartesian_product` for zonotopes and hyperrectangles ([#2680](https://github.com/JuliaReach/LazySets.jl/pull/2680))
- Generalize convexity assumption in docstrings of `ExponentialMap` ([#2681](https://github.com/JuliaReach/LazySets.jl/pull/2681))
- Generalize convexity assumption in docstrings of `Intersection` and add checks in places where convexity is required ([#2683](https://github.com/JuliaReach/LazySets.jl/pull/2683))
- Generalize convexity assumption in docstrings of `IntersectionArray` ([#2685](https://github.com/JuliaReach/LazySets.jl/pull/2685))

#### Bug fixes

- Fix new ambiguities in v1.6 ([#2684](https://github.com/JuliaReach/LazySets.jl/pull/2684))
- Fix `_nonlinear_polynomial` for order `<= 1` ([#2687](https://github.com/JuliaReach/LazySets.jl/pull/2687))

#### Internal changes

- 
