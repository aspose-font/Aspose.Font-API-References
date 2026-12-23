---
title: "System::Text::Json::Serialization::Converters::Int32Converter 类"
linktitle: "Int32Converter"
second_title: "Aspose.Font 适用于 C++"
description: "如何在 C++ 中使用 System::Text::Json::Serialization::Converters::Int32Converter 类."
type: docs
weight: 2500
url: /zh/cpp/system.text.json.serialization.converters/int32converter/
---
## Int32Converter class




```cpp
class Int32Converter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<int32_t>
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Int32Converter](./int32converter/)() |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadNumberWithCustomHandling](./readnumberwithcustomhandling/)(Utf8JsonReader\&, JsonNumberHandling, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | 将第 n 个模板参数设置为弱指针（而不是共享指针）。允许在容器中将指针切换为弱模式。 |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, int32_t, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, int32_t, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
| [WriteNumberWithCustomHandling](./writenumberwithcustomhandling/)(System::SharedPtr\<Utf8JsonWriter\>, int32_t, JsonNumberHandling) override |  |
## 另请参阅

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
