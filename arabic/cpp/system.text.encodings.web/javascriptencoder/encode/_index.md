---
title: "System::Text::Encodings::Web::JavaScriptEncoder::Encode method"
linktitle: "Encode"
second_title: "Aspose.Font لـ C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::Encode method. يُهرب نطاق إدخال UTF-16 إلى نطاق هدف UTF-16 في C++."
type: docs
weight: 200
url: /ar/cpp/system.text.encodings.web/javascriptencoder/encode/
---
## JavaScriptEncoder::Encode method


يهرب نطاق إدخال UTF-16 إلى نطاق هدف UTF-16.

```cpp
Buffers::OperationStatus System::Text::Encodings::Web::JavaScriptEncoder::Encode(ReadOnlySpan<char16_t> text, Span<char16_t> destination, int32_t &charsConsumed, int32_t &charsWritten, bool isFinalBlock)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| نص | ReadOnlySpan\<char16_t\> | النص المصدر UTF-16. |
| الوجهة | Span\<char16_t\> | المخزن المؤقت الوجهة للمخرجات المهربة. |
| charsConsumed | int32_t\& | عدد أحرف المصدر المستهلكة. |
| charsWritten | int32_t\& | عدد الأحرف الوجهة المكتوبة. |
| isFinalBlock | bool | ما إذا كان هذا هو الكتلة النهائية من الإدخال. |

### ReturnValue

حالة العملية.

## انظر أيضًا

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
