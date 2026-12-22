---
title: "طريقة System::Buffers::Text::Base64::DecodeFromUtf8"
linktitle: "DecodeFromUtf8"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Buffers::Text::Base64::DecodeFromUtf8. تقوم بفك تشفير النص المشفر بقاعدة 64 والمُرمَّز بـ UTF-8 إلى مجموعة من البايتات في C++."
type: docs
weight: 100
url: /ar/cpp/system.buffers.text/base64/decodefromutf8/
---
## Base64::DecodeFromUtf8 method


يفك تشفير النص المشفر بـ UTF-8 بصيغة base-64 إلى مقطع من البايتات.

```cpp
static OperationStatus System::Buffers::Text::Base64::DecodeFromUtf8(ReadOnlySpan<uint8_t> source, Span<uint8_t> destination, int32_t &consumed, int32_t &written)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| المصدر | ReadOnlySpan\<uint8_t\> | مجموعة النص المشفر بقاعدة 64 والمُرمَّز بـ UTF-8 المراد فك تشفيرها. |
| الوجهة | Span\<uint8_t\> | مجموعة الوجهة للبايتات المفكوكة. |
| مستهلك | int32_t\& | عدد البايتات المصدر المستهلكة. |
| مكتوب | int32_t\& | عدد البايتات المكتوبة إلى الوجهة. |

### ReturnValue

حالة العملية.

## انظر أيضًا

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [Base64](../)
* Namespace [System::Buffers::Text](../../)
* Library [Aspose.Font for C++](../../../)
