---
title: "System::Text::Json::Serialization::Metadata::PolymorphicTypeResolver Klasse"
linktitle: "PolymorphicTypeResolver"
second_title: "Aspose.Font für C++"
description: "Wie man die Klasse System::Text::Json::Serialization::Metadata::PolymorphicTypeResolver in C++ verwendet."
type: docs
weight: 2000
url: /de/cpp/system.text.json.serialization.metadata/polymorphictyperesolver/
---
## PolymorphicTypeResolver class




```cpp
class PolymorphicTypeResolver : public System::Object
```

## Methoden

| Methode | Beschreibung |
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
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
