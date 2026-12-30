---
title: "System::Array::ConstrainedCopy Methode"
linktitle: "ConstrainedCopy"
second_title: "Aspose.Font für C++"
description: "System::Array::ConstrainedCopy Methode. Kopiert einen Bereich von Elementen aus einem System.Array, beginnend bei der angegebenen Quelle, in C++."
type: docs
weight: 4900
url: /de/cpp/system/array/constrainedcopy/
---
## Array::ConstrainedCopy method


Kopiert einen Bereich von Elementen aus einem [System.Array](../), beginnend bei der angegebenen Quelle.

```cpp
template<typename SrcType,typename DstType> static void System::Array<T>::ConstrainedCopy(const ArrayPtr<SrcType> &srcArray, int64_t srcIndex, const ArrayPtr<DstType> &dstArray, int64_t dstIndex, int64_t count)
```


| Parameter | Beschreibung |
| --- | --- |
| SrcType | Typ der Elemente im Quell-Array |
| DstType | Typ der Elemente im Ziel-Array |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| srcArray | const ArrayPtr\<SrcType\>\& | Quell-Array |
| srcIndex | int64_t | [Index](../../index/) im Quellarray, das den Beginn des Bereichs der zu kopierenden Elemente bezeichnet |
| dstArray | const ArrayPtr\<DstType\>\& | Zielarray |
| dstIndex | int64_t | [Index](../../index/) im Zielarray, an dem das Einfügen der kopierten Elemente beginnt |
| Anzahl | int64_t | Die Anzahl der zu kopierenden Elemente |
## Hinweise


TEMPORÄRE ROHE IMPLEMENTIERUNG OHNE IRGENDEINE UNDOES!
## Siehe auch

* Typedef [ArrayPtr](../../arrayptr/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
