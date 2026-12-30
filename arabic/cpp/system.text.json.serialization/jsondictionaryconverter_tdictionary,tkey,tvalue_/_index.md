---
title: "الفئة System::Text::Json::Serialization::JsonDictionaryConverter< TDictionary, TKey, TValue >"
linktitle: "JsonDictionaryConverter< TDictionary, TKey, TValue >"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام الفئة System::Text::Json::Serialization::JsonDictionaryConverter< TDictionary, TKey, TValue > في C++."
type: docs
weight: 1300
url: /ar/cpp/system.text.json.serialization/jsondictionaryconverter_tdictionary,tkey,tvalue_/
---
## JsonDictionaryConverter< TDictionary, TKey, TValue > class




```cpp
template<typename TDictionary,typename TKey,typename TValue>class JsonDictionaryConverter< TDictionary, TKey, TValue > : public System::Text::Json::Serialization::JsonDictionaryConverter<TDictionary>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_ElementType](./get_elementtype/)() override |  |
| [get_KeyType](./get_keytype/)() override |  |
| [OnTryRead](./ontryread/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>, ReadStack\&, TDictionary\&) override |  |
| [OnTryWrite](./ontrywrite/)(System::SharedPtr\<Utf8JsonWriter\>, TDictionary, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | تعيين الوسيط n'th للقالب إلى مؤشر ضعيف (بدلاً من مشترك). يسمح بتبديل المؤشرات في الحاويات إلى الوضع الضعيف. |
## انظر أيضًا

* Class [JsonDictionaryConverter< TDictionary >](../jsondictionaryconverter_tdictionary_/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
