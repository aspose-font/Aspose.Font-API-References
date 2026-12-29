---
title: "System::Text::Json::Serialization::Converters::ArrayConverter فئة"
linktitle: "ArrayConverter"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام System::Text::Json::Serialization::Converters::ArrayConverter الفئة في C++."
type: docs
weight: 100
url: /ar/cpp/system.text.json.serialization.converters/arrayconverter/
---
## ArrayConverter class




```cpp
template<typename TCollection,typename TElement>class ArrayConverter : public System::Text::Json::Serialization::Converters::IEnumerableDefaultConverter<System::SharedPtr<Array<TElement>>, TElement>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_CanHaveMetadata](./get_canhavemetadata/)() override |  |
| [get_IsConvertibleCollection](./get_isconvertiblecollection/)() override |  |
| [get_SupportsCreateObjectDelegate](./get_supportscreateobjectdelegate/)() override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | تعيين الوسيط n'th للقالب إلى مؤشر ضعيف (بدلاً من مشترك). يسمح بتبديل المؤشرات في الحاويات إلى الوضع الضعيف. |
## انظر أيضًا

* Class [IEnumerableDefaultConverter](../ienumerabledefaultconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
