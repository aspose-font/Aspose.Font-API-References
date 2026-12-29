---
title: "System::Buffers::ReadOnlySequenceSegment class"
linktitle: "ReadOnlySequenceSegment"
second_title: "Aspose.Font per C++"
description: "Classe System::Buffers::ReadOnlySequenceSegment. Rappresenta un nodo di lista collegata che contiene un singolo segmento di memoria contiguo partecipante a un ReadOnlySequence<T> a più segmenti in C++."
type: docs
weight: 800
url: /it/cpp/system.buffers/readonlysequencesegment/
---
## ReadOnlySequenceSegment class


Rappresenta un nodo di lista collegata che contiene un singolo segmento di memoria contiguo partecipante a un [ReadOnlySequence<T>](../readonlysequence/) a più segmenti.

```cpp
template<typename T>class ReadOnlySequenceSegment : public System::Object
```


| Parametro | Descrizione |
| --- | --- |
| T | Il tipo di elementi contenuti nel segmento. |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [get_Memory](./get_memory/)() const | Ottiene la memoria contigua detenuta da questo segmento. |
| [get_Next](./get_next/)() const | Ottiene il segmento successivo nella sequenza. |
| [get_RunningIndex](./get_runningindex/)() const | Ottiene l'indice del primo elemento di questo segmento all'interno della sequenza complessiva. |
| [ReadOnlySequenceSegment](./readonlysequencesegment/)() | Costruisce un segmento vuoto. |
| explicit [ReadOnlySequenceSegment](./readonlysequencesegment/)(const ReadOnlyMemory\<T\>\&) | Costruisce un segmento che avvolge il blocco di memoria fornito. |
| [set_Memory](./set_memory/)(const ReadOnlyMemory\<T\>\&) | Imposta la memoria contigua detenuta da questo segmento. |
| [set_Next](./set_next/)(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&) | Imposta il segmento successivo nella sequenza. |
| [set_RunningIndex](./set_runningindex/)(int64_t) | Imposta l'indice del primo elemento di questo segmento all'interno della sequenza complessiva. |

## Vedi anche

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
