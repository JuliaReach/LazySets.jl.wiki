Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

#### Breaking changes

- downgraded dependency `Distributions.jl` due to upstream incompatibilities ([#1665](https://github.com/JuliaReach/LazySets.jl/pull/1665))

#### Features

- rejection sampling for an arbitrary `LazySet` ([#1612](https://github.com/JuliaReach/LazySets.jl/pull/1612))
- overapproximation of `ResetMap` by `CartesianProductArray` ([#1677](https://github.com/JuliaReach/LazySets.jl/pull/1677))

#### Enhancements

- revised lazy-map constructors ([#1627](https://github.com/JuliaReach/LazySets.jl/pull/1627))
- added a dimensional check in the zonotope constructor ([#1664](https://github.com/JuliaReach/LazySets.jl/pull/1664))
- (*internal*:) changed the directory structure of the package by adding more subdirectories; this change does not affect the programmatic behavior, but (hopefully) simplifies the navigation for developers ([#1656](https://github.com/JuliaReach/LazySets.jl/pull/1656))
- generalized overapproximation methods for `Zonotope`s to `AbstractZonotope` ([#1681](https://github.com/JuliaReach/LazySets.jl/pull/1681))

#### Bug-fixes

- fix a 4-point convex hull special case when the points are aligned ([#1673](https://github.com/JuliaReach/LazySets.jl/pull/1673))
