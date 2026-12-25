---
title: "Metodo System::Buffers::ArrayPool::Return"
linktitle: "Invio"
second_title: "Aspose.Font per C++"
description: "Metodo System::Buffers::ArrayPool::Return. Restituisce un buffer precedentemente noleggiato al pool in C++."
type: docs
weight: 300
url: /it/cpp/system.buffers/arraypool/return/
---
## ArrayPool::Return method


Restituisce un buffer precedentemente noleggiato al pool.

```cpp
void System::Buffers::ArrayPool<T>::Return(const ArrayPtr<T> &array, bool clearArray=false)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| array | const ArrayPtr\<T\>\& | Il buffer ottenuto precedentemente da [Rent()](../rent/). |
| clearArray | bool | Se true, il contenuto del buffer viene cancellato prima del pooling. |
## Osservazioni



Gli array la cui lunghezza non corrisponde alla configurazione di questo pool (ad esempio quelli allocati da [Rent()](../rent/) oltre m_maxArrayLength, o provenienti da un altro pool) non vengono inseriti nel pool e sono semplicemente rilasciati dal meccanismo di conteggio dei riferimenti / [GC](../../../system/gc/).

## Vedi anche

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [ArrayPool](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
