---
title: "System::ReadOnlyMemory classe"
linktitle: "ReadOnlyMemory"
second_title: "Aspose.Font per C++"
description: "System::ReadOnlyMemory classe. Rappresenta un segmento di memoria di sola lettura supportato da un array in C++."
type: docs
weight: 6000
url: /it/cpp/system/readonlymemory/
---
## ReadOnlyMemory class


Rappresenta un segmento di memoria di sola lettura supportato da un array.

```cpp
template<typename T>class ReadOnlyMemory : public System::Details::MemoryCore<T>
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| static [get_Empty](./get_empty/)() | Ottiene un'istanza vuota di [ReadOnlyMemory](./). |
| [get_Span](./get_span/)() const | Ottiene uno span di sola lettura che rappresenta la memoria corrente. |
| [Slice](./slice/)(int32_t, int32_t) const | Crea una porzione della memoria di sola lettura corrente. |
| static [to_ReadOnlyMemory](./to_readonlymemory/)(const ArrayPtr\<T\>\&) | Crea un'istanza di [ReadOnlyMemory](./) dall'array specificato. |
| [ToString](./tostring/)() const | Converte la memoria di sola lettura di caratteri in una rappresentazione stringa. |
| [ToString](./tostring/)() const | Converte la normale memoria di sola lettura in una rappresentazione stringa. |
## Osservazioni


Espone uno span di sola lettura sull'area dell'array e supporta il slicing.
## Vedi anche

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
