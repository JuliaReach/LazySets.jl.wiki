Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

#### Features

- added concrete intersection of `Interval`s ([#890](https://github.com/JuliaReach/LazySets.jl/pull/890))
- added `rand` for creating random sets ([#870](https://github.com/JuliaReach/LazySets.jl/pull/870))

#### Bug fixes

- fixed radius hyperrectangle of interval ([#866](https://github.com/JuliaReach/LazySets.jl/pull/886))
- fixed one and two vertex corner cases of convex hull ([#889](https://github.com/JuliaReach/LazySets.jl/pull/889))
- fixed concrete intersection of `HPpolygon`s ([#884](https://github.com/JuliaReach/LazySets.jl/pull/884))
- fixed usage of `isdefined` when importing from different modules ([#910](https://github.com/JuliaReach/LazySets.jl/pull/910))
- fixed `vertices_list` of polygon with infeasible constraints ([#919](https://github.com/JuliaReach/LazySets.jl/pull/919))

#### Minor changes

- constraints of new `HPolygon`s are now sorted by default ([#896](https://github.com/JuliaReach/LazySets.jl/pull/896))