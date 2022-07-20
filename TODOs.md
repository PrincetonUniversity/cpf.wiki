## NOELLE

### Make process
@Simone

- generate top-level Makefile and CMakefile

### Inlining
@Simone

- A new design with engine and protocols from the clients.
- Compute all options in one pass and the client decides on the subset.


## CPF

### PDG
@Ziyang

- Switch to NOELLE's PDG (`-noelle-disable-pdg-svf`)
- LoopDependenceInfo
  `std::vector<LoopStructure *> *getLoopStructures(void);`
  `LoopDependenceInfo *getLoop(LoopStructure *loop`
From LoopDependenceInfo object, invokes:
`SCCDAGAttrs *getSCCManager(void) const;`
  This gets better PDG and SCCDAG than building ourselves.

### Induction Variables
@Ziyang

- Use NOELLE's

### Loops

- LoopStructure to replace GimmeLoop and ModuleLoop

### Profilers

Decouple the profilers from CPF.

### DbgClean

- Look into NOELLE's metadata clean

### Metadata (namer)

- Replace with NOELLE's metadata manager

### Devirt and ExternalCallProm

- Merge with devirtualizer

### Graph Algorithms

- Check the usage in CPF
- Merge with NOELLE

### LAMP and PointsToProfiler
@Yebin

- Should get replaced by SLAMP, in its own repository

### Redux

- Profile-guided reduction only
- Use NOELLE's static reduction

### Repl
@Yian

- Merge into NOELLE, maybe clients use them differently

### Utilities

- Check each one in CPF and SCAF, check users
