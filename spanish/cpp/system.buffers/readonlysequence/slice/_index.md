---
title: "Método System::Buffers::ReadOnlySequence::Slice"
linktitle: "Slice"
second_title: "Aspose.Font para C++"
description: "Método System::Buffers::ReadOnlySequence::Slice. Crea una porción de la secuencia definida por una posición de inicio y fin en C++."
type: docs
weight: 1400
url: /es/cpp/system.buffers/readonlysequence/slice/
---
## ReadOnlySequence::Slice(const SequencePosition\&, const SequencePosition\&) const method


Crea una porción de la secuencia definida por una posición de inicio y fin.

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(const SequencePosition &start, const SequencePosition &end) const
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| start | const SequencePosition\& | La posición del primer elemento de la porción. |
| end | const SequencePosition\& | La posición inmediatamente después del último elemento de la porción. |

### ReturnValue

Un [ReadOnlySequence](../) que representa el subrango solicitado.

## Ver también

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::Slice(int64_t) const method


Crea una porción de la secuencia que comienza en el desplazamiento dado.

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(int64_t start) const
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| start | int64_t | El desplazamiento del primer elemento de la porción. |

### ReturnValue

Un [ReadOnlySequence](../) que representa el subrango solicitado.

## Ver también

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::Slice(int64_t, int64_t) const method


Crea una porción de la secuencia definida por un inicio y una longitud.

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(int64_t start, int64_t length) const
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| start | int64_t | El desplazamiento del primer elemento de la porción. |
| longitud | int64_t | El número de elementos en la porción. |

### ReturnValue

Un [ReadOnlySequence](../) que representa el subrango solicitado.

## Ver también

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
