# Operations

the set of operations in MLIR is extensible.

Operations are modeled using a small set of concepts, enabling operations to be reasoned about and manipulated generically. These concepts are:

- A name for the operation.
- A list of SSA operand values.
- A list of attributes.
- A list of types for result values.
- A source location for debugging purposes.
- A list of successors blocks (for branches, mostly).
- A list of regions (for structural operations like functions).

## Opaque API

MLIR può manipolare IR anche senza conoscere il significato delle operazioni scritte al suo interno

- Opaque = il compilatore non conosce il significato dell'operazione

MLIR distingue due livelli:

**Operazioni registrate**: quando registri un dialect e le sue operazioni

MLIR conosce:

- quanti operandi
- quanti risultati
- quali tipi sono validi
- se è terminator
- eventuali verifiche

E può fare:

- parsing dal mlir text
- verifiche semantiche
- trasformazioni
- analisi

**Operazioni non registrate (opaque)**

Se il dialect non è registrato, MLIR vede solo la forma sintattica, ad esempio:

"toy.transpose"

Per MLIR è semplicemente:

operation name = "toy.transpose"
operands = (...)
results = (...)
attributes = {...}

This is because **IR elements can always be reduced to the above fundamental concepts**

Non conosce:

- cosa fa
- se è valida
- quali tipi dovrebbe avere
- quanti operandi dovrebbe avere

È una scatola nera.

Quindi "Opaque API" significa: **MLIR può rappresentare e manipolare operazioni senza sapere cosa fanno.**

## Context e registrazione dei dialetti e passi

Qua sotto aggiungiamo dei dialetti ad un DialectRegistry in maniera tale da renderli noti ad un MLIRContext.

```
mlir::DialectRegistry registry;
registerAllDialects(registry);
registry.insert<mlir::ppu::PPUDialect>();
```

**MLIRContext** è l'oggetto che contiene lo stato runtime di una specifica istanza di MLIR.

Dentro un context vivono, tra le altre cose:

- loaded dialects
- uniqued types
- uniqued attributes
- MLIR operations
- dialect registry

Il punto importante è: **un dialect registrato non è necessariamente un dialect caricato nel contesto**

Il DialectRegistry è un catalogo di dialect disponibili (e di estensioni associate). Quando fai:

```
mlir::DialectRegistry registry;
registerAllDialects(registry);
registry.insert<mlir::ppu::PPUDialect>();
```

non stai ancora creando un PPUDialect. Stai dicendo: "Se qualcuno vuole usare PPUDialect, questa è la classe che sa come crearlo."

### perché bisogna registrare i dialect?

Immagina che il file input contenga:

```
module {
  %0 = arith.constant 42 : i32
}
```

Il parser vede: arith.constant, e deve sapere che cos'è arith. Il registry gli permette di trovare la classe che definisce il dialetto e caricarla nel contesto in maniera tale da conoscere:

- quali operations esistono;
- quali attributes esistono;
- quali types esistono;
- quali interfaces sono associate;
- ecc.

### pass registry

Similmente, anche i passi devono essere registrati in un registro (PassRegistry), altrimenti il tool non è in grado di sapere qual'è la classe che implementa il passo associato al nome fornito da CLI. 

