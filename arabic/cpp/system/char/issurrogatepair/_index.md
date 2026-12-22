---
title: "System::Char::IsSurrogatePair method"
linktitle: "IsSurrogatePair"
second_title: "Aspose.Font لـ C++"
description: "System::Char::IsSurrogatePair method. يحدد ما إذا كان الحرفان المحددان يشكلان surrogate pair في C++."
type: docs
weight: 1700
url: /ar/cpp/system/char/issurrogatepair/
---
## Char::IsSurrogatePair(char_t, char_t) method


يحدد ما إذا كان الحرفان المحددان لتكوين زوج بديل UTF-16.

```cpp
static bool System::Char::IsSurrogatePair(char_t highSurrogate, char_t lowSurrogate)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| highSurrogate | char_t | حرف يتم اختباره ليكون high surrogate |
| lowSurrogate | char_t | حرف يتم اختباره ليكون low surrogate |

### ReturnValue

صحيح إذا كان الحرفان المحددان يشكلان surrogate pair، وإلا - خطأ

## انظر أيضًا

* Class [Char](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Char::IsSurrogatePair(const String\&, int) method


يحدد ما إذا كان الحرفان المتتابعان في المخزن المؤقت المحدد يشكلان زوجًا بديلًا.

```cpp
static bool System::Char::IsSurrogatePair(const String &str, int index)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| str | const String\& | سلسلة |
| المؤشر | int | فهرس يبدأ من الصفر في الذاكرة المحددة حيث يبدأ تسلسل الأحرف للاختبار |

### ReturnValue

صحيح إذا كانت الأحرف المحددة زوجًا بديلًا، وإلا - خطأ

## انظر أيضًا

* Class [String](../../string/)
* Class [Char](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
