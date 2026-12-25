---
title: "System::Text::RegularExpressions::Regex::Matches طريقة"
linktitle: "Matches"
second_title: "Aspose.Font لـ C++"
description: "System::Text::RegularExpressions::Regex::Matches طريقة. يحصل على جميع المطابقات للتعبير النمطي في السلسلة المعطاة عن طريق المطابقة المتكررة في C++."
type: docs
weight: 700
url: /ar/cpp/system.text.regularexpressions/regex/matches/
---
## Regex::Matches(const String\&, int) method


يحصل على جميع مطابقات التعبير النمطي في السلسلة المعطاة عبر المطابقة المتكررة.

```cpp
MatchCollectionPtr System::Text::RegularExpressions::Regex::Matches(const String &input, int startat=0)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الإدخال | const String\& | السلسلة المدخلة. |
| startat | int | [Index](../../../system/index/) للبدء بالمطابقة عند. |

### ReturnValue

مجموعة جميع المطابقات التي تم العثور عليها.

## انظر أيضًا

* Typedef [MatchCollectionPtr](../../matchcollectionptr/)
* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Matches(const String\&, const String\&, RegexOptions, TimeSpan, int, int) method


يحصل على جميع المطابقات بين السلسلة والنمط.

```cpp
static MatchCollectionPtr System::Text::RegularExpressions::Regex::Matches(const String &input, const String &pattern, RegexOptions options=RegexOptions::None, TimeSpan matchTimeout=InfiniteMatchTimeout, int startat=0, int length=0)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الإدخال | const String\& | السلسلة المدخلة. |
| نمط | const String\& | نمط Regexp. |
| خيارات | RegexOptions | خيارات المطابقة. |
| matchTimeout | TimeSpan | مهلة. |
| startat | int | [Match](../../match/) موضع البداية. |
| الطول | int | عدد الأحرف للبحث عبرها (0 يعطل الحد). |

### ReturnValue

جميع المطابقات التي تم العثور عليها عن طريق المطابقة المتكررة.

## انظر أيضًا

* Typedef [MatchCollectionPtr](../../matchcollectionptr/)
* Class [String](../../../system/string/)
* Enum [RegexOptions](../../regexoptions/)
* Class [TimeSpan](../../../system/timespan/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
