---
title: "طريقة System::Char::ConvertToUtf32"
linktitle: "ConvertToUtf32"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Char::ConvertToUtf32. يحول زوج UTF-16 البديل المحدد إلى وحدة شفرة UTF-32 في C++."
type: docs
weight: 200
url: /ar/cpp/system/char/converttoutf32/
---
## Char::ConvertToUtf32(char_t, char_t) method


يحوّل الزوج البديل UTF-16 المحدد إلى وحدة رمز UTF-32.

```cpp
static int System::Char::ConvertToUtf32(char_t highSurrogate, char_t lowSurrogate)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| highSurrogate | char_t | البديل العالي لزوج UTF-16 المراد تحويله |
| lowSurrogate | char_t | البديل المنخفض لزوج UTF-16 المراد تحويله |

### ReturnValue

وحدة شفرة UTF-32 ناتجة عن التحويل

## انظر أيضًا

* Class [Char](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Char::ConvertToUtf32(const String\&, int) method


يحوّل قيمة حرف مشفر بـ UTF-16 أو زوج بديل في موضع محدد داخل سلسلة إلى وحدة رمز UTF-32.

```cpp
static int System::Char::ConvertToUtf32(const String &s, int index)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| s | const String\& | سلسلة تحتوي على حرف أو زوج بديل |
| المؤشر | int | موضع الفهرس للحرف أو الزوج البديل في السلسلة المحددة |

### ReturnValue

وحدة شفرة UTF-32 ناتجة عن التحويل

## انظر أيضًا

* Class [String](../../string/)
* Class [Char](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
