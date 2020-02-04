Here we collect the new features, bug fixes, etc. for the next release.

# RELEASE LOG FOR v1.27.0

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Ueli Wechsler ([@ueliwechsler](https://github.com/ueliwechsler))

#### Breaking changes

-

#### Features

- Concrete scale of interval ([#1906](https://github.com/JuliaReach/LazySets.jl/pull/1906))
- Plot recipe for unbounded sets ([#1910](https://github.com/JuliaReach/LazySets.jl/pull/1910))
- Plot recipe for `UnionSet` and `UnionSetArray` ([#1918](https://github.com/JuliaReach/LazySets.jl/pull/1918))

#### Enhancements

- Faster constraints list for interval ([#1908](https://github.com/JuliaReach/LazySets.jl/pull/1908))
- Faster concrete linear map for interval ([#1907](https://github.com/JuliaReach/LazySets.jl/pull/1907))
- Fix typo in error message ([#1919](https://github.com/JuliaReach/LazySets.jl/pull/1919))
- Generalize conversion and overapproximation for lazy linear maps of zonotopic sets ([#1920](https://github.com/JuliaReach/LazySets.jl/pull/1920))

#### Bug-fixes

- 

#### Internal changes

- Refactor boundness check for `HPolygon`, making `isbounded(::HPolygon, false)` more efficient ([#1931](https://github.com/JuliaReach/LazySets.jl/pull/1931))
