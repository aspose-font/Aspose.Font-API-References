---
title: "System::Text::Unicode::Utf8::FromUtf16 طريقة"
linktitle: "FromUtf16"
second_title: "Aspose.Font لـ C++"
description: "System::Text::Unicode::Utf8::FromUtf16 طريقة. يحول مدى من أحرف UTF-16 إلى مدى من بايتات UTF-8 في C++."
type: docs
weight: 100
url: /ar/cpp/system.text.unicode/utf8/fromutf16/
---
## Utf8::FromUtf16 method


تحول مجموعة من أحرف UTF-16 إلى مجموعة من بايتات UTF-8.

```cpp
static Buffers::OperationStatus System::Text::Unicode::Utf8::FromUtf16(ReadOnlySpan<char16_t> source, Span<uint8_t> destination, int32_t &charsRead, int32_t &bytesWritten, bool replaceInvalidSequences, bool isFinalBlock)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| المصدر | ReadOnlySpan\<char16_t\> | أحرف المصدر UTF-16. |
| الوجهة | Span\<uint8_t\> | المخزن الوجهة لبايتات UTF-8. |
| charsRead | int32_t\& | عدد أحرف المصدر المستهلكة. |
| bytesWritten | int32_t\& | عدد بايتات الوجهة المكتوبة. |
| replaceInvalidSequences | bool | ما إذا كان سيتم استبدال التسلسلات غير الصالحة بالحرف البديل. |
| isFinalBlock | bool | ما إذا كان هذا هو الكتلة النهائية من الإدخال. |

### ReturnValue

حالة العملية.

## انظر أيضًا

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [Utf8](../)
* Namespace [System::Text::Unicode](../../)
* Library [Aspose.Font for C++](../../../)
