---
title: "System::Text::Json::Serialization::Converters::ObjectWithParameterizedConstructorConverter sınıfı"
linktitle: "ObjectWithParameterizedConstructorConverter"
second_title: "Aspose.Font C++ için"
description: "C++'ta System::Text::Json::Serialization::Converters::ObjectWithParameterizedConstructorConverter sınıfını nasıl kullanılır."
type: docs
weight: 4200
url: /tr/cpp/system.text.json.serialization.converters/objectwithparameterizedconstructorconverter/
---
## ObjectWithParameterizedConstructorConverter class




```cpp
template<typename T>class ObjectWithParameterizedConstructorConverter : public System::Text::Json::Serialization::Converters::ObjectDefaultConverter<T>
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [get_ConstructorIsParameterized](./get_constructorisparameterized/)() override |  |
| [OnTryRead](./ontryread/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>, ReadStack\&, T\&) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | n'inci şablon argümanını zayıf gösterici (paylaşımlı yerine) olarak ayarlayın. Kapsayıcılardaki göstergeleri zayıf moda geçişe izin verir. |
## Ayrıca Bakınız

* Class [ObjectDefaultConverter](../objectdefaultconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
