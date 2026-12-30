---
title: "System::Memory classe"
linktitle: "Memory"
second_title: "Aspose.Font per C++"
description: "System::Memory classe. Rappresenta un segmento di memoria mutabile supportato da un array in C++."
type: docs
weight: 5000
url: /it/cpp/system/memory/
---
## Memory class


Rappresenta un segmento di memoria mutabile supportato da un array.

```cpp
template<typename T>class Memory : public System::Details::MemoryCore<T>
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [CopyTo](./copyto/)(const Memory\&) | Copia il contenuto di questa memoria nella memoria di destinazione. |
| static [get_Empty](./get_empty/)() | Restituisce un'istanza vuota di [Memory](./). |
| [get_Span](./get_span/)() const | Restituisce uno span che rappresenta la memoria corrente. |
| [operator ReadOnlyMemory< T >](./operatorreadonlymemory_t_/)() const | Converte implicitamente [Memory](./) in [ReadOnlyMemory](../readonlymemory/). |
| [Slice](./slice/)(int32_t, int32_t) const | Crea una slice della memoria corrente. |
| static [to_Memory](./to_memory/)(const ArrayPtr\<T\>\&) | Crea un'istanza di [Memory](./) dall'array specificato. |
| [ToString](./tostring/)() const | Converte la memoria di caratteri in una rappresentazione stringa. |
| [ToString](./tostring/)() const | Converte la memoria ordinaria in una rappresentazione stringa. |
| [TryCopyTo](./trycopyto/)(const Memory\&) | Tenta di copiare il contenuto di questa memoria nella memoria di destinazione. |
## Osservazioni


Espone uno span sull'area dell'array e supporta lo slicing e la copia.
## Vedi anche

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
