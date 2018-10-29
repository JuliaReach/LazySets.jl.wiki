Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements
* 

#### Features
* added `tohrep`/`tovrep` for `HPolytope`/`VPolytope` (also fixes `σ` for `VPolytope`) ([#603](https://github.com/JuliaReach/LazySets.jl/pull/603))
* added `==` comparison between set types ([#604](https://github.com/JuliaReach/LazySets.jl/pull/604))
* added conversion from an `AbstractHyperrectangle` to a polygon or a polytope in constraint representation ([#615](https://github.com/JuliaReach/LazySets.jl/pull/615))
* added `low` and `high` methods for all `AbstractHyperrectangle` types ([#618](https://github.com/JuliaReach/LazySets.jl/pull/618))
* added emptiness check for `HPolytope`s/`VPolytope`s and their intersection ([#624](https://github.com/JuliaReach/LazySets.jl/pull/624))
* added a function to control the backend for `Polyhedra.jl`-related operations (default for `Rational` numeric types: `:exact`) ([#625](https://github.com/JuliaReach/LazySets.jl/pull/625))
* added concrete `intersection` for `HPolytope` and `VPolytope` ([#633](https://github.com/JuliaReach/LazySets.jl/pull/633)), for polytopic sets (relying on `Polyhedra.jl`) ([#646](https://github.com/JuliaReach/LazySets.jl/pull/646)), for `HPolygons` ([#651](https://github.com/JuliaReach/LazySets.jl/pull/651)), for `HalfSpace` and `HPolytope` ([#765](https://github.com/JuliaReach/LazySets.jl/pull/765)), and for `HPolyhedron` and `AbstractPolytope` ([#774](https://github.com/JuliaReach/LazySets.jl/pull/774))
* added empty intersection check for a compact set with `Hyperplane` ([#650](https://github.com/JuliaReach/LazySets.jl/pull/650)), a `HalfSpace` ([#659](https://github.com/JuliaReach/LazySets.jl/pull/659)), and an `HPolytope` ([#713](https://github.com/JuliaReach/LazySets.jl/pull/713)), and for two `HalfSpace`s ([#782](https://github.com/JuliaReach/LazySets.jl/pull/782))
* added many `convert` methods for polytopes ([#636](https://github.com/JuliaReach/LazySets.jl/pull/636))
* added `vertices_list` for `CartesianProduct`(`Array`), `LinearMap`, and `ExponentialMap` ([#670](https://github.com/JuliaReach/LazySets.jl/pull/670))
* added lazy intersection (support function only) for a compact set with a `HalfSpace` and `Hyperplane` ([#677](https://github.com/JuliaReach/LazySets.jl/pull/677), [#685](https://github.com/JuliaReach/LazySets.jl/pull/685), [#694](https://github.com/JuliaReach/LazySets.jl/pull/694))
* added `overapproximate` for lazy intersection (support function only) of a polytope with a compact set ([#688](https://github.com/JuliaReach/LazySets.jl/pull/688)) and a `HalfSpace` ([#784](https://github.com/JuliaReach/LazySets.jl/pull/784))
* added support function for most lazy operations ([#716](https://github.com/JuliaReach/LazySets.jl/pull/716), [#717](https://github.com/JuliaReach/LazySets.jl/pull/717), [#719](https://github.com/JuliaReach/LazySets.jl/pull/719))
* added conservative emptiness check option for `Intersection` ([#723](https://github.com/JuliaReach/LazySets.jl/pull/723))
* added `constraints_list` methods for `VPolygon`/`VPolytope` ([#726](https://github.com/JuliaReach/LazySets.jl/pull/726)), `LineSegment` ([#728](https://github.com/JuliaReach/LazySets.jl/pull/728)), `Zonotope` ([#732](https://github.com/JuliaReach/LazySets.jl/pull/732)), `Ball1` ([#735](https://github.com/JuliaReach/LazySets.jl/pull/735)), `HalfSpace` ([#763](https://github.com/JuliaReach/LazySets.jl/pull/763)), and `CartesianProduct`(`Array`) ([#761](https://github.com/JuliaReach/LazySets.jl/pull/761))
* added `isempty` method for `EmptySet` ([#741](https://github.com/JuliaReach/LazySets.jl/pull/741))
* added `constrained_dimensions` method for unbounded sets ([#760](https://github.com/JuliaReach/LazySets.jl/pull/760))
* added `HPolyhedron` set type ([#767](https://github.com/JuliaReach/LazySets.jl/pull/767))
* added `swap` method for `Intersection` ([#819](https://github.com/JuliaReach/LazySets.jl/pull/819))
* added `isempty` methods for most set types  ([#859](https://github.com/JuliaReach/LazySets.jl/pull/859))

#### Bug fixes
* renamed `intersect` to `intersection ` for `HPolytope`/`VPolytope` (to be consistent with other concrete intersections) ([#596](https://github.com/JuliaReach/LazySets.jl/pull/596))
* fixed support for Julia v1.0 ([#668](https://github.com/JuliaReach/LazySets.jl/pull/668))
* fixed `vertices_list` for `Zonotope`s in non-2D dimensions ([#673](https://github.com/JuliaReach/LazySets.jl/pull/673))
* fixed support vector for `HalfSpace` ([#748](https://github.com/JuliaReach/LazySets.jl/pull/748))
* fixed binary method ambiguities ([#857](https://github.com/JuliaReach/LazySets.jl/pull/857), [#860](https://github.com/JuliaReach/LazySets.jl/pull/860))

#### Minor changes

* renamed interfaces `AbstractPointSymmetric` and -`Polytope` to `AbstractCentrallySymmetric` and -`Polytope` ([#588](https://github.com/JuliaReach/LazySets.jl/pull/588))
* Improved norm for hyperrectangular sets ([#592](https://github.com/JuliaReach/LazySets.jl/pull/592))
* Faster vertices_list implementation for centrally symmetric polytopes with radius 0 ([#590](https://github.com/JuliaReach/LazySets.jl/pull/590))
* revised plotting of polytopic set types (enabled plotting of 2D `VPolytope`s without loading `Polyhedra.jl`; always plot the exact polytope by default (instead of a box approximation)) ([#602](https://github.com/JuliaReach/LazySets.jl/pull/602))
* removed dependencies `Plots.jl` and `GR.jl` ([#648](https://github.com/JuliaReach/LazySets.jl/pull/648))
* added aliases `CompactSet` and `NonCompactSet` ([#649](https://github.com/JuliaReach/LazySets.jl/pull/649))
* added alias `isdisjoint` for `is_intersection_empty` ([#655](https://github.com/JuliaReach/LazySets.jl/pull/655))
* `linear_map` tries to preserve the input type for polytopes ([#636](https://github.com/JuliaReach/LazySets.jl/pull/636))
* made `Interval` an `AbstractHyperrectangle` ([#687](https://github.com/JuliaReach/LazySets.jl/pull/687))
* added boundedness check for support vector of polytope ([#711](https://github.com/JuliaReach/LazySets.jl/pull/711))
* added `constraints_list` to `AbstractPolytope` interface ([#734](https://github.com/JuliaReach/LazySets.jl/pull/734))
* support vector for empty `HPolytope` now raises an error message ([#752](https://github.com/JuliaReach/LazySets.jl/pull/752))
* added a cache to `Intersection`; now emptiness is determined only once ([#796](https://github.com/JuliaReach/LazySets.jl/pull/796))
* generalized default `is_intersection_empty` method ([#850](https://github.com/JuliaReach/LazySets.jl/pull/850))