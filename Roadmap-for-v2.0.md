Milestone:

- https://github.com/JuliaReach/LazySets.jl/issues?q=is%3Aopen+is%3Aissue+milestone%3Av2.0

Needs to be updated:

- Make unions a LazySet (https://github.com/JuliaReach/LazySets.jl/pull/1849)

Done:

- Make polynomial zonotope a LazySet (https://github.com/JuliaReach/LazySets.jl/pull/1848)


---

Vector / Matrix types for static arrays. Most often we use these types to allocate an empty array => should they return `MMatrix`?

```julia
_vector_type(::Type{<:AbstractSparseArray{T}}) where T = SparseVector{T, Int}
_vector_type(VT::Type{<:AbstractVector{T}}) where T = VT
_vector_type(::Type{<:AbstractMatrix{T}}) where T = Vector{T}
#_vector_type(::Type{SVector{S, T}}) where {S, T} = MVector{S, T}
#_vector_type(::Type{SMatrix{S1, S2, T, L}}) where {S1, S2, T, L} = MMatrix{S1, S2, T, L}

_matrix_type(::Type{<:AbstractVector{T}}) where T = Matrix{T}
_matrix_type(MT::Type{<:AbstractMatrix{T}}) where T = MT
_matrix_type(::Type{<:AbstractSparseVector{T}}) where T = SparseMatrixCSC{T, Int}
#_matrix_type(::Type{SVector{S, T}}) where {S, T} not available since the one dimension is lacking
#_matrix_type(::Type{SMatrix{S1, S2, T, L}}) where {S1, S2, T, L} = MMatrix{S1, S2, T, L}

```