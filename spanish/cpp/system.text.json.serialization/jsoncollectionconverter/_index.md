---
title: "System::Text::Json::Serialization::JsonCollectionConverter clase"
linktitle: "JsonCollectionConverter"
second_title: "Aspose.Font para C++"
description: "Cómo usar la clase System::Text::Json::Serialization::JsonCollectionConverter en C++."
type: docs
weight: 700
url: /es/cpp/system.text.json.serialization/jsoncollectionconverter/
---
## JsonCollectionConverter class




```cpp
template<typename TCollection,typename TElement>class JsonCollectionConverter : public System::Text::Json::Serialization::JsonResumableConverter<TCollection>
```

## Métodos

| Método | Descripción |
| --- | --- |
| [get_ElementType](./get_elementtype/)() override |  |
| [get_SupportsCreateObjectDelegate](./get_supportscreateobjectdelegate/)() override |  |
| [OnTryRead](./ontryread/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>, ReadStack\&, TCollection\&) override |  |
| [OnTryWrite](./ontrywrite/)(System::SharedPtr\<Utf8JsonWriter\>, TCollection, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Establecer el n-ésimo argumento de plantilla como un puntero débil (en lugar de compartido). Permite cambiar los punteros en contenedores a modo débil. |
## Ver también

* Class [JsonResumableConverter](../jsonresumableconverter/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
