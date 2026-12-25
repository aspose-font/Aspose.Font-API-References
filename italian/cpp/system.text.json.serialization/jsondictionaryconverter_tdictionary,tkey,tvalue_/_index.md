---
title: "System::Text::Json::Serialization::JsonDictionaryConverter< TDictionary, TKey, TValue > classe"
linktitle: "JsonDictionaryConverter< TDictionary, TKey, TValue >"
second_title: "Aspose.Font per C++"
description: "Come utilizzare la classe System::Text::Json::Serialization::JsonDictionaryConverter< TDictionary, TKey, TValue > in C++."
type: docs
weight: 1300
url: /it/cpp/system.text.json.serialization/jsondictionaryconverter_tdictionary,tkey,tvalue_/
---
## JsonDictionaryConverter< TDictionary, TKey, TValue > class




```cpp
template<typename TDictionary,typename TKey,typename TValue>class JsonDictionaryConverter< TDictionary, TKey, TValue > : public System::Text::Json::Serialization::JsonDictionaryConverter<TDictionary>
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [get_ElementType](./get_elementtype/)() override |  |
| [get_KeyType](./get_keytype/)() override |  |
| [OnTryRead](./ontryread/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>, ReadStack\&, TDictionary\&) override |  |
| [OnTryWrite](./ontrywrite/)(System::SharedPtr\<Utf8JsonWriter\>, TDictionary, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Imposta il n‑esimo argomento del modello come puntatore debole (anziché condiviso). Consente di passare i puntatori nei contenitori alla modalità debole. |
## Vedi anche

* Class [JsonDictionaryConverter< TDictionary >](../jsondictionaryconverter_tdictionary_/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
