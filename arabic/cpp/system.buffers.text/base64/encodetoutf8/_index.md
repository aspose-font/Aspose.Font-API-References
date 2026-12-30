---
title: "طريقة System::Buffers::Text::Base64::EncodeToUtf8"
linktitle: "EncodeToUtf8"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Buffers::Text::Base64::EncodeToUtf8. تقوم بترميز مجموعة من البايتات إلى نص مشفر بقاعدة 64 ومُرمَّز بـ UTF-8 في C++."
type: docs
weight: 300
url: /ar/cpp/system.buffers.text/base64/encodetoutf8/
---
## Base64::EncodeToUtf8 method


يقوم بترميز مقطع البايتات إلى نص مشفر بـ UTF-8 بصيغة base-64.

```cpp
static OperationStatus System::Buffers::Text::Base64::EncodeToUtf8(ReadOnlySpan<uint8_t> source, Span<uint8_t> destination, int32_t &consumed, int32_t &written)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| المصدر | ReadOnlySpan\<uint8_t\> | مجموعة البايتات المراد ترميزها. |
| الوجهة | Span\<uint8_t\> | مجموعة الوجهة للنص المشفر. |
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
