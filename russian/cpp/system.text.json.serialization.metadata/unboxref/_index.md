---
title: "Метод System::Text::Json::Serialization::Metadata::UnboxRef"
linktitle: "UnboxRef"
second_title: "Aspose.Font для C++"
description: "Метод System::Text::Json::Serialization::Metadata::UnboxRef. Разворачивает упакованный тип значения в изменяемую ссылку, позволяя модифицировать упакованное значение на месте. Поддерживает только обёртки BoxedValue<T> для типов значений, не наследуемых от Object в C++."
type: docs
weight: 2400
url: /ru/cpp/system.text.json.serialization.metadata/unboxref/
---
## System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr\<Object\>\&) method


Разворачивает упакованный тип значения в изменяемую ссылку, позволяя модифицировать упакованное значение на месте. Поддерживает только обёртки [BoxedValue<T>](../../system/boxedvalue/) для типов значений, не наследуемых от [Object](../../system/object/).

```cpp
template<class T> std::enable_if<!std::is_enum<T>::value &&IsBoxable<T>::value &&!std::is_base_of<Object, T>::value, T &>::type System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr<Object> &obj)
```


| Параметр | Описание |
| --- | --- |
| T | Тип значения не наследуется от [Object](../../system/object/). |

| Параметр | Тип | Описание |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../system/object/) для развёртывания. |

### ReturnValue

Изменяемая ссылка на сохранённое значение.

## См. также

* Class [Object](../../system/object/)
* Class [SmartPtr](../../system/smartptr/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
## System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr\<Object\>\&) method


Разворачивает упакованный тип значения в изменяемую ссылку, позволяя модифицировать упакованное значение на месте. Поддерживает как обёртки [BoxedValue<T>](../../system/boxedvalue/), так и необработанные экземпляры T.

```cpp
template<class T> std::enable_if<!std::is_enum<T>::value &&IsBoxable<T>::value &&std::is_base_of<Object, T>::value, T &>::type System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr<Object> &obj)
```


| Параметр | Описание |
| --- | --- |
| T | Тип значения наследуется от [Object](../../system/object/). |

| Параметр | Тип | Описание |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../system/object/) для развёртывания. |

### ReturnValue

Изменяемая ссылка на сохранённое значение.

## См. также

* Class [Object](../../system/object/)
* Class [SmartPtr](../../system/smartptr/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
