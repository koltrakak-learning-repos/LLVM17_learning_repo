# Debugging from the command-line

Assertions need to be enabled

- shows the SDAG (textually) after each stage (initial, optimized, legalized, selected)
    - `llc -mtriple=myRiscv -debug-only=isel test.ll`
    - more detail on a single stage
        - `llc -mtriple=myRiscv -debug-only=legalize-types test.ll`
        - `llc -mtriple=myRiscv -debug-only=dagcombine test.ll`
- machine IR after every pass (regalloc, prologue/epilogue, ...)
    - `llc -mtriple=myRiscv -print-after-all test.ll`
    - stop at a specific point and dump MIR
        - `llc -mtriple=myRiscv -stop-after=finalize-isel test.ll -o -`

## Graphical DAGs

(needs graphviz)

Ogni opzione mostra il DAG **prima** della fase indicata. In altre parole, per vedere il risultato di una fase bisogna selezionare l'opzione successiva

Generalità:

- posso specificare più opzioni nello stesso comando per far si che si aprano più grafici contemporaneamente
- `-filter-view-dags=<nome>` permette di mostrare solamente il grafico del BB filtrato. Utile con funzioni con più BB dato che altrimenti si aprono tanti grafici

### Grafici relativi al SelectionDAG

- `-view-dag-combine1-dags`	
    - Il DAG iniziale, appena costruito da SelectionDAGBuilder, prima del primo DAGCombine. 
    - **NB**: Qui compaiono CopyFromReg (argomenti) e RISCVISD::RET_FLAG (ret) prodotti da LowerFormalArguments/LowerReturn.
- `-view-legalize-types-dags`
    - Il DAG dopo il primo combine, prima della type legalization.
- `-view-dag-combine-lt-dags`	
    - Il DAG dopo la type legalization, prima del combine successivo (“lt” = legalize types). 
    - I tipi illegali (es. i64) sono già stati spezzati.
- `-view-legalize-dags`	
    - Il DAG prima della operation legalization (qui entrano in gioco Expand/Promote/Custom).
- `-view-dag-combine2-dags`	
    - Il DAG dopo la operation legalization, prima del terzo combine. 
    - Per vedere il risultato di LowerOperation è questo.
- `-view-isel-dags`	
    - Il DAG legalizzato e ottimizzato, in ingresso all’instruction selection. 
    - Il nome dice “as they are selected”, ma è il DAG prima della selezione.
- `-view-sched-dags`	
    - Il DAG dopo l’isel, con nodi di tipo MachineSDNode, prima dello scheduling. 
    - È l’unico che mostra il risultato del pattern matching.

### Grafici relativi a scheduling

- `-view-sunit-dags`	
    - Il grafo di dipendenze dello scheduler (SUnit) costruito a partire dal DAG selezionato. 
- `-view-misched-dags`
    - il grafo del MachineScheduler (lavora su MachineInstr (post-isel) e non su SDNode). 
- `-view-edge-bundles`
    - gli edge bundle usati dal greedy register allocator (spill placement). 
    - Riguarda il CFG, non i singoli DAG.

# LLDB

RelWithDebugInfo effettivamente causa abbastanza confusione durante lo stepping

Molto utile avere un call stack per orientarsi all'interno di llvm

Non so perchè ma nella watch window bisogna prefissare le espressioni con '/nat' affinchè vengano valutate

## dump()

Almost everything in LLVM has a dump() method. Definitely anything descending from Value, which includes Instruction, BasicBlock, Function, and even metadata (MDNode)

Open the Debug Console and use expr or e:

- expr CurDAG->dump()      # whole DAG (in SelectionDAGISel methods)
- expr N->dump()           # a single node
- expr N->dumpr()          # node and its operands recursively
- expr MF->dump()          # MachineFunction (after isel)
- expr MI->dump()          # a MachineInstr
- expr F.dump()            # LLVM IR function

## LLDB from CLI

**NB**: usare lldb da cli è principalmente utile per visualizzare grafi (impossibile far funzionare questa funzionalità da vscode)

- usa -- per spezzare l'invocazione di lldb con l'invocazione del programma da debuggare
    - e.g: `bin/lldb -- bin/llc -mtriple=myRiscv  ../llvm/test/CodeGen/MyRV/alu32.ll`

- `breakpoint set -f MyRISCVISelLowering.cpp -l 87`
    - per settare un breakpoint in una linea di un file
    - `breakpoint list`
        - per listare i breakpoint settati
- `run / r`
    - == continue == F5
- `next / n`
    - == step == F10
    - TODO: aggiungi le altre modalità di stepping
- `list` / `l`
    - lista un pezzo del programma
- `expr / e <expr>`
    - evaluate an expression
    - espressioni particolarmente utili sono: `e x.dump()` ed `e x.viewGraph()/viewCFG()/...`
    - NB: non so bene cosa significhi ma a quanto pare: "The only real limitation is that you must have #include'd the headers for things you wish to work with, otherwise it probably won't have the full definition of the classes"

# generalità e altre risorse

When working with LLVM IR a useful feature is being able to map llvm instructions back to the source code they came from: https://bholt.org/posts/llvm-debugging.html 

documentazione: https://llvm.org/docs/DebuggingLLVM.html