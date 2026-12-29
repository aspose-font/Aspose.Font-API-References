---
title: "classe System::Text::Json::Serialization::JsonConverter"
linktitle: "JsonConverter"
second_title: "Aspose.Font pour C++"
description: "Comment utiliser la classe System::Text::Json::Serialization::JsonConverter en C++."
type: docs
weight: 800
url: /fr/cpp/system.text.json.serialization/jsonconverter/
---
## JsonConverter class




```cpp
template<typename T>class JsonConverter : public System::Text::Json::Serialization::JsonConverterBase
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [CanConvert](./canconvert/)(const System::TypeInfo\&) override |  |
| virtual [get_HandleNull](./get_handlenull/)() |  |
| [get_Type](./get_type/)() override |  |
| virtual [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) |  |
| virtual [ReadAsPropertyName](./readaspropertyname/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Définir le n-ième argument de modèle comme un pointeur faible (plutôt que partagé). Permet de basculer les pointeurs dans les conteneurs en mode faible. |
| virtual [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>) |  |
| virtual [WriteAsPropertyName](./writeaspropertyname/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>) |  |
## Voir aussi

* Class [JsonConverterBase](../jsonconverterbase/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
