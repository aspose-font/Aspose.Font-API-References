---
title: "System::Text::Json::Serialization::Converters::ReadOnlyMemoryByteConverter Klasse"
linktitle: "ReadOnlyMemoryByteConverter"
second_title: "Aspose.Font für C++"
description: "Wie verwendet man die System::Text::Json::Serialization::Converters::ReadOnlyMemoryByteConverter Klasse in C++."
type: docs
weight: 4400
url: /de/cpp/system.text.json.serialization.converters/readonlymemorybyteconverter/
---
## ReadOnlyMemoryByteConverter class




```cpp
class ReadOnlyMemoryByteConverter : public System::Text::Json::Serialization::JsonConverter<ReadOnlyMemory<uint8_t>>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [get_HandleNull](./get_handlenull/)() override |  |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Setzt das n'te Template-Argument auf einen schwachen Zeiger (statt eines geteilten). Ermöglicht das Umschalten von Zeigern in Containern in den schwachen Modus. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, ReadOnlyMemory\<uint8_t\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Siehe auch

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
