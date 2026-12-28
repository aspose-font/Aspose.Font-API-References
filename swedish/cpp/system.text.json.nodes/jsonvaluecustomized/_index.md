---
title: "System::Text::Json::Nodes::JsonValueCustomized klass"
linktitle: "JsonValueCustomized"
second_title: "Aspose.Font för C++"
description: "Hur man använder System::Text::Json::Nodes::JsonValueCustomized klass i C++."
type: docs
weight: 700
url: /sv/cpp/system.text.json.nodes/jsonvaluecustomized/
---
## JsonValueCustomized class




```cpp
template<typename TValue>class JsonValueCustomized : public System::Text::Json::Nodes::JsonValue<TValue>
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [DeepCloneCore](./deepclonecore/)() override |  |
| [JsonValueCustomized](./jsonvaluecustomized/)(TValue, System::SharedPtr\<Serialization::Metadata::JsonTypeInfo\<TValue\>\>, Nullable\<JsonNodeOptions\>) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Sätt n:te mallargument till en svag pekare (istället för delad). Tillåter att byta pekare i behållare till svagt läge. |
| [WriteTo](./writeto/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Fält

| Fält | Beskrivning |
| --- | --- |
| [Value](../jsonvalue/value/) |  |
## Se även

* Class [JsonValue](../jsonvalue/)
* Namespace [System::Text::Json::Nodes](../)
* Library [Aspose.Font for C++](../../)
