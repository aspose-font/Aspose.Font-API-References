---
title: "System::Array::ConstrainedCopy yöntemi"
linktitle: "ConstrainedCopy"
second_title: "Aspose.Font C++ için"
description: "System::Array::ConstrainedCopy yöntemi. C++'de belirtilen kaynaktan başlayan bir System.Array'den eleman aralığını kopyalar."
type: docs
weight: 4900
url: /tr/cpp/system/array/constrainedcopy/
---
## Array::ConstrainedCopy method


Belirtilen kaynaktan başlayan bir [System.Array](../) içindeki eleman aralığını kopyalar.

```cpp
template<typename SrcType,typename DstType> static void System::Array<T>::ConstrainedCopy(const ArrayPtr<SrcType> &srcArray, int64_t srcIndex, const ArrayPtr<DstType> &dstArray, int64_t dstIndex, int64_t count)
```


| Parametre | Açıklama |
| --- | --- |
| SrcType | Kaynak dizideki elemanların tipi |
| DstType | Hedef dizi içindeki öğelerin türü |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| srcArray | const ArrayPtr\<SrcType\>\& | Kaynak dizi |
| srcIndex | int64_t | [Index](../../index/) kaynak dizide kopyalanacak öğeler aralığının başlangıcını belirten |
| dstArray | const ArrayPtr\<DstType\>\& | Hedef dizi |
| dstIndex | int64_t | [Index](../../index/) hedef dizide kopyalanan öğelerin eklenmeye başlanacağı indeks |
| sayım | int64_t | Kopyalanacak öğelerin sayısı |
## Açıklamalar


GEÇİCİ HAM UYGULAMA, HİÇBİR DÜZELTME YOK!
## Ayrıca Bakınız

* Typedef [ArrayPtr](../../arrayptr/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
