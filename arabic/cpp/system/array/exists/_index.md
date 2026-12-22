---
title: "طريقة System::Array::Exists"
linktitle: "Exists"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Array::Exists. تحدد ما إذا كان كائن Array المحدد يحتوي على عنصر يفي بمتطلبات التابع المحدد في C++."
type: docs
weight: 5200
url: /ar/cpp/system/array/exists/
---
## Array::Exists method


تحدد ما إذا كان كائن [Array](../) المحدد يحتوي على عنصر يفي بمتطلبات التابع المحدد.

```cpp
static bool System::Array<T>::Exists(ArrayPtr<T> arr, std::function<bool(T)> match)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| arr | ArrayPtr\<T\> | المصفوفة للبحث عن العنصر فيها |
| دالة شرطية تحدد الشروط لمطابقة عناصر المصفوفة ضدها | std::function\<bool(T)> | كائن دالة يحدد المتطلبات ويتحقق مما إذا كان العنصر يفي بها |

### ReturnValue

صحيح إذا كان **arr** يحتوي على عنصر يفي بالمتطلبات المحددة بواسطة **match**

## انظر أيضًا

* Typedef [ArrayPtr](../../arrayptr/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
