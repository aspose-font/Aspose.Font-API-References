---
title: "System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8 method"
linktitle: "EncodeUtf8"
second_title: "Aspose.Font لـ C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8 method. يُهرب نطاق إدخال UTF-8 إلى نطاق هدف UTF-8 في C++."
type: docs
weight: 300
url: /ar/cpp/system.text.encodings.web/javascriptencoder/encodeutf8/
---
## JavaScriptEncoder::EncodeUtf8 method


يهرب نطاق إدخال UTF-8 إلى نطاق هدف UTF-8.

```cpp
Buffers::OperationStatus System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8(ReadOnlySpan<uint8_t> utf8Text, Span<uint8_t> destination, int32_t &bytesConsumed, int32_t &bytesWritten, bool isFinalBlock)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| utf8Text | ReadOnlySpan\<uint8_t\> | نص UTF-8 المصدر. |
| الوجهة | Span\<uint8_t\> | المخزن المؤقت الوجهة للمخرجات المهربة. |
| bytesConsumed | int32_t\& | عدد البايتات المصدر المستهلكة. |
| bytesWritten | int32_t\& | عدد بايتات الوجهة المكتوبة. |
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
