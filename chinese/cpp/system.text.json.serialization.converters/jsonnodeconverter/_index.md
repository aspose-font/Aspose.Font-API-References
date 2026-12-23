---
title: "System::Text::Json::Serialization::Converters::JsonNodeConverter 类"
linktitle: "JsonNodeConverter"
second_title: "Aspose.Font 适用于 C++"
description: "如何在 C++ 中使用 System::Text::Json::Serialization::Converters::JsonNodeConverter 类。"
type: docs
weight: 3200
url: /zh/cpp/system.text.json.serialization.converters/jsonnodeconverter/
---
## JsonNodeConverter class




```cpp
class JsonNodeConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<Nodes::JsonNode>>
```

## 方法

| 方法 | 描述 |
| --- | --- |
| static [Create](./create/)(JsonElement, Nullable\<Nodes::JsonNodeOptions\>) |  |
| static [get_Instance](./get_instance/)() |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| static [ReadAsJsonElement](./readasjsonelement/)(Utf8JsonReader\&, Nodes::JsonNodeOptions) |  |
| static [ReadAsJsonNode](./readasjsonnode/)(Utf8JsonReader\&, Nodes::JsonNodeOptions) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | 将第 n 个模板参数设置为弱指针（而不是共享指针）。允许在容器中将指针切换为弱模式。 |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Nodes::JsonNode\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## 另请参阅

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
