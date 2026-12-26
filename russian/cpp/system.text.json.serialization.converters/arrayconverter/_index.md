---
title: "Класс System::Text::Json::Serialization::Converters::ArrayConverter"
linktitle: "ArrayConverter"
second_title: "Aspose.Font для C++"
description: "Как использовать класс System::Text::Json::Serialization::Converters::ArrayConverter в C++."
type: docs
weight: 100
url: /ru/cpp/system.text.json.serialization.converters/arrayconverter/
---
## ArrayConverter class




```cpp
template<typename TCollection,typename TElement>class ArrayConverter : public System::Text::Json::Serialization::Converters::IEnumerableDefaultConverter<System::SharedPtr<Array<TElement>>, TElement>
```

## Методы

| Метод | Описание |
| --- | --- |
| [get_CanHaveMetadata](./get_canhavemetadata/)() override |  |
| [get_IsConvertibleCollection](./get_isconvertiblecollection/)() override |  |
| [get_SupportsCreateObjectDelegate](./get_supportscreateobjectdelegate/)() override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Установите n‑й шаблонный аргумент как слабый указатель (а не shared). Позволяет переключать указатели в контейнерах в режим weak. |
## См. также

* Class [IEnumerableDefaultConverter](../ienumerabledefaultconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
