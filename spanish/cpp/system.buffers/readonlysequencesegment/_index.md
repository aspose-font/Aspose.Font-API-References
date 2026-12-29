---
title: "System::Buffers::ReadOnlySequenceSegment clase"
linktitle: "ReadOnlySequenceSegment"
second_title: "Aspose.Font para C++"
description: "System::Buffers::ReadOnlySequenceSegment clase. Representa un nodo de lista enlazada que contiene un único segmento de memoria contiguo que participa en una ReadOnlySequence<T> de varios segmentos en C++."
type: docs
weight: 800
url: /es/cpp/system.buffers/readonlysequencesegment/
---
## ReadOnlySequenceSegment class


Representa un nodo de lista enlazada que contiene un único segmento de memoria contiguo que participa en una [ReadOnlySequence<T>](../readonlysequence/) de varios segmentos.

```cpp
template<typename T>class ReadOnlySequenceSegment : public System::Object
```


| Parámetro | Descripción |
| --- | --- |
| T | El tipo de elementos que contiene el segmento. |
## Métodos

| Método | Descripción |
| --- | --- |
| [get_Memory](./get_memory/)() const | Obtiene la memoria contigua que posee este segmento. |
| [get_Next](./get_next/)() const | Obtiene el siguiente segmento en la secuencia. |
| [get_RunningIndex](./get_runningindex/)() const | Obtiene el índice del primer elemento de este segmento dentro de la secuencia completa. |
| [ReadOnlySequenceSegment](./readonlysequencesegment/)() | Construye un segmento vacío. |
| explicit [ReadOnlySequenceSegment](./readonlysequencesegment/)(const ReadOnlyMemory\<T\>\&) | Construye un segmento que envuelve el bloque de memoria proporcionado. |
| [set_Memory](./set_memory/)(const ReadOnlyMemory\<T\>\&) | Establece la memoria contigua que posee este segmento. |
| [set_Next](./set_next/)(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&) | Establece el siguiente segmento en la secuencia. |
| [set_RunningIndex](./set_runningindex/)(int64_t) | Establece el índice del primer elemento de este segmento dentro de la secuencia completa. |

## Ver también

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
