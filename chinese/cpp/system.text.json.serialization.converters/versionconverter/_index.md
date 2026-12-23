---
title: "System::Text::Json::Serialization::Converters::VersionConverter 类"
linktitle: "VersionConverter"
second_title: "Aspose.Font 适用于 C++"
description: "如何在 C++ 中使用 System::Text::Json::Serialization::Converters::VersionConverter 类。"
type: docs
weight: 5700
url: /zh/cpp/system.text.json.serialization.converters/versionconverter/
---
## VersionConverter class




```cpp
class VersionConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<Version>
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | 将第 n 个模板参数设置为弱指针（而不是共享指针）。允许在容器中将指针切换为弱模式。 |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, Version, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, Version, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
## 另请参阅

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
