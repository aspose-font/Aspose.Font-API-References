---
title: "System::Buffers::BuffersExtensions::CopyTo yöntemi"
linktitle: "CopyTo"
second_title: "Aspose.Font C++ için"
description: "System::Buffers::BuffersExtensions::CopyTo yöntemi. Verilen ReadOnlySequence öğelerini C++'ta hedef span'e kopyalar."
type: docs
weight: 100
url: /tr/cpp/system.buffers/buffersextensions/copyto/
---
## BuffersExtensions::CopyTo method


Verilen [ReadOnlySequence](../../readonlysequence/) öğelerini hedef span'e kopyalar.

```cpp
template<typename T> static void System::Buffers::BuffersExtensions::CopyTo(const ReadOnlySequence<T> &source, Span<T> destination)
```


| Parametre | Açıklama |
| --- | --- |
| T | Öğelerin türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kaynak | const ReadOnlySequence\<T\>\& | Öğeleri kopyalanan dizi. |
| destination | Span\<T\> | Doldurulacak hedef span. |

## Ayrıca Bakınız

* Class [ReadOnlySequence](../../readonlysequence/)
* Class [Span](../../../system/span/)
* Class [BuffersExtensions](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
