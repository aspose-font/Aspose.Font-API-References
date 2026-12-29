---
title: "System::Buffers::ReadOnlySequence::TryGet método"
linktitle: "TryGet"
second_title: "Aspose.Font para C++"
description: "System::Buffers::ReadOnlySequence::TryGet método. Recupera el bloque de memoria que contiene la posición dada en C++."
type: docs
weight: 1500
url: /es/cpp/system.buffers/readonlysequence/tryget/
---
## ReadOnlySequence::TryGet method


Recupera el bloque de memoria que contiene la posición dada.

```cpp
bool System::Buffers::ReadOnlySequence<T>::TryGet(SequencePosition &position, ReadOnlyMemory<T> &memory, bool advance) const
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| posición | SequencePosition\& | En la entrada, una posición que identifica un segmento. En la salida, se actualiza a la posición del primer elemento del siguiente segmento (si **advance** es true), o se deja al final de la memoria devuelta en caso contrario. |
| memoria | ReadOnlyMemory\<T\>\& | Cuando este método retorna, contiene el bloque de memoria que comienza en la posición dada. |
| avanzar | bool | Verdadero para avanzar la posición al siguiente segmento después de la lectura. |

### ReturnValue

Verdadero si se encontró un segmento y **memory** fue poblada; de lo contrario, falso.

## Ver también

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
