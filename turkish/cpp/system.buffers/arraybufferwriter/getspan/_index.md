---
title: "System::Buffers::ArrayBufferWriter::GetSpan method"
linktitle: "GetSpan"
second_title: "Aspose.Font C++ için"
description: "System::Buffers::ArrayBufferWriter::GetSpan yöntemi. İstenen uzunluğa (sizeHint ile belirtilen) en az kadar bir Span döndürür. Eğer sizeHint sağlanmazsa (veya 0'a eşitse), C++'ta boş olmayan bir tampon döndürülür."
type: docs
weight: 1000
url: /tr/cpp/system.buffers/arraybufferwriter/getspan/
---
## ArrayBufferWriter::GetSpan method


İstenen uzunluğa ( **sizeHint** ile belirtilen) en az kadar bir [Span](../../../system/span/) döndürür. Eğer **sizeHint** sağlanmazsa (veya 0'a eşitse), boş olmayan bir tampon döndürülür.

```cpp
Span<T> System::Buffers::ArrayBufferWriter<T>::GetSpan(int32_t sizeHint=0) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| sizeHint | int32_t | Mevcut olması gereken minimum eleman sayısı. |

### ReturnValue

Yazılabilecek bir [Span](../../../system/span/).
## Açıklamalar



Bu, asla boş bir [Span](../../../system/span/) döndürmez.

Ardışık çağrıların aynı tamponu ya da aynı boyutta tamponu döndüreceği garantisi yoktur.

Daha fazla veri yazmaya devam etmek için Advance'i çağırdıktan sonra yeni bir tampon talep etmelisiniz ve önceden alınmış bir tamponu yazamazsınız.

## Ayrıca Bakınız

* Class [Span](../../../system/span/)
* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
