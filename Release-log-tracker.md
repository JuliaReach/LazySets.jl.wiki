Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Note: this release is fully compatible with Julia v0.7/1.0 and also with Julia v0.6.

#### Features

* added most standard methods for `UnionSet` and `UnionSetArray` ([#1012](https://github.com/JuliaReach/LazySets.jl/pull/1012))
* added membership test for `VPolytope` ([#999](https://github.com/JuliaReach/LazySets.jl/pull/999))
* added subset test for `HPolyhedron` ([#975](https://github.com/JuliaReach/LazySets.jl/pull/975))
* added `linear_map` for `HPolyhedron` (requires map to be invertible) and `HPolytope` ([#980](https://github.com/JuliaReach/LazySets.jl/pull/980)), `Intersection` ([#1065](https://github.com/JuliaReach/LazySets.jl/pull/1065)), and `EmptySet` ([#1062](https://github.com/JuliaReach/LazySets.jl/pull/1062))
* added `split` method for zonotopes ([#1018](https://github.com/JuliaReach/LazySets.jl/pull/1018))
* added `use_type_assumption` option to `isbounded` for thoroughly checking for boundedness of `HPolytope` and `HPolygon` ([#978](https://github.com/JuliaReach/LazySets.jl/pull/978))
* added `check_boundedness` option to the constructor of `HPolytope` and `HPolygon` ([#978](https://github.com/JuliaReach/LazySets.jl/pull/978))
* added `constraints_list` for `Hyperplane` and `Line` ([#1046](https://github.com/JuliaReach/LazySets.jl/pull/1046)), `LinearMap` ([#1058](https://github.com/JuliaReach/LazySets.jl/pull/1058)), `Intersection` and `IntersectionArray` ([#1053](https://github.com/JuliaReach/LazySets.jl/pull/1053))
* added `tosimplehrep` ([#1053](https://github.com/JuliaReach/LazySets.jl/pull/1053))
* added `remove_redundant_constraints` and `remove_redundant_constraints!` ([#1053](https://github.com/JuliaReach/LazySets.jl/pull/1053))
* added more concrete linear map, `linear_map`, methods (empty set [#1065](https://github.com/JuliaReach/LazySets.jl/pull/1065), lazy intersection [#1062](https://github.com/JuliaReach/LazySets.jl/pull/1062))

#### Bug fixes

* fixed `isdisjoint` between polyhedra ([#1044](https://github.com/JuliaReach/LazySets.jl/pull/1044))

#### Enhancements

* efficient concrete intersection with `AbstractSingleton` ([#1027](https://github.com/JuliaReach/LazySets.jl/pull/1027))
* intersection of polyhedra now makes use of `remove_redundant_constraints` by default, and it returns an empty set if the intersection is detected to be empty ([#1040](https://github.com/JuliaReach/LazySets.jl/pull/1040)); use the `use_polyhedra_interface=true` keyword in `intersection` to get the old behavior
* `isempty` for `HPolyhedron` and `HPolytope` does not require `Polyhedra` anymore ([#1056](https://github.com/JuliaReach/LazySets.jl/pull/1056))