Stavolta, abbiamo un pass registry globale e basta (non c'è bisogno poi neanche di nessun contesto)


                        APPLICATION
                            |
            +---------------+---------------+
            |                               |
            v                               v
    GLOBAL PASS REGISTRY             DialectRegistry
            |                               |
    registerAllPasses()             insert<PPU>()
    ppu::registerPasses()           registerAllDialects()
            |                         addExtension(...)
            |                               |
            v                               v
      "which passes?"                "which dialects and extensions
                                        are available?"
            |                               |
            +---------------+---------------+
                            |
                            v
                      MLIRContext
                            |
                  +---------+---------+
                  |                   |
                  v                   v
            loaded dialects      pass execution
                  |
                  +-- PPU
                  |    |
                  |    +-- interfaces
                  |
                  +-- arith
                  +-- func
                  +-- ...








# Dialect Conversion (i.e lowering)

If not for types, dialect conversion would be essentially the same as a normal pass: you write some rewrite patterns and apply them to the IR. 

In addition to lowering the op, we need to lower the types used and defined by the ops we're converting (e.g. poly.poly<N> type to something like tensor<Nxi32>) because the lowered op doesn't know about the types of the high-level op. 

This is where the type obstacle comes into play. Once you change a specific value's type, say, while lowering an op that produces that value as output, **then all downstream users of that value are still expecting the old type and are technically invalid until they are lowered**. 

MLIR handles this situation with the Dialect Conversion Framework. At a high level, this framework works by:

- lowering ops in a certain sorted order
- converting the types as they go
- and giving the op converters **access to both the original types of each op as well as what the in-progress converted types** look like at the time the op is visited by the framework

NB: Each op-based rewrite pattern is expected to make that op type-legal after it’s visited, but it need not worry about downstream ops (whethere they are users or uses of the op that is being currently converted).

Finally, the dialect conversion framework keeps track of any type conflicts that aren’t resolved, and if any remain at the end of the pass one of two things happens.

- The conversion framework allows one to optionally implement what’s called a **type materializer**, which inserts new intermediate ops that resolve type conflicts.
  - So the first possibility is that the dialect conversion framework uses your type materializer hooks to patch up the IR, and the pass ends successfully.
- If those hooks fail, or if you didn’t define any hooks, then the pass fails and complains that it couldn’t fix the type conflicts.

## Creating a lowering

A lowering has the exact same pass shell as any other rewrite:

```C++
struct PolyToStandard : impl::PolyToStandardBase<PolyToStandard> {
  using PolyToStandardBase::PolyToStandardBase;

  void runOnOperation() override {
    MLIRContext *context = &getContext();
    auto *module = getOperation();
    // implement pass
  }
};
```

The only caveat are the **dependent dialects**:

```
let dependentDialects = [
  "mlir::arith::ArithDialect",
  "mlir::tutorial::poly::PolyDialect",
  "mlir::tensor::TensorDialect",
];
```

In particular, a lowering must depend in this way on **any dialects that contains operations or types that the lowering will create**

- this to ensure that MLIR loads those dialects before trying to run the pass (otherwise MLIR wouldn't know how to create anything).

Lowerings are usually located in `lib/Conversion`

### Conversion Target

A ConversionTarget tells the driver that applies the conversion patterns, what ops need to be rewritten (i.e. converted) as per the lowering. Abbiamo tre categoria di op per un conversion target:

- legali, non c'è bisogno di riscriverle
- illegali, vanno riscritte
- non specificate, dipende dal driver se vanno riscritte o meno

For example, a ConversionTarget allows you to:

- declare an entire dialect as "illegal" **after the lowering is complete**
- declare specific ops as illegal, or even conditionally legal


```C++
void runOnOperation() override {
  MLIRContext *context = &getContext();
  auto *module = getOperation();

  ConversionTarget target(*context);
  // add illegal and legal targets
  target.addLegalDialect<arith::ArithDialect>();
  target.addIllegalDialect<PolyDialect>();
  // ...

  RewritePatternSet patterns(context);
  // add conversion patterns and type converters
  PolyToStandardTypeConverter typeConverter(context);
  // ...
  patterns.add<ConvertAdd>(typeConverter, context)
  // ...

  // kick off the lowering with the partial conversion driver
  if (failed(applyPartialConversion(module, target, std::move(patterns)))) {
    signalPassFailure();
  }
}
```
### kicking off the lowering

Usually we use `applyPartialConversion` instead of the more natural sounding alternative `applyFullConversion` for a silly reason: the error messages are better. 

- If `applyFullConversion` fails, even in debug mode, you don’t get a lot of information about what went wrong. 
- In partial mode, you can see the steps and what type conflicts it wasn’t able to patch up at the end. 

As far as I can tell, partial conversion is a strict generalization of full conversion, and I haven’t found a reason to use `applyFullConversion` ever.

- `applyPartialConversion` fails if an **explicitly illegal** op remains. Doesn't fail if something not marked as illegal remains
- `applyFullConversion` fails if anything other than **explicitly legal** ops remains

Notes:

- the conversion framework applies folding eagerly come il greedy pattern rewriter (e diversamente da custom pass pipelines)
- custom pipelines don't reach a fixed point by default, the conversion framework does. This is a problem when lowering reintroduces ops already lowered before in the pipeline (they won't get lowered again)

## Type converters and conversion patterns

TypeConverter subclasses specify how to convert types

- basically in the constructor we call `addConversion` for each specific type we need to convert 
  - addConversion is a **stateful** call and pushes the conversions in a stack
  - i.e. the type conversion rules are applied from the last one to the first
- the default addConversion([](Type type) { return type; }); signifies “no work needed, this type is legal.” 


```C++
class PolyToStandardTypeConverter : public TypeConverter {
 public:
  PolyToStandardTypeConverter(MLIRContext *ctx) {
    addConversion([](Type type) { return type; });
    addConversion([ctx](PolynomialType type) -> Type {
      int degreeBound = type.getDegreeBound();
      IntegerType elementTy = IntegerType::get(ctx, 32, IntegerType::SignednessSemantics::Signless);
      return RankedTensorType::get({degreeBound}, elementTy);
    });

    // We don't include any custom materialization hooks because this lowering
    // is all done in a single pass. The dialect conversion framework works by
    // resolving intermediate (mid-pass) type conflicts by inserting
    // unrealized_conversion_cast ops, AND ONLY CONVERTING THOSE TO CUSTOM
    // MATERIALIZATIONS IF THEY PERSIST AT THE END OF THE PASS.
    // 
    // In our case, we'd only need to use custom materializations if we split 
    // this lowering across multiple passes.
  }
};
```

NB: By itself this type converter does nothing, because it is only used in conjunction with a specific kind of rewrite pattern, a subclass of OpConversionPattern.


```C++
struct ConvertAdd : public OpConversionPattern<AddOp> {
  using OpConversionPattern::OpConversionPattern;

  LogicalResult matchAndRewrite(AddOp op, OpAdaptor adaptor,
    ConversionPatternRewriter &rewriter) const override 
  {
    // The main thing to notice is that we don’t have to convert 
    // the types ourselves. The conversion framework converted 
    // the operands in advance, put them on the OpAdaptor, and we 
    // can just focus on creating the lowered op.
    arith::AddIOp addOp = rewriter.create<arith::AddIOp>(
      op.getLoc(), adaptor.getLhs(), adaptor.getRhs());
    rewriter.replaceOp(op.getOperation(), addOp.getOperation());

    return success();
  }
};
```

An OpConversionPattern's `matchAndRewrite` method has two new arguments: 

- `OpAdaptor`:
  - **holds the type-converted operands during dialect conversion**
  - Meanwhile, the AddOp argument (same as a normal rewrite pattern) contains the original, un-type-converted operands and results.
  - In this case, it's an alias for AddOp::Adaptor which is part of the generated C++ code
    - It's called "adaptor" because **it uses the table-gen defined names for an op's arguments and results** in the method names, rather than generic getOperand equivalents. 
  - NB: Basically we can match with the op that we want to lower while preserving its old operands, and convert this op inside the conversion pattern by creating the lowered op with the new operands saved in the adaptor

- The `ConversionPatternRewriter` is like a PatternRewriter
  - it has additional methods relevant to dialect conversion, such as **convertRegionTypes* (which is a helper for applying type conversions for ops with nested regions)
    - TODO: ci sono anche helper per la conversione dei prototipi delle funzioni forse, dovrei controllare
  - All modifications to the IR must go through the ConversionPatternRewriter!
    - it's this special kind of rewriter that populates the OpAdaptors with the new operands.
    - when replacing an op with a new one using this rewriter the mapping between new value and old value gets automatically stored

### builtin.unrealized_conversion_cast

Trying to lower the following IR with the previously exposed type convderter and conversion pattern won't work for the following snippet:

```MLIR
func.func @test_lower_add(%0 : !poly.poly<10>, %1 : !poly.poly<10>) {
  %2 = poly.add %0, %1: !poly.poly<10>
  return
}
```

The pass fails here because of a type conflict between the **function arguments** and the converted add op

```MLIR
func.func @test_lower_add(%arg0: !poly.poly<10>, %arg1: !poly.poly<10>) {
  %0 = builtin.unrealized_conversion_cast %arg1 : !poly.poly<10> to tensor<10xi32>
  %1 = builtin.unrealized_conversion_cast %arg0 : !poly.poly<10> to tensor<10xi32>
  %2 = arith.addi %1, %0 : tensor<10xi32>
  %3 = poly.add %arg0, %arg1 : !poly.poly<10>
  return
}
```

**`builtin.unrealized_conversion_cast`** is the internal stand-in for a type conflict before attempting to use user-defined materialization hooks to fix the conflicts (which we didn’t implement). It's basically a **forced type coercion**. 

From the docs:

```
This operation is only intended to be used to satisfy the temporary intermixing of type systems during the conversion of one type system to another.
```

Basically the `builtin.unrealized_conversion_cast` ops are meant to be temporary ops that resolve mid-conversion-pass type conflicts. These ops should disappear when everything finishes getting converted at the end of the pass. 

- they use the type converters that you specify to know to which type to cast to

In this case though, we're never lowering the function op and converting its arguments! This means that `builtin.unrealized_conversion_cast` ops remain in the IR after the conversion pass finishes, thus making the lowering fail with this error: `failed to legalize unresolved materialization from '!poly.poly<10>' to 'tensor<10xi32>' that remained live after conversion`

- TODO: dovrei capire meglio che cosa fallisce qui. L'operazione non è stata marcata come illegal esplicitamente. Forse il legalizer dopo il passo?


Un passo utile da ricrodare è: **-reconcile-unrealized-casts**

Eliminate unrealized_conversion_cast operations, commonly introduced by **partial dialect conversions**, that transitively convert a value to another value of the same type, that is:

```
%0 = "producer.op"() : () -> !type.A
%1 = unrealized_conversion_cast %0 : !type.A to !type.B
%2 = unrealized_conversion_cast %1 : !type.B to !type.C
%3 = unrealized_conversion_cast %2 : !type.C to !type.A
"consumer.op"(%3) : (!type.A) -> ()
```

### How to resolve 

So at this point we have two options to make the pass succeed:

- Convert the types in the function ops as well.
- Add a custom type materializer to replace the unrealized conversion cast.

Let's leave custom type materializers for later.

NB: Converting the types of structural ops like `func.func` is not immediate. Luckily, MLIR has some TypeConversion helpers:

```C++
...

PolyToStandardTypeConverter typeConverter(context);
patterns.add<ConvertAdd>(typeConverter, context);



populateFunctionOpInterfaceTypeConversionPattern<func::FuncOp>(patterns, typeConverter);
target.addDynamicallyLegalOp<func::FuncOp>([&](func::FuncOp op) {
  return typeConverter.isSignatureLegal(op.getFunctionType()) &&
         typeConverter.isLegal(&op.getBody());
});

populateReturnOpTypeConversionPattern(patterns, typeConverter);
target.addDynamicallyLegalOp<func::ReturnOp>([&](func::ReturnOp op) {
  return typeConverter.isLegal(op); 
});

populateCallOpTypeConversionPattern(patterns, typeConverter);
target.addDynamicallyLegalOp<func::CallOp>([&](func::CallOp op) {
  return typeConverter.isLegal(op); 
});

populateBranchOpInterfaceTypeConversionPattern(patterns, typeConverter);
// TODO: questo è strano ma non ho voglia di esplorare adesso
target.markUnknownOpDynamicallyLegal([&](Operation *op) {
  return isNotBranchOpInterfaceOrReturnLikeOp(op) ||
         isLegalForBranchOpInterfaceTypeConversionPattern(op, typeConverter) ||
         isLegalForReturnOpTypeConversionPattern(op, typeConverter);
});



if (failed(applyPartialConversion(module, target, std::move(patterns)))) {
  signalPassFailure();
}
```

basically you call these helpers that use interfaces to define patterns to support type conversions for all function-looking ops (func/call/return), and all if/then/else-looking ops. 

We just call those helpers and give them our type converter, and it gives us patterns to add to our RewritePatternSet.

abbiamo anche altri helper, e.g. 

- populateSCFStructuralTypeConversions -> Generic patterns that convert SCF dialect ops.

### Materialization hooks for custom type materializers

Custom type materializers are necessary only when type conflicts must persist across multiple passes (**not the usual case**)

- in the poly example we have no trouble lowering all of poly in one pass; that's why we postponed this case

```C++
class PolyToStandardTypeConverter : public TypeConverter {
 public:
  PolyToStandardTypeConverter(MLIRContext *ctx) {
    addConversion([](Type type) { return type; });
    addConversion([ctx](PolynomialType type) -> Type {
      int degreeBound = type.getDegreeBound();
      IntegerType elementTy = IntegerType::get(ctx, 32, IntegerType::SignednessSemantics::Signless);
      return RankedTensorType::get({degreeBound}, elementTy);
    });

    // Convert from a tensor type to a poly type: use from_tensor
    addSourceMaterialization([](OpBuilder &builder, Type type,
                                ValueRange inputs, Location loc) -> Value {
      return builder.create<poly::FromTensorOp>(loc, type, inputs[0]);
    });

    // Convert from a poly type to a tensor type: use to_tensor
    addTargetMaterialization([](OpBuilder &builder, Type type,
                                ValueRange inputs, Location loc) -> Value {
      return builder.create<poly::ToTensorOp>(loc, type, inputs[0]);
    });
  }
};
```


The dialect conversion framework works by resolving intermediate (mid-pass) type conflicts by inserting unrealized_conversion_cast ops. **Only if they persist at the end of the pass** it attempts to convert these unrealized_conversion_cast ops to custom materializations (using the materialization hooks) 

**Conversion Hook signature**:

- OpBuilder &builder: 
  - Positioned at the insertion point where the conversion driver wants the new cast/adapter op created.
- **Type type**: 
  - The desired **output type** of the materialization op you are constructing 
  - (i.e., the type the downstream consumer expects).
- **ValueRange inputs**: 
  - The existing SSA value(s) being adapted. 
  - It is a ValueRange (not a single Value) because a 1-to-N type conversion can map one source type to multiple converted values.
    - NB: inputs[0] assumes a 1-to-1 conversion
      - If your TypeConverter ever splits one type into multiple values (lowering a memref to a descriptor), inputs.size() can be greater than 1 and inputs[0] will silently drop the rest.
- Location loc: 
- Return (Value): 
  - The newly materialized SSA value of type type

The dialect conversion driver calls the materialization hooks automatically whenever a value's current SSA type does not match the type expected at a use site.

**Source vs Target materialization**:

In MLIR's dialect conversion terminology, source means the original (pre-conversion) type and target means the converted (post-conversion) type:

- Source materialization 
  - materialization per adeguarmi ad una source op (i.e. pre-conversion)
    - (converted/target value -> original source type) 
  - Used when a value was replaced with a converted value, but some remaining user still expects the original source type
    - capita quando non abbiamo lowerato l'operazione che usa la definizione (e.g. func.return)
- Target materialization 
  - materialization per adeguarmi ad una target op (i.e. post-conversion)
    - (source/unconverted value -> converted target type): 
  - Used when a conversion pattern expects operands of the target type (according to the TypeConverter), but the available operand still has its original source type (or another mismatched type).
    - capita quando non abbiamo lowerato l'operazione che definisce l'operando (e.g. caso func.func arguments)
