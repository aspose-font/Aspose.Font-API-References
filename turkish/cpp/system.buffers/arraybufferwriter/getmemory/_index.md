---
title: "System::Buffers::ArrayBufferWriter::GetMemory method"
linktitle: "GetMemory"
second_title: "Aspose.Font C++ için"
description: "System::Buffers::ArrayBufferWriter::GetMemory yöntemi. İstenen uzunluğa (sizeHint ile belirtilen) en az kadar bir Memory döndürür. Eğer sizeHint sağlanmazsa (veya 0'a eşitse), C++'ta boş olmayan bir tampon döndürülür."
type: docs
weight: 900
url: /tr/cpp/system.buffers/arraybufferwriter/getmemory/
---
## ArrayBufferWriter::GetMemory method


İstenen uzunluğa ( **sizeHint** ile belirtilen) en az kadar bir [Memory](../../../system/memory/) döndürür. Eğer **sizeHint** sağlanmazsa (veya 0'a eşitse), boş olmayan bir tampon döndürülür.

```cpp
Memory<T> System::Buffers::ArrayBufferWriter<T>::GetMemory(int32_t sizeHint=0) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| sizeHint | int32_t | Mevcut olması gereken minimum eleman sayısı. |

### ReturnValue

Yazılabilecek bir [Memory](../../../system/memory/).
## Açıklamalar



Bu, asla boş bir [Memory](../../../system/memory/) döndürmez.

Ardışık çağrıların aynı tamponu ya da aynı boyutta tamponu döndüreceği garantisi yoktur.

Daha fazla veri yazmaya devam etmek için Advance'i çağırdıktan sonra yeni bir tampon talep etmelisiniz ve önceden alınmış bir tamponu yazamazsınız.

## Ayrıca Bakınız

* Class [Memory](../../../system/memory/)
* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
