---
title: "System::Text::Json::Serialization::Converters::ObjectConverter 类"
linktitle: "ObjectConverter"
second_title: "Aspose.Font 适用于 C++"
description: "如何在 C++ 中使用 System::Text::Json::Serialization::Converters::ObjectConverter 类。"
type: docs
weight: 4000
url: /zh/cpp/system.text.json.serialization.converters/objectconverter/
---
## ObjectConverter class




```cpp
class ObjectConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<Object>>
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [ObjectConverter](./objectconverter/)() |  |
| [ReadAsPropertyName](./readaspropertyname/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | 将第 n 个模板参数设置为弱指针（而不是共享指针）。允许在容器中将指针切换为弱模式。 |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Object\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyName](./writeaspropertyname/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Object\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Object\>, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
## 另请参阅

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
