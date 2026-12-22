---
title: "System::Text::Json::Serialization::Converters::ByteConverter فئة"
linktitle: "ByteConverter"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام فئة System::Text::Json::Serialization::Converters::ByteConverter في C++."
type: docs
weight: 400
url: /ar/cpp/system.text.json.serialization.converters/byteconverter/
---
## ByteConverter class




```cpp
class ByteConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<uint8_t>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [ByteConverter](./byteconverter/)() |  |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadNumberWithCustomHandling](./readnumberwithcustomhandling/)(Utf8JsonReader\&, JsonNumberHandling, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | تعيين الوسيط n'th للقالب إلى مؤشر ضعيف (بدلاً من مشترك). يسمح بتبديل المؤشرات في الحاويات إلى الوضع الضعيف. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, uint8_t, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, uint8_t, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
| [WriteNumberWithCustomHandling](./writenumberwithcustomhandling/)(System::SharedPtr\<Utf8JsonWriter\>, uint8_t, JsonNumberHandling) override |  |
## انظر أيضًا

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
