---
title: "الفئة System::Text::Json::Serialization::Converters::DecimalConverter"
linktitle: "DecimalConverter"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام الفئة System::Text::Json::Serialization::Converters::DecimalConverter في C++."
type: docs
weight: 900
url: /ar/cpp/system.text.json.serialization.converters/decimalconverter/
---
## DecimalConverter class




```cpp
class DecimalConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<Decimal>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [DecimalConverter](./decimalconverter/)() |  |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadNumberWithCustomHandling](./readnumberwithcustomhandling/)(Utf8JsonReader\&, JsonNumberHandling, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | تعيين الوسيط n'th للقالب إلى مؤشر ضعيف (بدلاً من مشترك). يسمح بتبديل المؤشرات في الحاويات إلى الوضع الضعيف. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, Decimal, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, Decimal, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
| [WriteNumberWithCustomHandling](./writenumberwithcustomhandling/)(System::SharedPtr\<Utf8JsonWriter\>, Decimal, JsonNumberHandling) override |  |
## انظر أيضًا

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
