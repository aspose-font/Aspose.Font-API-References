---
title: "System::Text::Json::Serialization::Converters::ObjectDefaultConverter الفئة"
linktitle: "ObjectDefaultConverter"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام الفئة System::Text::Json::Serialization::Converters::ObjectDefaultConverter في C++."
type: docs
weight: 4100
url: /ar/cpp/system.text.json.serialization.converters/objectdefaultconverter/
---
## ObjectDefaultConverter class




```cpp
template<typename T>class ObjectDefaultConverter : public System::Text::Json::Serialization::JsonObjectConverter<T>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_CanHaveMetadata](./get_canhavemetadata/)() override |  |
| [get_SupportsCreateObjectDelegate](./get_supportscreateobjectdelegate/)() override |  |
| [OnTryRead](./ontryread/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>, ReadStack\&, T\&) override |  |
| [OnTryWrite](./ontrywrite/)(System::SharedPtr\<Utf8JsonWriter\>, T, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) override |  |
| static [PopulatePropertiesFastPath](./populatepropertiesfastpath/)(System::SharedPtr\<Object\>, System::SharedPtr\<Metadata::JsonTypeInfoBase\>, System::SharedPtr\<JsonSerializerOptions\>, Utf8JsonReader\&, ReadStack\&) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | تعيين الوسيط n'th للقالب إلى مؤشر ضعيف (بدلاً من مشترك). يسمح بتبديل المؤشرات في الحاويات إلى الوضع الضعيف. |
## انظر أيضًا

* Class [JsonObjectConverter](../../system.text.json.serialization/jsonobjectconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
