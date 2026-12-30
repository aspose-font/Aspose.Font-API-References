---
title: "طريقة System::Text::Json::Serialization::Metadata::UnboxRef"
linktitle: "UnboxRef"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Text::Json::Serialization::Metadata::UnboxRef. تقوم بإلغاء تغليف نوع قيمة مُغلق إلى مرجع قابل للتعديل يسمح بتعديل القيمة المُغلقة في مكانها. تدعم فقط أغطية BoxedValue<T>، للأنواع القيمة التي لا تُشتق من Object في C++."
type: docs
weight: 2400
url: /ar/cpp/system.text.json.serialization.metadata/unboxref/
---
## System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr\<Object\>\&) method


يقوم بإلغاء تغليف نوع قيمة مُغلق إلى مرجع قابل للتعديل يسمح بتعديل القيمة المُغلقة في مكانها. يدعم فقط أغطية [BoxedValue<T>](../../system/boxedvalue/) ، للأنواع القيمة التي لا تُشتق من [Object](../../system/object/).

```cpp
template<class T> std::enable_if<!std::is_enum<T>::value &&IsBoxable<T>::value &&!std::is_base_of<Object, T>::value, T &>::type System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr<Object> &obj)
```


| معامل | الوصف |
| --- | --- |
| T | نوع قيمة غير مشتق من [Object](../../system/object/). |

| معامل | نوع | الوصف |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../system/object/) لإلغاء التغليف. |

### ReturnValue

مرجع قابل للتعديل للقيمة المخزنة.

## انظر أيضًا

* Class [Object](../../system/object/)
* Class [SmartPtr](../../system/smartptr/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
## System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr\<Object\>\&) method


يقوم بإلغاء تغليف نوع قيمة مُغلق إلى مرجع قابل للتعديل يسمح بتعديل القيمة المُغلقة في مكانها. يدعم كلًا من أغطية [BoxedValue<T>](../../system/boxedvalue/) وحالات T الخام.

```cpp
template<class T> std::enable_if<!std::is_enum<T>::value &&IsBoxable<T>::value &&std::is_base_of<Object, T>::value, T &>::type System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr<Object> &obj)
```


| معامل | الوصف |
| --- | --- |
| T | نوع قيمة مشتق من [Object](../../system/object/). |

| معامل | نوع | الوصف |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../system/object/) لإلغاء التغليف. |

### ReturnValue

مرجع قابل للتعديل للقيمة المخزنة.

## انظر أيضًا

* Class [Object](../../system/object/)
* Class [SmartPtr](../../system/smartptr/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
