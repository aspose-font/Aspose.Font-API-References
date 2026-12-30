---
title: "Clase System::Text::Json::Serialization::Converters::DictionaryDefaultConverter"
linktitle: "DictionaryDefaultConverter"
second_title: "Aspose.Font para C++"
description: "Cómo usar la clase System::Text::Json::Serialization::Converters::DictionaryDefaultConverter en C++."
type: docs
weight: 1100
url: /es/cpp/system.text.json.serialization.converters/dictionarydefaultconverter/
---
## DictionaryDefaultConverter class




```cpp
template<typename TDictionary,typename TKey,typename TValue>class DictionaryDefaultConverter : public System::Text::Json::Serialization::JsonDictionaryConverter<TDictionary, TKey, TValue>
```

## Métodos

| Método | Descripción |
| --- | --- |
| [get_CanHaveMetadata](./get_canhavemetadata/)() override |  |
| [OnWriteResume](./onwriteresume/)(System::SharedPtr\<Utf8JsonWriter\>, TDictionary, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Establecer el n-ésimo argumento de plantilla como un puntero débil (en lugar de compartido). Permite cambiar los punteros en contenedores a modo débil. |
## Ver también

* Class [JsonDictionaryConverter< TDictionary, TKey, TValue >](../../system.text.json.serialization/jsondictionaryconverter_tdictionary,tkey,tvalue_/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
