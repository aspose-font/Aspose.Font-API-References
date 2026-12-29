---
title: "System::Buffers::ReadOnlySequence::TryGet method"
linktitle: "TryGet"
second_title: "Aspose.Font C++ için"
description: "System::Buffers::ReadOnlySequence::TryGet method. Verilen konumu içeren bellek bloğunu C++'ta alır."
type: docs
weight: 1500
url: /tr/cpp/system.buffers/readonlysequence/tryget/
---
## ReadOnlySequence::TryGet method


Verilen konumu içeren bellek bloğunu alır.

```cpp
bool System::Buffers::ReadOnlySequence<T>::TryGet(SequencePosition &position, ReadOnlyMemory<T> &memory, bool advance) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| position | SequencePosition\& | Girişte, bir segmenti tanımlayan bir konum. Çıkışta, bir sonraki segmentin ilk öğesinin konumuna güncellenir (**advance** doğru ise) veya döndürülen belleğin sonunda bırakılır. |
| bellek | ReadOnlyMemory\<T\>\& | Bu yöntem döndüğünde, verilen konumda başlayan bellek bloğunu içerir. |
| advance | bool | Okuduktan sonra konumu bir sonraki segmente ilerletmek için True. |

### ReturnValue

Bir segment bulundu ve **memory** doldurulduysa True; aksi takdirde false.

## Ayrıca Bakınız

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
