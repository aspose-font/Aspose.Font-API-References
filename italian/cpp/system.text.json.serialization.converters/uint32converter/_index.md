---
title: "System::Text::Json::Serialization::Converters::UInt32Converter classe"
linktitle: "UInt32Converter"
second_title: "Aspose.Font per C++"
description: "Come utilizzare la classe System::Text::Json::Serialization::Converters::UInt32Converter in C++."
type: docs
weight: 5300
url: /it/cpp/system.text.json.serialization.converters/uint32converter/
---
## UInt32Converter class




```cpp
class UInt32Converter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<uint32_t>
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadNumberWithCustomHandling](./readnumberwithcustomhandling/)(Utf8JsonReader\&, JsonNumberHandling, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Imposta il n‑esimo argomento del modello come puntatore debole (anziché condiviso). Consente di passare i puntatori nei contenitori alla modalità debole. |
| [UInt32Converter](./uint32converter/)() |  |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, uint32_t, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, uint32_t, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
| [WriteNumberWithCustomHandling](./writenumberwithcustomhandling/)(System::SharedPtr\<Utf8JsonWriter\>, uint32_t, JsonNumberHandling) override |  |
## Vedi anche

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
