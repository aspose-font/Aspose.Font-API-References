---
title: "System::Text::Json::Nodes::JsonValueOfElement clase"
linktitle: "JsonValueOfElement"
second_title: "Aspose.Font para C++"
description: "Cómo usar la clase System::Text::Json::Nodes::JsonValueOfElement en C++."
type: docs
weight: 800
url: /es/cpp/system.text.json.nodes/jsonvalueofelement/
---
## JsonValueOfElement class




```cpp
class JsonValueOfElement : public System::Text::Json::Nodes::JsonValue<JsonElement>
```

## Métodos

| Método | Descripción |
| --- | --- |
| [DeepCloneCore](./deepclonecore/)() override |  |
| [DeepEqualsCore](./deepequalscore/)(System::SharedPtr\<JsonNode\>) override |  |
| [get_UnderlyingElement](./get_underlyingelement/)() override |  |
| [GetValue](./getvalue/)() |  |
| [JsonValueOfElement](./jsonvalueofelement/)(JsonElement, Nullable\<JsonNodeOptions\>) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Establecer el n-ésimo argumento de plantilla como un puntero débil (en lugar de compartido). Permite cambiar los punteros en contenedores a modo débil. |
| [TryGetValue](./trygetvalue/)(TypeToConvert\&) |  |
| [TryGetValueCore](./trygetvaluecore/)(const System::TypeInfo\&, void *) override | Accesor sin tipo usado por [GetValue<T>()](./getvalue/); sobrescrito por nodos de valor. |
| [WriteTo](./writeto/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Campos

| Campo | Descripción |
| --- | --- |
| [Value](../jsonvalue/value/) |  |
## Ver también

* Class [JsonValue](../jsonvalue/)
* Namespace [System::Text::Json::Nodes](../)
* Library [Aspose.Font for C++](../../)
