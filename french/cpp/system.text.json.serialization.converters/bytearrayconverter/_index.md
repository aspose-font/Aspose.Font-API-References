---
title: "System::Text::Json::Serialization::Converters::ByteArrayConverter classe"
linktitle: "ByteArrayConverter"
second_title: "Aspose.Font pour C++"
description: "Comment utiliser la classe System::Text::Json::Serialization::Converters::ByteArrayConverter en C++."
type: docs
weight: 300
url: /fr/cpp/system.text.json.serialization.converters/bytearrayconverter/
---
## ByteArrayConverter class




```cpp
class ByteArrayConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<Array<uint8_t>>>
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Définir le n-ième argument de modèle comme un pointeur faible (plutôt que partagé). Permet de basculer les pointeurs dans les conteneurs en mode faible. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Array\<uint8_t\>\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Voir aussi

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
