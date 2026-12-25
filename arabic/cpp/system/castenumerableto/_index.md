---
title: "طريقة System::CastEnumerableTo"
linktitle: "تحويل_قابل_للعد_إلى"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::CastEnumerableTo. تقوم بالتحويل الصريح لعناصر الكائن القابل للتعداد المحدد إلى نوع مختلف في C++."
type: docs
weight: 16900
url: /ar/cpp/system/castenumerableto/
---
## System::CastEnumerableTo(const From\&) method


تنفّذ التحويل الصريح لعناصر الكائن القابل للتعداد المحدد إلى نوع مختلف.

```cpp
template<class To,class From> std::enable_if<System::detail::has_method_get_Count<From>::value, Collections::Generic::ListPtr<To>>::type System::CastEnumerableTo(const From &enumerable)
```


| معامل | الوصف |
| --- | --- |
| إلى | النوع الذي سيُحوَّل إليه عناصر الكائن القابل للتعداد ثابتًا |
| From | نوع الكائن القابل للتعداد |

| معامل | نوع | الوصف |
| --- | --- | --- |
| قابل للتعداد | const From\& | هو وراثة لكائن Enumerable مع طريقة get_Count معرفة ويحتوي على العناصر للتحويل |

### ReturnValue

مؤشر إلى مجموعة جديدة تحتوي على عناصر من النوع **To** المكافئة لعناصر **enumerable**

## انظر أيضًا

* Class [ListPtr](../../system.collections.generic/listptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::CastEnumerableTo(const From\&) method


تنفّذ التحويل الصريح لعناصر الكائن القابل للتعداد المحدد إلى نوع مختلف.

```cpp
template<class To,class From> std::enable_if<!System::detail::has_method_get_Count<From>::value, Collections::Generic::ListPtr<To>>::type System::CastEnumerableTo(const From &enumerable)
```


| معامل | الوصف |
| --- | --- |
| إلى | النوع الذي سيُحوَّل إليه عناصر الكائن القابل للتعداد ثابتًا |
| From | نوع الكائن القابل للتعداد |

| معامل | نوع | الوصف |
| --- | --- | --- |
| قابل للتعداد | const From\& | كائن Enumerable يحتوي على العناصر للتحويل |

### ReturnValue

مؤشر إلى مجموعة جديدة تحتوي على عناصر من النوع **To** المكافئة لعناصر **enumerable**

## انظر أيضًا

* Class [ListPtr](../../system.collections.generic/listptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
