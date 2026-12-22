---
title: "طريقة System::MakeWeakPtr"
linktitle: "MakeWeakPtr"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::MakeWeakPtr. تُحوِّل المؤشر الخام إلى مؤشر ضعيف. تحميل زائد للمؤشرات الثابتة. مفيد على سبيل المثال عند استخدام المتغيّر ''this'' في طرق C# التي تُترجم إلى const في C++."
type: docs
weight: 27200
url: /ar/cpp/system/makeweakptr/
---
## System::MakeWeakPtr(const X *) method


يحوِّل المؤشر الخام إلى مؤشر ضعيف. تحميل زائد للمؤشرات الثابتة. مفيد على سبيل المثال عند استخدام المتغيّر 'this' في طرق C# التي تُترجم إلى const.

```cpp
template<class X> SmartPtr<X> System::MakeWeakPtr(const X *p)
```


| معامل | الوصف |
| --- | --- |
| X | نوع العنصر المشار إليه. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| p | const X * | مؤشر خام إلى كائن. |

### ReturnValue

مؤشر ذكي ضعيف إلى كائن.

## انظر أيضًا

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::MakeWeakPtr(X *) method


يحوِّل المؤشر الخام إلى مؤشر ضعيف.

```cpp
template<class X> SmartPtr<X> System::MakeWeakPtr(X *p)
```


| معامل | الوصف |
| --- | --- |
| X | نوع العنصر المشار إليه. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| p | X * | مؤشر خام إلى كائن. |

### ReturnValue

مؤشر ذكي ضعيف إلى كائن.

## انظر أيضًا

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
