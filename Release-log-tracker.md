Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements
* 

#### Features
* 

#### Bug fixes
* renamed `intersect` to `intersection ` for `HPolytope`/`VPolytope` (to be consistent with other concrete intersections) ([#596](https://github.com/JuliaReach/LazySets.jl/pull/596))

#### Minor changes
* renamed interfaces `AbstractPointSymmetric` and -`Polytope` to `AbstractCentrallySymmetric` and -`Polytope` ([#588](https://github.com/JuliaReach/LazySets.jl/pull/588))
* Improved norm for hyperrectangular sets ([#592](https://github.com/JuliaReach/LazySets.jl/pull/592))
* Faster vertices_list implementation for centrally symmetric polytopes with radius 0 ([#590](https://github.com/JuliaReach/LazySets.jl/pull/590))