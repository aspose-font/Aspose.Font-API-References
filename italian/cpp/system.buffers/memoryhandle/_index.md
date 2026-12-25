---
title: "Classe System::Buffers::MemoryHandle"
linktitle: "MemoryHandle"
second_title: "Aspose.Font per C++"
description: "Classe System::Buffers::MemoryHandle. Rappresenta un handle a un blocco di memoria in C++."
type: docs
weight: 500
url: /it/cpp/system.buffers/memoryhandle/
---
## MemoryHandle class


Rappresenta un handle a un blocco di memoria.

```cpp
class MemoryHandle : public System::IDisposable,
                     public System::Details::BoxableObjectBase
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [ASPOSECPP_VALUE_TYPE_IMPLEMENTS_INTERFACES](./asposecpp_value_type_implements_interfaces/)() |  |
| virtual [Dispose](./dispose/)() | Rilascia le risorse detenute dal handle di memoria. |
| [get_Pointer](./get_pointer/)() const | Restituisce il puntatore di memoria grezzo associato a questo handle. |
| [MemoryHandle](./memoryhandle/)(void *) | Inizializza una nuova istanza del tipo [MemoryHandle](./). |
## Osservazioni


Questo tipo valore avvolge un puntatore di memoria grezzo e fornisce un'astrazione di handle eliminabile. Viene utilizzato per rappresentare la proprietà di una regione di memoria nelle API relative ai buffer. La gestione reale della memoria (allocazione e deallocazione) non è eseguita da questo tipo. Tutti gli oggetti sono non spostabili in C++, quindi mantiene semplicemente un puntatore al blocco di memoria.
## Vedi anche

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
