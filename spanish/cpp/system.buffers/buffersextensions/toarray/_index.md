---
title: "System::Buffers::BuffersExtensions::ToArray método"
linktitle: "ToArray"
second_title: "Aspose.Font para C++"
description: "System::Buffers::BuffersExtensions::ToArray método. Copia los elementos de la ReadOnlySequence dada a una matriz recién asignada en C++."
type: docs
weight: 200
url: /es/cpp/system.buffers/buffersextensions/toarray/
---
## BuffersExtensions::ToArray method


Copia los elementos de la [ReadOnlySequence](../../readonlysequence/) dada a una matriz recién asignada.

```cpp
template<typename T> static SharedPtr<Array<T>> System::Buffers::BuffersExtensions::ToArray(const ReadOnlySequence<T> &sequence)
```


| Parámetro | Descripción |
| --- | --- |
| T | El tipo de elementos. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| secuencia | const ReadOnlySequence\<T\>\& | La secuencia cuyos elementos se copian. |

### ReturnValue

Una nueva matriz que contiene una copia de los elementos en la secuencia.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Array](../../../system/array/)
* Class [ReadOnlySequence](../../readonlysequence/)
* Class [BuffersExtensions](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
