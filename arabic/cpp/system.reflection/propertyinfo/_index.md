---
title: "فئة System::Reflection::PropertyInfo"
linktitle: "PropertyInfo"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Reflection::PropertyInfo. تمثّل معلومات الخاصية في C++."
type: docs
weight: 1100
url: /ar/cpp/system.reflection/propertyinfo/
---
## PropertyInfo class


يمثل معلومات الخاصية.

```cpp
class PropertyInfo : public System::Reflection::MemberInfo
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_MemberType](./get_membertype/)() const override | يحصل على قيمة [MemberTypes](../membertypes/) تشير إلى أن هذا العضو هو خاصية. |
| [get_PropertyType](./get_propertytype/)() | يحصل على نوع الخاصية. |
| [GetValue](./getvalue/)(System::SharedPtr\<System::Object\>) | يحصل على قيمة الخاصية من كائن محدد. |
| [GetValue](./getvalue/)(System::SharedPtr\<System::Object\>, System::ArrayPtr\<System::SharedPtr\<System::Object\>\>) | يحصل على قيمة الخاصية من كائن محدد. |
| [PropertyInfo](./propertyinfo/)(String, System::SharedPtr\<PropertyType\>(ClassType::*)() const) | منشئ. خاصية ذات دالة الحصول الثابتة فقط. |
| [PropertyInfo](./propertyinfo/)(String, System::SharedPtr\<PropertyType\>(ClassType::*)()) | منشئ. خاصية ذات دالة الحصول غير الثابتة فقط. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(System::SharedPtr\<PropertyType\>), System::SharedPtr\<PropertyType\>(ClassType::*)() const) | منشئ. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(System::Nullable\<NullableType\>), System::Nullable\<NullableType\>(ClassType::*)()) | منشئ. خاصية [Nullable](../../system/nullable/) مع مُعيّن ودالة الحصول. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(System::Nullable\<NullableType\>), System::Nullable\<NullableType\>(ClassType::*)() const) | منشئ. خاصية [Nullable](../../system/nullable/) مع دالة الحصول الثابتة فقط. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(System::SharedPtr\<PropertyType\>), System::SharedPtr\<PropertyType\>(ClassType::*)()) | منشئ. خاصية [Object](../../system/object/) مع دالة الحصول فقط. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(System::String), System::String(ClassType::*)()) | يبني معلومات خاصية السلسلة. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(System::String), System::String(ClassType::*)() const) | يبني معلومات خاصية السلسلة من فئة ذات دالة الحصول الثابتة. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(System::Decimal), System::Decimal(ClassType::*)()) | يبني معلومات خاصية [Decimal](../../system/decimal/). |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(System::Decimal), System::Decimal(ClassType::*)() const) | يبني معلومات خاصية [Decimal](../../system/decimal/) من فئة ذات دالة الحصول الثابتة. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(bool), bool(ClassType::*)()) | يبني معلومات خاصية منطقية. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(bool), bool(ClassType::*)() const) | يبني معلومات خاصية منطقية من فئة ذات دالة الحصول الثابتة. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(int64_t), int64_t(ClassType::*)()) | يبني معلومات خاصية int64_t. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(int64_t), int64_t(ClassType::*)() const) | يُنشئ معلومات الخاصية int64_t من الفئة باستخدام getter ثابت. |
| [set_PropertyType](./set_propertytype/)(const TypeInfo\&) | يضبط نوع هذه الخاصية. |
| [SetValue](./setvalue/)(System::SharedPtr\<System::Object\>, System::SharedPtr\<System::Object\>) | يعيّن قيمة الخاصية لكائن محدد. |
| [SetValue](./setvalue/)(System::SharedPtr\<System::Object\>, System::SharedPtr\<System::Object\>, System::ArrayPtr\<System::SharedPtr\<System::Object\>\>) | يعيّن قيمة الخاصية لكائن محدد. |
## انظر أيضًا

* Class [MemberInfo](../memberinfo/)
* Namespace [System::Reflection](../)
* Library [Aspose.Font for C++](../../)
