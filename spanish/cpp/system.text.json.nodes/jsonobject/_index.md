---
title: "Clase System::Text::Json::Nodes::JsonObject"
linktitle: "JsonObject"
second_title: "Aspose.Font para C++"
description: "Cómo usar la clase System::Text::Json::Nodes::JsonObject en C++."
type: docs
weight: 400
url: /es/cpp/system.text.json.nodes/jsonobject/
---
## JsonObject class




```cpp
class JsonObject : public System::Text::Json::Nodes::JsonNode,
                   public System::Collections::Generic::IDictionary<String, System::SharedPtr<JsonNode>>,
                   public System::Collections::Generic::IList<Collections::Generic::KeyValuePair<String, System::SharedPtr<JsonNode>>>
```

## Métodos

| Método | Descripción |
| --- | --- |
| [Add](./add/)(const String\&, const System::SharedPtr\<JsonNode\>\&) override |  |
| [Add](./add/)(const Collections::Generic::KeyValuePair\<String, System::SharedPtr\<JsonNode\>\>\&) override |  |
| [Clear](./clear/)() override | Elimina todos los elementos de la colección. |
| [ContainsKey](./containskey/)(const String\&) const override | Comprueba si el contenedor contiene la clave. |
| static [Create](./create/)(JsonElement, Nullable\<JsonNodeOptions\>) |  |
| [get_Count](./get_count/)() const override | Desoculta la función miembro get_Count. |
| [GetAt](./getat/)(int32_t) |  |
| [GetEnumerator](./getenumerator/)() override | Obtiene el enumerador. |
| [idx_get](./idx_get/)(const String\&) const override | Función getter. |
| [idx_get](./idx_get/)(int32_t) const override |  |
| [idx_set](./idx_set/)(const String\&, System::SharedPtr\<JsonNode\>) override |  |
| [idx_set](./idx_set/)(int32_t, Collections::Generic::KeyValuePair\<String, System::SharedPtr\<JsonNode\>\>) override |  |
| [IndexOf](./indexof/)(const String\&) const |  |
| [Insert](./insert/)(int32_t, String, System::SharedPtr\<JsonNode\>) |  |
| [JsonObject](./jsonobject/)(Nullable\<JsonNodeOptions\>) |  |
| [JsonObject](./jsonobject/)(System::SharedPtr\<Collections::Generic::IEnumerable\<Collections::Generic::KeyValuePair\<String, System::SharedPtr\<JsonNode\>\>\>\>, Nullable\<JsonNodeOptions\>) |  |
| [Remove](./remove/)(const String\&) override | Elimina la clave del contenedor. |
| [RemoveAt](./removeat/)(int32_t) override |  |
| [SetAt](./setat/)(int32_t, String, System::SharedPtr\<JsonNode\>) |  |
| [SetAt](./setat/)(int32_t, System::SharedPtr\<JsonNode\>) |  |
| [TryAdd](./tryadd/)(String, System::SharedPtr\<JsonNode\>) |  |
| [TryAdd](./tryadd/)(String, System::SharedPtr\<JsonNode\>, int32_t\&) |  |
| [TryGetPropertyValue](./trygetpropertyvalue/)(String, System::SharedPtr\<JsonNode\>\&) |  |
| [TryGetPropertyValue](./trygetpropertyvalue/)(String, System::SharedPtr\<JsonNode\>\&, int32_t\&) |  |
| [WriteTo](./writeto/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Ver también

* Class [JsonNode](../jsonnode/)
* Class [IDictionary](../../system.collections.generic/idictionary/)
* Class [IList](../../system.collections.generic/ilist/)
* Namespace [System::Text::Json::Nodes](../)
* Library [Aspose.Font for C++](../../)
