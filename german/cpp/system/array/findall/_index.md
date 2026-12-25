---
title: "System::Array::FindAll-Methode"
linktitle: "FindAll"
second_title: "Aspose.Font für C++"
description: "System::Array::FindAll-Methode. Ruft alle Elemente ab, die den durch das angegebene Prädikat definierten Bedingungen in C++ entsprechen."
type: docs
weight: 5400
url: /de/cpp/system/array/findall/
---
## Array::FindAll method


Ruft alle Elemente ab, die den durch das angegebene Prädikat definierten Bedingungen entsprechen.

```cpp
static System::ArrayPtr<T> System::Array<T>::FindAll(System::ArrayPtr<T> arr, System::Predicate<T> match)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arr | System::ArrayPtr\<T\> | [Array](../) zum Durchsuchen von Elementen |
| Ein Prädikat, das die Bedingungen definiert, gegen die Array-Elemente abgeglichen werden sollen | Kopie des ersten Elements im Array, das die durch das Prädikat definierten Bedingungen erfüllt, andernfalls der Standardwert des Typs T | Methode System::Array::GetUpperBound |

### ReturnValue

Ein [Array](../), das alle Elemente enthält, die den durch das angegebene Prädikat definierten Bedingungen entsprechen, falls vorhanden; andernfalls ein leeres [Array](../).

## Siehe auch

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [Predicate](../../predicate/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
