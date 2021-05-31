## Profilers

- Edge Profiler

With LLVM profile, record the edge count and facilitate control speculation.

- Loop Profiler

[Loop Profiling](Loop Profiling) profiles the execution time of all loops and functions. This is used to highlight the hot loops/functions and to estimate the cost after parallelization.

- LAMP Profiler

LAMP (Loop-Aware Memory Profiling) is used to profile the memory dependences using a shadow memory.

- SpecPriv Profiler

SpecPriv profiler uses a set of profiling techniques described in [this paper](https://liberty.princeton.edu/Publications/pldi12_privateer.pdf)