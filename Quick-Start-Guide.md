## Design and Overview

The CPF framework does several profiling runs, then uses [SCAF](https://liberty.princeton.edu/Projects/AutoPar/SCAF/) to generate a speculation-aware PDG. Afterwards, it uses a collaborative component that let Critics (PS-DSWP/DSWP/DOALL etc.,) to specify dependences as criticisms that inhibit the parallelization and let Remediators (control speculation, privatization, reduction, etc.m) answer these criticisms as remedies. An Orchestrator then maps remedies to criticisms and create a best plan.

Steps:
- [Profiling](Profiling)
- [Preprocessing Passes](Preprocessing-Passes)
- [Parallelization](Parallelization-Procedure)

