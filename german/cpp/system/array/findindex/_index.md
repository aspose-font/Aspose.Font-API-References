---
title: "System::Array::FindIndex method"
linktitle: "FindIndex"
second_title: "Aspose.Font für C++"
description: "System::Array::FindIndex method. Durchsucht das angegebene Array nach dem ersten Element, das die Bedingungen des angegebenen Prädikats in C++ erfüllt."
type: docs
weight: 5500
url: /de/cpp/system/array/findindex/
---
## Array::FindIndex method


Sucht das erste Element im angegebenen Array, das die Bedingungen des angegebenen Prädikats erfüllt.

```cpp
static int System::Array<T>::FindIndex(System::ArrayPtr<T> arr, System::Predicate<T> match)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arr | System::ArrayPtr\<T\> | System::Predicate\<T\> |
| Ein Prädikat, das die Bedingungen definiert, gegen die Array-Elemente abgeglichen werden sollen | Kopie des ersten Elements im Array, das die durch das Prädikat definierten Bedingungen erfüllt, andernfalls der Standardwert des Typs T | Methode System::Array::GetUpperBound |

### ReturnValue

Der Index des ersten Elements im Array, das die durch das Prädikat definierten Bedingungen erfüllt, andernfalls -1

## Siehe auch

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [Predicate](../../predicate/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
