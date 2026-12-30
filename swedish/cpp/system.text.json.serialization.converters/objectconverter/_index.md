---
title: "System::Text::Json::Serialization::Converters::ObjectConverter klass"
linktitle: "ObjectConverter"
second_title: "Aspose.Font för C++"
description: "Hur man använder System::Text::Json::Serialization::Converters::ObjectConverter klass i C++."
type: docs
weight: 4000
url: /sv/cpp/system.text.json.serialization.converters/objectconverter/
---
## ObjectConverter class




```cpp
class ObjectConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<Object>>
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [ObjectConverter](./objectconverter/)() |  |
| [ReadAsPropertyName](./readaspropertyname/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Sätt n:te mallargument till en svag pekare (istället för delad). Tillåter att byta pekare i behållare till svagt läge. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Object\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyName](./writeaspropertyname/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Object\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Object\>, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
## Se även

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
