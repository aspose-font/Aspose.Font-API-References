---
title: "الفئة System::Text::Json::Serialization::JsonCollectionConverter"
linktitle: "JsonCollectionConverter"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام الفئة System::Text::Json::Serialization::JsonCollectionConverter في C++."
type: docs
weight: 700
url: /ar/cpp/system.text.json.serialization/jsoncollectionconverter/
---
## JsonCollectionConverter class




```cpp
template<typename TCollection,typename TElement>class JsonCollectionConverter : public System::Text::Json::Serialization::JsonResumableConverter<TCollection>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_ElementType](./get_elementtype/)() override |  |
| [get_SupportsCreateObjectDelegate](./get_supportscreateobjectdelegate/)() override |  |
| [OnTryRead](./ontryread/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>, ReadStack\&, TCollection\&) override |  |
| [OnTryWrite](./ontrywrite/)(System::SharedPtr\<Utf8JsonWriter\>, TCollection, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | تعيين الوسيط n'th للقالب إلى مؤشر ضعيف (بدلاً من مشترك). يسمح بتبديل المؤشرات في الحاويات إلى الوضع الضعيف. |
## انظر أيضًا

* Class [JsonResumableConverter](../jsonresumableconverter/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
