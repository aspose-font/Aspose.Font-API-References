---
title: "فئة System::Text::Json::Serialization::JsonConverter"
linktitle: "JsonConverter"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام فئة System::Text::Json::Serialization::JsonConverter في C++."
type: docs
weight: 800
url: /ar/cpp/system.text.json.serialization/jsonconverter/
---
## JsonConverter class




```cpp
template<typename T>class JsonConverter : public System::Text::Json::Serialization::JsonConverterBase
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [CanConvert](./canconvert/)(const System::TypeInfo\&) override |  |
| virtual [get_HandleNull](./get_handlenull/)() |  |
| [get_Type](./get_type/)() override |  |
| virtual [Read](./read/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) |  |
| virtual [ReadAsPropertyName](./readaspropertyname/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | تعيين الوسيط n'th للقالب إلى مؤشر ضعيف (بدلاً من مشترك). يسمح بتبديل المؤشرات في الحاويات إلى الوضع الضعيف. |
| virtual [Write](./write/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>) |  |
| virtual [WriteAsPropertyName](./writeaspropertyname/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>) |  |
## انظر أيضًا

* Class [JsonConverterBase](../jsonconverterbase/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
