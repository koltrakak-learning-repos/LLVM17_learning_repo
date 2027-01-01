# cast / dynamic_cast / isa

# Value

A value represents data at runtime (and it is associated with a type known at compile-time) whereas types model compile-time information about values

Complementary to this, attributes attach compile-time information to operations

# ArrayRef

Un ArrayRef<T> è essenzialmente

```C++
const T *data;
size_t size;
```

Per convenzione, nelle librerie LLVM/MLIR si preferisce ArrayRef<T> quando

- la funzione non modifica il contenitore
- non importa quale il contenitore viene utilizzato (vector, set, ...)
  - posso iterare con un for each un'arrayRef e basta

Ad esempio:

```C++

SinkInfo classifySink(ArrayRef<ReductionLevel> chain)

anziché

SinkInfo classifySink(const SmallVector<ReductionLevel> &chain)
```

# ValueRange / TypeRange

This class provides an abstraction over the different types of ranges (as in foreach-able ranges) over Values.

- rappresenta una **view** (i.e. **non-owning**) su una sequenza di Value
  - siccome è non-owning non è consentito modificare gli elementi
- può quindi rappresentare:
  - OperandRange
  - ResultRange
  - ArrayRef<...>
  - un singolo Value
  - ...
- ValueRange nasconde queste differenze dietro un'unica interfaccia iterabile, 
  - in many cases, this prevents the need to explicitly materialize a SmallVector
- this class should be used in places that are not suitable for a more derived type (e.g. ArrayRef)
  - ArrayRef<...> richiede un array contiguo di puntatori/wrapper Value in memoria. 
  - Se hai un OperandRange non puoi passarlo come ArrayRef<Value> a costo zero senza costruire un vettore temporaneo.


# SmallVector

```C++
llvm::SmallVector<mlir::Value, 4> ubs;
```

Il secondo template argument specifica il numero di elementi che stanno nel buffer interno allocato sullo stack. Se si riesce a dare una dimensione appropriata si evitano allocazioni sull'heap in caso si ecceda la sua dimensione.

# success() / failure() / LogicalResult

# NotifyMatchFailure()

ritorna comunque failure, ma non è più un fallimento silenzioso come se si usa failure()

eseguendo con i flag di debug vedi il messaggio di fallimento

# ::get

# replaceOp() / replaceOpWithNewOp<>()

metodi dei rewriter che sostituiscono una op con un'altra aggiustando anche gli usi della vecchia op

differiscono in quanto il primo richiede che la new-op sia già stata creata mentre la seconda crea anche la new-op
