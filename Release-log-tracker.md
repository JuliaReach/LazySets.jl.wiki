Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

This release is compatible with the current stable Julia v1.2 and the upcoming Julia v1.3.
Upper bounds have been added to all dependencies ([#1782](https://github.com/JuliaReach/LazySets.jl/pull/1782)), as required by the new [automatic merging mechanism for the General registry](https://discourse.julialang.org/t/announcement-automatic-merging-for-the-general-registry/29961).

#### Breaking changes

- changed interface of `linear_map` for polyhedra: option `use_inv` is now part of the more general option `algorithm` ([#1713](https://github.com/JuliaReach/LazySets.jl/pull/1713)) and the default algorithm is chosen consistently (in particular we check for full row rank for `"division"` algorithm) ([#1777](https://github.com/JuliaReach/LazySets.jl/pull/1777))

#### Features

- added `chebyshev_center` function for polyhedra and `Ball2` ([#1696](https://github.com/JuliaReach/LazySets.jl/pull/1696))
- added lazy `Bloating` operation ([#1778](https://github.com/JuliaReach/LazySets.jl/pull/1778))

#### Enhancements

- added options to `linear_map` for 1) using the constraint representation without invertibility check, 2) using the vertex representation for invertible matrices, and 3) passing the inverse matrix directly ([#1713](https://github.com/JuliaReach/LazySets.jl/pull/1713))
- overload `overapproximate` for the reduction of the order of a zonotope ([#1766](https://github.com/JuliaReach/LazySets.jl/pull/1766))

#### Bug-fixes

- fixed division by zero in `constraints_list` of `Zonotope`s ([#1773](https://github.com/JuliaReach/LazySets.jl/pull/1773))
- fixed `constraints_list` of `Zonotope`s with sparse generator matrix ([#1774](https://github.com/JuliaReach/LazySets.jl/pull/1774))