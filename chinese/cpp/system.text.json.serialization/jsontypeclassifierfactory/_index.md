---
title: "System::Text::Json::Serialization::JsonTypeClassifierFactory 类"
linktitle: "JsonTypeClassifierFactory"
second_title: "Aspose.Font 适用于 C++"
description: "如何在 C++ 中使用 System::Text::Json::Serialization::JsonTypeClassifierFactory 类。"
type: docs
weight: 2100
url: /zh/cpp/system.text.json.serialization/jsontypeclassifierfactory/
---
## JsonTypeClassifierFactory class




```cpp
template<typename T>class JsonTypeClassifierFactory : public System::Text::Json::Serialization::JsonTypeClassifierFactoryBase
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [CanClassify](./canclassify/)(System::SharedPtr\<JsonTypeClassifierContext\>) override |  |
| virtual [CreateJsonClassifier](../jsontypeclassifierfactorybase/createjsonclassifier/)(System::SharedPtr\<JsonTypeClassifierContext\>, System::SharedPtr\<JsonSerializerOptions\>) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | 将第 n 个模板参数设置为弱指针（而不是共享指针）。允许在容器中将指针切换为弱模式。 |
## 另请参阅

* Class [JsonTypeClassifierFactoryBase](../jsontypeclassifierfactorybase/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
