---
title: "System::Text::Json::Serialization::Metadata::PolymorphicTypeResolver 类"
linktitle: "PolymorphicTypeResolver"
second_title: "Aspose.Font 适用于 C++"
description: "如何在 C++ 中使用 System::Text::Json::Serialization::Metadata::PolymorphicTypeResolver 类。"
type: docs
weight: 2000
url: /zh/cpp/system.text.json.serialization.metadata/polymorphictyperesolver/
---
## PolymorphicTypeResolver class




```cpp
class PolymorphicTypeResolver : public System::Object
```

## 方法

| 方法 | 描述 |
| --- | --- |
| static [FindNearestPolymorphicBaseType](./findnearestpolymorphicbasetype/)(System::SharedPtr\<JsonTypeInfoBase\>) |  |
| [get_BaseType](./get_basetype/)() |  |
| [get_CustomTypeDiscriminatorPropertyNameJsonEncoded](./get_customtypediscriminatorpropertynamejsonencoded/)() |  |
| [get_CustomTypeDiscriminatorPropertyNameUtf8](./get_customtypediscriminatorpropertynameutf8/)() |  |
| [get_IgnoreUnrecognizedTypeDiscriminators](./get_ignoreunrecognizedtypediscriminators/)() |  |
| [get_UnknownDerivedTypeHandling](./get_unknownderivedtypehandling/)() |  |
| [get_UsesTypeDiscriminators](./get_usestypediscriminators/)() |  |
| static [IsSupportedDerivedType](./issupportedderivedtype/)(const TypeInfo\&, const TypeInfo\&) |  |
| static [IsSupportedPolymorphicBaseType](./issupportedpolymorphicbasetype/)(const TypeInfo\&) |  |
| [PolymorphicTypeResolver](./polymorphictyperesolver/)(System::SharedPtr\<JsonSerializerOptions\>, System::SharedPtr\<JsonPolymorphismOptions\>, const TypeInfo\&, bool) |  |
| [TryGetDerivedJsonTypeInfo](./trygetderivedjsontypeinfo/)(const TypeInfo\&, System::SharedPtr\<JsonTypeInfoBase\>\&, System::SharedPtr\<Object\>\&) |  |
| [TryGetDerivedJsonTypeInfo](./trygetderivedjsontypeinfo/)(System::SharedPtr\<Object\>, System::SharedPtr\<JsonTypeInfoBase\>\&) |  |
| [TryResolveDerivedJsonTypeInfo](./tryresolvederivedjsontypeinfo/)(const TypeInfo\&, System::SharedPtr\<JsonTypeInfoBase\>\&) |  |
## 另请参阅

* Class [Object](../../system/object/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
