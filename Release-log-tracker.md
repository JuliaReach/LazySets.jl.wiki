Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

#### Breaking changes

#### Features

#### Enhancements

#### Bug-fixes

* fixed compilation problems on Windows due to type parameters ([#1640](https://github.com/JuliaReach/LazySets.jl/pull/1640))

---

RELEASE LOG FOR v1.18

#### Announcements

#### Breaking changes

#### Features

* added `hausdorff_distance` function to compute the Hausdorff distance between two sets ([#1538](https://github.com/JuliaReach/LazySets.jl/pull/1538))
* added alternative `Zonotope` overapproximation of the convex hull of two zonotopes ([#1397](https://github.com/JuliaReach/LazySets.jl/pull/1397))
* added concrete `intersection` between `CartesianProductArray` and `AbstractPolyhedron` ([#1608](https://github.com/JuliaReach/LazySets.jl/pull/1608))
* added concrete `convex_hull` of polytopic sets ([#1637](https://github.com/JuliaReach/LazySets.jl/pull/1637))
* added `implementing_sets` function to obtain the list of `LazySet` types that implement a set operation ([#1616](https://github.com/JuliaReach/LazySets.jl/pull/1616))
* added concrete `linear_map` for polyhedral `CartesianProduct`s and `CartesianProductArray`s ([#1618](https://github.com/JuliaReach/LazySets.jl/pull/1618))

#### Enhancements

#### Bug-fixes

* fixed ambiguities for lazy `Intersection` of polyhedra ([#1354](https://github.com/JuliaReach/LazySets.jl/pull/1354))
* fixed set membership test for `VPolytope` ([#1646](https://github.com/JuliaReach/LazySets.jl/pull/1646))
