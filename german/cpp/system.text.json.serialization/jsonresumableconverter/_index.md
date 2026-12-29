---
title: "System::Text::Json::Serialization::JsonResumableConverter Klasse"
linktitle: "JsonResumableConverter"
second_title: "Aspose.Font für C++"
description: "Wie man die System::Text::Json::Serialization::JsonResumableConverter Klasse in C++ verwendet."
type: docs
weight: 1600
url: /de/cpp/system.text.json.serialization/jsonresumableconverter/
---
## JsonResumableConverter class




```cpp
template<typename T>class JsonResumableConverter : public System::Text::Json::Serialization::JsonConverter<T>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [get_HandleNull](./get_handlenull/)() override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Setzt das n'te Template-Argument auf einen schwachen Zeiger (statt eines geteilten). Ermöglicht das Umschalten von Zeigern in Containern in den schwachen Modus. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Siehe auch

* Class [JsonConverter](../jsonconverter/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
