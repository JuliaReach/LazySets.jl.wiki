Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

This release is compatible with the new Julia version 1.2 and the upcoming Julia version 1.3.

#### Breaking changes

- allow `AbstractVector`s in `Hyperrectangle` fields ([#1717](https://github.com/JuliaReach/LazySets.jl/pull/1717))

#### Features

- added functions to (de)activate assertions ([#1732](https://github.com/JuliaReach/LazySets.jl/pull/1732))

#### Enhancements

- faster method for `isdisjoint(::CartesianProductArray, ::HalfSpace)` ([#1730](https://github.com/JuliaReach/LazySets.jl/pull/1730))

#### Bug-fixes

- remove duplicate vertex when applying `convex_hull` to a set or list consisting of a single point ([#1718](https://github.com/JuliaReach/LazySets.jl/pull/1718))