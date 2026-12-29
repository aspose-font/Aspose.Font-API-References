---
title: "System::Buffers::Text::Base64::EncodeToUtf8 yöntemi"
linktitle: "EncodeToUtf8"
second_title: "Aspose.Font C++ için"
description: "System::Buffers::Text::Base64::EncodeToUtf8 yöntemi. C++'ta bayt aralığını UTF-8 kodlu base-64 metnine kodlar."
type: docs
weight: 300
url: /tr/cpp/system.buffers.text/base64/encodetoutf8/
---
## Base64::EncodeToUtf8 method


Bayt aralığını UTF-8 kodlu base-64 metne kodlar.

```cpp
static OperationStatus System::Buffers::Text::Base64::EncodeToUtf8(ReadOnlySpan<uint8_t> source, Span<uint8_t> destination, int32_t &consumed, int32_t &written)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kaynak | ReadOnlySpan\<uint8_t\> | Kodlanacak bayt aralığı. |
| destination | Span\<uint8_t\> | Kodlanmış metin için hedef aralık. |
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
