---
title: "الفئة System::Text::Json::Serialization::Converters::DictionaryDefaultConverter"
linktitle: "DictionaryDefaultConverter"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام الفئة System::Text::Json::Serialization::Converters::DictionaryDefaultConverter في C++."
type: docs
weight: 1100
url: /ar/cpp/system.text.json.serialization.converters/dictionarydefaultconverter/
---
## DictionaryDefaultConverter class




```cpp
template<typename TDictionary,typename TKey,typename TValue>class DictionaryDefaultConverter : public System::Text::Json::Serialization::JsonDictionaryConverter<TDictionary, TKey, TValue>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_CanHaveMetadata](./get_canhavemetadata/)() override |  |
| [OnWriteResume](./onwriteresume/)(System::SharedPtr\<Utf8JsonWriter\>, TDictionary, System::SharedPtr\<JsonSerializerOptions\>, WriteStack\&) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | تعيين الوسيط n'th للقالب إلى مؤشر ضعيف (بدلاً من مشترك). يسمح بتبديل المؤشرات في الحاويات إلى الوضع الضعيف. |
## انظر أيضًا

* Class [JsonDictionaryConverter< TDictionary, TKey, TValue >](../../system.text.json.serialization/jsondictionaryconverter_tdictionary,tkey,tvalue_/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
