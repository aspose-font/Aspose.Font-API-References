---
title: "System::Cast_noexcept طريقة"
linktitle: "تحويل_بدون_استثناء"
second_title: "Aspose.Font لـ C++"
description: "System::Cast_noexcept طريقة. يُجري تحويلًا على كائنات SmartPtr في C++."
type: docs
weight: 16800
url: /ar/cpp/system/cast_noexcept/
---
## System::Cast_noexcept method


ينفذ التحويل على كائنات [SmartPtr](../smartptr/).

```cpp
template<typename TTo,typename TFrom> std::enable_if<!IsExceptionWrapper<TTo>::value, typenameCastResult<TTo>::type>::type System::Cast_noexcept(SmartPtr<TFrom> const &obj)
```


| معامل | الوصف |
| --- | --- |
| TTo | نوع العنصر المشار إليه. |
| TFrom | نوع العنصر المصدر. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| obj | SmartPtr\<TFrom\> const\& | مؤشر المصدر. |

### ReturnValue

نتيجة التحويل إذا كان التحويل مسموحًا أو nullptr خلاف ذلك.

## انظر أيضًا

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
