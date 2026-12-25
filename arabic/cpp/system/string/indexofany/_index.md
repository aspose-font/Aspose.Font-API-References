---
title: "طريقة System::String::IndexOfAny"
linktitle: "IndexOfAny"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::String::IndexOfAny. بحث أمامي عن الحرف في C++."
type: docs
weight: 1600
url: /ar/cpp/system/string/indexofany/
---
## String::IndexOfAny(char_t, int) const method


بحث أمامي عن حرف.

```cpp
int System::String::IndexOfAny(char_t c, int startIndex=0) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| c | char_t | الحرف المراد البحث عنه. |
| startIndex | int | [Index](../../index/) للبدء في البحث عند. |

### ReturnValue

[Index](../../index/) of first character position since startIndex or -1 if not found.

## انظر أيضًا

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOfAny(const ArrayPtr\<char_t\>\&) const method


يبحث عن أي من الأحرف الممررة عبر السلسلة بأكملها. يقارن الحرف الأول في السلسلة بجميع الأحرف في anyOf، ثم يقارن الثاني وهكذا. يُرجع فهرس أول حرف يطابق أيًا من الأحرف المستهدفة.

```cpp
int System::String::IndexOfAny(const ArrayPtr<char_t> &anyOf) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| anyOf | const ArrayPtr\<char_t\>\& | [Array](../../array/) من الأحرف للبحث عنها. لا يهم ترتيبها. |

### ReturnValue

[Index](../../index/) of the first matching character or -1 if not found.

## انظر أيضًا

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOfAny(const ArrayPtr\<char_t\>\&, int32_t) const method


يبحث عن أي من الأحرف الممررة عبر المقطع الفرعي. يقارن الحرف الأول في السلسلة بجميع الأحرف في anyOf، ثم يقارن الثاني وهكذا. يُرجع فهرس أول حرف يطابق أيًا من الأحرف المستهدفة.

```cpp
int System::String::IndexOfAny(const ArrayPtr<char_t> &anyOf, int32_t startindex) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| anyOf | const ArrayPtr\<char_t\>\& | [Array](../../array/) من الأحرف للبحث عنها. لا يهم ترتيبها. |
| startindex | int32_t | [Index](../../index/) لبدء البحث من. |

### ReturnValue

[Index](../../index/) of the first matching character or -1 if not found.

## انظر أيضًا

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOfAny(const ArrayPtr\<char_t\>\&, int32_t, int32_t) const method


يبحث عن أي من الأحرف الممررة عبر المقطع الفرعي. يقارن الحرف الأول في السلسلة بجميع الأحرف في anyOf، ثم يقارن الثاني وهكذا. يُرجع فهرس أول حرف يطابق أيًا من الأحرف المستهدفة.

```cpp
int System::String::IndexOfAny(const ArrayPtr<char_t> &anyOf, int32_t startindex, int32_t count) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| anyOf | const ArrayPtr\<char_t\>\& | [Array](../../array/) من الأحرف للبحث عنها. لا يهم ترتيبها. |
| startindex | int32_t | [Index](../../index/) لبدء البحث من. |
| عدد | int32_t | عدد الأحرف للبحث عبرها. |

### ReturnValue

[Index](../../index/) of the first matching character or -1 if not found.

## انظر أيضًا

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOfAny(const String\&, int) const method


وبالتالي يبحث عن جميع أحرف str في هذا. إذا تم العثور على الحرف الأول، تُرجع موقعه، وإلا يُبحث عن الحرف الثاني وهكذا.

```cpp
int System::String::IndexOfAny(const String &str, int startIndex=0) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| str | const String\& | [String](../) من الأحرف للبحث عنها. ترتيب الأحرف مهم. |
| startIndex | int | الموضع للبدء في البحث منه. |

### ReturnValue

[Index](../../index/) of first found character or -1 if none is found.

## انظر أيضًا

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
