---
title: "System::Text::Json::Serialization::JsonCollectionConverter klass"
linktitle: "JsonCollectionConverter"
second_title: "Aspose.Font för C++"
description: "Hur man använder System::Text::Json::Serialization::JsonCollectionConverter klass i C++."
type: docs
weight: 700
url: /sv/cpp/system.text.json.serialization/jsoncollectionconverter/
---
## JsonCollectionConverter class




```cpp
template<typename TCollection,typename TElement>class JsonCollectionConverter : public System::Text::Json::Serialization::JsonResumableConverter<TCollection>
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [get_ElementType](./get_elementtype/)() override |  |
| [get_SupportsCreateObjectDelegate](./get_supportscreateobjectdelegate/)() override |  |
| [OnTryRead](./ontryread/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>, ReadStack\&, TCollection\&) override |  |
| [OnTryWrite](./ontrywrite/)(System::SharedPtr\<Utf8JsonWriter\>, TCollection, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Sätt n:te mallargument till en svag pekare (istället för delad). Tillåter att byta pekare i behållare till svagt läge. |
## Se även

* Class [JsonResumableConverter](../jsonresumableconverter/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
