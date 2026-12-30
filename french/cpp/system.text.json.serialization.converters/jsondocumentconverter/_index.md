---
title: "System::Text::Json::Serialization::Converters::JsonDocumentConverter classe"
linktitle: "JsonDocumentConverter"
second_title: "Aspose.Font pour C++"
description: "Comment utiliser la classe System::Text::Json::Serialization::Converters::JsonDocumentConverter en C++."
type: docs
weight: 2900
url: /fr/cpp/system.text.json.serialization.converters/jsondocumentconverter/
---
## JsonDocumentConverter class




```cpp
class JsonDocumentConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<JsonDocument>>
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [get_HandleNull](./get_handlenull/)() override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Définir le n-ième argument de modèle comme un pointeur faible (plutôt que partagé). Permet de basculer les pointeurs dans les conteneurs en mode faible. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<JsonDocument\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Voir aussi

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
