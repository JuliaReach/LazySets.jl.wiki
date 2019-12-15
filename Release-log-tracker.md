Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

#### Features

- Added the function `isconvextype` to check if a given set type is guaranteed to be convex ([#1834](https://github.com/JuliaReach/LazySets.jl/pull/1834)).
- Special cases for `isconvextype` of the set complement ([#1847](https://github.com/JuliaReach/LazySets.jl/pull/1847))

#### Enhancements

#### Bug-fixes

-----
-----

## RELEASE LOG FOR v1.24.0

#### Announcements

First time contributor:

- Daniel Freire ([@dfcaporale](https://github.com/dfcaporale))

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Daniel Freire ([@dfcaporale](https://github.com/dfcaporale))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Ueli Wechsler ([@ueliwechsler](https://github.com/ueliwechsler))

#### Breaking changes

#### Features

- Membership check for lazy M-sum of abstract singleton and set ([#1795](https://github.com/JuliaReach/LazySets.jl/pull/1795))
- Conversion of lazy convex hull of singletons to VPolytope ([#1817](https://github.com/JuliaReach/LazySets.jl/pull/1817))
- Robust equivalence check for sets, using double inclusion ([#1819](https://github.com/JuliaReach/LazySets.jl/pull/1819))
- Volume function for hyperrectangular sets ([#1812](https://github.com/JuliaReach/LazySets.jl/pull/1812))
- Volume function for the ball in the 2-norm ([#1829](https://github.com/JuliaReach/LazySets.jl/pull/1829))
- Concrete minkowski sum with singleton ([#1831](https://github.com/JuliaReach/LazySets.jl/pull/1831))
- `isuniversal` methods for all remaining sets ([#1799](https://github.com/JuliaReach/LazySets.jl/pull/1799))

#### Enhancements

- The inclusion check of a polytopic set `P` and a set `S` now uses the *constraints* lists of `S` as default, and support function evaluation of `P`, if possible; otherwise uses the vertices list of `P` as before. A new `algorithm` keyword allows to choose which method to use. ([#1796](https://github.com/JuliaReach/LazySets.jl/pull/1796))
- Membership function for a `Ball2` now uses `Tolerance` ([#1825](https://github.com/JuliaReach/LazySets.jl/pull/1825))
- Faster hyperrectangle support function for a vector with a single component ([#1785](https://github.com/JuliaReach/LazySets.jl/pull/1785))
- Concretely type linear constraint arrays in internal usage ([#1803](https://github.com/JuliaReach/LazySets.jl/pull/1803))
- Update some manual examples with respect to the refinement argument ([#1830](https://github.com/JuliaReach/LazySets.jl/pull/1830))
- Robust getfield comparison ([#1824](https://github.com/JuliaReach/LazySets.jl/pull/1824))
- We now print an informative error message if a required external package is missing ([#1808](https://github.com/JuliaReach/LazySets.jl/pull/1808))

#### Bug-fixes

- Inclusion check between hyperrectangular set is now robust ([#1810](https://github.com/JuliaReach/LazySets.jl/pull/1810))
- Fix order 0 for taylor model to zonotope conversion ([#1820](https://github.com/JuliaReach/LazySets.jl/pull/1820))
- Add missing function for approximate permutation check ([#1833](https://github.com/JuliaReach/LazySets.jl/pull/1833))