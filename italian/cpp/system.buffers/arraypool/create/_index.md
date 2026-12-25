---
title: "System::Buffers::ArrayPool::Create metodo"
linktitle: "Create"
second_title: "Aspose.Font per C++"
description: "Metodo System::Buffers::ArrayPool::Create. Crea una nuova istanza del pool con opzioni di configurazione personalizzate in C++."
type: docs
weight: 400
url: /it/cpp/system.buffers/arraypool/create/
---
## ArrayPool::Create method


Crea una nuova istanza di pool con opzioni di configurazione personalizzate.

```cpp
static SharedPtr<ArrayPool<T>> System::Buffers::ArrayPool<T>::Create(int32_t maxArrayLength, int32_t maxArraysPerBucket)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| maxArrayLength | int32_t | La lunghezza massima dell'array che può essere messa in pool. |
| maxArraysPerBucket | int32_t | Il numero massimo di array conservati in ogni bucket. |

### ReturnValue

Un [ArrayPool](../) con la configurazione specificata.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ArrayPool](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
