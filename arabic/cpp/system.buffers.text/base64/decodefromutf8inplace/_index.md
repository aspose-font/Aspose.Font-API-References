---
title: "طريقة System::Buffers::Text::Base64::DecodeFromUtf8InPlace"
linktitle: "DecodeFromUtf8InPlace"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Buffers::Text::Base64::DecodeFromUtf8InPlace. تقوم بفك ترميز نص base-64 المشفر بـ UTF-8 في الموقع في C++."
type: docs
weight: 200
url: /ar/cpp/system.buffers.text/base64/decodefromutf8inplace/
---
## Base64::DecodeFromUtf8InPlace method


يفك تشفير النص المشفر بـ UTF-8 بصيغة base-64 في الموقع.

```cpp
static OperationStatus System::Buffers::Text::Base64::DecodeFromUtf8InPlace(Span<uint8_t> buffer, int32_t &bytesWritten)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الذاكرة المؤقتة | Span\<uint8_t\> | المخزن الذي يحتوي على نص base-64 المشفر بـ UTF-8؛ عند النجاح يحتوي على البايتات المفكوكة. |
| bytesWritten | int32_t\& | عدد البايتات المكتوبة بعد فك الترميز. |

### ReturnValue

حالة العملية.

## انظر أيضًا

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [Span](../../../system/span/)
* Class [Base64](../)
* Namespace [System::Buffers::Text](../../)
* Library [Aspose.Font for C++](../../../)
