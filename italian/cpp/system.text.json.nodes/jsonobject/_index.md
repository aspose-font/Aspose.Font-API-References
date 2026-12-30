---
title: "System::Text::Json::Nodes::JsonObject classe"
linktitle: "JsonObject"
second_title: "Aspose.Font per C++"
description: "Come utilizzare la classe System::Text::Json::Nodes::JsonObject in C++."
type: docs
weight: 400
url: /it/cpp/system.text.json.nodes/jsonobject/
---
## JsonObject class




```cpp
class JsonObject : public System::Text::Json::Nodes::JsonNode,
                   public System::Collections::Generic::IDictionary<String, System::SharedPtr<JsonNode>>,
                   public System::Collections::Generic::IList<Collections::Generic::KeyValuePair<String, System::SharedPtr<JsonNode>>>
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Add](./add/)(const String\&, const System::SharedPtr\<JsonNode\>\&) override |  |
| [Add](./add/)(const Collections::Generic::KeyValuePair\<String, System::SharedPtr\<JsonNode\>\>\&) override |  |
| [Clear](./clear/)() override | Elimina tutti gli elementi dalla collezione. |
| [ContainsKey](./containskey/)(const String\&) const override | Verifica se il contenitore contiene la chiave. |
| static [Create](./create/)(JsonElement, Nullable\<JsonNodeOptions\>) |  |
| [get_Count](./get_count/)() const override | Rende visibile la funzione membro get_Count. |
| [GetAt](./getat/)(int32_t) |  |
| [GetEnumerator](./getenumerator/)() override | Ottiene l'enumeratore. |
| [idx_get](./idx_get/)(const String\&) const override | Funzione getter. |
| [idx_get](./idx_get/)(int32_t) const override |  |
| [idx_set](./idx_set/)(const String\&, System::SharedPtr\<JsonNode\>) override |  |
| [idx_set](./idx_set/)(int32_t, Collections::Generic::KeyValuePair\<String, System::SharedPtr\<JsonNode\>\>) override |  |
| [IndexOf](./indexof/)(const String\&) const |  |
| [Insert](./insert/)(int32_t, String, System::SharedPtr\<JsonNode\>) |  |
| [JsonObject](./jsonobject/)(Nullable\<JsonNodeOptions\>) |  |
| [JsonObject](./jsonobject/)(System::SharedPtr\<Collections::Generic::IEnumerable\<Collections::Generic::KeyValuePair\<String, System::SharedPtr\<JsonNode\>\>\>\>, Nullable\<JsonNodeOptions\>) |  |
| [Remove](./remove/)(const String\&) override | Rimuove la chiave dal contenitore. |
| [RemoveAt](./removeat/)(int32_t) override |  |
| [SetAt](./setat/)(int32_t, String, System::SharedPtr\<JsonNode\>) |  |
| [SetAt](./setat/)(int32_t, System::SharedPtr\<JsonNode\>) |  |
| [TryAdd](./tryadd/)(String, System::SharedPtr\<JsonNode\>) |  |
| [TryAdd](./tryadd/)(String, System::SharedPtr\<JsonNode\>, int32_t\&) |  |
| [TryGetPropertyValue](./trygetpropertyvalue/)(String, System::SharedPtr\<JsonNode\>\&) |  |
| [TryGetPropertyValue](./trygetpropertyvalue/)(String, System::SharedPtr\<JsonNode\>\&, int32_t\&) |  |
| [WriteTo](./writeto/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Vedi anche

* Class [JsonNode](../jsonnode/)
* Class [IDictionary](../../system.collections.generic/idictionary/)
* Class [IList](../../system.collections.generic/ilist/)
* Namespace [System::Text::Json::Nodes](../)
* Library [Aspose.Font for C++](../../)
