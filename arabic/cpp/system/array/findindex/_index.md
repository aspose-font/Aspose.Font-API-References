---
title: "System::Array::FindIndex method"
linktitle: "FindIndex"
second_title: "Aspose.Font لـ C++"
description: "System::Array::FindIndex method. يبحث عن أول عنصر في المصفوفة المحددة يحقق شروط الدالة الشرطية المحددة في C++."
type: docs
weight: 5500
url: /ar/cpp/system/array/findindex/
---
## Array::FindIndex method


يبحث عن أول عنصر في المصفوفة المحددة يفي بشروط الشرط المحدد.

```cpp
static int System::Array<T>::FindIndex(System::ArrayPtr<T> arr, System::Predicate<T> match)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| arr | System::ArrayPtr\<T\> | System::Predicate\<T\> |
| دالة شرطية تحدد الشروط لمطابقة عناصر المصفوفة ضدها | نسخة من العنصر الأول في المصفوفة الذي يحقق الشروط المحددة بواسطة الدالة الشرطية، وإلا القيمة الافتراضية من النوع T | طريقة System::Array::GetUpperBound |

### ReturnValue

فهرس أول عنصر في المصفوفة يحقق الشروط المحددة بواسطة الدالة الشرطية، وإلا -1.

## انظر أيضًا

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [Predicate](../../predicate/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
