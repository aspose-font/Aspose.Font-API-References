---
title: "System::Array::TrueForAll method"
linktitle: "TrueForAll"
second_title: "Aspose.Font für C++"
description: "System::Array::TrueForAll Methode. Bestimmt, ob alle Elemente im angegebenen Array die durch das angegebene Prädikat definierten Bedingungen in C++ erfüllen."
type: docs
weight: 6100
url: /de/cpp/system/array/trueforall/
---
## Array::TrueForAll method


Bestimmt, ob alle Elemente im angegebenen Array die durch das angegebene Prädikat definierten Bedingungen erfüllen.

```cpp
static bool System::Array<T>::TrueForAll(System::ArrayPtr<T> arr, System::Predicate<T> match)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arr | System::ArrayPtr\<T\> | [Array](../) Elemente, die gegen die Bedingungen abgeglichen werden sollen |
| Ein Prädikat, das die Bedingungen definiert, gegen die Array-Elemente abgeglichen werden sollen | Kopie des ersten Elements im Array, das die durch das Prädikat definierten Bedingungen erfüllt, andernfalls der Standardwert des Typs T | Methode System::Array::GetUpperBound |

### ReturnValue

true, wenn alle Elemente des Arrays arr die durch das Prädikat match definierten Bedingungen erfüllen, andernfalls false

## Siehe auch

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [Predicate](../../predicate/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
