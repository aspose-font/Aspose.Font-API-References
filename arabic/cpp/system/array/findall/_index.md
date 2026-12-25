---
title: "طريقة System::Array::FindAll"
linktitle: "FindAll"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Array::FindAll. تسترجع جميع العناصر التي تطابق الشروط المحددة بواسطة التابع المحدد في C++."
type: docs
weight: 5400
url: /ar/cpp/system/array/findall/
---
## Array::FindAll method


يسترجع جميع العناصر التي تطابق الشروط المحددة بواسطة الشرط المحدد.

```cpp
static System::ArrayPtr<T> System::Array<T>::FindAll(System::ArrayPtr<T> arr, System::Predicate<T> match)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| arr | System::ArrayPtr\<T\> | [Array](../) للبحث عن عناصر في |
| دالة شرطية تحدد الشروط لمطابقة عناصر المصفوفة ضدها | نسخة من العنصر الأول في المصفوفة الذي يحقق الشروط المحددة بواسطة الدالة الشرطية، وإلا القيمة الافتراضية من النوع T | طريقة System::Array::GetUpperBound |

### ReturnValue

[Array](../) يحتوي على جميع العناصر التي تطابق الشروط المحددة بواسطة التابع المحدد، إذا وُجدت؛ وإلا، يكون [Array](../) فارغًا.

## انظر أيضًا

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [Predicate](../../predicate/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
