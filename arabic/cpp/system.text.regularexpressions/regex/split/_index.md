---
title: "طريقة System::Text::RegularExpressions::Regex::Split"
linktitle: "تقسيم"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Text::RegularExpressions::Regex::Split. تقسم السلسلة وفقًا لتطابقات regex في C++."
type: docs
weight: 900
url: /ar/cpp/system.text.regularexpressions/regex/split/
---
## Regex::Split(const String\&) method


يقسم السلسلة وفق مطابقات التعبير النمطي.

```cpp
ArrayPtr<String> System::Text::RegularExpressions::Regex::Split(const String &input)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| input | const String\& | [String](../../../system/string/) للتقسيم. |

### ReturnValue

[Array](../../../system/array/) of substrings between matches.

## انظر أيضًا

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Split(const String\&, int) method


يقسم السلسلة وفق مطابقات التعبير النمطي.

```cpp
ArrayPtr<String> System::Text::RegularExpressions::Regex::Split(const String &input, int count)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| input | const String\& | [String](../../../system/string/) للتقسيم. |
| عدد | int | حد عدد السلاسل الفرعية. |

### ReturnValue

[Array](../../../system/array/) of substrings between matches.

## انظر أيضًا

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Split(const String\&, int, int) method


تقسم سلسلة الإدخال عددًا محددًا أقصى من المرات إلى مصفوفة من السلاسل الفرعية، في المواقع التي يحددها تعبير نمطي regular expression المحدد في مُنشئ [Regex](../). يبدأ البحث عن نمط التعبير النمطي من موضع حرف محدد في سلسلة الإدخال.

```cpp
ArrayPtr<String> System::Text::RegularExpressions::Regex::Split(const String &input, int count, int startat)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الإدخال | const String\& | السلسلة التي سيتم تقسيمها. |
| عدد | int | الحد الأقصى لعدد مرات حدوث التقسيم. |
| startat | int | موضع الحرف في سلسلة الإدخال حيث سيبدأ البحث. |

### ReturnValue

مصفوفة من السلاسل.

## انظر أيضًا

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Split(const String\&, const String\&, int, RegexOptions, TimeSpan) method


يقسم السلسلة باستخدام تعبير نمطي.

```cpp
static ArrayPtr<String> System::Text::RegularExpressions::Regex::Split(const String &input, const String &pattern, int count, RegexOptions options=RegexOptions::None, TimeSpan matchTimeout=InfiniteMatchTimeout)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الإدخال | const String\& | السلسلة المدخلة. |
| نمط | const String\& | نمط Regexp. |
| count | int | [Match](../../match/) حد العدد. |
| خيارات | RegexOptions | خيارات المطابقة. |
| matchTimeout | TimeSpan | مهلة. |

### ReturnValue

[Array](../../../system/array/) of strings between matchse.

## انظر أيضًا

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [String](../../../system/string/)
* Enum [RegexOptions](../../regexoptions/)
* Class [TimeSpan](../../../system/timespan/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Split(const String\&, const String\&, RegexOptions, TimeSpan) method


يقسم السلسلة باستخدام تعبير نمطي.

```cpp
static ArrayPtr<String> System::Text::RegularExpressions::Regex::Split(const String &input, const String &pattern, RegexOptions options=RegexOptions::None, TimeSpan matchTimeout=InfiniteMatchTimeout)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الإدخال | const String\& | السلسلة المدخلة. |
| نمط | const String\& | نمط Regexp. |
| خيارات | RegexOptions | خيارات المطابقة. |
| matchTimeout | TimeSpan | مهلة. |

### ReturnValue

[Array](../../../system/array/) of strings between matchse.

## انظر أيضًا

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [String](../../../system/string/)
* Enum [RegexOptions](../../regexoptions/)
* Class [TimeSpan](../../../system/timespan/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
