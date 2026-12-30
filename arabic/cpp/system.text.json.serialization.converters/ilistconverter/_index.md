---
title: "System::Text::Json::Serialization::Converters::IListConverter فئة"
linktitle: "IListConverter"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام فئة System::Text::Json::Serialization::Converters::IListConverter في C++."
type: docs
weight: 2200
url: /ar/cpp/system.text.json.serialization.converters/ilistconverter/
---
## IListConverter class




```cpp
template<typename TCollection>class IListConverter : public System::Text::Json::Serialization::JsonCollectionConverter<TCollection, System::SharedPtr<Object>>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [ConfigureJsonTypeInfo](./configurejsontypeinfo/)(System::SharedPtr\<Metadata::JsonTypeInfoBase\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [get_CanPopulate](./get_canpopulate/)() override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | تعيين الوسيط n'th للقالب إلى مؤشر ضعيف (بدلاً من مشترك). يسمح بتبديل المؤشرات في الحاويات إلى الوضع الضعيف. |
## انظر أيضًا

* Class [JsonCollectionConverter](../../system.text.json.serialization/jsoncollectionconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
