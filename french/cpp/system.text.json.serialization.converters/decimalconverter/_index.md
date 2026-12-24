---
title: "Classe System::Text::Json::Serialization::Converters::DecimalConverter"
linktitle: "DecimalConverter"
second_title: "Aspose.Font pour C++"
description: "Comment utiliser la classe System::Text::Json::Serialization::Converters::DecimalConverter en C++."
type: docs
weight: 900
url: /fr/cpp/system.text.json.serialization.converters/decimalconverter/
---
## DecimalConverter class




```cpp
class DecimalConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<Decimal>
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [DecimalConverter](./decimalconverter/)() |  |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadNumberWithCustomHandling](./readnumberwithcustomhandling/)(Utf8JsonReader\&, JsonNumberHandling, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Définir le n-ième argument de modèle comme un pointeur faible (plutôt que partagé). Permet de basculer les pointeurs dans les conteneurs en mode faible. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, Decimal, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, Decimal, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
| [WriteNumberWithCustomHandling](./writenumberwithcustomhandling/)(System::SharedPtr\<Utf8JsonWriter\>, Decimal, JsonNumberHandling) override |  |
## Voir aussi

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
