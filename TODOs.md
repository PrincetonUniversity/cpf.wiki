## NOELLE

### Make process
@Tommy

- generate top-level Makefile and CMakeFile
- CMake branch

### [DataFlow Bitset](https://github.com/arcana-lab/noelle/issues/55)
@Federico

- Replace set with bitset to improve performance

### Inliner
@Simone @Bangyen

- A new design with engine and protocols from the clients
    - Engine under core
    - Customizations (a set of starting functions, traversing order (lambda function), ordered list of inlining)
- Compute all options in one pass and the client decides on the subset.

### ~~SCC~~
@Simone

- [x] The hierarchy of SCC attributes (e.g., SCC attrs -> reduction -> (Binary Reduction, Call Reduction)) 

### Loop DG Optimistic
@Simone

- [x] A design that allows DG returned by LoopDependenceInfo to be modified, then generates another LDI object with the modified DG with an option to ignore all removable edges
- [ ] Test @Ziyang

### Generic Autotuner
@Enrico

- [x] A generic autotuner for all components to use
- [ ] Test @Simone

### REPL
@Yian @Nathan

- [x] Merge into NOELLE, maybe clients use them differently
- [ ] Check the document for list of feature requests

### Basic AA
@Atmn

Bring Basic AA in NOELLE without the bug

## CPF

### Preprocessing
@Ziyang

- Switch to gclang
- Check the output of the regression benchmarks
- Check NOELLEGym

### PDG
@Ziyang

- [x] Switch to NOELLE's PDG (`-noelle-disable-pdg-svf`)
    -  Need to disable NOELLE's callgraph integration with SVF as well @Simone
- [x] LoopDependenceInfo
  `std::vector<LoopStructure *> *getLoopStructures(void);`
  `LoopDependenceInfo *getLoop(LoopStructure *loop`
From LoopDependenceInfo object, invokes:
`SCCDAGAttrs *getSCCManager(void) const;`
  This gets better PDG and SCCDAG than building ourselves.
- [x] SCCManger: create SCCDAG from the optimistic version of the loop DG @Simone
   - [ ] Test @Ziyang
- [x] NOELLE builds the full program PDG, should build loop instead @Simone

### Induction Variables
@Ziyang

- [x] Use NOELLE's

### Loops
@Ziyang

- LoopStructure to replace GimmeLoop and ModuleLoop

### Profilers
@Ziyang/Yebin

- [ ] Decouple the profilers from CPF.

### DbgClean
@Ziyang

- [x] Look into NOELLE's metadata clean
- [ ] Removed from CPF
- Need to add cleaning debug symbols as a function as NOELLE's metadata clean
- NOELLE's metadata clean has the problem of not removing the root to the profiling info

### Metadata (namer)
@Ziyang @Yian

- [ ]Replace with NOELLE's metadata manager

### Devirt and ExternalCallProm

- Merge with devirtualizer

### Graph Algorithms
@Ziyang

- [x] Check the usage in CPF (ebk is used in selector; EdmondsKarp is used in PSDSWPCritic)
- Merge with NOELLE

### LAMP and PointsToProfiler
@Yebin

- [x] Should get replaced by SLAMP, in its own repository

### Redux
@Brian/Simone

- CPF keeps profile-guided reduction only
- Use NOELLE's static reduction
   - Moving non-speculative functionalities from CPF to NOELLE @Susan

### Utilities
@Ziyang: CPF ones

- Check each one in CPF and SCAF, check users
