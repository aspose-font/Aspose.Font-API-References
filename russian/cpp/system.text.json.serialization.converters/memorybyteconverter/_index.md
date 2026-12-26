---
title: "Класс System::Text::Json::Serialization::Converters::MemoryByteConverter"
linktitle: "MemoryByteConverter"
second_title: "Aspose.Font для C++"
description: "Как использовать класс System::Text::Json::Serialization::Converters::MemoryByteConverter в C++."
type: docs
weight: 3800
url: /ru/cpp/system.text.json.serialization.converters/memorybyteconverter/
---
## MemoryByteConverter class




```cpp
class MemoryByteConverter : public System::Text::Json::Serialization::JsonConverter<Memory<uint8_t>>
```

## Методы

| Метод | Описание |
| --- | --- |
| [get_HandleNull](./get_handlenull/)() override |  |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Установите n‑й шаблонный аргумент как слабый указатель (а не shared). Позволяет переключать указатели в контейнерах в режим weak. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, Memory\<uint8_t\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## См. также

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
