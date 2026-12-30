---
title: "System::Text::Json::Serialization::Converters::MemoryByteConverter klass"
linktitle: "MemoryByteConverter"
second_title: "Aspose.Font för C++"
description: "Hur man använder System::Text::Json::Serialization::Converters::MemoryByteConverter klass i C++."
type: docs
weight: 3800
url: /sv/cpp/system.text.json.serialization.converters/memorybyteconverter/
---
## MemoryByteConverter class




```cpp
class MemoryByteConverter : public System::Text::Json::Serialization::JsonConverter<Memory<uint8_t>>
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [get_HandleNull](./get_handlenull/)() override |  |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Sätt n:te mallargument till en svag pekare (istället för delad). Tillåter att byta pekare i behållare till svagt läge. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, Memory\<uint8_t\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Se även

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
