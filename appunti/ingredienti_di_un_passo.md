Passes in LLVM, much like in any other conventional compiler, have as their purpose to do a pass over the code and apply a specific transformation. For example, one pass might be responsible for eliminating dead code, while another pass might be responsible for replacing a call to a function with the body of the function itself.

This design has many benefits, one of them being the **separation of concerns**. Each pass is responsible for applying one and only one transformation, while it allows us to compose multiple of such passes to achieve a complex transformation result.

**But, it is not always profitable to apply a transformation even if it is possible**. For instance, it is usually not profitable to replace all function calls with their bodies, as it is usually not profitable to distribute all loops. This implies that we have to somehow take profitability into account when we apply a transformation.

Consider for example the case of loop distribution. We have to perform two actions. The first is deciding whether distributing encountered loops is profitable and which instructions we should extract. This involves reasoning like "I see a loop-carried dependence, so maybe I can put that in its own loop, which will enable parallelization". In a different loop, the reasoning for splitting might be different.

If the first action decides that we should in fact extract some instructions, a second action is triggered. This action is responsible for actually changing the code and it involves "creating a new loop, copying some instructions to the new loop, deleting these same instructions from the original loop" etc.

The point here is that the code which implements the first action and that which implements the second are wildly different. Not only do they serve distinct purposes, but also their implementation requires a different arsenal of knowledge.

Riassumendo:

- un passo prima fa un'analisi di profitability
- e poi applica la trasformazione
