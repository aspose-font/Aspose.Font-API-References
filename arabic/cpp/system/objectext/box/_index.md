---
title: "System::ObjectExt::Box طريقة"
linktitle: "Box"
second_title: "Aspose.Font لـ C++"
description: "System::ObjectExt::Box طريقة. تُعبئ قيم السلاسل النصية في C++."
type: docs
weight: 200
url: /ar/cpp/system/objectext/box/
---
## ObjectExt::Box(const String\&) method


يُغلف قيم السلاسل.

```cpp
SmartPtr<Object> System::ObjectExt::Box(const String &value)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | const String\& | قيمة للتعبئة. |

### ReturnValue

قيمة مُعبأة أو null إذا كانت السلسلة المصدرية null.

## انظر أيضًا

* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [String](../../string/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::Box(const T\&) method


تُعبئ أنواع [Nullable](../../nullable/) للتحويل إلى [Object](../../object/).

```cpp
template<typename T> static std::enable_if<IsNullable<T>::value, System::SmartPtr<System::Object>>::type System::ObjectExt::Box(const T &value)
```


| معامل | الوصف |
| --- | --- |
| T | نوع القيمة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | const T\& | قيمة للتعبئة. |

### ReturnValue

مؤشر ذكي إلى كائن يحتفظ بالقيمة المُعبأة.

## انظر أيضًا

* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::Box(const T\&) method


تُعبئ أنواع القيم للتحويل إلى [Object](../../object/). تنفيذ للأنواع غير الـ enum.

```cpp
template<typename T> static std::enable_if<!std::is_enum<T>::value &&!IsNullable<T>::value, System::SmartPtr<System::Object>>::type System::ObjectExt::Box(const T &value)
```


| معامل | الوصف |
| --- | --- |
| T | نوع القيمة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | const T\& | قيمة للتعبئة. |

### ReturnValue

مؤشر ذكي إلى كائن يحتفظ بالقيمة المُعبأة.

## انظر أيضًا

* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::Box(const T\&) method


تُعبئ أنواع القيم للتحويل إلى [Object](../../object/). تنفيذ لأنواع الـ enum.

```cpp
template<typename T> static std::enable_if<std::is_enum<T>::value, System::SmartPtr<System::Object>>::type System::ObjectExt::Box(const T &value)
```


| معامل | الوصف |
| --- | --- |
| T | نوع [Enum](../../enum/). |

| معامل | نوع | الوصف |
| --- | --- | --- |
| value | const T\& | قيمة [Enum](../../enum/) لتعبئتها. |

### ReturnValue

مؤشر ذكي إلى كائن يحتفظ بالقيمة المُعبأة.

## انظر أيضًا

* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
