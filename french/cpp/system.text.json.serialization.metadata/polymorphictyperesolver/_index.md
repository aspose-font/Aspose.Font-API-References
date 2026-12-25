---
title: "System::Text::Json::Serialization::Metadata::PolymorphicTypeResolver classe"
linktitle: "PolymorphicTypeResolver"
second_title: "Aspose.Font pour C++"
description: "Comment utiliser la classe System::Text::Json::Serialization::Metadata::PolymorphicTypeResolver en C++."
type: docs
weight: 2000
url: /fr/cpp/system.text.json.serialization.metadata/polymorphictyperesolver/
---
## PolymorphicTypeResolver class




```cpp
class PolymorphicTypeResolver : public System::Object
```

## Méthodes

| Méthode | Description |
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
## Voir aussi

* Class [Object](../../system/object/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
