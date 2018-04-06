Here we collect the new features, bug fixes, etc. for the next release.

#### Features
* added intersection check for `Zonotope` and `Hyperplane` ([#208](https://github.com/JuliaReach/LazySets.jl/pull/208))
* added order reduction for `Zonotope`s ([#211](https://github.com/JuliaReach/LazySets.jl/pull/211))
* added default `an_element` function implementation ([#216](https://github.com/JuliaReach/LazySets.jl/pull/216))
* added `VPolytope` ([#217](https://github.com/JuliaReach/LazySets.jl/pull/217))
* added `array` getter for n-ary operations ([#226](https://github.com/JuliaReach/LazySets.jl/pull/226))
* added conversion between some set types ([#225](https://github.com/JuliaReach/LazySets.jl/pull/225), [#227](https://github.com/JuliaReach/LazySets.jl/pull/227))
* added `PolynomialZonotope` ([#184](https://github.com/JuliaReach/LazySets.jl/pull/184)), then moved to [PolynomialZonotopes.jl](https://github.com/JuliaReach/PolynomialZonotopes.jl)
* added a convex hull of zonotopes `overapproximate` method into a zonotope ([#229](https://github.com/JuliaReach/LazySets.jl/pull/229))
* added `LineSegment` ([#231](https://github.com/JuliaReach/LazySets.jl/pull/231))
* generalized decomposition into arbitrary block structures ([#259](https://github.com/JuliaReach/LazySets.jl/pull/259), [#282](https://github.com/JuliaReach/LazySets.jl/pull/282))
* added `Interval` ([#277](https://github.com/JuliaReach/LazySets.jl/pull/277), [#316](https://github.com/JuliaReach/LazySets.jl/pull/316))

#### Bug fixes
* fixed scalar multiplication of `LinearMap` ([#204](https://github.com/JuliaReach/LazySets.jl/pull/204))
* fixed sparse direction in support vector computation of `ExponentialMap` ([#207](https://github.com/JuliaReach/LazySets.jl/pull/207))
* fixed plotting of a vector of `Zonotope`s ([2e779b9](https://github.com/JuliaReach/LazySets.jl/commit/2e779b9d428f87fc6f57c9e9df9e452b5e02fa78))
* fixed membership test for `Zonotope`s ([#247](https://github.com/JuliaReach/LazySets.jl/pull/247))
* fixed `singleton_list` function ([#252](https://github.com/JuliaReach/LazySets.jl/pull/252))
* fixed containment of `CartesianProductArray` ([#252](https://github.com/JuliaReach/LazySets.jl/pull/252))
* fixed assertion error in iterative refinement ([#260](https://github.com/JuliaReach/LazySets.jl/pull/260))
* fixed plot recipes for polytopes ([#276](https://github.com/JuliaReach/LazySets.jl/pull/276))
* fixed slowdowns with support vector functions ([#291](https://github.com/JuliaReach/LazySets.jl/pull/291), [#294](https://github.com/JuliaReach/LazySets.jl/pull/294))
* fixed creation of empty `HPolygon`s/`HPolytope`s ([#320](https://github.com/JuliaReach/LazySets.jl/pull/320))

#### Minor changes
* `Line` became a `LazySet` type ([#233](https://github.com/JuliaReach/LazySets.jl/pull/233))
* better error message for support vector of empty `HPolytope` ([#252](https://github.com/JuliaReach/LazySets.jl/pull/252))
* more consistent array set types ([#236](https://github.com/JuliaReach/LazySets.jl/pull/236), [#268](https://github.com/JuliaReach/LazySets.jl/pull/268))
* `overapproximate(S)` now returns an n-dimensional `Hyperrectangle` ([#271](https://github.com/JuliaReach/LazySets.jl/pull/271), [#289](https://github.com/JuliaReach/LazySets.jl/pull/289))
* changed output type of `ExponentialMap`'s `get_rows`/`get_columns` to dense matrices ([#304](https://github.com/JuliaReach/LazySets.jl/pull/304))
* revised `SparseMatrixExp` ([#307](https://github.com/JuliaReach/LazySets.jl/pull/307), [#309](https://github.com/JuliaReach/LazySets.jl/pull/309), [#312](https://github.com/JuliaReach/LazySets.jl/pull/312), [#313](https://github.com/JuliaReach/LazySets.jl/pull/313))