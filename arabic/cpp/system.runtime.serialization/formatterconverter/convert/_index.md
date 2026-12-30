---
title: "طريقة System::Runtime::Serialization::FormatterConverter::Convert"
linktitle: "تحويل"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Runtime::Serialization::FormatterConverter::Convert. معلومات RTTI في C++."
type: docs
weight: 100
url: /ar/cpp/system.runtime.serialization/formatterconverter/convert/
---
## FormatterConverter::Convert(System::SharedPtr\<Object\>, const TypeInfo\&) method


معلومات RTTI.

```cpp
System::SharedPtr<Object> System::Runtime::Serialization::FormatterConverter::Convert(System::SharedPtr<Object> value, const TypeInfo &type) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | System::SharedPtr\<Object\> | الكائن المراد تحويله. |
| type | const TypeInfo\& | الـ [System::TypeInfo](../../../system/typeinfo/) الذي سيتم تحويل القيمة إليه. |

### ReturnValue

القيمة المحوّلة.
## ملاحظات


يقوم بتحويل قيمة إلى [System::TypeInfo](../../../system/typeinfo/) المحدد.
## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [FormatterConverter](../)
* Namespace [System::Runtime::Serialization](../../)
* Library [Aspose.Font for C++](../../../)
## FormatterConverter::Convert(System::SharedPtr\<Object\>, TypeCode) method


يقوم بتحويل قيمة إلى [System::TypeCode](../../../system/typecode/) المحدد.

```cpp
System::SharedPtr<Object> System::Runtime::Serialization::FormatterConverter::Convert(System::SharedPtr<Object> value, TypeCode typeCode) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | System::SharedPtr\<Object\> | الكائن المراد تحويله. |
| typeCode | TypeCode | الـ [System::TypeCode](../../../system/typecode/) الذي سيتم تحويل القيمة إليه. |

### ReturnValue

القيمة المحوّلة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [TypeCode](../../../system/typecode/)
* Class [FormatterConverter](../)
* Namespace [System::Runtime::Serialization](../../)
* Library [Aspose.Font for C++](../../../)
