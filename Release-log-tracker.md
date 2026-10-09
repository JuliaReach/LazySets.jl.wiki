Here we collect the new features, bugfixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- 

#### Features

- Add some common methods (`tovrep`, `vertices_list`, `translate`, `translate!`) to `Polygon` ([#4374](https://github.com/JuliaReach/LazySets.jl/pull/4374))

#### Enhancements

- 

#### Bugfixes

- Fix support vector of empty `HPolygon` ([#4373](https://github.com/JuliaReach/LazySets.jl/pull/4373))

#### Internal changes

- Fixes (imports, Aqua tests, doctests) ([#4375](https://github.com/JuliaReach/LazySets.jl/pull/4375))
- Temporary workarounds for Expokit in tests (later reverted again) ([#4376](https://github.com/JuliaReach/LazySets.jl/pull/4376), [#4378](https://github.com/JuliaReach/LazySets.jl/pull/4378))
- Replace CompatHelper with dependabot ([#4377](https://github.com/JuliaReach/LazySets.jl/pull/4377), [#4379](https://github.com/JuliaReach/LazySets.jl/pull/4379))
- Add compatibility bounds for standard libraries to `test/Project.toml` ([#4380](https://github.com/JuliaReach/LazySets.jl/pull/4380), [#4381](https://github.com/JuliaReach/LazySets.jl/pull/4381), [#4382](https://github.com/JuliaReach/LazySets.jl/pull/4382), [#4383](https://github.com/JuliaReach/LazySets.jl/pull/4383))