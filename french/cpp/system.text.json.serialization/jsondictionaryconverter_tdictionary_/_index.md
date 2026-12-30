---
title: "classe System::Text::Json::Serialization::JsonDictionaryConverter< TDictionary >"
linktitle: "JsonDictionaryConverter< TDictionary >"
second_title: "Aspose.Font pour C++"
description: "Comment utiliser la classe System::Text::Json::Serialization::JsonDictionaryConverter< TDictionary > en C++."
type: docs
weight: 1200
url: /fr/cpp/system.text.json.serialization/jsondictionaryconverter_tdictionary_/
---
## JsonDictionaryConverter< TDictionary > class




```cpp
template<typename TDictionary>class JsonDictionaryConverter< TDictionary > : public System::Text::Json::Serialization::JsonResumableConverter<TDictionary>
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [get_SupportsCreateObjectDelegate](./get_supportscreateobjectdelegate/)() override |  |
| virtual [OnWriteResume](./onwriteresume/)(System::SharedPtr\<Utf8JsonWriter\>, TDictionary, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Définir le n-ième argument de modèle comme un pointeur faible (plutôt que partagé). Permet de basculer les pointeurs dans les conteneurs en mode faible. |
## Voir aussi

* Class [JsonResumableConverter](../jsonresumableconverter/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
