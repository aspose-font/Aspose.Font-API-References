---
title: "System::Text::Json::Serialization::Converters::EnumConverter فئة"
linktitle: "EnumConverter"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام System::Text::Json::Serialization::Converters::EnumConverter فئة في C++."
type: docs
weight: 1400
url: /ar/cpp/system.text.json.serialization.converters/enumconverter/
---
## EnumConverter class




```cpp
template<typename T>class EnumConverter : public System::Text::Json::Serialization::Converters::JsonPrimitiveConverter<T>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [EnumConverter](./enumconverter/)(EnumConverterOptions, System::SharedPtr\<JsonNamingPolicy\>, System::SharedPtr\<JsonSerializerOptions\>) |  |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [ReadAsPropertyNameCore](./readaspropertynamecore/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | تعيين الوسيط n'th للقالب إلى مؤشر ضعيف (بدلاً من مشترك). يسمح بتبديل المؤشرات في الحاويات إلى الوضع الضعيف. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [WriteAsPropertyNameCore](./writeaspropertynamecore/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>, bool) override |  |
## انظر أيضًا

* Class [JsonPrimitiveConverter](../jsonprimitiveconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
