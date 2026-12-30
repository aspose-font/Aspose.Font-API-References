---
title: "طريقة System::ConstCast"
linktitle: "تحويل_ثابت"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::ConstCast. نهاية التحويلات المهجورة في C++."
type: docs
weight: 17600
url: /ar/cpp/system/constcast/
---
## System::ConstCast method


نهاية التحويلات المهجورة.

```cpp
template<typename TTo,typename TFrom> CastResult<TTo>::type System::ConstCast(const SmartPtr<TFrom> &obj)
```


| معامل | الوصف |
| --- | --- |
| TTo | نوع العنصر المشار إليه. |
| TFrom | نوع العنصر المصدر. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| obj | const SmartPtr\<TFrom\>\& | مؤشر المصدر. |

### ReturnValue

نتيجة التحويل إذا كان التحويل مسموحًا أو nullptr خلاف ذلك.
## ملاحظات


ينفّذ تحويل const على كائنات [SmartPtr](../smartptr/).
## انظر أيضًا

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
