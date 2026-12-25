---
title: "System::Text::Json::Nodes::JsonArray Klasse"
linktitle: "JsonArray"
second_title: "Aspose.Font für C++"
description: "Wie man die Klasse System::Text::Json::Nodes::JsonArray in C++ verwendet."
type: docs
weight: 100
url: /de/cpp/system.text.json.nodes/jsonarray/
---
## JsonArray class




```cpp
class JsonArray : public System::Text::Json::Nodes::JsonNode,
                  public System::Collections::Generic::IList<System::SharedPtr<JsonNode>>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Add](./add/)(const System::SharedPtr\<JsonNode\>\&) override |  |
| [Clear](./clear/)() override | Löscht alle Elemente aus der Sammlung. |
| [Contains](./contains/)(const System::SharedPtr\<JsonNode\>\&) const override |  |
| static [Create](./create/)(JsonElement, Nullable\<JsonNodeOptions\>) |  |
| [get_Count](./get_count/)() const override | Liefert die Anzahl der Elemente in der Sammlung. |
| [GetEnumerator](./getenumerator/)() override | Ruft den Enumerator ab. |
| [GetValues](./getvalues/)() |  |
| [idx_get](./idx_get/)(int) const override | Liefert das Element am angegebenen Index. |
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
## Siehe auch

* Class [JsonNode](../jsonnode/)
* Class [IList](../../system.collections.generic/ilist/)
* Namespace [System::Text::Json::Nodes](../)
* Library [Aspose.Font for C++](../../)
