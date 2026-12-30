---
title: "System::Cast طريقة"
linktitle: "Cast"
second_title: "Aspose.Font لـ C++"
description: "System::Cast طريقة. ينفذ التحويل على كائنات SmartPtr في C++."
type: docs
weight: 16700
url: /ar/cpp/system/cast/
---
## System::Cast method


ينفذ التحويل على كائنات [SmartPtr](../smartptr/).

```cpp
template<typename TTo,typename TFrom> std::enable_if<!IsExceptionWrapper<TTo>::value, typenameCastResult<TTo>::type>::type System::Cast(SmartPtr<TFrom> const &obj)
```


| معامل | الوصف |
| --- | --- |
| TTo | نوع العنصر المشار إليه. |
| TFrom | نوع العنصر المصدر. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| obj | SmartPtr\<TFrom\> const\& | مؤشر المصدر. |

### ReturnValue

إرجاع النتيجة إذا كان التحويل مسموحًا.

## انظر أيضًا

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
