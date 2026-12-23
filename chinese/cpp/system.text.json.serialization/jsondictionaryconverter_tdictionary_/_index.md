---
title: "System::Text::Json::Serialization::JsonDictionaryConverter< TDictionary > 类"
linktitle: "JsonDictionaryConverter< TDictionary >"
second_title: "Aspose.Font 适用于 C++"
description: "如何在 C++ 中使用 System::Text::Json::Serialization::JsonDictionaryConverter< TDictionary > 类。"
type: docs
weight: 1200
url: /zh/cpp/system.text.json.serialization/jsondictionaryconverter_tdictionary_/
---
## JsonDictionaryConverter< TDictionary > class




```cpp
template<typename TDictionary>class JsonDictionaryConverter< TDictionary > : public System::Text::Json::Serialization::JsonResumableConverter<TDictionary>
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [get_SupportsCreateObjectDelegate](./get_supportscreateobjectdelegate/)() override |  |
| virtual [OnWriteResume](./onwriteresume/)(System::SharedPtr\<Utf8JsonWriter\>, TDictionary, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | 将第 n 个模板参数设置为弱指针（而不是共享指针）。允许在容器中将指针切换为弱模式。 |
## 另请参阅

* Class [JsonResumableConverter](../jsonresumableconverter/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
