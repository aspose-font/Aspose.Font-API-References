---
title: "System::Text::Json::Serialization::JsonCollectionConverter 类"
linktitle: "JsonCollectionConverter"
second_title: "Aspose.Font 适用于 C++"
description: "如何在 C++ 中使用 System::Text::Json::Serialization::JsonCollectionConverter 类。"
type: docs
weight: 700
url: /zh/cpp/system.text.json.serialization/jsoncollectionconverter/
---
## JsonCollectionConverter class




```cpp
template<typename TCollection,typename TElement>class JsonCollectionConverter : public System::Text::Json::Serialization::JsonResumableConverter<TCollection>
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [get_ElementType](./get_elementtype/)() override |  |
| [get_SupportsCreateObjectDelegate](./get_supportscreateobjectdelegate/)() override |  |
| [OnTryRead](./ontryread/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>, ReadStack\&, TCollection\&) override |  |
| [OnTryWrite](./ontrywrite/)(System::SharedPtr\<Utf8JsonWriter\>, TCollection, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | 将第 n 个模板参数设置为弱指针（而不是共享指针）。允许在容器中将指针切换为弱模式。 |
## 另请参阅

* Class [JsonResumableConverter](../jsonresumableconverter/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
