---
title: "System::Buffers::Text::Base64::DecodeFromUtf8 metodu"
linktitle: "DecodeFromUtf8"
second_title: "Aspose.Font C++ için"
description: "System::Buffers::Text::Base64::DecodeFromUtf8 metodu. C++'de UTF-8 kodlu base-64 metnini bir bayt aralığına çözer."
type: docs
weight: 100
url: /tr/cpp/system.buffers.text/base64/decodefromutf8/
---
## Base64::DecodeFromUtf8 method


UTF-8 kodlu base-64 metni bir bayt aralığına çözer.

```cpp
static OperationStatus System::Buffers::Text::Base64::DecodeFromUtf8(ReadOnlySpan<uint8_t> source, Span<uint8_t> destination, int32_t &consumed, int32_t &written)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kaynak | ReadOnlySpan\<uint8_t\> | Çözülecek UTF-8 base-64 metninin aralığı. |
| destination | Span\<uint8_t\> | Çözülen baytlar için hedef aralık. |
| tüketilen | int32_t\& | Tüketilen kaynak bayt sayısı. |
| yazılan | int32_t\& | Hedefe yazılan bayt sayısı. |

### ReturnValue

İşlemin durumu.

## Ayrıca Bakınız

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [Base64](../)
* Namespace [System::Buffers::Text](../../)
* Library [Aspose.Font for C++](../../../)
