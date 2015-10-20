# Development priorities

Not necessarily in order:

1. Parallel realizations with OpenMP. Thence a parallel SSA that can share common data and optimize data layouts.
2. OpenACC version of (1)
3. Serial diffusion OpSplit implementation.
4. Parallel diffusion OpSplit implementation with naive decomposition.
5. OpenACC version of (4)
6. Alternate selectors.

Along the way:

1. Profiling and easy optimizations. (e.g. RNG)
2. In-code performance monitors/stats. 
