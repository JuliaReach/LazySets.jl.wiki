Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- Add `complement` methods for `EmptySet` and `Universe` ([#3256](https://github.com/JuliaReach/LazySets.jl/pull/3256))
- Add `ngens` methods for `BallInf`, `Interval` and `LineSegment` ([#3255](https://github.com/JuliaReach/LazySets.jl/pull/3255))
- Add `reflect` methods for `EmptySet`, `Interval`, `ZeroSet`, `VPolytope` and `Universe` ([#3254](https://github.com/JuliaReach/LazySets.jl/pull/3254))
- Add option to `delaunay` to get 2D Delaunay triangulation for 3D sets ([#3260](https://github.com/JuliaReach/LazySets.jl/pull/3260))
- Add new `Tetrahedron` set type ([#3263](https://github.com/JuliaReach/LazySets.jl/pull/3263))
- Membership check for `Tetrahedron` ([#3267](https://github.com/JuliaReach/LazySets.jl/pull/3267))

#### Enhancements

- Let `generators` of `LineSegment` return an iterator ([#3257](https://github.com/JuliaReach/LazySets.jl/pull/3257))
- Generalize exponential backend in `symmetric_interval_hull` methods ([#3253](https://github.com/JuliaReach/LazySets.jl/pull/3253))
- Remove unused `AbstractStar` interface ([#3261](https://github.com/JuliaReach/LazySets.jl/pull/3261))
- Add some simple methods for `DensePolynomialZonotope` ([#3262](https://github.com/JuliaReach/LazySets.jl/pull/3262))
- Let `overapproximate` of `SimpleSparsePolynomialZonotope` with a `Zonotope` always return a `Zonotope` ([#3262](https://github.com/JuliaReach/LazySets.jl/pull/3262))
- Add `overapproximate` method for `DensePolynomialZonotope` with a `Zonotope` ([#3262](https://github.com/JuliaReach/LazySets.jl/pull/3262))

#### Bug fixes

- Fix function error (`raise` -> `throw`) ([#3252](https://github.com/JuliaReach/LazySets.jl/pull/3252))

#### Internal changes

- Revise interface tests ([#3264](https://github.com/JuliaReach/LazySets.jl/pull/3264))
- Use short form `IA` of `IntervalArithmetic` consistently ([#3265](https://github.com/JuliaReach/LazySets.jl/pull/3265))
- Remove constructor lists from documentation ([#3266](https://github.com/JuliaReach/LazySets.jl/pull/3266))