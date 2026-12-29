---
title: "classe System::Text::Json::Serialization::Converters::DateTimeOffsetConverter"
linktitle: "DateTimeOffsetConverter"
second_title: "Aspose.Font pour C++"
description: "Comment utiliser la classe System::Text::Json::Serialization::Converters::DateTimeOffsetConverter en C++."
type: docs
weight: 800
url: /fr/cpp/system.text.json.serialization.converters/datetimeoffsetconverter/
---
## DateTimeOffsetConverter class




```cpp
class DateTimeOffsetConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<DateTimeOffset>
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Définir le n-ième argument de modèle comme un pointeur faible (plutôt que partagé). Permet de basculer les pointeurs dans les conteneurs en mode faible. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, DateTimeOffset, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, DateTimeOffset, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
## Voir aussi

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
