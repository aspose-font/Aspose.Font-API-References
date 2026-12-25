---
title: "System::Text::Json::Serialization::Converters::IDictionaryOfTKeyTValueConverter فئة"
linktitle: "IDictionaryOfTKeyTValueConverter"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام System::Text::Json::Serialization::Converters::IDictionaryOfTKeyTValueConverter الفئة في C++."
type: docs
weight: 1800
url: /ar/cpp/system.text.json.serialization.converters/idictionaryoftkeytvalueconverter/
---
## IDictionaryOfTKeyTValueConverter class




```cpp
template<typename TDictionary,typename TKey,typename TValue>class IDictionaryOfTKeyTValueConverter : public System::Text::Json::Serialization::Converters::DictionaryDefaultConverter<TDictionary, TKey, TValue>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [ConfigureJsonTypeInfo](./configurejsontypeinfo/)(System::SharedPtr\<Metadata::JsonTypeInfoBase\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [get_CanPopulate](./get_canpopulate/)() override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | تعيين الوسيط n'th للقالب إلى مؤشر ضعيف (بدلاً من مشترك). يسمح بتبديل المؤشرات في الحاويات إلى الوضع الضعيف. |
## انظر أيضًا

* Class [DictionaryDefaultConverter](../dictionarydefaultconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
