---
title: "System::Text::Json::Serialization::JsonDictionaryConverter< TDictionary > Klasse"
linktitle: "JsonDictionaryConverter< TDictionary >"
second_title: "Aspose.Font für C++"
description: "Wie man die Klasse System::Text::Json::Serialization::JsonDictionaryConverter< TDictionary > in C++ verwendet."
type: docs
weight: 1200
url: /de/cpp/system.text.json.serialization/jsondictionaryconverter_tdictionary_/
---
## JsonDictionaryConverter< TDictionary > class




```cpp
template<typename TDictionary>class JsonDictionaryConverter< TDictionary > : public System::Text::Json::Serialization::JsonResumableConverter<TDictionary>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [get_SupportsCreateObjectDelegate](./get_supportscreateobjectdelegate/)() override |  |
| virtual [OnWriteResume](./onwriteresume/)(System::SharedPtr\<Utf8JsonWriter\>, TDictionary, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Setzt das n'te Template-Argument auf einen schwachen Zeiger (statt eines geteilten). Ermöglicht das Umschalten von Zeigern in Containern in den schwachen Modus. |
## Siehe auch

* Class [JsonResumableConverter](../jsonresumableconverter/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
