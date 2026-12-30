---
title: "طريقة System::String::LastIndexOfAny"
linktitle: "LastIndexOfAny"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::String::LastIndexOfAny. تبحث عن أي من الأحرف الممررة عبر السلسلة بأكملها من الخلف. تقارن الحرف الأخير في السلسلة بجميع الأحرف في anyOf، ثم تقارن السابق وهكذا. تُعيد فهرس أول تطابق يتم العثور عليه في C++."
type: docs
weight: 2500
url: /ar/cpp/system/string/lastindexofany/
---
## String::LastIndexOfAny(const ArrayPtr\<char_t\>\&) const method


يبحث عن أي من الأحرف المُمرَّرة عبر السلسلة بأكملها عكسيًا. يقارن الحرف الأخير في السلسلة بجميع الأحرف في anyOf، ثم يقارن السابق وهكذا. يُعيد فهرس أول تطابق تم العثور عليه.

```cpp
int System::String::LastIndexOfAny(const ArrayPtr<char_t> &anyOf) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| anyOf | const ArrayPtr\<char_t\>\& | [Array](../../array/) من الأحرف للبحث عنها. لا يهم ترتيبها. |

### ReturnValue

[Index](../../index/) of the last matching character or -1 if not found.

## انظر أيضًا

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOfAny(const ArrayPtr\<char_t\>\&, int32_t) const method


يبحث عن أي من الأحرف المُمرَّرة عبر الجزء الفرعي عكسيًا. يقارن الحرف الأخير في السلسلة بجميع الأحرف في anyOf، ثم يقارن السابق وهكذا. يُعيد فهرس أول تطابق تم العثور عليه.

```cpp
int System::String::LastIndexOfAny(const ArrayPtr<char_t> &anyOf, int32_t startindex) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| anyOf | const ArrayPtr\<char_t\>\& | [Array](../../array/) من الأحرف للبحث عنها. لا يهم ترتيبها. |
| startindex | int32_t | [Index](../../index/) لبدء البحث من. |

### ReturnValue

[Index](../../index/) of the last matching character or -1 if not found.

## انظر أيضًا

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOfAny(const ArrayPtr\<char_t\>\&, int32_t, int32_t) const method


يبحث عن أي من الأحرف المُمرَّرة عبر الجزء الفرعي عكسيًا. يقارن الحرف الأخير في السلسلة بجميع الأحرف في anyOf، ثم يقارن السابق وهكذا. يُعيد فهرس أول تطابق تم العثور عليه.

```cpp
int System::String::LastIndexOfAny(const ArrayPtr<char_t> &anyOf, int32_t startindex, int32_t count) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| anyOf | const ArrayPtr\<char_t\>\& | [Array](../../array/) من الأحرف للبحث عنها. لا يهم ترتيبها. |
| startindex | int32_t | [Index](../../index/) لبدء البحث من. |
| عدد | int32_t | عدد الأحرف للبحث عبرها. |

### ReturnValue

[Index](../../index/) of the last matching character or -1 if not found.

## انظر أيضًا

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
