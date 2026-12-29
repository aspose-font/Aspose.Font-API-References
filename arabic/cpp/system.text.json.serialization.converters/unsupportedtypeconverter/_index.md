---
title: "System::Text::Json::Serialization::Converters::UnsupportedTypeConverter فئة"
linktitle: "UnsupportedTypeConverter"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام فئة System::Text::Json::Serialization::Converters::UnsupportedTypeConverter في C++."
type: docs
weight: 5500
url: /ar/cpp/system.text.json.serialization.converters/unsupportedtypeconverter/
---
## UnsupportedTypeConverter class




```cpp
template<typename T>class UnsupportedTypeConverter : public System::Text::Json::Serialization::JsonConverter<T>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_ErrorMessage](./get_errormessage/)() |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | تعيين الوسيط n'th للقالب إلى مؤشر ضعيف (بدلاً من مشترك). يسمح بتبديل المؤشرات في الحاويات إلى الوضع الضعيف. |
| [UnsupportedTypeConverter](./unsupportedtypeconverter/)(String) |  |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## انظر أيضًا

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
