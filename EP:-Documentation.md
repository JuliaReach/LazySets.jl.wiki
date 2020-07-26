Enhancement proposal for the LazySets documentation.

---


LazySets is a library for set-based computations in the Euclidean space.
The library can handle the most common operations between sets, such as Minkowski sum,
cartesian product, convex hull and intersection, to mention a few. Moreover, several
set representations are defined, such as polyhedra in constraint and in
vertex representation, ellipsoids, balls in different norms, and specific classes
of polyhedra (such as intervals, zonotopes or hyperrectangles) for which specialized
methods apply. Applications that use LazySets can explore different approaches with
minimal changes in their code, because conversion between set representations as well as
overapproximation or underapproximation algorithms are implemented.

One of the key features of LazySets is specialization. On a more technical level, the
library is highly optimized to get the best possible performance given the following two
restrictions: the set type and the set dimension. For instance, consider the linear map
transformation, that is, to compute `Y = \{y : y = Ax for some x ∈ X\}`.
In LazySets, `linear_map(A, X)` returns a set representation of `Y` and the algorithm that is
actually used, as well as the type of `Y`, depends on the types of its arguments and the dimension of
`X` (in programming jargon, this is called *multiple dispatch*). In particular,
if `X` is a polygon in vertex representation (`VPolygon`) then the linear map is applied to
each vertex. However, if `X` is a 30-dimensional polyhedron in halfspace representation (`HPolyhedron`),
then the halfspace representation is used (if possible), because the cost of computing the vertex
representation increases exponentially with the dimension.

Moreover, in LazySets set operations can be performed in two possible (complementary) ways:
concretely or lazily, where concrete computation means that the result is a set, and in the
lazy computation the result is an object that represents the operation between the given sets.
For instance, while `linear_map(A, X)` computes the concrete linear map as explained in the previous
paragraph, `LinearMap(A, B)`, or simply `A * X`, computes the *lazy linear map*, which is just
a new object which "holds" the linear map computation until it is
actually needed. In other words, `LinearMap(A, X)` can be used to reason about
the linear map even if `X` is very high-dimensional, since this command just
builds an object representing the linear map of `X` by `A`. In Julia, Unicode
symbols such as `A * X`, `X ⊕ Y`, `X ⊖ Y`, `X × Y`, all default to lazy operations by design.
Unicode is input using the latex name of the symbol followed by the TAB key,
such as `\oplus[TAB]` for the (lazy) Minkowski sum `⊕`.

Furthermore, one can combine lazy set operations to build lazy expressions that represent several
operations between sets, such as eg. `Q = (Z ⊕ A*X) × T`.
By means of the basic tools of convex geometry, mainly support function theory, useful information
about `Q` can be obtained without *actually* computing the linear map, minkowski sum and cartesian product
in the above computation. For example, if the computation only involves querying information
about `Q` in a small number of directions, the lazy approach can be done very efficiently.

LazySets is a recent and actively developed academic library and it has been applied by its
developers to the problem of the reachability analysis of ordinary differential
equations with uncertain parameters and inputs. LazySets was the library used to
successfully verify for the first time a 10,000-dimensional system, using lazy
set-based matrix exponentiation techniques. We refer to [1-5] for applications
and for experimental evaluations.

[1] **Reach Set Approximation through Decomposition with Low-dimensional Sets and High-dimensional Matrices.** Sergiy Bogomolov, Marcelo Forets, Goran Frehse, Frédéric Viry, Andreas Podelski and Christian Schilling (2018) [HSCC'18](https://www.hscc2018.deib.polimi.it/) Proceedings of the 21st International Conference on Hybrid Systems: Computation and Control: 41–50. See the [ACM Digital Library link](http://dx.doi.org/10.1145/3178126.3178128), or the [arXiv: 1801.09526](https://arxiv.org/abs/1801.09526). Packages: [LazySets.jl](https://github.com/JuliaReach/LazySets.jl) and [Reachability.jl](https://github.com/JuliaReach/Reachability.jl).


[2] **JuliaReach: a Toolbox for Set-Based Reachability.** Sergiy Bogomolov, Marcelo Forets, Goran Frehse, Kostiantyn Potomkin, Christian Schilling. Published in Proceedings of [HSCC'19](http://hscc2019.eecs.umich.edu/): 22nd ACM International Conference on Hybrid Systems: Computation and Control (HSCC'19), see [ACM link here](https://dl.acm.org/citation.cfm?id=3311804). [Get pdf from arXiv: 1901.10736](https://arxiv.org/abs/1901.10736).


[3] **Reachability analysis of linear hybrid systems via block decomposition.** Sergiy Bogomolov, Marcelo Forets, Goran Frehse, Kostiantyn Potomkin, Christian Schilling. [Get pdf from arXiv: 1905.02458](https://arxiv.org/abs/1905.02458).


[4] **ARCH-COMP19 Category Report: Continuous and Hybrid Systems with Linear Continuous Dynamics.** Matthias Althoff, Stanley Bak, Marcelo Forets, Goran Frehse, Niklas Kochdumper, Rajarshi Ray, Christian Schilling and Stefan Schupp (2019) ARCH19. 6th International Workshop on Applied Verification of Continuous and Hybrid Systems, vol 61, pages 14--40 [doi: 10.29007/bj1w](https://easychair.org/publications/paper/1gbP). Packages: [Reachability.jl](https://github.com/JuliaReach/Reachability.jl).

[5] **ARCH-COMP19 Category Report: Continuous and Hybrid Systems with Nonlinear Dynamics.** Fabian Immler, Matthias Althoff, Luis Benet, Alexandre Chapoutot, Xin Chen, Marcelo Forets, Luca Geretti, Niklas Kochdumper, David P. Sanders and Christian Schilling (2019) ARCH19. 6th International Workshop on Applied Verification of Continuous and Hybrid Systems, vol 61, pages 41--61 [doi: 10.29007/bj1w](https://easychair.org/publications/paper/1gbP). Packages: [Reachability.jl](https://github.com/JuliaReach/Reachability.jl).