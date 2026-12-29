---
title: "System::Text::Json::Nodes::JsonValueOfElement classe"
linktitle: "JsonValueOfElement"
second_title: "Aspose.Font pour C++"
description: "Comment utiliser la classe System::Text::Json::Nodes::JsonValueOfElement en C++."
type: docs
weight: 800
url: /fr/cpp/system.text.json.nodes/jsonvalueofelement/
---
## JsonValueOfElement class




```cpp
class JsonValueOfElement : public System::Text::Json::Nodes::JsonValue<JsonElement>
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [DeepCloneCore](./deepclonecore/)() override |  |
| [DeepEqualsCore](./deepequalscore/)(System::SharedPtr\<JsonNode\>) override |  |
| [get_UnderlyingElement](./get_underlyingelement/)() override |  |
| [GetValue](./getvalue/)() |  |
| [JsonValueOfElement](./jsonvalueofelement/)(JsonElement, Nullable\<JsonNodeOptions\>) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Définir le n-ième argument de modèle comme un pointeur faible (plutôt que partagé). Permet de basculer les pointeurs dans les conteneurs en mode faible. |
| [TryGetValue](./trygetvalue/)(TypeToConvert\&) |  |
| [TryGetValueCore](./trygetvaluecore/)(const System::TypeInfo\&, void *) override | Accesseur sans type utilisé par [GetValue<T>()](./getvalue/); remplacé par les nœuds de valeur. |
| [WriteTo](./writeto/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Champs

| Champ | Description |
| --- | --- |
| [Value](../jsonvalue/value/) |  |
## Voir aussi

* Class [JsonValue](../jsonvalue/)
* Namespace [System::Text::Json::Nodes](../)
* Library [Aspose.Font for C++](../../)
