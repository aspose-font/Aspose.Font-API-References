---
title: "System::Text::Json::Serialization::JsonDictionaryConverter< TDictionary, TKey, TValue > 类"
linktitle: "JsonDictionaryConverter< TDictionary, TKey, TValue >"
second_title: "Aspose.Font 适用于 C++"
description: "如何在 C++ 中使用 System::Text::Json::Serialization::JsonDictionaryConverter< TDictionary, TKey, TValue > 类。"
type: docs
weight: 1300
url: /zh/cpp/system.text.json.serialization/jsondictionaryconverter_tdictionary,tkey,tvalue_/
---
## JsonDictionaryConverter< TDictionary, TKey, TValue > class




```cpp
template<typename TDictionary,typename TKey,typename TValue>class JsonDictionaryConverter< TDictionary, TKey, TValue > : public System::Text::Json::Serialization::JsonDictionaryConverter<TDictionary>
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [get_ElementType](./get_elementtype/)() override |  |
| [get_KeyType](./get_keytype/)() override |  |
| [OnTryRead](./ontryread/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>, ReadStack\&, TDictionary\&) override |  |
| [OnTryWrite](./ontrywrite/)(System::SharedPtr\<Utf8JsonWriter\>, TDictionary, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | 将第 n 个模板参数设置为弱指针（而不是共享指针）。允许在容器中将指针切换为弱模式。 |
## 另请参阅

* Class [JsonDictionaryConverter< TDictionary >](../jsondictionaryconverter_tdictionary_/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
