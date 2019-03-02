Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

Note: this release is fully compatible with Julia v0.6/v0.7/v1.0/v1.1.

#### Features

* added a lazy translation operation ([#1173](https://github.com/JuliaReach/LazySets.jl/pull/1173))

#### Bug fixes

* 

#### Enhancements

* fixed the documentation about "Polyhedral Computation" (Lotov's -> Kamenev's method) and added a new reference ([#1135](https://github.com/JuliaReach/LazySets.jl/pull/1135))

#### Breaking changes

* The interface for `decompose` has changed. We now require three arguments: the set, the partition (although there is an option to specify a uniform block size), and a single option for approximation ([#1179](https://github.com/JuliaReach/LazySets.jl/pull/1179))
