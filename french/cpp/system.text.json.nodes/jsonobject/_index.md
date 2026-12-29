---
title: "classe System::Text::Json::Nodes::JsonObject"
linktitle: "JsonObject"
second_title: "Aspose.Font pour C++"
description: "Comment utiliser la classe System::Text::Json::Nodes::JsonObject en C++."
type: docs
weight: 400
url: /fr/cpp/system.text.json.nodes/jsonobject/
---
## JsonObject class




```cpp
class JsonObject : public System::Text::Json::Nodes::JsonNode,
                   public System::Collections::Generic::IDictionary<String, System::SharedPtr<JsonNode>>,
                   public System::Collections::Generic::IList<Collections::Generic::KeyValuePair<String, System::SharedPtr<JsonNode>>>
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [Add](./add/)(const String\&, const System::SharedPtr\<JsonNode\>\&) override |  |
| [Add](./add/)(const Collections::Generic::KeyValuePair\<String, System::SharedPtr\<JsonNode\>\>\&) override |  |
| [Clear](./clear/)() override | Supprime tous les éléments de la collection. |
| [ContainsKey](./containskey/)(const String\&) const override | Vérifie si le conteneur contient la clé. |
| static [Create](./create/)(JsonElement, Nullable\<JsonNodeOptions\>) |  |
| [get_Count](./get_count/)() const override | Dévoile la fonction membre get_Count. |
| [GetAt](./getat/)(int32_t) |  |
| [GetEnumerator](./getenumerator/)() override | Obtient l'énumérateur. |
| [idx_get](./idx_get/)(const String\&) const override | Fonction d'accès. |
| [idx_get](./idx_get/)(int32_t) const override |  |
| [idx_set](./idx_set/)(const String\&, System::SharedPtr\<JsonNode\>) override |  |
| [idx_set](./idx_set/)(int32_t, Collections::Generic::KeyValuePair\<String, System::SharedPtr\<JsonNode\>\>) override |  |
| [IndexOf](./indexof/)(const String\&) const |  |
| [Insert](./insert/)(int32_t, String, System::SharedPtr\<JsonNode\>) |  |
| [JsonObject](./jsonobject/)(Nullable\<JsonNodeOptions\>) |  |
| [JsonObject](./jsonobject/)(System::SharedPtr\<Collections::Generic::IEnumerable\<Collections::Generic::KeyValuePair\<String, System::SharedPtr\<JsonNode\>\>\>\>, Nullable\<JsonNodeOptions\>) |  |
| [Remove](./remove/)(const String\&) override | Supprime la clé du conteneur. |
| [RemoveAt](./removeat/)(int32_t) override |  |
| [SetAt](./setat/)(int32_t, String, System::SharedPtr\<JsonNode\>) |  |
| [SetAt](./setat/)(int32_t, System::SharedPtr\<JsonNode\>) |  |
| [TryAdd](./tryadd/)(String, System::SharedPtr\<JsonNode\>) |  |
| [TryAdd](./tryadd/)(String, System::SharedPtr\<JsonNode\>, int32_t\&) |  |
| [TryGetPropertyValue](./trygetpropertyvalue/)(String, System::SharedPtr\<JsonNode\>\&) |  |
| [TryGetPropertyValue](./trygetpropertyvalue/)(String, System::SharedPtr\<JsonNode\>\&, int32_t\&) |  |
| [WriteTo](./writeto/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Voir aussi

* Class [JsonNode](../jsonnode/)
* Class [IDictionary](../../system.collections.generic/idictionary/)
* Class [IList](../../system.collections.generic/ilist/)
* Namespace [System::Text::Json::Nodes](../)
* Library [Aspose.Font for C++](../../)
