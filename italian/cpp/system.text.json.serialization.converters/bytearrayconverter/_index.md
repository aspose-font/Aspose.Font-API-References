---
title: "System::Text::Json::Serialization::Converters::ByteArrayConverter classe"
linktitle: "ByteArrayConverter"
second_title: "Aspose.Font per C++"
description: "Come utilizzare System::Text::Json::Serialization::Converters::ByteArrayConverter classe in C++."
type: docs
weight: 300
url: /it/cpp/system.text.json.serialization.converters/bytearrayconverter/
---
## ByteArrayConverter class




```cpp
class ByteArrayConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<Array<uint8_t>>>
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Imposta il n‑esimo argomento del modello come puntatore debole (anziché condiviso). Consente di passare i puntatori nei contenitori alla modalità debole. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Array\<uint8_t\>\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Vedi anche

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
