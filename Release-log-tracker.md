Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- Adapt to `Symbolics` v6.1 (old versions are not supported anymore) ([#3637](https://github.com/JuliaReach/LazySets.jl/pull/3637))
- Rename functions starting with `is_` consistently; in particular, rename `is_polyhedral` → `ispolyhedral` and `is_hyperplanar` → `ishyperplanar` ([#3627](https://github.com/JuliaReach/LazySets.jl/pull/3627))
- Remove `RotatedHyperrectangle` ([#3592](https://github.com/JuliaReach/LazySets.jl/pull/3592))

#### Features

- 

#### Enhancements

- 

#### Bug fixes

- Fix `intersection` of `LineSegments` ([#3630](https://github.com/JuliaReach/LazySets.jl/pull/3630))

#### Internal changes

- Allow `Symbolics` v6.1 and `SetProg` v0.4 in tests ([#3637](https://github.com/JuliaReach/LazySets.jl/pull/3637))
- Add commits since last release to README ([#3639](https://github.com/JuliaReach/LazySets.jl/pull/3639))