---
title: "System::Buffers::Text::Base64::DecodeFromUtf8InPlace yöntemi"
linktitle: "DecodeFromUtf8InPlace"
second_title: "Aspose.Font C++ için"
description: "System::Buffers::Text::Base64::DecodeFromUtf8InPlace yöntemi. C++'ta yerinde UTF-8 kodlu base-64 metnini çözer."
type: docs
weight: 200
url: /tr/cpp/system.buffers.text/base64/decodefromutf8inplace/
---
## Base64::DecodeFromUtf8InPlace method


UTF-8 kodlu base-64 metni yerinde çözer.

```cpp
static OperationStatus System::Buffers::Text::Base64::DecodeFromUtf8InPlace(Span<uint8_t> buffer, int32_t &bytesWritten)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| tampon | Span\<uint8_t\> | UTF-8 base-64 metnini içeren tampon; başarılı olduğunda çözülen baytları içerir. |
| bytesWritten | int32_t\& | Kod çözme sonrası yazılan bayt sayısı. |

### ReturnValue

İşlemin durumu.

## Ayrıca Bakınız

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [Span](../../../system/span/)
* Class [Base64](../)
* Namespace [System::Buffers::Text](../../)
* Library [Aspose.Font for C++](../../../)
