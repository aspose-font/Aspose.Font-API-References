---
title: "System::Text::Json::Serialization::Converters::JsonValueConverter فئة"
linktitle: "JsonValueConverter"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام System::Text::Json::Serialization::Converters::JsonValueConverter الفئة في C++."
type: docs
weight: 3500
url: /ar/cpp/system.text.json.serialization.converters/jsonvalueconverter/
---
## JsonValueConverter class




```cpp
class JsonValueConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<Nodes::JsonValueBase>>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| static [ReadNonNullPrimitiveValue](./readnonnullprimitivevalue/)(Utf8JsonReader\&, Nodes::JsonNodeOptions) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | تعيين الوسيط n'th للقالب إلى مؤشر ضعيف (بدلاً من مشترك). يسمح بتبديل المؤشرات في الحاويات إلى الوضع الضعيف. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Nodes::JsonValueBase\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## انظر أيضًا

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
