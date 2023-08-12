Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))
- Frederik Baymler Mathiesen ([Zinoex](https://github.com/Zinoex))

#### Breaking changes

- 

#### Features

- Revise binary and n-ary lazy operations ([#3358](https://github.com/JuliaReach/LazySets.jl/pull/3358))
  - new exported functions: `flatten`; `length` and `getindex` for binary operations; `iterate`
  - define a default `∈` (for getting an error message instead of a wrong default via iterate)
  - new internal features (not exported): `@declare_binary_operation` (some internal convenience definitions); `first` and `second` for binary operations; `concrete_function` (allows to define `concretize` only once)

#### Enhancements

- Better `constraints_list` of 1D and 2D `VPolytopes` ([#3350](https://github.com/JuliaReach/LazySets.jl/pull/3350))
- Switch from thread-local to task-local LP solvers ([#3356](https://github.com/JuliaReach/LazySets.jl/pull/3356))
- Fix plot of `UnionSet` and `UnionSetArray` ([#3355](https://github.com/JuliaReach/LazySets.jl/pull/3355), [#3359](https://github.com/JuliaReach/LazySets.jl/pull/3359))
- Generalize `linear_map_inverse` to `affine_map_inverse` (both unexported functions) ([#3360](https://github.com/JuliaReach/LazySets.jl/pull/3360)) 

#### Bug fixes

- 

#### Internal changes

- Replace `ColumnIterator` with `eachcol` ([#3357](https://github.com/JuliaReach/LazySets.jl/pull/3357))
- Adapt to `ReachabilityBase` v0.2 ([#3369](https://github.com/JuliaReach/LazySets.jl/pull/3369))