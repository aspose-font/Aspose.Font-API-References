---
title: "System::Text::Json::Serialization::Converters::UnsupportedTypeConverter Klasse"
linktitle: "UnsupportedTypeConverter"
second_title: "Aspose.Font für C++"
description: "Wie man die System::Text::Json::Serialization::Converters::UnsupportedTypeConverter Klasse in C++ verwendet."
type: docs
weight: 5500
url: /de/cpp/system.text.json.serialization.converters/unsupportedtypeconverter/
---
## UnsupportedTypeConverter class




```cpp
template<typename T>class UnsupportedTypeConverter : public System::Text::Json::Serialization::JsonConverter<T>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [get_ErrorMessage](./get_errormessage/)() |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Setzt das n'te Template-Argument auf einen schwachen Zeiger (statt eines geteilten). Ermöglicht das Umschalten von Zeigern in Containern in den schwachen Modus. |
| [UnsupportedTypeConverter](./unsupportedtypeconverter/)(String) |  |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Siehe auch

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
