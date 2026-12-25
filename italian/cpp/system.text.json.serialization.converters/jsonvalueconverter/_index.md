---
title: "Classe System::Text::Json::Serialization::Converters::JsonValueConverter"
linktitle: "JsonValueConverter"
second_title: "Aspose.Font per C++"
description: "Come utilizzare la classe System::Text::Json::Serialization::Converters::JsonValueConverter in C++."
type: docs
weight: 3500
url: /it/cpp/system.text.json.serialization.converters/jsonvalueconverter/
---
## JsonValueConverter class




```cpp
class JsonValueConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<Nodes::JsonValueBase>>
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| static [ReadNonNullPrimitiveValue](./readnonnullprimitivevalue/)(Utf8JsonReader\&, Nodes::JsonNodeOptions) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Imposta il n‑esimo argomento del modello come puntatore debole (anziché condiviso). Consente di passare i puntatori nei contenitori alla modalità debole. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Nodes::JsonValueBase\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Vedi anche

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
