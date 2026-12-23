---
title: "System::Text::Json::Serialization::JsonResumableConverter 类"
linktitle: "JsonResumableConverter"
second_title: "Aspose.Font 适用于 C++"
description: "如何在 C++ 中使用 System::Text::Json::Serialization::JsonResumableConverter 类。"
type: docs
weight: 1600
url: /zh/cpp/system.text.json.serialization/jsonresumableconverter/
---
## JsonResumableConverter class




```cpp
template<typename T>class JsonResumableConverter : public System::Text::Json::Serialization::JsonConverter<T>
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [get_HandleNull](./get_handlenull/)() override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | 将第 n 个模板参数设置为弱指针（而不是共享指针）。允许在容器中将指针切换为弱模式。 |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## 另请参阅

* Class [JsonConverter](../jsonconverter/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
