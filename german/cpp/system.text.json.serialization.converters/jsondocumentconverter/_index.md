---
title: "System::Text::Json::Serialization::Converters::JsonDocumentConverter Klasse"
linktitle: "JsonDocumentConverter"
second_title: "Aspose.Font für C++"
description: "Wie man die System::Text::Json::Serialization::Converters::JsonDocumentConverter Klasse in C++ verwendet."
type: docs
weight: 2900
url: /de/cpp/system.text.json.serialization.converters/jsondocumentconverter/
---
## JsonDocumentConverter class




```cpp
class JsonDocumentConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<JsonDocument>>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [get_HandleNull](./get_handlenull/)() override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Setzt das n'te Template-Argument auf einen schwachen Zeiger (statt eines geteilten). Ermöglicht das Umschalten von Zeigern in Containern in den schwachen Modus. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<JsonDocument\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Siehe auch

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
