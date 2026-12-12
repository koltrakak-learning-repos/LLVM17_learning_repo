# codegen steps overview

In questo file prenderò degli appunti riguardanti le fasi che llvm attraversa per passare da llvm-ir a assembly per il mio target

## Fase 1 - TargetMachine registration

The derived class `MyRISCVTargetMachine` is the the primary interface between the backend and other llvm tools

- it represent a target architecture and its compilation configuration
- coordina l'integrazione del tuo backend nel target-indipendent code generator di llvm
    - It creates and owns a number of objects used throughout the code generator (e.g. MyRISCVSubtarget, e a catena i vari instrInfo, registerInfo, ecc.). Many of the backend classes access one or more of these objects via pointers
    - it also registers the instruction selection pass into the pass registry (and optionally a number of additional backend-specific passes)

`MyRISCVSubtarget` is a bundle that owns the per-target objects the generic code asks for: InstrInfo, RegisterInfo, FrameLowering and TargetLowering, ecc.

- The Subtarget describes the particular implementation of the architecture
    - For example, two RISC-V processors might support different instruction extensions
    - The Subtarget is where LLVM obtains information about:
        - Available instruction features
        - CPU-specific properties
        - Register and instruction information
        - Target lowering configuration
-  The generic passes only ever do MF.getSubtarget().getX(), so everything is reached through the subtarget

## Fase 2 - Instruction selection

The majority of the code that lowers LLVM-IR into a SelectionDAG is target indipendent, because LLVM-IR contains operations that are relatively independent of the target architecture.

- A generic component called `SelectionDAGBuilder` translates LLVM-IR instructions into generic SelectionDAG nodes

However, LLVM cannot assume that every architecture implements every operation in exactly the same way. Thus we need to implement a few hooks to influence this process. These are defined by the TargetLowering interface, which allows your backend to specify how generic LLVM operations should be represented and legalized for your architecture.

`MyRISCVISelLowering.cpp` provides target-specific rules that influence how this translation and subsequent legalizations happen. Importantly, legalization can also involve:

- Type legalization: handling unsupported value types.
- Operation legalization: handling unsupported operations.
- Custom lowering: invoking target-specific lowering routines.

For example, suppose your architecture doesn't support i64 arithmetic natively. LLVM might need to split an i64 addition into multiple i32 operations.

```
- setOperationAction(ISD::ADD, MVT::i32, Legal);
    - ADD i32: this operation is directly supported.
- setOperationAction(ISD::ADD, MVT::i64, Expand);
    - ADD i64: this operation must be expanded.
- setOperationAction(ISD::MUL, MVT::i32, Expand);
    - MUL i32: this operation must be expanded into other operations.
```

Other actions may be:

- Custom: require target-specific lowering (dag2dag rewrite immagino)
- Promoted: converted to a wider type

The legalization machinery consults these rules and transforms the DAG accordingly

Due metodi importanti implementati da ISelLowering per la gestione delle funzioni durante la costruzione del dag iniziale (prima di qualsiasi legalizzazione) sono:

- LowerFormalArguments
- LowerReturn

Questi metodi si occupano di tradurre le calling convention dell'architettura in operazioni (magari custom)rappresentabili nel SelectionDAG. LLVM non può implementarle genericamente perché non esiste una convenzione universale per passare gli argomenti.

Lowering also handles other target-specific aspects, such as:

- Return instructions
- Branches
- Memory operations
- Addressing modes
- Special target-specific operations

La logica di instruction selection è definita in `MyRISCVISelDAGToDAG.cpp`. Qui definiamo il passo di isel specifico del backend in considerazione.

Più nel dettaglio si ha che MyRISCVISelDAGToDAG più che altro invoca codice generato da tablegen dai pattern definiti in `MyRISCVInstrInfo.td`. RISCVISelDAGToDAG implementa logica di isel custom solamente quando questi pattern sono insufficienti

## Fase 3 - Instruction scheduling

// TODO: ...

## Fase 4 - Register allocation and frame lowering

After isel we have a MachineFunction full of virtual registers. These passes run next, mostly generic code that asks your target for information:

- Register allocation 
    - is fully generic
    - It relies on `MyRISCVRegisterInfo.td` and on `MyRISCVRegisterInfo::getReservedRegs()`, which marks registers it must never allocate (zero, ra, sp, ...)
    - `MyRISCVCallingConv.td` interagisce in questa fase definendo quali registri vengono utilizzati come argomenti/valori di ritorno a/da funzione, e i caller/callee saved registers

- Prologue/epilogue insertion 
    - calls `MyRISCVFrameLowering::emitPrologue/emitEpilogue`, which adjust sp and set up the stack frame. 
    - It also calls `MyRISCVRegisterInfo::eliminateFrameIndex`, which replaces abstract frame-index operands with concrete sp+offset

## Fase 5 - Emission: AsmPrinter and MC lowering

The last step turns MachineInstrs into MCInsts, and then assembly text or an object file.

`MyRISCVAsmPrinter::EmitInstruction` is called for each MachineInstr and is responsible for the MI -> assembly/machine code translation

- It calls the lowering function in `MyRISCVMCInstLower.cpp`, which converts each MI into an equivalent MCInst
- Then the the MCInsts go to a Streamer, an interface that deals with the translation to assembly/binary code
    - With -filetype=asm, the instruction printer prints it using the AsmString from InstrInfo.td
    - With -filetype=obj, the code emitter encodes it using the encoding fields from the same def
