---
title: "System::Text::RegularExpressions::Regex::Replace طريقة"
linktitle: "Replace"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Text::RegularExpressions::Regex::Replace. يستبدل جميع التطابقات للـ regex في السلسلة بسلسلة الاستبدال في C++."
type: docs
weight: 800
url: /ar/cpp/system.text.regularexpressions/regex/replace/
---
## Regex::Replace(const String\&, const char_t *) method


يستبدل جميع مطابقات التعبير النمطي في السلسلة بسلسلة استبدال.

```cpp
String System::Text::RegularExpressions::Regex::Replace(const String &input, const char_t *replacement)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الإدخال | const String\& | السلسلة المدخلة. |
| استبدال | const char_t * | سلسلة الاستبدال. |

### ReturnValue

سلسلة الإدخال مع استبدال جميع تطابقات regex بسلسلة الاستبدال.

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const MatchEvaluator\&) method


يستبدل جميع المطابقات في السلسلة بسلاسل استبدال مُولَّدة بواسطة المُفوض.

```cpp
String System::Text::RegularExpressions::Regex::Replace(const String &input, const MatchEvaluator &evaluator)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الإدخال | const String\& | السلسلة المدخلة. |
| المقَيِّم | const MatchEvaluator\& | مُفَوَّض لتوليد سلاسل الاستبدال بناءً على التطابقات. |

### ReturnValue

سلاسل الإدخال مع استبدال جميع التطابقات.

## انظر أيضًا

* Class [String](../../../system/string/)
* Typedef [MatchEvaluator](../../matchevaluator/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const MatchEvaluator\&, int) method


يستبدل جميع المطابقات في السلسلة بسلاسل استبدال مُولَّدة بواسطة المُفوض.

```cpp
String System::Text::RegularExpressions::Regex::Replace(const String &input, const MatchEvaluator &evaluator, int count)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الإدخال | const String\& | السلسلة المدخلة. |
| المقَيِّم | const MatchEvaluator\& | مُفَوَّض لتوليد سلاسل الاستبدال بناءً على التطابقات. |
| عدد | int | حد عدد الاستبدالات. |

### ReturnValue

سلاسل الإدخال مع استبدال جميع التطابقات.

## انظر أيضًا

* Class [String](../../../system/string/)
* Typedef [MatchEvaluator](../../matchevaluator/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const MatchEvaluator\&, int, int) method


يستبدل جميع المطابقات في السلسلة بسلاسل استبدال مُولَّدة بواسطة المُفوض.

```cpp
String System::Text::RegularExpressions::Regex::Replace(const String &input, const MatchEvaluator &evaluator, int count, int startat)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الإدخال | const String\& | السلسلة المدخلة. |
| المقَيِّم | const MatchEvaluator\& | مُفَوَّض لتوليد سلاسل الاستبدال بناءً على التطابقات. |
| عدد | int | حد عدد الاستبدالات. |
| startat | int | [Index](../../../system/index/) في سلسلة الإدخال لتبدأ الاستبدال عند. |

### ReturnValue

سلاسل الإدخال مع استبدال جميع التطابقات.

## انظر أيضًا

* Class [String](../../../system/string/)
* Typedef [MatchEvaluator](../../matchevaluator/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const String\&) method


يستبدل جميع مطابقات التعبير النمطي في السلسلة بسلسلة استبدال.

```cpp
String System::Text::RegularExpressions::Regex::Replace(const String &input, const String &replacement)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الإدخال | const String\& | السلسلة المدخلة. |
| استبدال | const String\& | سلسلة الاستبدال. |

### ReturnValue

سلسلة الإدخال مع استبدال جميع تطابقات regex بسلسلة الاستبدال.

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const String\&, int) method


يستبدل السلاسل الفرعية في السلسلة. غير مُنفَّذ.

```cpp
String System::Text::RegularExpressions::Regex::Replace(const String &input, const String &replacement, int count)
```

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const String\&, int, int) method


يستبدل السلاسل الفرعية في السلسلة. غير مُنفَّذ.

```cpp
String System::Text::RegularExpressions::Regex::Replace(const String &input, const String &replacement, int count, int startat)
```

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const char_t *, const char_t *) method


يستبدل جميع مطابقات التعبير النمطي في السلسلة بسلسلة استبدال.

```cpp
static String System::Text::RegularExpressions::Regex::Replace(const String &input, const char_t *pattern, const char_t *replacement)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الإدخال | const String\& | السلسلة المدخلة. |
| pattern | const char_t * | [Regex](../) نمط. |
| استبدال | const char_t * | سلسلة الاستبدال. |

