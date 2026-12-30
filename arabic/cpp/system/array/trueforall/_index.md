---
title: "System::Array::TrueForAll method"
linktitle: "TrueForAll"
second_title: "Aspose.Font لـ C++"
description: "System::Array::TrueForAll method. يحدد ما إذا كانت جميع العناصر في المصفوفة المحددة تفي بالشروط المحددة بواسطة الدالة الشرطية المحددة في C++."
type: docs
weight: 6100
url: /ar/cpp/system/array/trueforall/
---
## Array::TrueForAll method


يحدد ما إذا كانت جميع العناصر في المصفوفة المحددة تفي بالشروط المحددة بواسطة الدالة الشرطية المحددة.

```cpp
static bool System::Array<T>::TrueForAll(System::ArrayPtr<T> arr, System::Predicate<T> match)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| arr | System::ArrayPtr\<T\> | [Array](../) العناصر التي يجب مطابقتها مع الشروط |
| دالة شرطية تحدد الشروط لمطابقة عناصر المصفوفة ضدها | نسخة من العنصر الأول في المصفوفة الذي يحقق الشروط المحددة بواسطة الدالة الشرطية، وإلا القيمة الافتراضية من النوع T | طريقة System::Array::GetUpperBound |

### ReturnValue

true إذا كانت جميع عناصر المصفوفة arr تفي بالشروط المحددة بواسطة الدالة الشرطية match، وإلا false

## انظر أيضًا

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [Predicate](../../predicate/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
