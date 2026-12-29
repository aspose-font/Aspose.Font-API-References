---
title: "طريقة System::ObjectExt::UnboxToNullable"
linktitle: "UnboxToNullable"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::ObjectExt::UnboxToNullable. تُزيل التغليف عن الكائن إلى نوع قابل للفراغ في C++."
type: docs
weight: 1800
url: /ar/cpp/system/objectext/unboxtonullable/
---
## ObjectExt::UnboxToNullable method


يفك تغليف الكائن إلى نوع قابل للفرغ.

```cpp
template<class T> static Nullable<T> System::ObjectExt::UnboxToNullable(const SmartPtr<Object> &obj, bool safe=true)
```


| معامل | الوصف |
| --- | --- |
| T | نوع الوجهة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../object/) للفك. |
| آمن | bool | إذا كان true، يُعيد nullptr عند الفشل، وإلا يرمي InvalidCastException. |

### ReturnValue

قيمة غير معبأة قابلة للفراغ (قد تكون null).

## انظر أيضًا

* Class [Nullable](../../nullable/)
* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
