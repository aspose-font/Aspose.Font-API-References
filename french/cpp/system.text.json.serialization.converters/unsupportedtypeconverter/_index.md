---
title: "System::Text::Json::Serialization::Converters::UnsupportedTypeConverter classe"
linktitle: "UnsupportedTypeConverter"
second_title: "Aspose.Font pour C++"
description: "Comment utiliser la classe System::Text::Json::Serialization::Converters::UnsupportedTypeConverter en C++."
type: docs
weight: 5500
url: /fr/cpp/system.text.json.serialization.converters/unsupportedtypeconverter/
---
## UnsupportedTypeConverter class




```cpp
template<typename T>class UnsupportedTypeConverter : public System::Text::Json::Serialization::JsonConverter<T>
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [get_ErrorMessage](./get_errormessage/)() |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Définir le n-ième argument de modèle comme un pointeur faible (plutôt que partagé). Permet de basculer les pointeurs dans les conteneurs en mode faible. |
| [UnsupportedTypeConverter](./unsupportedtypeconverter/)(String) |  |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Voir aussi

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