### ReturnValue

سلسلة الإدخال مع استبدال جميع تطابقات regex بسلسلة الاستبدال.

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const String\&, const char_t *) method


يستبدل جميع مطابقات التعبير النمطي في السلسلة بسلسلة استبدال.

```cpp
static String System::Text::RegularExpressions::Regex::Replace(const String &input, const String &pattern, const char_t *replacement)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الإدخال | const String\& | السلسلة المدخلة. |
| pattern | const String\& | [Regex](../) نمط. |
| استبدال | const char_t * | سلسلة الاستبدال. |

### ReturnValue

سلسلة الإدخال مع استبدال جميع تطابقات regex بسلسلة الاستبدال.

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const String\&, const MatchEvaluator\&) method


يستبدل مطابقات التعبير النمطي.

```cpp
static String System::Text::RegularExpressions::Regex::Replace(const String &input, const String &pattern, const MatchEvaluator &evaluator)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الإدخال | const String\& | السلسلة المدخلة. |
| نمط | const String\& | نمط Regexp. |
| المقَيِّم | const MatchEvaluator\& | مُفَوَّد لتوليد سلسلة الاستبدال لكل تطابق. |

### ReturnValue

[String](../../../system/string/) with all matches replaced.

## انظر أيضًا

* Class [String](../../../system/string/)
* Typedef [MatchEvaluator](../../matchevaluator/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const String\&, const MatchEvaluator\&, RegexOptions) method


يستبدل جميع المطابقات في السلسلة بسلاسل استبدال مُولَّدة بواسطة المُفوض (دالة ثابتة).

```cpp
static String System::Text::RegularExpressions::Regex::Replace(const String &input, const String &pattern, const MatchEvaluator &evaluator, RegexOptions options)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الإدخال | const String\& | السلسلة المدخلة. |
| pattern | const String\& | [Regex](../) نمط. |
| المقَيِّم | const MatchEvaluator\& | مُفَوَّض لتوليد سلاسل الاستبدال بناءً على التطابقات. |
| options | RegexOptions | [Regex](../) خيارات. |

### ReturnValue

سلاسل الإدخال مع استبدال جميع التطابقات.

## انظر أيضًا

* Class [String](../../../system/string/)
* Typedef [MatchEvaluator](../../matchevaluator/)
* Enum [RegexOptions](../../regexoptions/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const String\&, const String\&) method


يستبدل مطابقات التعبير النمطي.

```cpp
static String System::Text::RegularExpressions::Regex::Replace(const String &input, const String &pattern, const String &replacement)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الإدخال | const String\& | السلسلة المدخلة. |
| نمط | const String\& | نمط Regexp. |
| استبدال | const String\& | سلسلة الاستبدال. |

### ReturnValue

[String](../../../system/string/) with all matches replaced.

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const String\&, const String\&, RegexOptions) method


يستبدل جميع مطابقات التعبير النمطي في السلسلة بسلسلة استبدال.

```cpp
static String System::Text::RegularExpressions::Regex::Replace(const String &input, const String &pattern, const String &replacement, RegexOptions options)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الإدخال | const String\& | السلسلة المدخلة. |
| pattern | const String\& | [Regex](../) نمط. |
| استبدال | const String\& | سلسلة الاستبدال. |
| options | RegexOptions | [Regex](../) خيارات. |

### ReturnValue

سلسلة الإدخال مع استبدال جميع تطابقات regex بسلسلة الاستبدال.

## انظر أيضًا

* Class [String](../../../system/string/)
* Enum [RegexOptions](../../regexoptions/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
