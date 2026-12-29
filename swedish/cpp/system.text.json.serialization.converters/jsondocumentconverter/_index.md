---
title: "System::Text::Json::Serialization::Converters::JsonDocumentConverter klass"
linktitle: "JsonDocumentConverter"
second_title: "Aspose.Font för C++"
description: "Hur man använder System::Text::Json::Serialization::Converters::JsonDocumentConverter-klass i C++."
type: docs
weight: 2900
url: /sv/cpp/system.text.json.serialization.converters/jsondocumentconverter/
---
## JsonDocumentConverter class




```cpp
class JsonDocumentConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<JsonDocument>>
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [get_HandleNull](./get_handlenull/)() override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Sätt n:te mallargument till en svag pekare (istället för delad). Tillåter att byta pekare i behållare till svagt läge. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<JsonDocument\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Se även

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
