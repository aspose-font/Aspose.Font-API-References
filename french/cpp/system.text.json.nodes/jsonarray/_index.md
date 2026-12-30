---
title: "System::Text::Json::Nodes::JsonArray classe"
linktitle: "JsonArray"
second_title: "Aspose.Font pour C++"
description: "Comment utiliser la classe System::Text::Json::Nodes::JsonArray en C++."
type: docs
weight: 100
url: /fr/cpp/system.text.json.nodes/jsonarray/
---
## JsonArray class




```cpp
class JsonArray : public System::Text::Json::Nodes::JsonNode,
                  public System::Collections::Generic::IList<System::SharedPtr<JsonNode>>
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [Add](./add/)(const System::SharedPtr\<JsonNode\>\&) override |  |
| [Clear](./clear/)() override | Supprime tous les éléments de la collection. |
| [Contains](./contains/)(const System::SharedPtr\<JsonNode\>\&) const override |  |
| static [Create](./create/)(JsonElement, Nullable\<JsonNodeOptions\>) |  |
| [get_Count](./get_count/)() const override | Obtient le nombre d'éléments dans la collection. |
| [GetEnumerator](./getenumerator/)() override | Obtient l'énumérateur. |
| [GetValues](./getvalues/)() |  |
| [idx_get](./idx_get/)(int) const override | Obtient l'élément à l'index spécifié. |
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
## Voir aussi

* Class [JsonNode](../jsonnode/)
* Class [IList](../../system.collections.generic/ilist/)
* Namespace [System::Text::Json::Nodes](../)
* Library [Aspose.Font for C++](../../)
