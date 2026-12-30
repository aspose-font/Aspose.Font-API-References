---
title: "System::Buffers::BuffersExtensions::ToArray yöntemi"
linktitle: "ToArray"
second_title: "Aspose.Font C++ için"
description: "System::Buffers::BuffersExtensions::ToArray yöntemi. Verilen ReadOnlySequence öğelerini C++'ta yeni tahsis edilmiş bir diziye kopyalar."
type: docs
weight: 200
url: /tr/cpp/system.buffers/buffersextensions/toarray/
---
## BuffersExtensions::ToArray method


Verilen [ReadOnlySequence](../../readonlysequence/) öğelerini yeni tahsis edilmiş bir diziye kopyalar.

```cpp
template<typename T> static SharedPtr<Array<T>> System::Buffers::BuffersExtensions::ToArray(const ReadOnlySequence<T> &sequence)
```


| Parametre | Açıklama |
| --- | --- |
| T | Öğelerin türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| dizi | const ReadOnlySequence\<T\>\& | Öğeleri kopyalanan dizi. |

### ReturnValue

Dizideki öğelerin bir kopyasını içeren yeni bir dizi.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Array](../../../system/array/)
* Class [ReadOnlySequence](../../readonlysequence/)
* Class [BuffersExtensions](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
