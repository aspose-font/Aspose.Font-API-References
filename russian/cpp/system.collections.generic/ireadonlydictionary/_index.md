---
title: "Класс System::Collections::Generic::IReadOnlyDictionary"
linktitle: "IReadOnlyDictionary"
second_title: "Aspose.Font для C++"
description: "Класс System::Collections::Generic::IReadOnlyDictionary. Интерфейс для контейнеров, похожих на словари, только для чтения. Объекты этого класса должны создаваться только с помощью функции System::MakeObject(). Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель System::SmartPtr и используйте этот указатель для передачи его в функции в качестве аргумента в C++."
type: docs
weight: 2900
url: /ru/cpp/system.collections.generic/ireadonlydictionary/
---
## IReadOnlyDictionary class


Интерфейс для контейнеров, похожих на словари, только для чтения. Объекты этого класса должны создаваться только с помощью функции [System::MakeObject()](../../system/makeobject/). Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель [System::SmartPtr](../../system/smartptr/) и используйте этот указатель для передачи его в функции в качестве аргумента.

```cpp
template<typename TKey,typename TValue>class IReadOnlyDictionary : public System::Collections::Generic::IReadOnlyCollection<KeyValuePair<TKey, TValue>>
```


| Параметр | Описание |
| --- | --- |
| TKey | Тип ключа. |
| TValue | Тип значения. |
## Методы

| Метод | Описание |
| --- | --- |
| virtual [ContainsKey](./containskey/)(const TKey\&) const | Информация RTTI. |
| virtual [idx_get](./idx_get/)(const TKey\&) const | Функция получения. |
| virtual [TryGetValue](./trygetvalue/)(const TKey\&, TValue\&) const | Ищет значение и извлекает его, если найдено. |

## См. также

* Class [IReadOnlyCollection](../ireadonlycollection/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
