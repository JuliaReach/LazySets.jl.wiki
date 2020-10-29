Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Daniel Freire Caporale ([@dfcaporale](https://github.com/dfcaporale))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- Define `intersection` with `EmptySet` ([#2362](https://github.com/JuliaReach/LazySets.jl/pull/2362))
- Overapproximation of sets defined by (possibly nonlinear) inequalities through interval constraint programming ([#2379](https://github.com/JuliaReach/LazySets.jl/pull/2379))

#### Enhancements

- Faster box approximation of `VPolytope`/`VPolygon` ([#2252](https://github.com/JuliaReach/LazySets.jl/pull/2252))
- Generalize hyperrectangle to zonotope conversion and improve efficiency for static arrays ([#2383](https://github.com/JuliaReach/LazySets.jl/pull/2383))

#### Bug-fixes

- Rename build script to make it private and prevent a trigger during external build processes ([#2394](https://github.com/JuliaReach/LazySets.jl/pull/2394))

#### Internal changes

- 