Here we collect the new features, bugfixes, etc. for the next release.

#### Announcements

Contributors for this release:

- Marcelo Forets ([@mforets](https://github.com/mforets))
- Christian Schilling ([@schillic](https://github.com/schillic))

#### Breaking changes

- Make witness option of `isuniversal` for `Line` a positional argument; while this is technically breaking, it fixes an inconsistency with the API ([#4416](https://github.com/JuliaReach/LazySets.jl/pull/4416))

#### Features

- 

#### Enhancements

- Make `isempty` with witness option type-stable ([#4415](https://github.com/JuliaReach/LazySets.jl/pull/4415))
- Better `constraints_list` of `Line` ([#4424](https://github.com/JuliaReach/LazySets.jl/pull/4424))
- Make `isuniversal` with witness option type-stable ([#4416](https://github.com/JuliaReach/LazySets.jl/pull/4416))
- Make `isdisjoint` with witness option type-stable ([#4417](https://github.com/JuliaReach/LazySets.jl/pull/4417))
- Make `issubset` with witness option type-stable ([#4418](https://github.com/JuliaReach/LazySets.jl/pull/4418))
- Make `isstrictsubset` with witness option type-stable ([#4419](https://github.com/JuliaReach/LazySets.jl/pull/4419))
- Extend `isequivalent` with witness option everywhere and make it type-stable ([#4420](https://github.com/JuliaReach/LazySets.jl/pull/4420))
- Implement witness production for `isfeasible` ([#4421](https://github.com/JuliaReach/LazySets.jl/pull/4421))

#### Bugfixes

- 
#### Internal changes

- gitignore `CLAUDE.md` ([#4422](https://github.com/JuliaReach/LazySets.jl/pull/4422))
- Make tests executable without loading optional dependencies ([#4423](https://github.com/JuliaReach/LazySets.jl/pull/4423))
- Bring back IntervalConstraintProgramming tests ([#4425](https://github.com/JuliaReach/LazySets.jl/pull/4425))