---
title: "System::Text::Json::Serialization::Converters::GuidConverter فئة"
linktitle: "GuidConverter"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام System::Text::Json::Serialization::Converters::GuidConverter الفئة في C++."
type: docs
weight: 1500
url: /ar/cpp/system.text.json.serialization.converters/guidconverter/
---
## GuidConverter class




```cpp
class GuidConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<Guid>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | تعيين الوسيط n'th للقالب إلى مؤشر ضعيف (بدلاً من مشترك). يسمح بتبديل المؤشرات في الحاويات إلى الوضع الضعيف. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, Guid, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, Guid, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
## انظر أيضًا

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
