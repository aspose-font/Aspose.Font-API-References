---
title: "System::Text::Json::Serialization::Converters::EnumConverter classe"
linktitle: "EnumConverter"
second_title: "Aspose.Font per C++"
description: "Come utilizzare la classe System::Text::Json::Serialization::Converters::EnumConverter in C++."
type: docs
weight: 1400
url: /it/cpp/system.text.json.serialization.converters/enumconverter/
---
## EnumConverter class




```cpp
template<typename T>class EnumConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<T>
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [EnumConverter](./enumconverter/)(EnumConverterOptions, System::SharedPtr\<JsonNamingPolicy\>, System::SharedPtr\<JsonSerializerOptions\>) |  |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Imposta il n‑esimo argomento del modello come puntatore debole (anziché condiviso). Consente di passare i puntatori nei contenitori alla modalità debole. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
## Vedi anche

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
