---
title: "Klasse System::Text::Json::Serialization::Metadata::JsonTypeInfoResolverChain"
linktitle: "JsonTypeInfoResolverChain"
second_title: "Aspose.Font für C++"
description: "Wie man die Klasse System::Text::Json::Serialization::Metadata::JsonTypeInfoResolverChain in C++ verwendet."
type: docs
weight: 1800
url: /de/cpp/system.text.json.serialization.metadata/jsontypeinforesolverchain/
---
## JsonTypeInfoResolverChain class




```cpp
class JsonTypeInfoResolverChain : public System::Text::Json::Serialization::ConfigurationList<System::SharedPtr<IJsonTypeInfoResolver>>,
                                  public System::Text::Json::Serialization::Metadata::IJsonTypeInfoResolver,
                                  public System::Text::Json::Serialization::Metadata::IBuiltInJsonTypeInfoResolver
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [AddFlattened](./addflattened/)(System::SharedPtr\<IJsonTypeInfoResolver\>) |  |
| [get_IsReadOnly](./get_isreadonly/)() const override | Überprüft, ob die Sammlung schreibgeschützt ist. |
| [GetTypeInfo](./gettypeinfo/)(const TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [JsonTypeInfoResolverChain](./jsontypeinforesolverchain/)() |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Setzt das n'te Template-Argument auf einen schwachen Zeiger (statt eines geteilten). Ermöglicht das Umschalten von Zeigern in Containern in den schwachen Modus. |
| [ToString](./tostring/)() const override | Analog zur C#‑Methode [Object.ToString()](../../system/object/tostring/). Ermöglicht die Umwandlung benutzerdefinierter Objekte in einen String. |
## Siehe auch

* Class [ConfigurationList](../../system.text.json.serialization/configurationlist/)
* Class [IJsonTypeInfoResolver](../ijsontypeinforesolver/)
* Class [IBuiltInJsonTypeInfoResolver](../ibuiltinjsontypeinforesolver/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
