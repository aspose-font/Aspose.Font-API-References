---
title: "طريقة System::const_pointer_cast"
linktitle: "تحويل_مؤشر_ثابت"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::const_pointer_cast. تقوم بتحويل المؤشرات الذكية باستخدام const_cast في C++."
type: docs
weight: 17500
url: /ar/cpp/system/const_pointer_cast/
---
## System::const_pointer_cast method


يحوّل المؤشرات الذكية باستخدام const_cast.

```cpp
template<class Y,class X> SmartPtr<Y> System::const_pointer_cast(SmartPtr<X> const &x)
```


| معامل | الوصف |
| --- | --- |
| X | نوع العنصر المشار إليه بواسطة المؤشر المصدر. |
| Y | نوع العنصر المشار إليه بواسطة المؤشر الهدف. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| x | SmartPtr\<X\> const\& | مؤشر المصدر. |

### ReturnValue

المؤشر بعد التحويل.

## انظر أيضًا

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
