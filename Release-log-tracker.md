Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- Allow for nonpositive lazy `Bloating` ([#2800](https://github.com/JuliaReach/LazySets.jl/pull/2800))

#### Enhancements

- 

#### Bug fixes

- 

#### Internal changes

- Change implementation of `σ` for `BallInf` (may yield another result which is still correct; the support vector for `BallInf`s is generally not unique) ([#2800](https://github.com/JuliaReach/LazySets.jl/pull/2800))