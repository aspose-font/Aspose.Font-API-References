---
title: "System::Text::Json::Serialization::Converters::ByteArrayConverter الفئة"
linktitle: "ByteArrayConverter"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام الفئة System::Text::Json::Serialization::Converters::ByteArrayConverter في C++."
type: docs
weight: 300
url: /ar/cpp/system.text.json.serialization.converters/bytearrayconverter/
---
## ByteArrayConverter class




```cpp
class ByteArrayConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<Array<uint8_t>>>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)(JsonNumberHandling) override |  |
| [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | تعيين الوسيط n'th للقالب إلى مؤشر ضعيف (بدلاً من مشترك). يسمح بتبديل المؤشرات في الحاويات إلى الوضع الضعيف. |
| [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Array\<uint8_t\>\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## انظر أيضًا

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
