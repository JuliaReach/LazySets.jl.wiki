Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- Rename `get_A(::ResetMap)` and `get_b(::ResetMap)` to `matrix` and `vector` ([#1965](https://github.com/JuliaReach/LazySets.jl/pull/1965))

#### Features

- Add `togrep` methods for `AbstractZonotope`s ([#1884](https://github.com/JuliaReach/LazySets.jl/pull/1884))
- Add `AbstractAffineMap` interface ([#1965](https://github.com/JuliaReach/LazySets.jl/pull/1965))
- Add `VPolygon` constructor from matrix columns ([#1966](https://github.com/JuliaReach/LazySets.jl/pull/1996))

#### Enhancements

- Efficient way to obtain precise Interval bounds in 1D ([#1976](https://github.com/JuliaReach/LazySets.jl/pull/1976))
- Update docstrings:
    - Examples in half-space docstring ([#1992](https://github.com/JuliaReach/LazySets.jl/pull/1992))
    - Cross references ([#1993](https://github.com/JuliaReach/LazySets.jl/pull/1993))
- Use faster version of directions comparison in 2D ([#1986](https://github.com/JuliaReach/LazySets.jl/pull/1986))

#### Bug-fixes

- 

#### Internal changes

- 