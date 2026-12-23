---
title: "System::Text::Json::Nodes::JsonValueCustomized 类"
linktitle: "JsonValueCustomized"
second_title: "Aspose.Font 适用于 C++"
description: "如何在 C++ 中使用 System::Text::Json::Nodes::JsonValueCustomized 类。"
type: docs
weight: 700
url: /zh/cpp/system.text.json.nodes/jsonvaluecustomized/
---
## JsonValueCustomized class




```cpp
template<typename TValue>class JsonValueCustomized : public System::Text::Json::Nodes::JsonValue<TValue>
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [DeepCloneCore](./deepclonecore/)() override |  |
| [JsonValueCustomized](./jsonvaluecustomized/)(TValue, System::SharedPtr\<Serialization::Metadata::JsonTypeInfo\<TValue\>\>, Nullable\<JsonNodeOptions\>) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | 将第 n 个模板参数设置为弱指针（而不是共享指针）。允许在容器中将指针切换为弱模式。 |
| [WriteTo](./writeto/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## 字段

| 字段 | 描述 |
| --- | --- |
| [Value](../jsonvalue/value/) |  |
## 另请参阅

* Class [JsonValue](../jsonvalue/)
* Namespace [System::Text::Json::Nodes](../)
* Library [Aspose.Font for C++](../../)
