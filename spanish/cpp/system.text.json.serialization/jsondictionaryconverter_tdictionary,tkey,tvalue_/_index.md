---
title: "System::Text::Json::Serialization::JsonDictionaryConverter< TDictionary, TKey, TValue > clase"
linktitle: "JsonDictionaryConverter< TDictionary, TKey, TValue >"
second_title: "Aspose.Font para C++"
description: "Cómo usar la clase System::Text::Json::Serialization::JsonDictionaryConverter< TDictionary, TKey, TValue > en C++."
type: docs
weight: 1300
url: /es/cpp/system.text.json.serialization/jsondictionaryconverter_tdictionary,tkey,tvalue_/
---
## JsonDictionaryConverter< TDictionary, TKey, TValue > class




```cpp
template<typename TDictionary,typename TKey,typename TValue>class JsonDictionaryConverter< TDictionary, TKey, TValue > : public System::Text::Json::Serialization::JsonDictionaryConverter<TDictionary>
```

## Métodos

| Método | Descripción |
| --- | --- |
| [get_ElementType](./get_elementtype/)() override |  |
| [get_KeyType](./get_keytype/)() override |  |
| [OnTryRead](./ontryread/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>, ReadStack\&, TDictionary\&) override |  |
| [OnTryWrite](./ontrywrite/)(System::SharedPtr\<Utf8JsonWriter\>, TDictionary, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Establecer el n-ésimo argumento de plantilla como un puntero débil (en lugar de compartido). Permite cambiar los punteros en contenedores a modo débil. |
## Ver también

* Class [JsonDictionaryConverter< TDictionary >](../jsondictionaryconverter_tdictionary_/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
