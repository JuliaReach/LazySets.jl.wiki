Here we collect the new features, bug fixes, etc. for the next release.

#### Features

* added an interface to define template directions ([#330](https://github.com/JuliaReach/LazySets.jl/pull/330), [#334](https://github.com/JuliaReach/LazySets.jl/pull/334), [#352](https://github.com/JuliaReach/LazySets.jl/pull/352))
* added a caching lazy Minkowski sum type ([#349](https://github.com/JuliaReach/LazySets.jl/pull/349), [#354](https://github.com/JuliaReach/LazySets.jl/pull/354))

#### Bug fixes

* fixed constructor for rational `Interval` ([#325](https://github.com/JuliaReach/LazySets.jl/pull/325))
* fixed conversion from `HPolytope` to `HPolygon` ([#341](https://github.com/JuliaReach/LazySets.jl/pull/341))

#### Minor changes

* made overapproximate with the same type for any `LazySet` a no-op ([#328](https://github.com/JuliaReach/LazySets.jl/pull/328))
* updated the installation note, since `LazySets` is now registered in [METADATA](https://github.com/JuliaLang/METADATA.jl), the repository of registered Julia packages ([#327](https://github.com/JuliaReach/LazySets.jl/pull/327))
* fixed deprecations for concrete polyhedra doctests ([#329](https://github.com/JuliaReach/LazySets.jl/pull/329))