---
title: "طريقة System::MakeSharedPtr"
linktitle: "إنشاء مؤشر مشترك"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::MakeSharedPtr. تحوّل المؤشر الخام إلى مؤشر ذكي. تحميل زائد للمؤشرات الثابتة. مفيد، على سبيل المثال، عند استخدام المتغيّر ''this'' في طرق C# التي تُترجم إلى const في C++."
type: docs
weight: 26700
url: /ar/cpp/system/makesharedptr/
---
## System::MakeSharedPtr(const X *) method


يحوّل المؤشر الخام إلى مؤشر ذكي. تحميل زائد للمؤشرات الثابتة. مفيد، على سبيل المثال، عند استخدام المتغيّر 'this' في طرق C# التي تُترجم إلى const.

```cpp
template<class X> SmartPtr<X> System::MakeSharedPtr(const X *p)
```


| معامل | الوصف |
| --- | --- |
| X | نوع العنصر المشار إليه. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| p | const X * | مؤشر خام إلى كائن. |

### ReturnValue

مؤشر ذكي مشترك إلى كائن.

## انظر أيضًا

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::MakeSharedPtr(X *) method


يحوّل المؤشر الخام إلى مؤشر ذكي.

```cpp
template<class X> SmartPtr<X> System::MakeSharedPtr(X *p)
```


| معامل | الوصف |
| --- | --- |
| X | نوع العنصر المشار إليه. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| p | X * | مؤشر خام إلى كائن. |

### ReturnValue

مؤشر ذكي مشترك إلى كائن.

## انظر أيضًا

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
