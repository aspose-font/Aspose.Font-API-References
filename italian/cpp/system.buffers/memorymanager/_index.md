---
title: "Classe System::Buffers::MemoryManager"
linktitle: "MemoryManager"
second_title: "Aspose.Font per C++"
description: "Classe System::Buffers::MemoryManager. Fornisce un'astrazione per la gestione dei blocchi di memoria in C++."
type: docs
weight: 600
url: /it/cpp/system.buffers/memorymanager/
---
## MemoryManager class


Fornisce un'astrazione per la gestione dei blocchi di memoria.

```cpp
template<typename T>class MemoryManager : public System::IDisposable
```


| Parametro | Descrizione |
| --- | --- |
| T | Il tipo di elementi nella memoria. |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Dispose](./dispose/)() override | Disposa il gestore della memoria e rilascia tutte le risorse che detiene. |
| virtual [get_Memory](./get_memory/)() | Restituisce un [Memory<T>](../../system/memory/). |
| virtual [GetSpan](./getspan/)() | Restituisce uno span che avvolge la memoria sottostante. |
| virtual [Pin](./pin/)(int32_t) | Restituisce un handle alla memoria che è stata fissata in modo che il suo indirizzo possa essere ottenuto. |
| virtual [Unpin](./unpin/)() | Indica che la memoria può essere spostata nuovamente; rimuove il fissaggio della memoria precedentemente fissata. |

## Vedi anche

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
