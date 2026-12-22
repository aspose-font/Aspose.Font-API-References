---
title: "System::Reflection::MethodInfo فئة"
linktitle: "MethodInfo"
second_title: "Aspose.Font لـ C++"
description: "System::Reflection::MethodInfo فئة. تمثل معلومات حول طريقة الفئة في C++."
type: docs
weight: 900
url: /ar/cpp/system.reflection/methodinfo/
---
## MethodInfo class


يمثل معلومات عن طريقة الفئة.

```cpp
class MethodInfo : public System::Reflection::MemberInfo
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [AddParameter](./addparameter/)(const SharedPtr\<ParameterInfo\>\&) | يضيف معلمة إلى الطريقة. |
| [get_MemberType](./get_membertype/)() const override | يحصل على قيمة [MemberTypes](../membertypes/) تشير إلى أن هذا العضو هو طريقة. |
| [get_ReturnType](./get_returntype/)() const | يحصل على نوع الإرجاع للطريقة. |
| [GetParameters](./getparameters/)() const | يرجع معلمات الطريقة. |
| [MethodInfo](./methodinfo/)(const String\&) | ينشئ مثيلًا جديدًا من الفئة [MethodInfo](./). |
| [SetMemberType](./setmembertype/)(MemberTypes) | يضبط نوع العضو (يتجاوز التجريدي). |
| [SetReturnType](./setreturntype/)(const TypeInfo\&) | يضبط نوع الإرجاع للطريقة. |
## انظر أيضًا

* Class [MemberInfo](../memberinfo/)
* Namespace [System::Reflection](../)
* Library [Aspose.Font for C++](../../)
