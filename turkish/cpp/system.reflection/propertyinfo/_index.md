---
title: "System::Reflection::PropertyInfo sınıfı"
linktitle: "PropertyInfo"
second_title: "Aspose.Font C++ için"
description: "System::Reflection::PropertyInfo sınıfı. C++'ta özellik bilgilerini temsil eder."
type: docs
weight: 1100
url: /tr/cpp/system.reflection/propertyinfo/
---
## PropertyInfo class


Özellik (property) bilgisini temsil eder.

```cpp
class PropertyInfo : public System::Reflection::MemberInfo
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [get_MemberType](./get_membertype/)() const override | Bu üyenin bir özellik olduğunu gösteren bir [MemberTypes](../membertypes/) değeri alır. |
| [get_PropertyType](./get_propertytype/)() | Özellik tipini alır. |
| [GetValue](./getvalue/)(System::SharedPtr\<System::Object\>) | Belirli bir nesneden özellik değerini alır. |
| [GetValue](./getvalue/)(System::SharedPtr\<System::Object\>, System::ArrayPtr\<System::SharedPtr\<System::Object\>\>) | Belirli bir nesneden özellik değerini alır. |
| [PropertyInfo](./propertyinfo/)(String, System::SharedPtr\<PropertyType\>(ClassType::*)() const) | Yapıcı. Sadece const alıcıya sahip özellik. |
| [PropertyInfo](./propertyinfo/)(String, System::SharedPtr\<PropertyType\>(ClassType::*)()) | Yapıcı. Sadece non-const alıcıya sahip özellik. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(System::SharedPtr\<PropertyType\>), System::SharedPtr\<PropertyType\>(ClassType::*)() const) | Yapıcı. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(System::Nullable\<NullableType\>), System::Nullable\<NullableType\>(ClassType::*)()) | Yapıcı. Ayarlayıcı ve alıcıya sahip bir [Nullable](../../system/nullable/) özelliği. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(System::Nullable\<NullableType\>), System::Nullable\<NullableType\>(ClassType::*)() const) | Yapıcı. Sadece const alıcıya sahip bir [Nullable](../../system/nullable/) özelliği. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(System::SharedPtr\<PropertyType\>), System::SharedPtr\<PropertyType\>(ClassType::*)()) | Yapıcı. Sadece alıcıya sahip bir [Object](../../system/object/) özelliği. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(System::String), System::String(ClassType::*)()) | Dize özelliği bilgisini oluşturur. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(System::String), System::String(ClassType::*)() const) | Const alıcıya sahip sınıftan dize özelliği bilgisini oluşturur. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(System::Decimal), System::Decimal(ClassType::*)()) | [Decimal](../../system/decimal/) özelliği bilgisini oluşturur. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(System::Decimal), System::Decimal(ClassType::*)() const) | Const alıcıya sahip sınıftan [Decimal](../../system/decimal/) özelliği bilgisini oluşturur. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(bool), bool(ClassType::*)()) | Boolean özelliği bilgisini oluşturur. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(bool), bool(ClassType::*)() const) | Const alıcıya sahip sınıftan boolean özelliği bilgisini oluşturur. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(int64_t), int64_t(ClassType::*)()) | int64_t özelliği bilgisini oluşturur. |
| [PropertyInfo](./propertyinfo/)(String, void(ClassType::*)(int64_t), int64_t(ClassType::*)() const) | Const alıcıya sahip sınıftan int64_t özelliği bilgisini oluşturur. |
| [set_PropertyType](./set_propertytype/)(const TypeInfo\&) | Bu özelliğin tipini ayarlar. |
| [SetValue](./setvalue/)(System::SharedPtr\<System::Object\>, System::SharedPtr\<System::Object\>) | Özellik değerini belirli bir nesneye ayarlar. |
| [SetValue](./setvalue/)(System::SharedPtr\<System::Object\>, System::SharedPtr\<System::Object\>, System::ArrayPtr\<System::SharedPtr\<System::Object\>\>) | Özellik değerini belirli bir nesneye ayarlar. |
## Ayrıca Bakınız

* Class [MemberInfo](../memberinfo/)
* Namespace [System::Reflection](../)
* Library [Aspose.Font for C++](../../)
