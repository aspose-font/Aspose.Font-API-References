---
title: "System::Array::IndexOf method"
linktitle: "IndexOf"
second_title: "Aspose.Font für C++"
description: "System::Array::IndexOf method. Bestimmt den Index des ersten Auftretens des angegebenen Elements im Array in C++."
type: docs
weight: 2900
url: /de/cpp/system/array/indexof/
---
## Array::IndexOf(const T\&) const method


Bestimmt den Index des ersten Vorkommens des angegebenen Elements im Array.

```cpp
virtual int System::Array<T>::IndexOf(const T &item) const override
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Element | const T\& | Item-Index, dessen ermittelt werden soll |

### ReturnValue

[Index](../../index/) of the first occurrence of the specified item if the item is found, otherwise -1

## Siehe auch

* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::IndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&) method


Bestimmt den Index des ersten Vorkommens des angegebenen Elements im Array.

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::IndexOf(const ArrayPtr<ArrayType> &arr, const ValueType &value)
```


| Parameter | Beschreibung |
| --- | --- |
| ArrayType | Typ der Elemente im Zielarray |
| ValueType | Typ des zu suchenden Elements im Array |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arr | const ArrayPtr\<ArrayType\>\& | [Array](../) zum Durchsuchen des angegebenen Elements in |
| Wert | const ValueType\& | Item-Index, dessen ermittelt werden soll |

### ReturnValue

[Index](../../index/) of the first occurrence specified item if the item is found, otherwise -1

## Siehe auch

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::IndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&, int) method


Bestimmt den Index des ersten Vorkommens des angegebenen Elements im Array, beginnend ab dem angegebenen Index.

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::IndexOf(const ArrayPtr<ArrayType> &arr, const ValueType &value, int startIndex)
```


| Parameter | Beschreibung |
| --- | --- |
| ArrayType | Typ der Elemente im Zielarray |
| ValueType | Typ des zu suchenden Elements im Array |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arr | const ArrayPtr\<ArrayType\>\& | [Array](../) zum Durchsuchen des angegebenen Elements in |
| Wert | const ValueType\& | Item-Index, dessen ermittelt werden soll |
| startIndex | int | [Index](../../index/) bei dem die Suche gestartet wird |

### ReturnValue

[Index](../../index/) of the first occurrence of the specified item if the item is found, otherwise -1

## Siehe auch

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::IndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&, int, int) method


Bestimmt den Index des ersten Vorkommens des angegebenen Elements in einem durch den Startindex und die Anzahl der Elemente im Bereich definierten Teilbereich des Arrays.

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::IndexOf(const ArrayPtr<ArrayType> &arr, const ValueType &value, int startIndex, int count)
```


| Parameter | Beschreibung |
| --- | --- |
| ArrayType | Typ der Elemente im Zielarray |
| ValueType | Typ des zu suchenden Elements im Array |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arr | const ArrayPtr\<ArrayType\>\& | [Array](../) zum Durchsuchen des angegebenen Elements in |
| Wert | const ValueType\& | Item-Index, dessen ermittelt werden soll |
| startIndex | int | [Index](../../index/) bei dem die Suche gestartet wird |
| Anzahl | int | Anzahl der Elemente des zu durchsuchenden Bereichs |

### ReturnValue

[Index](../../index/) of the first occurrence of the specified item if the item is found, otherwise -1

## Siehe auch

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
