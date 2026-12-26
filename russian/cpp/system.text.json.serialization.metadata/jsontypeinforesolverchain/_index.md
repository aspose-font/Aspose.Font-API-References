---
title: "Класс System::Text::Json::Serialization::Metadata::JsonTypeInfoResolverChain"
linktitle: "JsonTypeInfoResolverChain"
second_title: "Aspose.Font для C++"
description: "Как использовать класс System::Text::Json::Serialization::Metadata::JsonTypeInfoResolverChain в C++."
type: docs
weight: 1800
url: /ru/cpp/system.text.json.serialization.metadata/jsontypeinforesolverchain/
---
## JsonTypeInfoResolverChain class




```cpp
class JsonTypeInfoResolverChain : public System::Text::Json::Serialization::ConfigurationList<System::SharedPtr<IJsonTypeInfoResolver>>,
                                  public System::Text::Json::Serialization::Metadata::IJsonTypeInfoResolver,
                                  public System::Text::Json::Serialization::Metadata::IBuiltInJsonTypeInfoResolver
```

## Методы

| Метод | Описание |
| --- | --- |
| [AddFlattened](./addflattened/)(System::SharedPtr\<IJsonTypeInfoResolver\>) |  |
| [get_IsReadOnly](./get_isreadonly/)() const override | Проверяет, является ли коллекция только для чтения. |
| [GetTypeInfo](./gettypeinfo/)(const TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [JsonTypeInfoResolverChain](./jsontypeinforesolverchain/)() |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Установите n‑й шаблонный аргумент как слабый указатель (а не shared). Позволяет переключать указатели в контейнерах в режим weak. |
| [ToString](./tostring/)() const override | Аналог метода C# [Object.ToString()](../../system/object/tostring/). Позволяет преобразовывать пользовательские объекты в строку. |
## См. также

* Class [ConfigurationList](../../system.text.json.serialization/configurationlist/)
* Class [IJsonTypeInfoResolver](../ijsontypeinforesolver/)
* Class [IBuiltInJsonTypeInfoResolver](../ibuiltinjsontypeinforesolver/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
