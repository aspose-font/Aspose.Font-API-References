---
title: "System::Text::Json::Nodes::JsonValueOfElement classe"
linktitle: "JsonValueOfElement"
second_title: "Aspose.Font per C++"
description: "Come utilizzare la classe System::Text::Json::Nodes::JsonValueOfElement in C++."
type: docs
weight: 800
url: /it/cpp/system.text.json.nodes/jsonvalueofelement/
---
## JsonValueOfElement class




```cpp
class JsonValueOfElement : public System::Text::Json::Nodes::JsonValue<JsonElement>
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [DeepCloneCore](./deepclonecore/)() override |  |
| [DeepEqualsCore](./deepequalscore/)(System::SharedPtr\<JsonNode\>) override |  |
| [get_UnderlyingElement](./get_underlyingelement/)() override |  |
| [GetValue](./getvalue/)() |  |
| [JsonValueOfElement](./jsonvalueofelement/)(JsonElement, Nullable\<JsonNodeOptions\>) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Imposta il n‑esimo argomento del modello come puntatore debole (anziché condiviso). Consente di passare i puntatori nei contenitori alla modalità debole. |
| [TryGetValue](./trygetvalue/)(TypeToConvert\&) |  |
| [TryGetValueCore](./trygetvaluecore/)(const System::TypeInfo\&, void *) override | Accessor senza tipo usato da [GetValue<T>()](./getvalue/); sovrascritto dai nodi valore. |
| [WriteTo](./writeto/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Campi

| Campo | Descrizione |
| --- | --- |
| [Value](../jsonvalue/value/) |  |
## Vedi anche

* Class [JsonValue](../jsonvalue/)
* Namespace [System::Text::Json::Nodes](../)
* Library [Aspose.Font for C++](../../)
