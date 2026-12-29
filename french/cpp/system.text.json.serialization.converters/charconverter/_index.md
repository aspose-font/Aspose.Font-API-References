---
title: "System::Text::Json::Serialization::Converters::CharConverter classe"
linktitle: "CharConverter"
second_title: "Aspose.Font pour C++"
description: "Comment utiliser la classe System::Text::Json::Serialization::Converters::CharConverter en C++."
type: docs
weight: 600
url: /fr/cpp/system.text.json.serialization.converters/charconverter/
---
## CharConverter class




```cpp
class CharConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<char16_t>
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Définir le n-ième argument de modèle comme un pointeur faible (plutôt que partagé). Permet de basculer les pointeurs dans les conteneurs en mode faible. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, char16_t, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, char16_t, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
## Voir aussi

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
