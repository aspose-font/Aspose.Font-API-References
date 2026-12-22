---
title: "System::Text::Json::Serialization::Converters::DateTimeOffsetConverter فئة"
linktitle: "DateTimeOffsetConverter"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام System::Text::Json::Serialization::Converters::DateTimeOffsetConverter الفئة في C++."
type: docs
weight: 800
url: /ar/cpp/system.text.json.serialization.converters/datetimeoffsetconverter/
---
## DateTimeOffsetConverter class




```cpp
class DateTimeOffsetConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<DateTimeOffset>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | تعيين الوسيط n'th للقالب إلى مؤشر ضعيف (بدلاً من مشترك). يسمح بتبديل المؤشرات في الحاويات إلى الوضع الضعيف. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, DateTimeOffset, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, DateTimeOffset, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
## انظر أيضًا

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
