---
title: "System::Buffers::ArrayBufferWriter::Advance yöntemi."
linktitle: "Advance"
second_title: "Aspose.Font C++ için"
description: "System::Buffers::ArrayBufferWriter::Advance yöntemi. Yazıcıya, belirli miktarda verinin C++'ta çıkış Span/Memory'ye yazıldığını bildirir."
type: docs
weight: 200
url: /tr/cpp/system.buffers/arraybufferwriter/advance/
---
## ArrayBufferWriter::Advance method


Yazıcıya **count** miktarında verinin çıkış Span/Memory'ye yazıldığını bildirir.

```cpp
void System::Buffers::ArrayBufferWriter<T>::Advance(int32_t count) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| sayım | int32_t | Yazılan öğelerin sayısı. |
## Açıklamalar



Daha fazla veri yazmaya devam etmek için Advance'i çağırdıktan sonra yeni bir tampon talep etmelisiniz ve önceden alınmış bir tamponu yazamazsınız.

## Ayrıca Bakınız

* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
