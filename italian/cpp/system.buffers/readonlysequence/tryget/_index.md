---
title: "System::Buffers::ReadOnlySequence::TryGet method"
linktitle: "TryGet"
second_title: "Aspose.Font per C++"
description: "System::Buffers::ReadOnlySequence::TryGet method. Recupera il blocco di memoria che contiene la posizione fornita in C++."
type: docs
weight: 1500
url: /it/cpp/system.buffers/readonlysequence/tryget/
---
## ReadOnlySequence::TryGet method


Recupera il blocco di memoria che contiene la posizione fornita.

```cpp
bool System::Buffers::ReadOnlySequence<T>::TryGet(SequencePosition &position, ReadOnlyMemory<T> &memory, bool advance) const
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| posizione | SequencePosition\& | In input, una posizione che identifica un segmento. In output, aggiornata alla posizione del primo elemento del segmento successivo (se **advance** è true), altrimenti lasciata alla fine della memoria restituita. |
| memoria | ReadOnlyMemory\<T\>\& | Al termine di questo metodo, contiene il blocco di memoria che inizia nella posizione specificata. |
| avanzare | bool | True per avanzare la posizione al segmento successivo dopo la lettura. |

### ReturnValue

True se è stato trovato un segmento e **memory** è stato popolato; altrimenti, false.

## Vedi anche

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
