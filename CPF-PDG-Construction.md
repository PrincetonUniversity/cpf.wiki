## High-Level View
- RemedSelector inherits ModulePass and Selector
- Selector computerVertices (get module loops)
- Selector calls PDGBuilder
  - Selector inherits UpdateOnClone (an interface which allows analysis to be updated when cloning functions)
- 



Inside [PDGBuilder](https://github.com/PrincetonUniversity/cpf/blob/master/liberty/lib/Speculation/PDGBuilder.cpp#L52), we first created a PDG of the loop of Interest by using NOELLE [constructor](https://github.com/scampanoni/noelle/blob/master/src/core/pdg/src/PDG.cpp#L59). 
* This PDG only consists of nodes representing basic blocks of the loop

------------------PDG with no Edges--------------------------------------
 
Then inside of the same [function](https://github.com/PrincetonUniversity/cpf/blob/master/liberty/lib/Speculation/PDGBuilder.cpp#L52), PDGBuilder queries SCAF to add intra/loop-carried edges to the PDG.
* First [construct memory edges](https://github.com/PrincetonUniversity/cpf/blob/master/liberty/lib/Speculation/PDGBuilder.cpp#L419) using [constructEdgesFromMemory](https://github.com/PrincetonUniversity/cpf/blob/master/liberty/lib/Speculation/PDGBuilder.cpp#L59). This is done in [NOELLE](https://github.com/PrincetonUniversity/SCAF/blob/v9.0.1/lib/MemoryAnalysisModules/LoopAA.cpp).
* Then [add speculative modules](https://github.com/PrincetonUniversity/cpf/blob/master/liberty/lib/Speculation/PDGBuilder.cpp#L78) to LoopAA stack, and query [Remediator](https://github.com/PrincetonUniversity/cpf/blob/master/liberty/lib/Orchestration/Remediator.cpp#L141) to annotate memory dependences with remedies. This is done in CPF/Remediators. 
* Then construct [control dependence edges](https://github.com/PrincetonUniversity/cpf/blob/master/liberty/lib/Speculation/PDGBuilder.cpp#L256), [live-in/outs](https://github.com/PrincetonUniversity/cpf/blob/master/liberty/lib/Speculation/PDGBuilder.cpp#L152). This is done in CPF/PDGBuilder.

-----------------PDG with edges added by SCAF and CPF, but some memory edges removed by SCAF------------------

Next, this PDG is further annotated by other remediators such as Control Spec, Mem Spec, and Mem versioning (currently enabled in [getRemediator](https://github.com/PrincetonUniversity/cpf/blob/master/liberty/lib/Orchestration/Orchestrator.cpp#L26)). This is done in CPF. This is where LDI (NOELLE API) was intended to be added in CPF (in [Selector](https://github.com/PrincetonUniversity/cpf/blob/master/liberty/lib/Speculation/Selector.cpp#L212), for some remediators like IV detection and reduction. However, constructing LDI requires a PDG that has [no edges added](https://github.com/scampanoni/noelle/blob/master/src/core/loops/src/LoopDependenceInfo.cpp#L85), but our PDG has already added edges and removed some with SCAF at this point.