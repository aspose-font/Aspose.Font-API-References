---
title: "System::Text::Json::Nodes::JsonArray classe"
linktitle: "JsonArray"
second_title: "Aspose.Font per C++"
description: "Come utilizzare la classe System::Text::Json::Nodes::JsonArray in C++."
type: docs
weight: 100
url: /it/cpp/system.text.json.nodes/jsonarray/
---
## JsonArray class




```cpp
class JsonArray : public System::Text::Json::Nodes::JsonNode,
                  public System::Collections::Generic::IList<System::SharedPtr<JsonNode>>
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Add](./add/)(const System::SharedPtr\<JsonNode\>\&) override |  |
| [Clear](./clear/)() override | Elimina tutti gli elementi dalla collezione. |
| [Contains](./contains/)(const System::SharedPtr\<JsonNode\>\&) const override |  |
| static [Create](./create/)(JsonElement, Nullable\<JsonNodeOptions\>) |  |
| [get_Count](./get_count/)() const override | Ottiene il numero di elementi nella collezione. |
| [GetEnumerator](./getenumerator/)() override | Ottiene l'enumeratore. |
| [GetValues](./getvalues/)() |  |
| [idx_get](./idx_get/)(int) const override | Restituisce l'elemento all'indice specificato. |
| [idx_set](./idx_set/)(int, System::SharedPtr\<JsonNode\>) override |  |
| [IndexOf](./indexof/)(const System::SharedPtr\<JsonNode\>\&) const override |  |
| [Insert](./insert/)(int32_t, const System::SharedPtr\<JsonNode\>\&) override |  |
| [JsonArray](./jsonarray/)(Nullable\<JsonNodeOptions\>) |  |
| [JsonArray](./jsonarray/)(JsonNodeOptions, const System::SharedPtr\<Array\<System::SharedPtr\<JsonNode\>\>\>\&) |  |
| [JsonArray](./jsonarray/)(const System::SharedPtr\<Array\<System::SharedPtr\<JsonNode\>\>\>\&) |  |
| [Remove](./remove/)(const System::SharedPtr\<JsonNode\>\&) override |  |
| [RemoveAll](./removeall/)(Func\<System::SharedPtr\<JsonNode\>, bool\>) |  |
| [RemoveAt](./removeat/)(int32_t) override |  |
| [RemoveRange](./removerange/)(int32_t, int32_t) |  |
| [WriteTo](./writeto/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Vedi anche

* Class [JsonNode](../jsonnode/)
* Class [IList](../../system.collections.generic/ilist/)
* Namespace [System::Text::Json::Nodes](../)
* Library [Aspose.Font for C++](../../)
