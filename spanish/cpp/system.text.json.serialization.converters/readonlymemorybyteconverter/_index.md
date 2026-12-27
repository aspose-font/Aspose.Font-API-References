---
title: "System::Text::Json::Serialization::Converters::ReadOnlyMemoryByteConverter clase"
linktitle: "ReadOnlyMemoryByteConverter"
second_title: "Aspose.Font para C++"
description: "Cómo usar la clase System::Text::Json::Serialization::Converters::ReadOnlyMemoryByteConverter en C++."
type: docs
weight: 4400
url: /es/cpp/system.text.json.serialization.converters/readonlymemorybyteconverter/
---
## ReadOnlyMemoryByteConverter class




```cpp
class ReadOnlyMemoryByteConverter : public System::Text::Json::Serialization::JsonConverter<ReadOnlyMemory<uint8_t>>
```

## Métodos

| Método | Descripción |
| --- | --- |
| [get_HandleNull](./get_handlenull/)() override |  |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Establecer el n-ésimo argumento de plantilla como un puntero débil (en lugar de compartido). Permite cambiar los punteros en contenedores a modo débil. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, ReadOnlyMemory\<uint8_t\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Ver también

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
