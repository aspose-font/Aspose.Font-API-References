---
title: "Classe System::Text::Json::Serialization::Converters::GuidConverter"
linktitle: "GuidConverter"
second_title: "Aspose.Font per C++"
description: "Come utilizzare la classe System::Text::Json::Serialization::Converters::GuidConverter in C++."
type: docs
weight: 1500
url: /it/cpp/system.text.json.serialization.converters/guidconverter/
---
## GuidConverter class




```cpp
class GuidConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<Guid>
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Imposta il n‑esimo argomento del modello come puntatore debole (anziché condiviso). Consente di passare i puntatori nei contenitori alla modalità debole. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, Guid, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, Guid, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
## Vedi anche

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
